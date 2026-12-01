[← Índice](../../README.es.md) · [Anterior: Capítulo 6: el indexador ligero elimina el Gateway: coste, límites y lecturas verificables](06-solucion-recomendada.md) · [Siguiente: Capítulo 8: qué va primero, fases F0–F5 y las tres etapas finales](08-hoja-de-ruta.md)

<a id="s7"></a>

# 7. Qué hay que cambiar en cada repositorio para eliminar el Gateway

Cada cambio indica su prioridad y su esfuerzo. La valoración global de cada bloque está en el capítulo [4](04-05-estrategias.md#s4), el capítulo [6](06-solucion-recomendada.md#s6) y el capítulo [9](09-nodos-ligeros.md#s9).

Prioridad: **P0** imprescindible · **P1** necesario para todos los casos de uso · **P2** mejora.
Esfuerzo: **S** días · **M** 1-3 semanas · **L** más de un mes · **XL** varios meses o más. Como referencia aproximada: S < 0,25 personas-mes; M ≈ 0,25-0,75; L ≈ 1-3; XL > 3.

<a id="s7-1"></a>

## 7.1 Nuevo repositorio: `radix-lite-indexer` (estrategia E3)

**Componentes:**

- **Ingesta (P0/M):**
  - `/core/stream/transactions` con recibos y eventos;
  - cursor persistente, tolerante a reinicios;
  - filtrar los cambios de ronda para los índices de entidad.
- **Índices (P0/M):**

  | Índice | Para qué |
  |---|---|
  | (a) `entity → [state_version]`, con cambios fungibles y de NFT, clase de manifiesto, emisores de eventos y recursos del manifiesto | Historial |
  | (b) `(resource, nf_id) → vault → entidad global` | Ubicación de NFT |
  | (c) `subintent_hash → state_version` | Pre-autorizaciones (o leerlo del nodo cuando exista N1) |
  | (d) `badge → entidades` | Reglas de rol, para MFA |
  | (e) `(entidad, clave de metadato) → last_updated_state_version` | Recuperación de cuentas |
  | (f) `locker → cuenta → último toque` | Lockers |
  | (g) emisiones por validador y época | Uptime |
  | (h) `resource → (entidad, saldo)` | Titulares de un recurso (exploradores) |
  | (i) agregados por hora y día: transacciones, comisiones, cuentas activas, TPS | Estadísticas (exploradores) |
  | (j) texto de `name`, `symbol` y `tags` → entidad, más `timestamp → state_version` | Búsqueda y navegación por fecha (exploradores) |

- **API de lectura en el formato actual de las apps (P0/L).** Hay que implementar estas rutas, con el mismo JSON que esperan hoy los clientes:
  - `status/gateway-status`, `status/network-configuration`;
  - `transaction/{construction, preview, preview-v2, submit, status, subintent-status, committed-details, account-deposit-pre-validation}`;
  - `state/entity/details` (con `aggregation_level`, `opt_ins` y `explicit_metadata`);
  - `state/entity/page/{fungibles, non-fungibles, non-fungible-vaults, non-fungible-vault/ids, fungible-vaults, metadata}`;
  - `state/non-fungible/{data, location, ids}`;
  - `state/key-value-store/{keys, data}`;
  - `state/validators/list`;
  - `state/account/page/{resource-preferences, authorized-depositors}`;
  - `state/account-lockers/touched-at`, `state/account-locker/page/vaults`;
  - `stream/transactions` (con los filtros que usan los wallets);
  - `extensions/entities-by-role-requirement/lookup`;
  - `extensions/resource-holders/page` (exploradores);
  - `statistics/validators/uptime`;
  - endpoints propios de estadísticas y búsqueda, para exploradores (índices i y j).

  Las lecturas de estado actual se resuelven en vivo contra el nodo. Los modelos de referencia están en `babylon-gateway/src/RadixDlt.NetworkGateway.GatewayApi`.
- **Reenvío de transacciones (P0/S).** Copiar `PendingTransactionResubmissionService` (`babylon-gateway`, `PendingTransactionResubmissionService.cs:123-307`; valores por defecto en `MempoolOptions.cs:74-99`).
- **Coherencia (P0/S).** Fijar la `state_version` de cada petición paginada y rechazar la petición si el nodo ha avanzado más allá del cursor.
- **Modo público (P0/S):**
  - CORS;
  - límite de peticiones por IP;
  - límites de página;
  - TLS;
  - lista blanca de endpoints;
  - imagen Docker y plantilla para `babylon-nodecli`.
- **Snapshots (P2/M).** Exportar e importar índices firmados para no tener que sincronizar desde la génesis.
- **Conformidad (P0/M).** Comparar respuestas contra el Gateway público con un muestreo continuo, antes de que se apague.

<a id="s7-2"></a>

## 7.2 `radixdlt/babylon-node` (estrategia E2)

| # | Cambio | P / Esfuerzo |
|---|---|---|
| N1 | `/core/transaction/subintent-status` (y versión LTS), leyendo `finalized_subintent_hashes`, que ya existe | P0 / S |
| N6 | **Modo de lectura pública:** `api.public.*` con lista blanca, CORS, límite de peticiones, límites de página, `enable_unbounded_endpoints=false` forzado | P0 / M |
| N5b | `last_updated_at_state_version` en `/object/attached-modules/metadata/{entry, iterator}` | P1 / S |
| N2 | Índice opcional `db.non_fungible_location_index.enable` y `/core/state/non-fungible-location` | P1 / M |
| N3 | Índice de cambios por entidad global (no solo cuentas), con cambios de NFT, clase de manifiesto y filtros | P1 / L |
| N4 | Índice inverso de reglas de rol y `/core/extra/entities-by-role-requirement` | P1 / M |
| N5 | Nodo de archivo: `state_version_history_length` sin límite práctico, `LedgerStateSelector::ByTimestamp` (ya está previsto en el esquema, `engine-state-api-schema.yaml:595`) y `at_ledger_state` en la LTS | P1 / M |
| N7 | Endpoints por lotes: metadatos y estado de varias entidades a la vez, leídos en una sola instantánea con `MultiGet` de RocksDB. Necesarios para los nodos de lectura públicos (sección [6.4](06-solucion-recomendada.md#s6-4)) | P1 / S-M |
| N8-N9 | Toques de lockers y emisiones de validadores | P2 / S |
| N10 | **Exportación canónica del historial:** opción para que `/stream/transactions` devuelva el recibo registrado en la cadena (`LedgerTransactionReceipt`) codificado en SBOR, y regla de exportar antes de podar en R8 (sección [6.5](06-solucion-recomendada.md#s6-5)) | P1 / S-M |
| (D) | Convención de metadatos del validador `api_endpoints` (lista de URLs con capacidades) y documentación para operadores | P0 / S |

Los cambios para **reducir la RAM y el disco del nodo** (R1-R11: ajustes de RocksDB, poda, arranque desde un snapshot verificado, actualización de protocolo de la estadística de propuestas y migración de Java a Rust) están en el **capítulo [9](09-nodos-ligeros.md#s9)**, con el detalle de cada uno en la sección [9.4](09-nodos-ligeros.md#s9-4).

Todos los índices deben ser **flags opcionales**, como los que ya existen, para no penalizar a los validadores que no quieran servir lecturas.

La compilación del nodo para x86_64 y ARM64 depende hoy de ejecutores propios de la Foundation; la sección [10.11](10-guia-de-implementacion.md#s10-11) explica cómo puede hacerla la comunidad.

<a id="s7-3"></a>

## 7.3 `radixdlt/babylon-nodecli` (despliegue de nodos)

- **P0/S:** añadir un perfil «nodo de lectura pública» con:
  - Engine State API activada (hoy el asistente propone `N`, `node-runner-cli/utils/Prompts.py:252-257`);
  - `db.historical_substate_values` y `db.entity_listing_indices` según el perfil;
  - el sidecar `radix-lite-indexer`;
  - proxy TLS.
- **P1/S:** asistente para publicar `api_endpoints` en los metadatos del validador.
- **P0/S:** perfil **«nodo pequeño» de 4 GB** (R2, sección [9.4](09-nodos-ligeros.md#s9-4)): memoria Java, mempool y canales P2P reducidos, opciones de RocksDB y validador sin índices de API.
- **P0/S, seguridad:** el comando de snapshot comunitario descarga sin verificar TLS (`verify=False`) un *script* remoto que después se ejecuta con bash, y no comprueba ningún hash ni firma del snapshot (`node-runner-cli/ledger_snapshot/__init__.py:30-42`). Hay que verificar TLS y un hash o firma publicados; a medio plazo, sustituirlo por el arranque verificado (R9).

<a id="s7-4"></a>

## 7.4 `radixdlt/babylon-gateway`

- **Sin cambios para el objetivo.** Se usa como **especificación** de la API, de la lógica de reenvío y de la clasificación de errores al enviar (`TransactionSubmitter.cs:115-230`).
- **P2:** separar el contrato OpenAPI en un paquete independiente, versionado y compartido con `radix-lite-indexer`, para garantizar la compatibilidad.

<a id="s7-5"></a>

## 7.5 `radixdlt/sargon` (núcleo de los wallets)

Esta sección describe **qué** cambiar; la sección [10.4](10-guia-de-implementacion.md#s10-4) explica **cómo** hacerlo paso a paso.

1. **P0/M — Trait `LedgerBackend`.**
   - `GatewayClient` (`crates/gateway/client-and-api/src/client/gateway_client.rs:11-40`) es una estructura (*struct*) concreta. Hay que extraer un trait con los métodos de `methods/state_methods.rs` y `methods/transaction_methods.rs`, y devolverlo desde `SargonOS::gateway_client()` (`system/os/os/src/sargon_os_gateway_client.rs:8-17`).
   - Hay cinco sitios que crean su propio cliente y deben pasar a usar el trait:
     - `transaction_intent_builder.rs:58`
     - `xrd_balances_fetcher.rs:46`
     - `access_controller_state_repository_client.rs:27`
     - `radix-name-service/src/service.rs:30`
     - `app/home-cards/src/manager.rs:45`
2. **P0/S — Varios endpoints con conmutación por error y descubrimiento en la cadena.**
   - `SavedGateways` (`crates/profile/models/gateway/src/saved_gateways.rs:16-24`) admite una lista, pero solo usa el actual.
   - Hay que añadir conmutación por error y comprobación de red.
   - Añadir el descubrimiento (D): leer `api_endpoints` de los validadores activos con `/state/consensus-manager` y sus metadatos.
3. **P0/M — Reenvío local.** Hoy `sargon_os_transaction_status.rs:38-105` solo consulta el estado. Hay que guardar el contenido de la transacción notarizada y reenviarlo con espera exponencial hasta que se confirme o caduque su época. Así la transacción no se pierde si el punto de acceso cambia o se reinicia.
4. **P1/M — `NodeBackend` nativo** (Core y Engine State API, con DTOs generados de los YAML del nodo), para cuando exista E2.
   - Implica un cambio de esquema del Profile: `Gateway { network, url }` (`gateway.rs:21-27`) pasa a llevar `kind: GatewayApi | NodeApi`.
   - Hay que coordinarlo con iOS y Android y prever una migración.
5. **P1/S — Servicios fijos.** Hacer configurable `nft-pricing-service.radixdlt.com` (`non_fungibles_prices_service/remote_fetcher.rs:4-5`).

<a id="s7-6"></a>

## 7.6 `babylon-wallet-android` (y los forks `-iroh`, `wallet-pr-*`)

- **P0/S.** `BaseUrlInterceptor` (`di/HttpModule.kt:128-144`) solo reescribe el esquema y el host, y **pierde el puerto y la ruta**. Un punto de acceso como `https://nodo:8443/gw` deja de funcionar al cambiar de punto de acceso.
- **P0/S.** `HomeCardsManager` usa `Gateway.mainnet` fijo (`di/ApplicationModule.kt:74-87`); debe usar el punto de acceso actual.
- **P0/S.** En Ajustes → Gateways (`GatewaysViewModel.kt:105-133`), mostrar la lista descubierta en la cadena y probar varios puntos de acceso.
- **P1/M.** Cuando Sargon tenga `LedgerBackend`, crear la implementación de nodo de los repositorios de `di/DataModule.kt:48-137`:
  - `StateRepository`
  - `StreamRepository`
  - `TransactionRepository`
  - `NetworkInfoRepository`
  - `AccountLockersRepository`
  - `ResolveAccountsLedgerStateRepository`

  La paginación y la agregación están en `data/gateway/extensions/StateEntityDetailsApiHelper.kt`.
- **P1/S.** Hacer configurables, con una alternativa de respaldo:
  - `image-service.radixdlt.com` (`app/build.gradle:70,112`, `Thumbnail.kt:523`), cargando la imagen original si no está disponible;
  - `dapps-list.radixdlt.com` (`DAppDirectoryRepository.kt:81-87`);
  - los enlaces al dashboard (`NetworkIdExtensions.kt:50-56`).

<a id="s7-7"></a>

## 7.7 `radixdlt/babylon-wallet-ios`

Los cambios son simétricos a los de Android. Los clientes de DI (`DependencyKey`) permiten sustituir la `liveValue`:

- **P0/S:**
  - conmutación por error y descubrimiento en `GatewaysClient` y `NetworkSwitchingClient` (`NetworkSwitchingClient+Live.swift:30`).
- **P1/M:**
  - `GatewayAPIClient` (`Clients/GatewayAPI/GatewayAPIClient/GatewayAPIClient+Interface.swift:5`, con los endpoints en `+Live.swift:122-217`);
  - `OnLedgerEntitiesClient`;
  - `TransactionHistoryClient`;
  - `AccountLockersClient`;
  - `TransactionClient`.
- **P1/S:**
  - `image-service` (`URLFormatterClient+Live.swift:20-22`);
  - `dapps-list` (`DAppsDirectoryClient+Live.swift:4`);
  - dashboard (`Radix+Dashboard.swift:48-102`).

<a id="s7-8"></a>

## 7.8 `radix-dapp-toolkit`

- **P0/S.** Aceptar **una lista** de puntos de acceso con conmutación por error en `gatewayBaseUrl`, o descubrimiento en la cadena. La URL por defecto está fija en `modules/gateway/types.ts:60-97`.
- **P1/S.** Proveedor `NodeGatewayApiService` para la API nativa del nodo (E2). Se inyecta por `GatewayModule({ providers: { gatewayApiService } })` (`gateway.module.ts:16-26`) y solo necesita tres funciones:
  - `getTransactionStatus`
  - `getSubintentStatus`
  - `getEntityMetadataPage`
- **P1/S.** El relé de Radix Connect está fijo en `modules/wallet-request/wallet-request.ts:159`; hay que añadir la opción `relayUrl`.
- **P2/S.** Enlaces fijos (`connect-button.module.ts:305,307`, `packages/connect-button/src/config.ts:3`).

<a id="s7-9"></a>

## 7.9 `radixdlt/rola` (inicio de sesión en todas las dApps)

- **P0/S.** ROLA ya permite inyectar un cliente propio (`gatewayApiClient`, `rola.ts:26,35`; `gateway.ts:20-24`); solo el valor por defecto es la URL pública (`RadixNetworkConfigById[networkId].gatewayUrl`). Hay que:
  - documentar esa opción y aceptar una lista de puntos de acceso o el descubrimiento;
  - añadir la opción `ownerKeysReader` para leer `owner_keys` con la Engine State API (`/object/attached-modules/metadata/entry`).
- **P1/S.** El paquete `python/` ya recibe el proveedor de metadatos como parámetro (`rola/core.py:14`); basta con añadir un proveedor que lea `owner_keys` del nodo o del indexador.
- **Nota de seguridad.** Hoy, si no se puede consultar el ledger, ROLA devuelve un error (`couldNotVerifyPublicKeyOnLedger`, `rola.ts:55-78`). Aceptar solo la derivación de la dirección sin consultar `owner_keys` sería inseguro, porque daría por buenas claves que el usuario ya ha rotado. Por eso ROLA necesita siempre al menos un punto de acceso de lectura.

<a id="s7-10"></a>

## 7.10 `connector-extension` y `connector-extension-iroh`

Las referencias de línea corresponden a `connector-extension-iroh`; en `connector-extension` los ficheros equivalentes pueden tener otra numeración.

- **P1/S.** `src/chrome/background/create-gateway-module.ts:1-13` usa la URL fija de `RadixNetworkConfigById`. Hay que añadir la URL o la lista de puntos de acceso a la página de opciones (`src/options/index.ts:20-23`).
- **P1/S.** Con un servidor de señalización propio, la extensión sigue usando los TURN de RDX con credenciales fijas (`src/config.ts:44-53, 97-101`). Hay que permitir configurar el TURN.
- **P2/S.** Explorador configurable (`src/utils/explorer.ts:6`).

<a id="s7-11"></a>

## 7.11 Transporte de Radix Connect: `radix-connect-iroh`, `radix-connect-webrtc` y los repositorios oficiales `radix-connect-relay` y `signaling-server`

No usan el Gateway, pero son infraestructura P1 que también depende de un único operador:

- **`radix-connect-iroh`:** ya admite relé propio (`Relays::Custom`, `crates/radix-connect-iroh/src/config.rs:15-18`). P2: varios relés propios y pkarr propio. La sección [10.9](10-guia-de-implementacion.md#s10-9) explica cómo alojar un relé.
- **`radix-connect-webrtc`:** P2/S. Permitir **sustituir** los STUN de Google (`src/connector/connector-client.ts:115-131`), no solo añadir otros.
- **`radix-connect-relay` y `signaling-server`:** P1/S. Publicar imágenes y guías para alojarlos uno mismo y anunciarlos con el mismo mecanismo de descubrimiento (D).

<a id="s7-12"></a>

## 7.12 `radixdlt-rust-sdk`

- **P0/M.** Crear un crate ligero `ledger-api` con el trait `LedgerBackend` y dos implementaciones: el formato de API actual (servido por el indexador ligero) y la API nativa del nodo.
- **P0/S.** Varios cambios en `gateway-tx`:
  - `Gateway` (`crates/gateway-tx/src/lib.rs:145`) implementa el trait.
  - **Fallo:** `fungible_balance` (`:213-228`) solo lee la primera página, así que un saldo en la página 2 aparece como 0.
  - Las URLs fijas (`:38-40`) pasan a ser una lista con descubrimiento.
- **P1/S.** `connect-iroh`: `Wallet.gateway` (`crates/connect-iroh/src/protocol.rs:249`) pasa a ser `Box<dyn LedgerBackend>`.
- **P1/S.** `connector-mcp/src/gateway.rs:10-15` tiene las URLs fijas.
- **P1/S.** `rola`: implementar la lectura de `owner_keys` (`crates/rola/src/lib.rs:8-9`).
- **P1/S, seguridad.** `connect-webrtc/src/connector.rs:56-70` tiene credenciales TURN en el código.

<a id="s7-13"></a>

## 7.13 `consultation_v3` (idéntico a `consultation_v2`)

- **P0/S.** Configurar el punto de acceso:
  - `packages/shared/src/gateway.ts:10-42`;
  - `envVars.ts:8-15`, que no tiene `GATEWAY_URL`, así que el frontend usa siempre el Gateway público;
  - la RDT de `apps/consultation/src/lib/dappToolkit.ts:46-50`.
- **P0/M.** **Recuento sin historia arbitraria (E6):**
  - Manejar `TemperatureCheckCreatedEvent` y `ProposalCreatedEvent`, que hoy se ignoran (`governanceEvents.ts:66-69`).
  - En ese momento, guardar en la base de datos el snapshot completo: saldos de XRD, LSU, LSULP y pool units de los participantes, tasas de canje y estado de los pools.
  - Para los fungibles también sirve el «delta inverso»: saldo actual menos `fungible_entity_balance_changes` de `/lts/stream/account-transaction-outcomes`.
  - Hoy `voteCalculation.ts:178-216` y `scripts/tally.ts` dependen de `at_ledger_state` antiguo.
- **P1/S, fallo actual.** `accountBalanceState.ts:110-124` lee los validadores en el estado actual, no en el del snapshot.
- **P1/M.** Si se usa la API nativa del nodo, `poll.ts:30-45` pierde `affected_global_entities_filter`: hay que leer todo el stream y filtrar por emisor.
- **P2.** En el blueprint (`scrypto/`), emitir en `Created` los parámetros del snapshot y valorar recuentos en la propia cadena. Esto afecta a las reglas de `governance-framework` sobre «snapshot al abrir» y repeticiones.

<a id="s7-14"></a>

## 7.14 `wallet-agent-ai`

- **P0/S.** URLs fijas en `src/network-config.ts:14-22`; la red se deduce de la URL (`:33-36`, `weft.ts:211-225`).
- **P1/S, al migrar.** Hoy consulta el Gateway (`src/core/RadixClient.ts:123`) y compara el estado con `"Rejected"` / `"PermanentlyRejected"` (`:143`), valores que el Gateway sí devuelve. Al pasar a la LTS del nodo hay que traducir `PermanentRejection` y `FateUncertainButLikelyRejection`; además, hoy no trata `LikelyButNotCertainRejection` del Gateway.
- **P1/M.** Crear la interfaz `LedgerReader` para sus ~25 llamadas `fetch` al Gateway.
- **P1/S.** `waitForOwnerApproval` (`AgentWallet.ts:697-722`) debe vigilar el estado del componente en vez de filtrar el stream.
- **P2.** La API de Astrolescent debe admitir una instancia propia.

<a id="s7-15"></a>

## 7.15 `Radix-Desktop-Tool`

- La URL ya se puede cambiar en la interfaz (`src/views/LocalSettings.vue`). Con E3 funciona sin cambios.
- **P2/M.** Para la API nativa del nodo hay que bifurcar `@atlantis-l/radix-tool`.
- **P1.** El historial (`HistoryCheck.vue:999`) depende del índice (a) de E3, o de N3.

<a id="s7-16"></a>

## 7.16 Exploradores de transacciones: Radix Dashboard, exploradores comunitarios y un nuevo explorador de referencia

> [!IMPORTANT]
> - **¿Es posible?** Sí.
> - **Dificultad:** Media.
> - **Esfuerzo y plazo:** ~2-3 personas-mes para el explorador de referencia + ~1-2 para sus índices (estimación).

- **Radix Dashboard (código no público).** Usa la API del Gateway, así que funciona con E3 si se configura su URL de API y E3 incluye los índices (h), (i) y (j). Hay que confirmarlo con quien lo opere. **P0:** pedir que se publique su código o que haya un despliegue comunitario.
- **Exploradores comunitarios.** No se ha podido verificar su backend. Si usan la API del Gateway, les sirve E3 cambiando la URL. Si tienen su propio indexador, ya no dependen del Gateway.
- **P0/L — Nuevo repositorio `radix-explorer` (explorador de referencia, código abierto, sitio estático).** Así ninguna entidad controla el único explorador.
  - **Fuente de datos:** la API de lectura de `radix-lite-indexer` y de los nodos, con la lista de puntos de acceso descubierta en la cadena (metadatos `api_endpoints` de los validadores) y conmutación por error.
  - **Páginas mínimas:**
    - transacción (recibo, manifiesto, eventos, cambios de saldo, comisión);
    - cuenta, componente, recurso y paquete;
    - NFT, con su ubicación;
    - titulares de un recurso;
    - validadores;
    - últimas transacciones;
    - estadísticas;
    - búsqueda.
  - **Despliegue:** sitio estático publicable en cualquier alojamiento o en IPFS, sin servidor propio.
  - **Verificación:** mostrar de qué nodo viene cada dato y, opcionalmente, comparar dos puntos de acceso (`state_version` y hash del acumulador).
- **Developer Console (código no público).** Solo necesita preview, envío, estado y detalles de entidad, así que funciona con E3 o con el nodo. **P1:** publicar su código o tener un sustituto comunitario.

<a id="s7-17"></a>

## 7.17 Repositorios con cambios menores o sin cambios

- **`olympia-wallet`:** su uso actual (exportar cuentas) es fuera de línea. **P2/S:** cuando exista el archivo de Olympia ([2.2](01-02-situacion-actual.md#s2-2)), apuntar a él en vez de a `olympia-gateway.radixdlt.com` (`src/helpers/network.ts:14-39`).
- **`radixdlt/explorer`** (explorador de Olympia): **P1/S:** servir el historial desde el archivo estático de Olympia en vez de desde el Gateway de Olympia; o integrarlo en el explorador de referencia ([7.16](#s7-16)).
- **`wallet-compatible-derivation`:** derivación de claves fuera de línea, sin red.
- **`governance-framework`:** solo lo dicho en la sección [7.13](#s7-13).
- **`reference/hyperscale-rs`:**
  - Otra red, no compatible con Babylon.
  - Su RPC (`crates/production/src/rpc/routes.rs:13-35`) no tiene lecturas de estado.
  - Según la Foundation, con el Xi'an basado en Hyperscale habría que construir un acceso nuevo de todos modos. La interfaz `LedgerBackend` de los clientes es donde se añadiría esa tercera implementación. Con Xi'an con Scrypto (capítulo [13](13-xian-con-scrypto.md#s13)), el acceso actual se mantiene, adaptado a cada fragmento.

<a id="s7-18"></a>

## 7.18 Nuevo repositorio: `radix-history` (historial descentralizado)

Implementa la sección [6.5](06-solucion-recomendada.md#s6-5), y comparte su valoración (¿es posible?, dificultad y esfuerzo). Estructura propuesta:

| Módulo | Qué hace |
|---|---|
| `segment-format` | Especificación versionada y biblioteca del formato de segmento: cabecera, transacciones en bruto, recibos (con N10), pruebas, hash del segmento anterior. Es el contrato entre nodos y servicios de historial. |
| `exporter` | Proceso junto al nodo: lee `/core/stream/transactions` y `/core/stream/proofs`, corta segmentos por épocas, los codifica de forma determinista y los sube con dirección por contenido. Más adelante, el mismo código entra en `babylon-node` (N10). |
| `verifier` | Comprueba un segmento: firmas de las pruebas (más de 2/3 del stake de la época), árbol de transacciones de cada época contra `transaction_tree_hash` y, con N10, recibos contra `receipt_tree_hash`. |
| `archive` | Recibe segmentos, los verifica, los replica y publica **recibos** firmados (hash del segmento y épocas cubiertas). |
| `composer` y `query` | Construyen y sirven los índices de consulta (por cuenta, recurso y fecha) en el mismo formato de API que el indexador ligero. Son reconstruibles: si tienen un error, se regeneran desde los segmentos. |
| `mirrors` | Herramientas para replicar en S3, IPFS y Arweave, y comprobar que cada réplica conserva todos los segmentos. |

---

[← Índice](../../README.es.md) · [Anterior: Capítulo 6: el indexador ligero elimina el Gateway: coste, límites y lecturas verificables](06-solucion-recomendada.md) · [Siguiente: Capítulo 8: qué va primero, fases F0–F5 y las tres etapas finales](08-hoja-de-ruta.md)
