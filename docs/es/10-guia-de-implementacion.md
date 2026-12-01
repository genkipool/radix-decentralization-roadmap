[← Índice](../../README.es.md) · [Anterior: Capítulo 9: nodos más ligeros (RAM y disco) y migración de Java a Rust](09-nodos-ligeros.md) · [Siguiente: Capítulo 11: etapa final B, migración a Hyperscale](11-evolucion-hyperscale.md)

<a id="s10"></a>

# 10. Cómo se construye el sustituto del Gateway: indexador, lecturas en el nodo y archivo

Las secciones de este capítulo heredan la valoración (¿es posible?, dificultad y esfuerzo) de lo que implementan:

- 10.1 → recuadro de la estrategia E3 (capítulo [4](04-05-estrategias.md#s4));
- 10.2 → su propio recuadro;
- 10.3 → recuadro de la estrategia E2 (capítulo [4](04-05-estrategias.md#s4));
- 10.4 → recuadro de la sección [10.2](#s10-2) y tabla de la conclusión;
- 10.5 → su propio recuadro;
- 10.6 → recuadro de la sección [6.2](06-solucion-recomendada.md#s6-2);
- 10.7 → sin valoración propia (es un procedimiento);
- 10.8 → su propio recuadro.

Este capítulo explica **cómo** construir las piezas principales. Los fragmentos de código son **orientativos**: muestran la forma de la solución, no código listo para producción, y hay que ajustarlos a la versión exacta de cada dependencia.

<a id="s10-1"></a>

## 10.1 `radix-lite-indexer`: el sustituto del Gateway

Los diagramas de funcionamiento del nodo de lectura y del envío de transacciones están en el capítulo [6](06-solucion-recomendada.md#s6).

### Arquitectura

```
radix-lite-indexer/
├── crates/
│   ├── core-client/   # Cliente tipado de la Core API y la Engine State API (generado de los YAML del nodo)
│   ├── ingest/        # Bucle de ingesta del stream y escritura de índices
│   ├── store/         # Índices en RocksDB (o SQLite): esquemas y consultas
│   ├── api/           # Servidor HTTP (axum): rutas en el formato que usan hoy las apps
│   ├── submit/        # Envío y reenvío de transacciones
│   └── snapshot/      # Exportar e importar índices firmados
├── conformance/       # Pruebas que comparan respuestas con el Gateway público
└── deploy/            # docker-compose, systemd, plantilla para babylon-nodecli
```

Una ventaja importante: **Babylon tiene finalidad inmediata** (consenso BFT), así que una transacción confirmada nunca se revierte. El indexador **no necesita gestionar reorganizaciones de cadena**, lo que lo simplifica mucho frente a indexadores de otras redes.

### Modelo de datos

Todas las claves van en orden de bytes, para recorrerlas por rangos.

| Tabla | Clave | Valor | Escribe | Sirve a |
|---|---|---|---|---|
| `entity_tx` | `entity_address ‖ state_version (BE)` | bits: clase de manifiesto, ¿cambió saldo?, ¿emitió evento?, ¿depósito/retiro? | cada transacción de usuario y la génesis | historial filtrado |
| `entity_tx_by_resource` | `entity ‖ resource ‖ state_version` | delta (fungible) o ids añadidos/quitados (NFT) | idem | historial por recurso, `balance_changes` |
| `nf_location` | `resource ‖ local_id` | `vault ‖ global_owner ‖ state_version` | cambios de vaults NFT | `state/non-fungible/location`, exploradores |
| `holders` | `resource ‖ saldo invertido ‖ owner` (para recorrerlos ordenados por saldo), con un índice auxiliar `resource ‖ owner → saldo` para actualizar | saldo | cambios de vaults | `extensions/resource-holders`, exploradores |
| `subintents` | `subintent_hash` | `state_version ‖ intent_hash` | anulaciones de subintents | `transaction/subintent-status` (hasta que exista N1) |
| `role_badges` | `badge (resource[:id]) ‖ entity` | — | cambios de `RoleAssignment` | `entities-by-role-requirement` |
| `metadata_updated` | `entity ‖ key` | `state_version` | cambios del módulo de metadatos | `last_updated_at_state_version` |
| `ts_index` | `timestamp_ms` (por minuto) | `state_version` | cada transacción | navegación por fecha |
| `stats_hourly` | `hora` | contadores | cada transacción | estadísticas |
| `search_terms` | `término normalizado ‖ entity` | — | metadatos `name`, `symbol`, `tags` | búsqueda |
| `validator_epoch` | `validator ‖ epoch` | propuestas hechas y perdidas | eventos de cambio de época | uptime |
| `locker_touch` | `cuenta ‖ locker` | `state_version` del último cambio | cambios en account lockers | `state/account-lockers/touched-at` (índice f) |
| `cursor` | `"cursor"` | última `state_version` procesada | cada lote | reanudar |

### Bucle de ingesta

Pseudocódigo:

```rust
loop {
    let from = store.cursor()? + 1;
    let page = core.stream_transactions(from, LIMIT /* p. ej. 1000 */).await?;  // /core/stream/transactions
    if page.transactions.is_empty() { sleep(500ms).await; continue; }

    let mut batch = store.batch();
    for tx in page.transactions {
        match tx.ledger_transaction.kind() {
            RoundUpdate => { stats.count_round(&mut batch, &tx); continue; }   // no se indexan entidades
            Genesis | Flash | ProtocolUpdate | User => {}
        }
        let changes = decode_state_changes(&tx.receipt);                       // creados, actualizados, borrados
        index_entities(&mut batch, &tx, &changes);       // entity_tx, entity_tx_by_resource
        index_vaults(&mut batch, &tx, &changes);         // nf_location, holders (vault -> ancestro global vía ancestry)
        index_roles_and_metadata(&mut batch, &tx, &changes);
        index_subintents(&mut batch, &tx);
        index_time_and_stats(&mut batch, &tx);
    }
    batch.set_cursor(last_state_version);
    store.write(batch)?;                                  // atómico: índices y cursor juntos
}
```

**Detalles importantes:**

1. **Génesis.** Se empieza en la versión 1. Las transacciones de génesis (versiones 1-647) contienen el estado migrado de Olympia y tienen recibos muy grandes. Hay que procesarlas en streaming, sin cargar el recibo entero en memoria.
2. **Ancestro global de un vault.** El recibo dice qué vault cambió. Para saber de qué cuenta o componente es, se usa la ascendencia del nodo: se guarda al ver la creación del vault, o se consulta `/entity/info` la primera vez.
3. **Escritura atómica.** Los índices y el cursor se escriben en el mismo lote. Si el proceso se cae, se reanuda desde el cursor y repetir trabajo no causa problemas, porque las escrituras son idempotentes.
4. **Rendimiento.** Para la primera sincronización (~567 millones de versiones), descargar lotes grandes en paralelo y escribir en orden. Los cambios de ronda solo se cuentan.
5. **Datos que pide al nodo.** Pedir `transaction_format_options.balance_changes=true` y usar esos cambios de saldo, que salen de la ejecución local y no de los valores previos del recibo. Así el nodo de lectura puede aplicar R4. El nodo necesita el índice de ejecuciones locales, pero no el de cambios de cuenta (sección [9.6](09-nodos-ligeros.md#s9-6)).
6. **Caché de respuestas.** Guardar en memoria las respuestas por entidad junto con su `state_version`, e invalidarlas cuando el bucle de ingesta indexe una transacción que toque esa entidad (sección [6.4](06-solucion-recomendada.md#s6-4)).

### Capa de API

Servidor `axum` con estas capas:

- `tower_http::cors::CorsLayer`;
- un limitador por IP (por ejemplo, `tower_governor`);
- límite de tamaño de petición;
- un tiempo máximo por petición.

Cada ruta resuelve sus datos de una de estas formas:

| Ruta (formato que usan hoy las apps) | Se resuelve con |
|---|---|
| `status/gateway-status`, `transaction/construction` | Core: `/status/network-status`, `/lts/transaction/construction` |
| `transaction/preview`, `preview-v2` | Core: reenvío directo |
| `transaction/submit` | módulo `submit` (ver «Reenvío de transacciones», más abajo) |
| `transaction/status` | Core `/lts/transaction/status` + tabla de pendientes del módulo `submit`, traduciendo estados |
| `transaction/subintent-status` | índice `subintents` (o N1) |
| `transaction/committed-details` | Core `/transaction/receipt` |
| `transaction/account-deposit-pre-validation` | Core `/lts/state/account-deposit-behaviour` |
| `state/entity/details` | Core `/state/*` + Engine State (metadatos, roles, campos); agrega por recurso; `last_updated` desde `metadata_updated` |
| `state/entity/page/fungibles` | Core `/lts/state/account-all-fungible-resource-balances` (cuentas) o vaults del componente |
| `state/entity/page/non-fungibles`, `non-fungible-vault/ids` | Engine State `/object/collection/iterator` |
| `state/non-fungible/data` | Core `/state/non-fungible` |
| `state/non-fungible/location` | índice `nf_location` |
| `state/key-value-store/*` | Engine State `/kv-store/*` |
| `state/validators/list` | Core `/state/consensus-manager` + `/state/validator` |
| `stream/transactions` (con filtros) | índices `entity_tx*` + Core `/transaction/receipt` para el detalle |
| `extensions/entities-by-role-requirement/lookup` | índice `role_badges` |
| `extensions/resource-holders/page` | índice `holders` |
| `statistics/validators/uptime` | índice `validator_epoch` |
| `state/account-lockers/touched-at` | índice `locker_touch` |
| `state/account-locker/page/vaults`, `state/account/page/{resource-preferences, authorized-depositors}`, `state/entity/page/{metadata, fungible-vaults, non-fungible-vaults}` | Engine State API (colecciones y metadatos) y Core |

**Lecturas coherentes.**

- Al empezar una petición paginada, se fija `state_version = min(nodo, cursor del indexador)` y se incluye en el cursor de paginación.
- Si el nodo ya ha avanzado y la lectura actual no puede fijarse en esa versión, se devuelve la página con `ledger_state` actualizado; el formato de la API ya lo permite.
- Para lecturas exactas en el pasado reciente se activa `db.historical_substate_values.enable` en el nodo de lectura.

### Reenvío de transacciones (módulo `submit`)

```text
al recibir submit(payload):
  validar formato y ventana de época (start <= época_actual+1 < end)
  guardar en tabla `pending`: {intent_hash, payload, primer_envío, intentos=0, próximo_intento}
  enviar a Core /lts/transaction/submit
cada 5 s:
  para cada pendiente con próximo_intento <= ahora:
    estado = Core /lts/transaction/status
    si CommittedSuccess/CommittedFailure/PermanentRejection -> cerrar
    si época_actual >= end_epoch                           -> cerrar como caducada
    si intentos >= 5 o han pasado 5 min desde el primer envío -> dejar de reenviar (se sigue consultando el estado)
    si NotSeen o FateUncertain                             -> reenviar; intentos += 1;
                                                              próximo_intento = ahora + 10 s * 2^intentos
```

Son los mismos parámetros que usa hoy el Gateway: base de 10 s, ×2, hasta 5 intentos, máximo 5 minutos.

### Pruebas de conformidad

1. **Antes de que se apague el Gateway público:** grabar peticiones reales y sus respuestas, en un muestreo de las rutas de la tabla y con direcciones variadas (cuentas antiguas de Olympia, cuentas con NFT, validadores, pools).
2. **Comparar** con lo que responde el indexador campo a campo, ignorando los campos que cambian con el tiempo (`ledger_state`).
3. **Integración continua:** cada cambio del indexador pasa estas pruebas.
4. **Prueba con apps reales:** wallet Android/iOS en Stokenet y mainnet apuntando al indexador mediante Ajustes → Gateways. Recorrer saldos, NFT, staking, historial, envío y pre-autorizaciones.

### Despliegue junto al nodo

```yaml
# docker-compose (fragmento)
services:
  core:            # nodo completo, tal como hoy
    image: radixdlt/babylon-node:v1.4.0.0
    environment:
      RADIXDLT_DB_HISTORICAL_SUBSTATE_VALUES_ENABLE: "true"   # lecturas coherentes recientes
      RADIXDLT_ENTITY_LISTING_INDICES_ENABLE: "true"
      RADIXDLT_ENGINE_STATE_API_PORT: "3336"
  indexer:
    image: radix-lite-indexer:latest
    environment:
      CORE_API_URL: http://core:3333/core
      ENGINE_STATE_API_URL: http://core:3336/engine-state
      PUBLIC_BIND: 0.0.0.0:8080
      RATE_LIMIT_RPS: "20"
    volumes: [ "indexer-data:/data" ]
  proxy:           # TLS
    image: caddy:2
    ports: [ "443:443" ]
```

<a id="s10-2"></a>

## 10.2 Descubrimiento de nodos de lectura en la cadena

> [!IMPORTANT]
> - **¿Es posible?** Sí.
> - **Dificultad:** Media.
> - **Esfuerzo y plazo:** ~3-5 personas-mes en los clientes (estimación, incluye la conmutación por error y el reenvío).

**Formato propuesto.** Un metadato `api_endpoints` en el componente del validador, que el propietario puede escribir con una transacción normal. Su valor es una cadena JSON:

```json
{
  "v": 1,
  "endpoints": [
    { "url": "https://read.validador-ejemplo.org", "api": "radix-read-v1",
      "features": ["state", "submit", "history", "holders", "nf-location", "explorer"],
      "network": "mainnet" }
  ]
}
```

**Algoritmo del cliente:**

1. **Lista de arranque.** Llevar en el binario una lista de 5-10 puntos de acceso de distintos operadores, solo para el primer contacto.
2. **Lectura de la lista completa.** Leer de cualquiera de ellos el conjunto de validadores activos (`/state/consensus-manager`) y el metadato `api_endpoints` de cada uno.
3. **Comprobación.** Comprobar cada punto de acceso:
   - que la red coincide (`status/network-configuration`);
   - que la `state_version` está cerca de la mayoría (no va retrasada);
   - la latencia.
4. **Uso.** Elegir los 2-3 mejores y repartir peticiones. Si uno falla, pasar al siguiente. Opcionalmente, comparar `state_version` y el hash del acumulador entre dos para detectar un nodo que devuelve datos incorrectos.
5. **Caché.** Guardar la lista y refrescarla cada pocas horas.

<a id="s10-3"></a>

## 10.3 Cambios en `babylon-node` para servir lecturas (N1, N5b, N6)

**N1. Estado de un subintent.** Nuevo handler en `core-rust/core-api-server/src/core_api/handlers/`:

```rust
pub(crate) async fn handle_transaction_subintent_status(
    state: State<CoreApiState>,
    Json(request): Json<models::TransactionSubintentStatusRequest>,
) -> Result<Json<models::TransactionSubintentStatusResponse>, ResponseError> {
    let hash = extract_subintent_hash(&request.subintent_hash)?;
    let db = state.state_manager.database.snapshot();
    // El índice ya existe (column family finalized_subintent_hashes, column_families.rs:153-163);
    // hay que añadir `impl TransactionIndex<&SubintentHash>` para poder consultarlo.
    let committed_at = db.get_txn_state_version_by_identifier(&hash);
    let identifiers = committed_at.and_then(|v| db.get_committed_transaction_identifiers(v));
    Ok(Json(to_api_subintent_status(committed_at, identifiers)?))
}
```

Además hay que:

- añadir la ruta en `core_api/server.rs`;
- añadir el esquema en `core-api-schema.yaml` y regenerar los modelos;
- escribir pruebas.

**N5b. `last_updated_at_state_version` en los metadatos.** Para no añadir un índice, se puede estudiar obtener la versión del último cambio de la entrada a partir del nodo hoja del árbol de estado, cuyas claves en la base de datos incluyen la versión en que se escribió (a confirmar en el código de `radix-substate-store-impls`). Si no fuera viable, se añade un índice pequeño.

**N6. Modo de lectura pública.**

- Nueva sección de configuración `api.public.*`.
- En el router de axum de la Core API y la Engine State API:
  - capa CORS;
  - limitador por IP;
  - lista blanca de rutas: lecturas, preview, submit y status, **nunca** `/mempool/*` ni las rutas no acotadas;
  - forzar `enable_unbounded_endpoints=false`.

<a id="s10-4"></a>

## 10.4 Cambios en los clientes

**Sargon: interfaz `LedgerBackend` y reenvío** (qué cambiar: sección [7.5](07-cambios-por-repositorio.md#s7-5)).

1. Definir el trait en un crate nuevo, `crates/gateway/backend`, con los métodos de alto nivel usados en `methods/state_methods.rs` y `methods/transaction_methods.rs`.
2. Implementarlo para el `GatewayClient` actual, sin cambiar su comportamiento.
3. Cambiar `SargonOS::gateway_client()` (`system/os/os/src/sargon_os_gateway_client.rs:8-17`) para que devuelva `Arc<dyn LedgerBackend>`, y los cinco sitios que construyen su propio cliente para que lo reciban.
4. **Lista de puntos de acceso:**
   - `SavedGateways` pasa a usar `current` + `other` como lista con conmutación por error;
   - añadir el descubrimiento de 10.2 detrás de una opción.
5. **Reenvío:**
   - guardar el contenido de la transacción notarizada en el almacenamiento seguro del host (el driver ya existe) hasta que se confirme o caduque su época;
   - el bucle de `sargon_os_transaction_status.rs:38-105` reenvía cuando el estado indica que la transacción no se conoce o tiene un destino incierto (`Unknown` o `CommitPendingOutcomeUnknown` con el Gateway; `NotSeen` o `FateUncertain` con la LTS del nodo).
6. **Pruebas:** un mock del trait para las pruebas unitarias, y pruebas de integración contra un indexador en Stokenet.

**Android: corregir que se pierda el puerto y la ruta** (`di/HttpModule.kt:128-144`):

```kotlin
val target = currentGatewayUrl.toHttpUrl()
val newUrl = original.url.newBuilder()
    .scheme(target.scheme).host(target.host).port(target.port)
    .encodedPath(target.encodedPath.trimEnd('/') + original.url.encodedPath)
    .build()
```

**Radix dApp Toolkit:** lista de puntos de acceso con conmutación por error:

```ts
const gatewayApiService = FailoverGatewayApiService({
  endpoints: ['https://read.a.org', 'https://read.b.org'],   // o descubiertos en la cadena
  networkId,
})
const rdt = RadixDappToolkit({ /* ... */, providers: { gatewayModule: GatewayModule({ clientConfig, providers: { gatewayApiService } }) } })
```

**ROLA:** lector de `owner_keys` inyectable:

```ts
const rola = Rola({
  networkId, applicationName, expectedOrigin, dAppDefinitionAddress,
  ownerKeysReader: (address) => readMetadataEntry(endpoints, address, 'owner_keys'), // Engine State o indexador
})
```

<a id="s10-5"></a>

## 10.5 Archivo verificable de Olympia

> [!IMPORTANT]
> - **¿Es posible?** Sí, si se obtiene una copia de la base de datos de Olympia o mientras su Gateway siga activo.
> - **Dificultad:** Baja.
> - **Esfuerzo y plazo:** semanas (estimación). Urgente.

> [!NOTE]
> **Estado (8-nov-2026):** completada salvo el sellado con varias firmas y las réplicas en IPFS, BitTorrent y Arweave. El archivo está en Hugging Face y archive.org, funciona en un explorador y se ha verificado contra la génesis de Babylon. Todo el detalle, paso a paso, en el [informe de progreso F0.1](progreso-f0-1-archivo-y-explorador-olympia.md).

1. **Obtener los datos.** Pedir a la Foundation, o a cualquier operador que la conserve, una copia de la base de datos de un nodo de Olympia o de su Gateway (`olympia-gateway.radixdlt.com`, versión 337 759 839). Como alternativa, recorrer sus endpoints de transacciones por cuenta para todas las cuentas mientras siga activo.

1. **Obtener los datos.** Hay tres fuentes posibles, de mejor a peor:
   - **La base de datos del Gateway de Olympia** (PostgreSQL), si la Foundation o un operador la conserva. Ya tiene las transacciones indexadas por cuenta, token y validador, y basta exportarla.
   - **La base de datos de un nodo de Olympia al final de la red**, que existe en `snapshots.radix.live` (FTP, `.archive/.OLYMPIA-END/RADIXDB-api.tar.zst`, ~95 GiB, con índices de API; sección [2.2](01-02-situacion-actual.md#s2-2)). Para extraer de ella las transacciones hay que leerla con el software del nodo de Olympia (`radixdlt/olympia-node`, archivado), en una sola pasada, y calcular su hash antes de nada.
   - **Recorrer los endpoints de transacciones por cuenta** de `olympia-gateway.radixdlt.com` (versión 337 759 839) para todas las cuentas. El 4-nov-2026 seguía respondiendo, pero puede apagarse en cualquier momento.

   En los tres casos, contrastar el resultado con el Gateway de Olympia mientras exista: la versión final (337 759 839) y muestras de cuentas y transacciones deben coincidir.
2. **Exportar.**
   - Transacciones en orden, en ficheros JSON Lines o Parquet por bloques de versiones.
   - Un **índice estático por dirección**: `rdx1…` → lista de bloques y posiciones.
   - Un fichero que relacione cada dirección de Olympia con su cuenta de Babylon.
   - **Herramienta sugerida:** DuckDB lee una base de datos PostgreSQL directamente (extensión `postgres`) y escribe Parquet comprimido con zstd (`COPY … TO 'fichero.parquet' (FORMAT parquet, COMPRESSION zstd)`). Conviene ordenar cada tabla por su clave de búsqueda (dirección, hash de transacción, token, validador, versión), para que cada consulta lea pocos bloques. El tamaño final hay que medirlo; no hay una cifra publicada.
3. **Sellar.**
   - Calcular un árbol de Merkle sobre los ficheros y publicar la raíz.
   - Que **varias personas independientes** firmen la raíz y la publiquen, por ejemplo en RadixTalk y en una transacción de Babylon con un mensaje.
4. **Publicar** en IPFS (con varios servicios de *pinning* independientes), BitTorrent y, si es posible, Arweave.
5. **Integrar** en el explorador de referencia y en `olympia-wallet`: leer el índice estático y descargar solo los bloques necesarios.
6. **Servir el archivo sin un servidor de base de datos.** Como el archivo no cambia, basta un almacenamiento de ficheros que admita peticiones HTTP con rango (`Range`):
   - El navegador consulta los ficheros directamente con **DuckDB-Wasm** (Parquet) o con **sql.js-httpvfs** (SQLite con índices). Ambos descargan solo las partes del fichero que necesita cada consulta, no el archivo entero.
   - **Requisitos y límites conocidos:** el almacenamiento debe enviar las cabeceras CORS para `GET` y `HEAD`. La documentación de DuckDB-Wasm advierte que las peticiones con rango pueden fallar en Firefox y con algunas URL prefirmadas de S3, y que entonces se descarga el fichero entero. Hay que probarlo con los navegadores de destino.
   - **Alojamiento:** cualquier almacenamiento compatible con S3 o servidor de ficheros estáticos. Por ejemplo, la capa gratuita de Cloudflare R2 incluye 10 GB-mes de almacenamiento y no cobra la descarga de datos (condiciones publicadas en nov-2026; hay que comprobarlas antes de usarla). Un solo proveedor sería otra dependencia central; se evita con varias copias (IPFS, BitTorrent, otros S3) y con el hash sellado en el paso 3, que permite verificar cualquier espejo.
   - **Compatibilidad:** si `olympia-wallet` o el explorador de Olympia deben seguir funcionando sin cambios, una función pequeña puede responder a las rutas del Gateway de Olympia que usan, leyendo los mismos ficheros. Para aceptar también una cuenta de Babylon (`account_rdx16…`), hay que tener en cuenta que su dirección es un hash de la clave pública y no se puede convertir directamente a `rdx1…`. Solo se puede si la cuenta ha firmado alguna transacción en Babylon: de esa firma secp256k1 se recupera la clave pública, y de la clave, la dirección de Olympia.

<a id="s10-6"></a>

## 10.6 Lecturas verificables: la solución a largo plazo

**Nodo.** Endpoint `POST /core/state/proof` que reciba una lista de claves de substate y devuelva:

- los valores;
- la **multiprueba de Merkle** del árbol de estado contra `state_tree_hash` en la versión V;
- la **prueba del ledger firmada** de V.

La ventana del árbol de estado ya conserva las versiones recientes (`state_hash_tree.*`). Para transacciones y recibos, las pruebas van contra `transaction_tree_hash` y `receipt_tree_hash`; esto necesita conservar los acumuladores que R5 poda, así que esa información quedaría en los nodos de archivo.

**Cliente ligero** (crate Rust, compilado también a WebAssembly):

1. Arranca desde un **punto de control**: la prueba de una época reciente incluida en la versión de la app.
2. **Sigue los cambios de época:** descarga las pruebas de época desde el punto de control (`/stream/proofs`) y comprueba que cada una la firma más de 2/3 del stake del conjunto anterior. Así conoce los validadores actuales.
3. **Verifica cada lectura:**
   - la prueba del ledger la firma más de 2/3 del stake de la época;
   - la multiprueba de Merkle cuadra con `state_tree_hash`.
4. Si algo falla, descarta el nodo y pregunta a otro ([10.2](#s10-2)).

**Índices verificables (actualización de protocolo).** Para que el historial y los titulares también se puedan demostrar completos, el motor tendría que mantener en el estado una raíz por entidad (por ejemplo, un acumulador de las transacciones que la afectan). Requiere una actualización de protocolo y su diseño debe hacerse junto con R10.

<a id="s10-7"></a>

## 10.7 Cómo probar y desplegar cada fase sin cortes

1. **Stokenet primero.** Cada cambio se despliega antes en Stokenet, que gestiona la comunidad desde junio de 2026 según radix.wiki. Según la misma fuente, la mayor parte de sus nodos los aloja un solo operador, así que conviene sumar nodos de otros operadores para las pruebas.
2. **Métricas.** Las métricas de tamaño por column family (`raw_db_size`), el RSS del proceso, las rondas perdidas por validador, la latencia de la API y el retraso del indexador se publican en un panel compartido.
3. **Opciones desactivadas por defecto.** Los cambios de almacenamiento entran como opciones. Se activan primero en nodos completos y después en validadores.
4. **Vuelta atrás.**
   - Para el indexador, basta con apuntar las apps a otro punto de acceso.
   - Para las opciones del nodo, conservar una copia (checkpoint) antes de activar las que borran datos (R3, R4, R5, R7, R8).
5. **Actualizaciones de protocolo** (R10, índices verificables): siguen el proceso habitual de señal de preparación de los validadores.

<a id="s10-8"></a>

## 10.8 Exportador de historial: el primer experimento

> [!IMPORTANT]
> - **¿Es posible?** Sí, sin cambiar el nodo.
> - **Dificultad:** Baja-media.
> - **Esfuerzo y plazo:** ~1-2 personas-mes; semanas (estimación).

**Qué se quiere demostrar:** la propiedad de la que depende todo el diseño de la sección [6.5](06-solucion-recomendada.md#s6-5). **Dos exportadores independientes, junto a dos nodos distintos, producen segmentos idénticos byte a byte.** Esta prueba la propuso Daffy, que aportó el diseño. En Babylon hay un solo fragmento, así que la prueba aísla la exportación.

**Pasos:**

1. **Leer del nodo:** `/core/stream/transactions` con `transaction_format_options.raw_ledger_transaction=true` (transacciones en bruto) y `/core/stream/proofs` (pruebas firmadas, incluidos los cambios de época).
2. **Fijar los límites:** un segmento cubre un número fijo de épocas, decidido solo por el número de época. Por ejemplo, 12 épocas son aproximadamente una hora. Nunca se usa el reloj del nodo.
3. **Codificar de forma determinista:**
   - una cabecera con la red, las épocas y versiones de estado cubiertas y el hash del segmento anterior (cadena de hashes);
   - las transacciones en bruto, en orden;
   - la cabecera de fin de cada época (raíces de estado, transacciones y recibos, y versión);
   - las firmas, en un fichero aparte que no entra en el hash comparado, porque cada nodo puede guardar un subconjunto distinto de firmas de la misma prueba (`core-api-schema.yaml:844-849`);
   - una codificación binaria con longitudes explícitas (por ejemplo, SBOR), sin marcas de tiempo locales ni campos opcionales que puedan variar entre nodos.
4. **Verificar** cada segmento antes de subirlo:
   - las firmas de cada prueba suman más de 2/3 del stake del conjunto de validadores de esa época;
   - el árbol de transacciones de cada época, recalculado desde la raíz anterior, coincide con el `transaction_tree_hash` firmado.
5. **Subir** a un almacenamiento compatible con S3, con el hash del segmento como nombre. La subida es idempotente: si dos exportadores suben lo mismo, el resultado es igual.
6. **Ejecutar dos exportadores** junto a dos nodos de Stokenet, a ser posible de operadores distintos (hoy la mayor parte de Stokenet la aloja un solo operador, según radix.wiki), durante varias semanas, y comparar el hash de cada segmento. Repetir con nodos de versiones distintas.
7. **Prototipo de recibos:** un servicio que descarga cada segmento, lo verifica y publica un recibo firmado (hash y épocas). Así se prueba la regla de exportar antes de podar sin tocar el nodo.
8. **Métricas:** última época exportada, última con recibo, retraso y bytes pendientes.

**Criterio de éxito:**

- el 100 % de los segmentos son idénticos entre exportadores;
- la verificación pasa;
- se publica el tamaño medido por época.

**Después:** añadir los recibos en forma canónica cuando exista N10, llevar el exportador dentro del nodo y conectar la regla de recibos con la poda de R8.

<a id="s10-9"></a>

## 10.9 Relés iroh propios para Radix Connect y los nodos de lectura

> [!IMPORTANT]
> - **¿Es posible?** Sí. `iroh-relay` es de código abierto y se aloja como cualquier servicio, y `radix-connect-iroh` ya admite un relé propio.
> - **Dificultad:** Baja.
> - **Esfuerzo y plazo:** días por relé; ~1 persona-mes para admitir varios relés en los clientes y anunciarlos en la cadena (estimación).

**Qué hace un relé.** En iroh, el relé ayuda a dos extremos a encontrarse y a abrir una conexión directa entre ellos, y reenvía el tráfico cuando la conexión directa no es posible. El tráfico va cifrado de extremo a extremo, así que el relé no puede leerlo. Por defecto, los clientes usan los relés públicos de n0 (`RelayMode::Default`), que son otra dependencia central. Los datos de esta sección corresponden a `iroh-relay` 1.4.1, la versión de iroh que usa `radix-connect-iroh`.

**Pasos:**

1. **Instalar.** El binario está en el crate `iroh-relay` y necesita la característica `server` (`cargo install iroh-relay --features server`). También hay una imagen oficial, `n0computer/iroh-relay`. Conviene usar la misma versión que la biblioteca iroh de los clientes.
2. **Configurar** con un fichero TOML. Ejemplo con los campos de la versión 1.4.1:

   ```toml
   enable_relay = true
   http_bind_addr = "[::]:80"
   enable_quic_addr_discovery = true   # UDP 7842 por defecto; necesita TLS
   enable_metrics = false              # o proteger el puerto 9090

   [tls]
   hostname = "relay.ejemplo.org"
   cert_mode = "LetsEncrypt"           # certificado automático; o "Manual"
   contact = "operador@ejemplo.org"
   cert_dir = "/var/lib/iroh-relay/certs"

   [limits]
   accept_conn_limit = 50.0            # conexiones nuevas por segundo
   accept_conn_burst = 100
   ```

   - Puertos: 80/TCP (HTTP y validación de Let's Encrypt), 443/TCP (HTTPS) y 7842/UDP (descubrimiento de direcciones por QUIC).
   - Para pruebas locales, `iroh-relay --dev` arranca sin TLS en el puerto 3340.
   - `[limits.client.rx]` limita además los bytes por segundo que acepta de cada cliente (`bytes_per_second`, `max_burst_bytes`).
3. **Arrancar** con `iroh-relay --config-path relay.toml`, como servicio del sistema o en un contenedor con el fichero montado.
4. **Decidir el acceso** (campo `access`): `everyone` (por defecto), una lista `allowlist` o `denylist` de identificadores de extremo, `shared_token`, o `http`, que pregunta a un servicio propio por cada conexión.
   - Un token incluido en un wallet de código abierto **no es secreto**. Sirve para relés privados entre operadores, no para restringir un relé público. Un relé público se protege con `limits`.
5. **Usarlo en los clientes** con `RelayMode::Custom(RelayMap::from_iter([...]))`, como ya hace `radix-connect-iroh` con un relé (`crates/radix-connect-iroh/src/session/endpoint.rs:70`).
   - Con varios relés de operadores distintos, cada extremo usa el más cercano y pasa a otro si uno falla. La documentación de iroh recomienda al menos dos relés en regiones distintas.
6. **Anunciarlos en la cadena**, con el mismo mecanismo que los nodos de lectura (metadatos `api_endpoints` del validador, sección [10.2](#s10-2)), para que los clientes no dependan de una lista fija.
7. **Dónde alojarlo.** El relé no guarda estado del ledger, así que puede ir en el mismo servidor que un nodo o en una máquina aparte. Su consumo depende del tráfico que reenvía, y hay que medirlo. También se puede incrustar en un binario Rust propio, con la biblioteca `iroh-relay` y la característica `server`.

<a id="s10-10"></a>

## 10.10 Protección de un nodo de lectura público frente al abuso

> [!IMPORTANT]
> - **¿Es posible?** Sí. Son técnicas conocidas en servidores web y en otras redes.
> - **Dificultad:** Media.
> - **Esfuerzo y plazo:** ~1-2 personas-mes, junto al modo público N6 y la prueba de carga de la sección [6.4](06-solucion-recomendada.md#s6-4) (estimación).

**Principio.** El código de los wallets es abierto, así que cualquier dirección, identificador o token que lleven es público. Ocultar el nodo en el cliente no lo protege. La protección está en el propio nodo de lectura o en su indexador, que debe rechazar lo abusivo **antes de leer de RocksDB**.

**Capas, de la más barata a la más cara:**

1. **Filtrar por protocolo.** Con QUIC/iroh, cada servicio usa su propio identificador de protocolo (ALPN), y las conexiones con otro ALPN se rechazan en el saludo, antes de llegar a la aplicación. En HTTP, solo se sirven las rutas de la lista blanca de N6.
2. **Límites por IP y por clave.** Cubetas de fichas (*token bucket*) en memoria: `tower_governor` en el servidor HTTP o `governor` en un servidor iroh. En iroh, cada conexión se autentica con la clave del extremo, pero crear claves es gratis. Por eso el límite por clave se combina con el límite por IP (o por prefijo de red en IPv6).
3. **Coste por tipo de petición.** Una lectura sencilla gasta una ficha; las pesadas (vista previa de transacciones, listas largas) gastan más o tienen su propio límite. Los endpoints no acotados siguen desactivados (`enable_unbounded_endpoints=false`).
4. **Varios nodos** con conmutación por error en los clientes ([10.2](#s10-2), [10.4](#s10-4)), para que ningún nodo tenga que absorber todo el tráfico.

**Cómo comprobarlo:** en la prueba de carga de la sección [6.4](06-solucion-recomendada.md#s6-4), medir los rechazos de cada capa y la latencia de los clientes legítimos mientras se simula tráfico abusivo.

<a id="s10-11"></a>

## 10.11 Compilación comunitaria para x86_64 y ARM64

> [!IMPORTANT]
> - **¿Es posible?** Sí.
> - **Dificultad:** Baja.
> - **Esfuerzo y plazo:** de días a ~2 semanas para adaptar los flujos de compilación (estimación); más si se busca que la compilación sea reproducible.

**Situación (comprobada en `radixdlt/babylon-node`).**

- El nodo ya publica imágenes Docker para `linux/amd64` y `linux/arm64` (`.github/workflows/docker.yml`). La versión ARM64 de la parte en Rust se compila de forma cruzada (`docker/base-images/rust-builder.dockerfile` y `docker/build_scripts/cargo_build_by_platform.sh`).
- Ese flujo depende de **ejecutores propios de la Foundation** (`selfhosted-ubuntu-22.04-16-cores`, `docker.yml:20`) y de flujos reutilizables del repositorio `radixdlt/public-iac-resuable-artifacts`. Si la Foundation deja de mantenerlos, la comunidad necesita compilar por su cuenta.

**Pasos:**

1. En un fork público, usar los **ejecutores alojados de GitHub, gratuitos en repositorios públicos**: `ubuntu-24.04` (x86_64) y `ubuntu-24.04-arm` (ARM64, de 4 vCPU, disponible de forma general desde agosto de 2025). Compilar en nativo en ARM64 evita la emulación y la compilación cruzada de RocksDB.
2. Una matriz con las dos arquitecturas y las mismas dependencias que hoy (Rust, Java y clang/libclang para RocksDB). Publicar binarios e imágenes con sus sumas SHA-256.
3. **Compilación reproducible:** fijar las versiones del toolchain y de las imágenes base, y que dos personas independientes compilen y comparen los hashes antes de publicar. Así se puede confiar en binarios que ya no compila la Foundation.
4. **Firmar los artefactos** con las claves de varios mantenedores y anunciarlos por los mismos canales que las actualizaciones del nodo.
5. Aplicar lo mismo al indexador ligero ([7.1](07-cambios-por-repositorio.md#s7-1)), al exportador de historial ([10.8](#s10-8)) y a `iroh-relay`, si se distribuye junto al nodo.

---

[← Índice](../../README.es.md) · [Anterior: Capítulo 9: nodos más ligeros (RAM y disco) y migración de Java a Rust](09-nodos-ligeros.md) · [Siguiente: Capítulo 11: etapa final B, migración a Hyperscale](11-evolucion-hyperscale.md)
