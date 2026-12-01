[← Índice](../../README.es.md) · [Anterior: Capítulo 10: cómo se construye el sustituto del Gateway: indexador, lecturas en el nodo y archivo](10-guia-de-implementacion.md) · [Siguiente: Capítulo 12: referencias de otras redes descentralizadas](12-referencias-otras-redes.md)

<a id="s11"></a>

# 11. Etapa final B: migrar de Babylon a Hyperscale

> [!IMPORTANT]
> - **¿Es posible?** Sí, con condiciones: la red y los fondos pueden migrar; los contratos Scrypto y las dApps no, deben reescribirse. Con el código actual (en desarrollo) todavía no es posible en producción.
> - **Dificultad:** Muy alta.
> - **Esfuerzo y plazo:** ~110-210 personas-mes sin contar las dApps; 2-4 años (estimación).

**Objetivo de este capítulo.** Describir qué sería necesario para que Radix adopte Hyperscale como evolución final de la red (FINAL B), quién tendría que hacerlo y con qué dificultad. Las alternativas, seguir mejorando Babylon (FINAL A) y Xi'an con Scrypto (FINAL C), se comparan en la sección [13.11](13-xian-con-scrypto.md#s13-11).

Los apartados 11.1 a 11.8 desarrollan la valoración del recuadro de este capítulo; la sección [11.4](#s11-4) tiene la suya propia.

Hyperscale es de código abierto y la Foundation está en modo de mantenimiento. Por tanto, si la comunidad decide adoptarlo, será la propia comunidad quien tenga que adaptar el código de Radix y dirigir la migración.

> [!NOTE]
> **Alternativa sin migrar:** el capítulo [13](13-xian-con-scrypto.md#s13) describe una tercera etapa final (FINAL C) en la que Babylon evoluciona en su propia cadena hasta una red fragmentada, como prometía Xi'an, **conservando Scrypto**. Allí se comparan las tres opciones.

## Veredicto: ¿es posible migrar Radix usando el código de Hyperscale?

**Sí, es posible, pero no de forma directa ni con el código tal como está hoy.**

| Qué se quiere migrar | ¿Es posible con el código de Hyperscale? | Condición |
|---|---|---|
| La red (consenso, validadores, nodos) | **Sí** | Es el propósito de `hyperscale-rs`. Requiere completarlo para mainnet y que los validadores generen claves BLS nuevas. |
| Los saldos de XRD | **Sí** | Con una génesis y un contrato de reclamación verificable (estrategia M1). La génesis actual ya admite saldos del token de comisiones. |
| Las cuentas y claves de los usuarios | **Sí, con dirección nueva** | Hyperscale acepta las mismas claves Ed25519 y secp256k1, pero las direcciones cambian (`account_rdx…` → `account_hs…`). |
| Otros tokens, NFT y stakes | **Sí, con desarrollo adicional** | Hay que ampliar la génesis o reemitirlos mediante reclamación; hoy no hay forma de importarlos. |
| Los contratos Scrypto y las dApps | **No** | Hyperscale declara la compatibilidad con Scrypto como no-objetivo. Cada contrato debe reescribirse con su SDK. |
| El historial de Babylon | **No dentro de Hyperscale** | Se conserva aparte, en nodos de archivo y almacenamiento distribuido verificable. |
| El software actual (wallets, RDT, ROLA, exploradores) | **No sin adaptarlo** | Formato de transacción, direcciones y API distintos. Hyperscale tampoco tiene todavía API de lectura ni indexador. |

En resumen: la **red y los fondos** pueden migrar a Hyperscale; las **aplicaciones** tienen que rehacerse. Con el código actual (versión en desarrollo, v0.0.6) **todavía no es posible hacerlo en producción**; hace falta el trabajo descrito en las secciones [11.5](#s11-5) y [11.6](#s11-6).

```mermaid
flowchart TB
    O["<b>Olympia</b><br/>2021-2023"] -->|"migración por génesis<br/>sep-2023"| B["<b>Babylon</b> · 2023-hoy<br/>con Gateway central"]
    B -->|"capítulos 6, 9 y 10 · 2027"| BS["<b>Babylon sin Gateway</b><br/>nodos de 4-8 GB"]
    BS -->|"sección 6.2"| BV["<b>Babylon con lecturas verificables</b>"]
    BV -.->|"FINAL A · capítulo 9"| A["<b>A · Seguir mejorando Babylon</b><br/>nodo en Rust (R11)<br/>1-3 años"]
    BV -.->|"FINAL B · capítulo 11"| H["<b>B · Hyperscale</b><br/>red fragmentada nueva<br/>2-4 años"]
    BV -.->|"FINAL C · capítulo 13"| X["<b>C · Xi'an con Scrypto</b><br/>Babylon fragmentada<br/>3-5 años"]
    classDef old fill:#eeeeee,stroke:#888,color:#000
    classDef bad fill:#ffd6d6,stroke:#c00,color:#000
    classDef good fill:#d9f7d9,stroke:#080,color:#000
    class O old
    class B bad
    class BS,BV,A,H,X good
```

### Etapa final B: qué pasaría de Babylon a Hyperscale

**¿Es posible?** Sí, con condiciones: la red y los fondos pueden migrar con la estrategia M1 (génesis y reclamación verificable), aunque con el código actual de Hyperscale, todavía en desarrollo, no es posible en producción. **Dificultad:** muy alta. **Scrypto no es compatible:** los contratos y las dApps tendrían que reescribirse. En verde, lo que pasa directamente; en amarillo, lo que pasa con cambios; en rojo, lo que no pasa.

```mermaid
flowchart LR
    subgraph BAB["Babylon hoy"]
        B1["Red: consenso y validadores"]
        B2["Saldos de XRD"]
        B3["Cuentas y claves de los usuarios"]
        B4["Otros tokens y NFT"]
        B5["Contratos Scrypto y dApps"]
        B6["Historial del ledger"]
    end
    subgraph HS["Radix en Hyperscale"]
        H1["Nueva red fragmentada<br/>validadores con claves BLS nuevas"]
        H2["XRD en la génesis<br/>y reclamación verificable"]
        H3["Mismas claves<br/>direcciones nuevas account_hs…"]
        H4["Reemitidos por cada proyecto<br/>con la misma prueba de saldo"]
        H5["Contratos reescritos<br/>con el SDK de Hyperscale"]
        H6[("Archivo verificable<br/>fuera de la red")]
    end
    B1 -->|Sí| H1
    B2 -->|Sí| H2
    B3 -->|Sí, con dirección nueva| H3
    B4 -->|Sí, si el proyecto lo decide| H4
    B5 -.->|No compatible: hay que reescribirlos| H5
    B6 -.->|No entra en Hyperscale| H6
    classDef yes fill:#d9f7d9,stroke:#080,color:#000
    classDef partial fill:#fff3c4,stroke:#b58900,color:#000
    classDef no fill:#ffd6d6,stroke:#c00,color:#000
    class B1,B2,H1,H2 yes
    class B3,B4,H3,H4 partial
    class B5,B6,H5,H6 no
```

<a id="s11-1"></a>

## 11.1 Qué es Hyperscale

Hyperscale es un diseño de red **fragmentada** (*sharded*): el estado se reparte entre varios fragmentos, cada uno con su propio consenso, y la capacidad crece al añadir fragmentos. Su objetivo es escalar sin perder la **composición atómica**: una transacción que afecta a varios fragmentos se confirma en todos o en ninguno.

| Aspecto | Hyperscale (`hyperscale-rs`) |
|---|---|
| Código | `github.com/hyperscalers/hyperscale-rs` y `github.com/hyperscalers/hyperscale-vm`, licencia MIT o Apache-2.0, en Rust |
| Actividad | ~4 450 commits en hyperscale-rs, la gran mayoría de un único desarrollador; última versión publicada v0.0.6 (ene-2026); actividad hasta nov-2026 |
| Madurez | Ambos repositorios advierten: «Work in progress. Do not use.» |
| Consenso | Tres capas: HotStuff-2 por fragmento, certificados de ejecución y una cadena *beacon* (un bloque por época de 5 minutos) que gestiona validadores y fragmentos |
| Fragmentación | Dinámica: los fragmentos se dividen o se fusionan según la carga (desactivado por defecto) |
| Modelo de estado | Un único árbol de Merkle (JMT binario, Blake3); cada cuenta y lo que posee viven en el mismo fragmento |
| Ejecución | Máquina virtual WASM propia, con acceso al estado **declarado antes de ejecutar** |
| Red | QUIC mediante iroh |
| Firmas de validadores | BLS12-381, con agregación de firmas |
| Firmas de usuarios | Ed25519, secp256k1 (las mismas que Babylon) y ML-DSA-65 (post-cuántica) |
| Pruebas publicadas por la Foundation | 500 000 TPS sostenidas en la prueba pública (publicada el 31-ene-2026, con más de 100 fragmentos y picos de más de 700 000); la publicación de cierre (20-feb-2026) habla de 128 fragmentos y picos de más de 800 000. Se hicieron con el código «Hyperscale» cuyo autor publicó parcialmente en `github.com/DanoshiFusermoto/Hyperscale`; el artículo no menciona `hyperscale-rs`, y este repositorio no publica cifras de rendimiento. |
| Situación del proyecto (según radix.wiki, fuente secundaria, nov-2026; RFC original en RadixTalk) | `hyperscale-rs` fue propuesto como candidato de producción en un RFC de la comunidad (20-abr-2026); solo se financió el primero de seis hitos. El 3-sep-2026 su desarrollador dejó las propuestas, subvenciones y colaboraciones con Radix, pero siguió desarrollando el código, y considera a Radix una de varias redes candidatas, no la única. Ha indicado que existe una vía para pasar a Hyperscale (en sus palabras, *upgrade path*) y que la guiaría. |

```mermaid
flowchart TB
    CLIENT["Wallet o aplicación"]
    BEACON["<b>Cadena beacon</b><br/>un bloque por época de 5 min<br/>validadores y topología de fragmentos"]
    subgraph SHARDS["Fragmentos: cada uno con su consenso HotStuff-2"]
        S1["Fragmento 1<br/>cuentas con prefijo A"]
        S2["Fragmento 2<br/>cuentas con prefijo B"]
        S3["Fragmento N<br/>se divide o fusiona<br/>según la carga"]
        S1 <-->|"transacción entre fragmentos:<br/>provisión, ejecución, certificación"| S2
    end
    VM["<b>Máquina virtual WASM</b><br/>acceso al estado declarado<br/>antes de ejecutar"]
    EC["<b>Certificados de ejecución</b><br/>los validadores<br/>firman el resultado"]
    CLIENT -->|"envía al fragmento<br/>de su cuenta"| S1
    BEACON --> S1
    BEACON --> S3
    S2 -->|"ejecutan en"| VM
    S2 -->|"producen"| EC
```

<a id="s11-2"></a>

## 11.2 Diferencias con Babylon que afectan a la migración

| Aspecto | Babylon (hoy) | Hyperscale |
|---|---|---|
| Contratos | Scrypto sobre Radix Engine | SDK propio con acceso declarado. **La compatibilidad con Scrypto es un no-objetivo explícito**, sin capa de adaptación (`hyperscale-vm/docs/00-overview.md`) |
| Codificación de datos | SBOR | HBOR |
| Direcciones | `account_rdx1…` (30 bytes, Blake2b) | `account_hs1…` (32 bytes, Blake3): **no se pueden convertir** |
| Claves de usuario | Ed25519 y secp256k1 | Las mismas, más ML-DSA. **Un usuario puede usar sus claves actuales**, pero su cuenta tendrá otra dirección. |
| Claves de validador | secp256k1 | BLS12-381: **todos los validadores necesitan claves nuevas** |
| Comisiones | Modelo de Babylon, con royalties para desarrolladores | Todas las comisiones se queman; los validadores cobran de una emisión fija; **no hay royalties** |
| Paquetes | Inmutables, con componentes configurables | Inmutables; las actualizaciones se hacen publicando una versión nueva a la que cada usuario migra |
| Génesis | Se usó para migrar Olympia (saldos, stakes, tokens, validadores) | Solo admite saldos del token de comisiones y pools de staking; **no hay importación de otros tokens, NFT ni componentes** |
| API para clientes | Core API, Engine State API (y hoy el Gateway) | RPC mínimo: estado del nodo, envío, preview y estado de transacción. **Sin lecturas de estado, historial ni eventos.** |
| Enrutamiento | Una sola cadena | Los clientes deben saber qué nodos alojan el fragmento de cada cuenta |

**Conclusión de la comparación:** pasar a Hyperscale **no es una actualización de protocolo**, sino una **migración a una red nueva**, parecida a la de Olympia a Babylon en 2023 pero más profunda. Las aplicaciones no se trasladan: hay que reescribirlas. Según radix.wiki (fuente secundaria), en agosto de 2026 se confirmó que una máquina virtual propia (`hyperscale-vm`) sustituía al trabajo previo de adaptar el Radix Engine a una red fragmentada.

<a id="s11-3"></a>

## 11.3 Estrategias de migración

### M1. Migración por génesis con reclamación verificable (recomendada)

> [!IMPORTANT]
> - **¿Es posible?** Sí.
> - **Dificultad:** Alta.
> - **Esfuerzo y plazo:** incluido en los 15-30 personas-mes de la migración (sección [11.6](#s11-6), estimación).

> [!NOTE]
> **Referencia en otras redes:** Cosmos Hub migró su estado a una nueva génesis (`cosmoshub-3` → `cosmoshub-4`, 2021), y el contrato `MerkleDistributor` de Uniswap implementa reclamaciones con prueba de Merkle. Ver capítulo [12](12-referencias-otras-redes.md#s12).

1. **Congelar Babylon** en una época acordada. `v1.4.0.0` ya incluye un mecanismo de «moratoria» de transacciones de usuario (commit `8ea6cf97`, «Add support for user transaction moratoriums») que puede servir de base.
2. **Publicar la raíz final del estado** de Babylon (`state_tree_hash` firmado por los validadores en la última época) y archivar el ledger en nodos de archivo y almacenamiento distribuido (secciones [9.4](09-nodos-ligeros.md#s9-4) (R9) y 9.6; procedimiento análogo al del archivo de Olympia, sección [10.5](10-guia-de-implementacion.md#s10-5)).
3. **Génesis de Hyperscale** con los saldos de XRD que se puedan asignar directamente: cuentas cuya clave pública ya es conocida porque la cuenta ha firmado alguna vez.
4. **Contrato de reclamación en Hyperscale** para todo lo demás. El usuario presenta:
   - una **prueba de Merkle** de su saldo contra la raíz final de Babylon;
   - una firma con la clave que controla esa cuenta, o la prueba de su badge si la cuenta está securificada.

   El contrato verifica ambas y entrega los fondos en la cuenta nueva. No hace falta confiar en ningún operador.
5. **Otros tokens y NFT:** cada proyecto decide si los reemite en Hyperscale usando la misma prueba de saldo.

**Por qué es la recomendada:**

- reutiliza piezas de este informe (pruebas de Merkle y snapshots verificados);
- no deja a nadie fuera, porque quien no reclame puede hacerlo más tarde;
- no exige confiar en un puente.

```mermaid
flowchart TB
    subgraph BAB["Babylon"]
        direction LR
        F["<b>1.</b> Congelación acordada<br/>moratoria de transacciones"] --> R["<b>2.</b> Raíz final del estado<br/>firmada por los validadores"] --> AR[("Archivo del historial<br/>verificable")]
    end
    subgraph HS["Hyperscale (puente temporal opcional con Babylon: M2)"]
        direction LR
        G["<b>3.</b> Génesis<br/>XRD de cuentas con clave conocida<br/>validadores con claves BLS nuevas"] --> U["Cuentas nuevas<br/>account_hs…"]
        C["<b>4.</b> Contrato de reclamación<br/>prueba de Merkle + firma"] --> U
        D2["dApps reescritas<br/>con el SDK de Hyperscale"]
    end
    BAB -->|"la raíz final<br/>alimenta 3 y 4"| HS
```

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario con su wallet
    participant A as Archivo de Babylon
    participant C as Contrato de reclamación<br/>en Hyperscale
    U->>A: pide la prueba de Merkle de su saldo en la raíz final
    A-->>U: saldo + prueba de Merkle
    Note right of U: firma la reclamación con la clave de su cuenta de Babylon
    U->>C: envía saldo, prueba y firma
    Note left of C: ¿la prueba cuadra con la raíz final publicada?
    Note left of C: ¿la firma corresponde a la cuenta de Babylon?
    alt ambas comprobaciones son correctas
        C-->>U: entrega los fondos en su cuenta account_hs…
    else alguna falla
        C-->>U: rechaza la reclamación
    end
```

### M2. Coexistencia con un puente

> [!IMPORTANT]
> - **¿Es posible?** Sí, como apoyo temporal.
> - **Dificultad:** Alta.
> - **Esfuerzo y plazo:** incluido en los 15-30 personas-mes de la migración (sección [11.6](#s11-6), estimación). El puente añade un riesgo de seguridad.

Babylon y Hyperscale funcionan a la vez, y un puente traslada XRD y otros activos.

- **Ventaja:** la migración es gradual y no hay un día de corte.
- **Inconvenientes:**
  - durante años hay dos redes que mantener, con la liquidez dividida entre ellas;
  - el puente es un objetivo de ataque.

  Un puente basado en clientes ligeros (verificando pruebas firmadas de ambas redes) es más seguro que uno de custodios.
- **Uso razonable:** como complemento temporal de M1, para dar margen a las dApps mientras se reescriben.

### M3. Hacer compatible Scrypto con Hyperscale

> [!IMPORTANT]
> - **¿Es posible?** No con el diseño actual de Hyperscale; solo bifurcándolo.
> - **Dificultad:** Muy alta. No recomendada.
> - **Esfuerzo y plazo:** no estimado, porque no se recomienda.

Consiste en ejecutar el Radix Engine dentro de Hyperscale, o traducir Scrypto a su SDK. El análisis completo está en la sección [11.4](#s11-4).

<a id="s11-4"></a>

## 11.4 ¿Se puede mantener Scrypto con Hyperscale?

> [!IMPORTANT]
> - **¿Es posible?** No con el diseño actual de Hyperscale. Solo bifurcándolo (estrategia M3), y aun así con limitaciones.
> - **Dificultad:** Muy alta. No recomendada.
> - **Esfuerzo y plazo:** la alternativa realista, reescribir los contratos, depende de cada proyecto.

**Por qué no es posible directamente:**

- La documentación de la máquina virtual de Hyperscale declara como no-objetivo la «compatibilidad con Scrypto o EVM», sin capa de adaptación (`hyperscale-vm/docs/00-overview.md`). También descarta ejecutar varios motores en la misma red.
- Scrypto lee el estado que descubre durante la ejecución. Hyperscale exige **declarar antes de ejecutar** qué estado se va a leer o escribir, para poder repartir la transacción entre fragmentos; en su SDK, intentar acceder a una clave que no se puede declarar es un error de compilación (`hyperscale-vm/docs/01-effects-and-routing.md`).
- Los formatos son distintos: SBOR frente a HBOR, y direcciones distintas.

**Qué sí se conserva, y facilita la reescritura:**

- El SDK de Hyperscale también usa Rust y una macro `#[blueprint]`, como Scrypto.
- Tiene conceptos nativos parecidos a los de Babylon: recursos fungibles y no fungibles, badges y reglas de autorización, cuentas virtuales derivadas de la clave, personas, módulo de metadatos con verificación de dApps en ambos sentidos y staking (`hyperscale-vm/docs/07-stdlib-and-upgrades.md`).
- Por tanto, **la lógica de negocio y el conocimiento de los desarrolladores de Scrypto se pueden reaprovechar**, aunque el código haya que reescribirlo.

**Opciones realistas:**

| Opción | ¿Es posible? | Dificultad |
|---|---|---|
| Reescribir cada contrato con el SDK de Hyperscale | Sí | Media-alta por proyecto |
| Herramientas que ayuden a traducir contratos Scrypto sencillos al SDK de Hyperscale | Sí, en parte | Alta |
| Bifurcar Hyperscale para ejecutar el Radix Engine (M3) | Solo con limitaciones: se perdería la composición entre fragmentos para esos contratos | Muy alta |
| Fragmentar Babylon conservando Scrypto, sin Hyperscale (capítulo [13](13-xian-con-scrypto.md#s13)): cada transacción declara las entidades globales que usa, lo que permite mantener la composición entre fragmentos | Sí, con condiciones | Muy alta |

<a id="s11-5"></a>

## 11.5 Qué tendría que modificar o construir la comunidad

| Área | Trabajo necesario | Dificultad |
|---|---|---|
| **Hyperscale para mainnet** | Sustituir valores de desarrollo (p. ej. `SHARD_CAPACITY=4`, ratios de comisiones provisionales); auditorías de seguridad independientes; ampliar la verificación formal (hoy acotada); herramientas para operadores (equivalente a `babylon-nodecli`, despliegue de *vnodes*); decidir los parámetros económicos (emisión, comisiones, stake mínimo) y que el token de comisiones sea XRD | Muy alta |
| **Génesis y reclamación** | Ampliar la génesis de Hyperscale (otros recursos, stakes) o escribir el contrato de reclamación de M1; herramienta de exportación del estado final de Babylon con pruebas | Alta |
| **Babylon (lado de salida)** | Congelación ordenada (moratoria), publicación de la raíz final firmada, endpoint de pruebas de Merkle (sección [10.6](10-guia-de-implementacion.md#s10-6)), nodos de archivo | Media |
| **API de lectura e indexador de Hyperscale** | Hoy no existen. Hay que añadir lecturas de estado, eventos, recibos e historial, conscientes de la fragmentación. El diseño del indexador ligero, el descubrimiento en la cadena y el cliente ligero de este informe se pueden reutilizar. Hace falta además un orden global derivado para la API actual (sección [13.9](13-xian-con-scrypto.md#s13-9)) y exportar el historial por fragmento (sección [6.5](06-solucion-recomendada.md#s6-5)). | Alta |
| **Sargon y wallets iOS/Android** | Soporte de HBOR, nuevas direcciones y sobres de transacción, fragmentos; convivencia con Babylon durante la transición; flujo de reclamación; agenda que relacione direcciones antiguas y nuevas. Gracias a la interfaz `LedgerBackend` propuesta (sección [10.4](10-guia-de-implementacion.md#s10-4)), Hyperscale sería un backend más. | Muy alta |
| **Wallet de hardware (Ledger)** | Nueva app de firma para el formato de Hyperscale | Media |
| **RDT, ROLA y Radix Connect** | Nuevos tipos de petición y verificación del inicio de sesión. Radix Connect (relé, WebRTC o iroh) se puede reutilizar como canal. | Media |
| **dApps** | **Reescribir cada contrato** con el SDK de Hyperscale, rediseñando los patrones que consultan estado no declarado; sin royalties; migrar liquidez (DEX, préstamos) | Muy alta, por proyecto |
| **Exploradores, exchanges, custodios, puentes (p. ej. Hyperlane)** | Integración con la nueva red | Media, por integración |
| **Gobernanza** | Decidir si se adopta, el calendario, la financiación y los parámetros; comunicación a usuarios | Alta (organizativa) |

<a id="s11-6"></a>

## 11.6 Esfuerzo y plazo

Son estimaciones de orden de magnitud, para planificar, no presupuestos:

| Bloque | Esfuerzo estimado |
|---|---|
| Endurecer Hyperscale para mainnet (sin contar auditorías externas) | 40-80 personas-mes |
| API de lectura, indexador y explorador para Hyperscale | 15-30 personas-mes |
| Migración: congelación, exportación, génesis, reclamación y puente temporal | 15-30 personas-mes |
| Sargon, wallets, Ledger, RDT y ROLA | 40-70 personas-mes |
| **Total del núcleo (sin dApps de terceros)** | **~110-210 personas-mes**, del orden de **2-4 años** con un equipo pequeño |

**Dificultad global de la migración a Hyperscale: muy alta.** Es el proyecto más grande de todo el informe.

<a id="s11-7"></a>

## 11.7 Riesgos

- **Dependencia de una sola persona.** Casi todo el código de `hyperscale-rs` lo ha escrito un único desarrollador. La comunidad necesitaría formar un equipo que lo entienda y lo mantenga.
- **Destino del código.** Su desarrollador considera a Radix una de varias redes candidatas. Si el proyecto evoluciona en otra dirección, la comunidad tendría que mantener su propia bifurcación, algo que la licencia (MIT o Apache-2.0) permite.
- **Madurez.** El proyecto se declara en desarrollo y no apto para su uso.
- **Ecosistema.** Todas las dApps tienen que reescribirse; algunas pueden no hacerlo.
- **Usuarios que no reclamen.** La reclamación debe quedar abierta durante mucho tiempo y ser sencilla.
- **Seguridad** del contrato de reclamación y de cualquier puente.
- **Economía.** Cambian el modelo de comisiones, la emisión y las royalties, lo que afecta a validadores y desarrolladores.

<a id="s11-8"></a>

## 11.8 Cómo encaja con el resto del informe

1. **Babylon tiene que seguir funcionando durante años**, porque la migración llevaría de 2 a 4 años. El trabajo para eliminar el Gateway y aligerar los nodos (capítulo [6](06-solucion-recomendada.md#s6), capítulo [9](09-nodos-ligeros.md#s9) y capítulo [10](10-guia-de-implementacion.md#s10)) sigue siendo necesario.
2. **Muchas piezas se reutilizan:**
   - la interfaz `LedgerBackend` de los clientes;
   - el descubrimiento de nodos en la cadena;
   - el indexador ligero;
   - los snapshots verificados;
   - las pruebas de Merkle y el cliente ligero.

   Estas mismas piezas son las que necesitan Hyperscale y la reclamación de M1.
3. **Decisión sobre R11 (migración del nodo de Babylon a Rust).** Conviene **aplicar R1-R9**, de coste moderado (R1-R4 en semanas; R5-R9 en meses), y **aplazar R11 hasta que la gobernanza elija la etapa final** (con FINAL C, R11 se sustituye por la etapa C4 del capítulo [13](13-xian-con-scrypto.md#s13)), porque su esfuerzo (30-50 personas-mes) competiría con el de la migración. Si se elige FINAL A, o la decisión se retrasa, R11 vuelve a ser la vía para nodos de 4 GB con margen.
4. **Alternativa que conviene comparar:** Cardano aumenta la capacidad de su capa 1 con Leios mediante una bifurcación de protocolo en la misma cadena, sin migrar a una red nueva (sección [12.2](12-referencias-otras-redes.md#s12-2)). Antes de decidir, la gobernanza debería comparar la migración a Hyperscale con la opción de seguir mejorando Babylon en su propia cadena y con la de fragmentarla conservando Scrypto (capítulo [13](13-xian-con-scrypto.md#s13)), cuya etapa C0 mide con datos reales cuántas transacciones serían entre fragmentos.
5. **Recomendación:** que la gobernanza elija primero entre las tres etapas finales (FINAL A, B o C, sección [13.11](13-xian-con-scrypto.md#s13-11)), con los datos de la etapa C0 del capítulo [13](13-xian-con-scrypto.md#s13); si elige Hyperscale, con la estrategia M1 y M2 como apoyo temporal. Mientras tanto, mantener el plan a corto plazo de este informe, cuyo valor no depende de esa decisión.

---

[← Índice](../../README.es.md) · [Anterior: Capítulo 10: cómo se construye el sustituto del Gateway: indexador, lecturas en el nodo y archivo](10-guia-de-implementacion.md) · [Siguiente: Capítulo 12: referencias de otras redes descentralizadas](12-referencias-otras-redes.md)
