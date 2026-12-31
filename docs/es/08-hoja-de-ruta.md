[← Índice](../../README.es.md) · [Anterior: Capítulo 7: qué hay que cambiar en cada repositorio para eliminar el Gateway](07-cambios-por-repositorio.md) · [Siguiente: Capítulo 9: nodos más ligeros (RAM y disco) y migración de Java a Rust](09-nodos-ligeros.md)

<a id="s8"></a>

# 8. Qué va primero: fases F0–F5, la decisión de 2027 y las tres etapas finales

> [!IMPORTANT]
> - **¿Es posible?** Solo en parte antes del 31-dic-2026: el subconjunto crítico del indexador ligero puede tener un prototipo si se empieza ya; el resto del plan llega en 2027 y años siguientes.
> - **Dificultad:** Media para el calendario a corto plazo; muy alta para las lecturas verificables (F4) y para la etapa final que se elija (F5).
> - **Esfuerzo y plazo:** las fechas suponen un equipo dedicado de unas 4-5 personas a tiempo completo (supuesto de este informe); con menos personas, los plazos se alargan.
> - **Qué decide este capítulo:** el orden del trabajo común (F0–F4) y el momento, en sep-2027, en que la gobernanza elige **una** de las tres etapas finales: A, B o C (sección [8.2](#s8-2)).

```mermaid
gantt
    title Orden de ejecución orientativo (supone un equipo dedicado de 4-5 personas)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Urgente
    Archivo de Olympia                       :done, 2026-11-05, 4d
    Prototipo del indexador ligero           :done, 2026-11-05, 55d
    Medir disco y RAM; R1-R2 RocksDB y perfil 4 GB :done, 2026-11-10, 50d
    Experimento de exportación de historial  :done, 2026-11-15, 45d
    Fin de la financiación del Gateway       :milestone, 2026-12-31, 0d
    section Paridad
    Índices completos y exploradores         :2027-01-01, 60d
    Clientes con conmutación por error y descubrimiento   :2027-02-01, 90d
    Segmentos de historial v1 y espejos públicos :2027-01-15, 75d
    section Nodo
    Índices dentro de babylon-node           :2027-03-01, 270d
    R3-R4 validadores sin índices de API     :2027-01-15, 45d
    R5-R8 poda con exportar antes de podar (N10) :2027-03-01, 150d
    R9 arranque desde snapshot verificado    :2027-04-01, 180d
    R10 actualización de protocolo           :2027-07-01, 120d
    section Común
    Lecturas verificables y cliente ligero   :2027-09-01, 540d
    section Decisión y etapa elegida
    C0 medición con el historial de mainnet  :2027-01-01, 240d
    Decisión entre FINAL A, B y C            :milestone, 2027-09-30, 0d
    FINAL A · R11 y ajustes del nodo         :2027-10-01, 600d
    FINAL B · migración a Hyperscale         :2027-10-01, 1095d
    FINAL C · Xi'an con Scrypto (C1-C6)      :2027-10-01, 1460d
```

| Fase | Fechas orientativas | Contenido | Resultado |
|---|---|---|---|
| **F0** | nov.-dic. 2026 | **Archivo verificable del ledger de Olympia** ([2.2](01-02-situacion-actual.md#s2-2)), antes de que se apague. **Confirmar y publicar el tamaño por column family de un nodo de mainnet** (ya hay una primera medición aportada por Daffy, miembro de la comunidad: ~493 GB). R1-R2 (RocksDB y perfil de 4 GB). Prototipo de `radix-lite-indexer` con el subconjunto crítico: estado, envío, preview, saldos, NFT, metadatos, subintents, validadores. Perfil en `babylon-nodecli`. Pruebas de conformidad contra el Gateway público. Experimento de exportación de historial ([10.8](10-guia-de-implementacion.md#s10-8)). | Wallets, RDT y ROLA actuales funcionan cambiando solo la URL |
| **F1** | ene.-feb. 2027 | Índices de historial, ubicación de NFT y reglas de rol. Índices para exploradores (titulares, estadísticas, búsqueda). Reenvío. Modo público. Snapshots. R3-R4 (validadores sin índices de API; recibos sin valores previos). Caché del indexador y prueba de carga de un nodo de lectura público ([6.4](06-solucion-recomendada.md#s6-4)). Convención `api_endpoints` en los validadores. Primera versión de `radix-explorer`. Formato de segmento de historial v1 y primeros espejos públicos ([6.5](06-solucion-recomendada.md#s6-5)). | Paridad con lo que usan los clientes. Exploradores sin Gateway. Varios operadores de nodos sirviendo datos con el indexador. |
| **F2** | feb.-abr. 2027 | Clientes: listas con conmutación por error y descubrimiento (Sargon, wallets, RDT, ROLA, extensión, SDK). Reenvío en Sargon. Correcciones (`BaseUrlInterceptor`, mainnet fijo, servicios fijos). | Sin proveedor por defecto central |
| **F3** | 2027 | Etapa C0 del capítulo [13](13-xian-con-scrypto.md#s13) (medición con el historial de mainnet), antes de la decisión sobre la evolución final. `babylon-node`: N1, N6, N7, N5b, después N2-N4. R5-R8 (reducción de disco y nodo podado, con la regla de exportar antes de podar y N10) y R9 (arranque desde snapshot verificado). Captura de snapshots en consultation. | Cada nodo es un punto de acceso; el indexador pasa a ser opcional |
| **F4** | 2027-2029 | **Trabajo común que no depende de la decisión:** R10 (estadística de propuestas por validador), endpoint de pruebas de Merkle y cliente ligero ([6.2](06-solucion-recomendada.md#s6-2), [10.6](10-guia-de-implementacion.md#s10-6)) y diseño de índices verificables. **R11 no va aquí:** es la etapa A y solo se ejecuta si se elige (sección [8.2](#s8-2)). | Acceso sin confiar en el nodo; base lista para A, B o C |
| **F5** | desde oct-2027 | **La etapa final elegida, una sola:** **A** seguir mejorando Babylon (R11 y los ajustes R1-R10, capítulo [9](09-nodos-ligeros.md#s9)); **B** migrar a Hyperscale (capítulo [11](11-evolucion-hyperscale.md#s11)); **C** fragmentar Babylon con Scrypto (capítulo [13](13-xian-con-scrypto.md#s13), etapas C1-C6). Se comparan en la sección [8.2](#s8-2). | Una sola evolución final, decidida con el informe C0 |

<a id="s8-1"></a>

## 8.1 Las fases paso a paso

Cada fase indica su objetivo, los pasos en orden, lo que se entrega y cómo se sabe que está terminada. **F0–F4 son trabajo común: no dependen de qué etapa final se elija. Solo F5 cambia según la decisión.**

La confusión habitual es tratar A como si fuera una fase anterior a la decisión. No lo es: **A, B y C son las tres opciones de F5** y se comparan en la sección [8.2](#s8-2).

**Cómo avanza cada objetivo a lo largo de las fases:**

| Objetivo | F0 | F1 | F2 | F3 | F4 (común) | F5 (etapa elegida) |
|---|---|---|---|---|---|---|
| 1. Eliminar el Gateway | Prototipo del subconjunto crítico | Paridad con lo que usan los clientes | Clientes sin URL central | Lectura dentro del nodo (E2) | — | A: misma API de Babylon; B: API nueva de Hyperscale; C: API por fragmento |
| 2. Que el acceso no dependa de nadie | Experimento de historial | Varios operadores; segmentos replicados | Descubrimiento en la cadena y conmutación | Cada nodo es un punto de acceso; exportar antes de podar | Lecturas verificables | A: se mantiene; B: hay que construirla; C: lecturas por fragmento |
| 3. Nodos más ligeros | Medir; R1-R2 | R3-R4 | — | R5-R9 | R10 y lecturas verificables | A: R11; B: nodo de Hyperscale; C: etapa C4 |
| 4. Todo en la capa 1 | — | `api_endpoints` en la cadena | — | — | R10; índices verificables | A: misma capa 1; B: nueva capa 1; C: misma capa 1 fragmentada |
| 5. Conservar el historial | Archivo de Olympia; experimento de historial | Segmentos v1 y espejos públicos | — | N10 y exportar antes de podar | — | A: sin cambios; B: archivo aparte; C: exportación por fragmento |
| 6. Evolución final | — | Etapa C0: empieza (ene-2027) | — | C0: informe (ago-2027) | — | Decisión (sep-2027) y una de A, B o C |

### F0 · nov.-dic. 2026: salvar lo urgente y demostrar el sustituto

**Objetivo:** que nada se pierda si el Gateway se apaga el 31-dic-2026 y que exista un sustituto probado para lo imprescindible.

1. **Archivo de Olympia** ([10.5](10-guia-de-implementacion.md#s10-5)): obtener una copia, exportar, sellar con varias firmas y publicar en IPFS, BitTorrent y Arweave.
   - **Estado: completada el 8-nov-2026** (copia, export, publicación en Hugging Face y archive.org, explorador y verificación contra la génesis de Babylon). El sellado con varias firmas y las réplicas en IPFS, BitTorrent y Arweave quedan fuera, por decisión del responsable. Detalle en el [informe de progreso](progreso-f0-1-archivo-y-explorador-olympia.md).
2. **Grabar el Gateway público:** peticiones y respuestas reales de las rutas del capítulo [2](01-02-situacion-actual.md#s2), con direcciones variadas, para las pruebas de conformidad ([10.1](10-guia-de-implementacion.md#s10-1)). Solo es posible mientras siga activo.
   - **Estado: completada el 7-dic-2026** (4 874 peticiones de mainnet y 4 982 de Stokenet grabadas en 32/36 rutas; 5 073 reenviadas en vivo en F3). Detalle en el [informe de progreso](progreso-f0-2-a-f0-7-mediciones-r1-r2-y-radixd.md#f0-2).
3. **Medir:** tamaño por column family (`raw_db_size`) y RAM real de un nodo de mainnet, confirmando la medición aportada (~493 GB).
   - **Estado: completada el 7-dic-2026** (`v1.4.0.0` oficial en mainnet, ~575 M de versiones: 817,8-818,6 GB con índices / 659,2 GB sin índices, 22,1-22,4 GiB RSS con índices / 17,8 GiB sin índices, desglose por CF y rendimiento Core API). Detalle en el [informe de progreso](progreso-f0-2-a-f0-7-mediciones-r1-r2-y-radixd.md#f0-3).
4. **Ajuste de RocksDB (R1) y perfil de memoria reducida (R2) en Stokenet y mainnet:** límites de memoria/compresión de RocksDB y perfil ligero, con prueba prolongada.
   - **Estado: completada el 22-dic-2026** en Stokenet y mainnet (R1 con [`linuxx5046/babylon-rocksdb-tuning`](https://github.com/linuxx5046/babylon-rocksdb-tuning): mainnet 818,6 → 325,1 GB, −60 %; Stokenet 34,91 → 20,44 GB, −41 %; R2: mainnet 2,91-2,96 GiB en 24 h, Stokenet 4,05 GiB de media en 7 días bajo `memory.max` de 4,5 GiB). Detalle en el [informe de progreso](progreso-f0-2-a-f0-7-mediciones-r1-r2-y-radixd.md#f0-4).
5. **Prototipo de `radix-lite-indexer`** con el subconjunto crítico: estado, envío con reenvío, simulación, saldos, NFT, metadatos, subintents y validadores ([10.1](10-guia-de-implementacion.md#s10-1)).
   - **Estado: completada el 28-dic-2026** (superado: índice integrado completo en `radixd` de 2-3 GB en mainnet, las 36 rutas de la Gateway API, 5 050/5 073 respuestas idénticas frente al Gateway oficial en vivo, validado con Radix Wallet Android y `radix-community`). Detalle en el [informe de progreso](progreso-f0-5-f1-1-f1-3-f1-4-indexador-y-api-radixd.md#f0-5).
6. **Perfil en `babylon-nodecli`** para desplegar nodo e indexador juntos.
   - **Estado: completada el 22-dic-2026** (unificado en `radixd` / `radix-cli` con `radixd.toml`, `import`, snapshots verificados, vuelta atrás automática en actualizaciones fallidas y unidad systemd endurecida). Detalle en el [informe de progreso](progreso-f0-2-a-f0-7-mediciones-r1-r2-y-radixd.md#f0-6).
7. **Experimento de historial** ([10.8](10-guia-de-implementacion.md#s10-8)): dos exportadores junto a dos nodos, comprobando que sus segmentos son idénticos.
   - **Estado: completada el 30-dic-2026** (determinismo verificado criptográficamente contra pruebas de época firmadas y byte a byte con N10a en Stokenet y época 364 877 de mainnet con 0 bytes de diferencia; prototipo Parquet de 40 M de versiones en Stokenet = 9,0 GB; `export run` completo de mainnet de 580 771 405 tx = 157,6 GB; la comparación de réplicas entre dos operadores pasa a F1.8). Detalle en el [informe de progreso](progreso-f0-2-a-f0-7-mediciones-r1-r2-y-radixd.md#f0-7).

**Entregables:** archivo de Olympia sellado y replicado; prototipo publicado; mediciones publicadas; informe del experimento de historial.
**Criterio de éxito:** los wallets Android e iOS, la RDT y ROLA funcionan en Stokenet y mainnet apuntando al prototipo, y las pruebas de conformidad del subconjunto crítico pasan.

### F1 · ene.-feb. 2027: paridad y varios operadores

**Objetivo:** cubrir todo lo que usan los clientes y los exploradores, con varios operadores independientes.

1. Índices de historial, ubicación de NFT, reglas de rol, lockers y emisiones (índices a-g, sección [7.1](07-cambios-por-repositorio.md#s7-1)).
   - **Estado: completada el 28-dic-2026** en `radixd` (las 36 rutas de la Gateway API; ventana reciente de 8 M de versiones en el índice mientras F4 conecta el historial antiguo en Parquet). Detalle en el [informe de progreso](progreso-f0-5-f1-1-f1-3-f1-4-indexador-y-api-radixd.md#f1-1).
2. Índices para exploradores: titulares, estadísticas y búsqueda (h-j) y primera versión de `radix-explorer`.
3. Reenvío de transacciones y modo público con límites ([10.1](10-guia-de-implementacion.md#s10-1)).
   - **Estado: completada el 28-dic-2026** en `radixd` (5 reintentos durante 2,5 min; `public_http` con presupuestos por cliente y red, `429`/`503` + `Retry-After` y recarga de TLS). Detalle en el [informe de progreso](progreso-f0-5-f1-1-f1-3-f1-4-indexador-y-api-radixd.md#f1-3).
4. Caché del indexador y **prueba de carga** de un nodo de lectura público ([6.4](06-solucion-recomendada.md#s6-4)).
   - **Estado: completada el 28-dic-2026** en `radixd` (cachés compartidas, 384 pet./s en detalles de 20 entidades, 8 235 pet./s en claves KVS, prueba de abuso de 9 horas en mainnet desde 256 redes con mediana de 1-11 ms para clientes normales). Detalle en el [informe de progreso](progreso-f0-5-f1-1-f1-3-f1-4-indexador-y-api-radixd.md#f1-4).
5. Snapshots de índices, para que un operador nuevo no tenga que indexar desde la génesis.
6. R3-R4 en `babylon-node`: validadores sin índices de API y recibos sin valores previos ([9.4](09-nodos-ligeros.md#s9-4)).
7. Convención `api_endpoints` en los metadatos de los validadores ([10.2](10-guia-de-implementacion.md#s10-2)).
8. **Formato de segmento v1** y primeros espejos públicos en al menos dos almacenamientos de operadores distintos ([6.5](06-solucion-recomendada.md#s6-5)).

**Entregables:** indexador completo; explorador de referencia; resultados de la prueba de carga; primeros segmentos públicos.
**Criterio de éxito:** al menos tres operadores independientes sirven el formato de API de forma estable, y ningún cliente necesita ya el Gateway público.

### F2 · feb.-abr. 2027: clientes sin proveedor por defecto

**Objetivo:** que wallets, dApps y herramientas encuentren los nodos por sí mismos y cambien de uno a otro sin intervención.

1. Interfaz `LedgerBackend` en Sargon, con lista de arranque, descubrimiento en la cadena y conmutación por error ([10.4](10-guia-de-implementacion.md#s10-4)).
2. Reenvío de transacciones también en Sargon.
3. Lo mismo en la RDT, ROLA, la Connector Extension y el SDK.
4. Correcciones pendientes: `BaseUrlInterceptor`, mainnet fijo y servicios fijos (capítulo [7](07-cambios-por-repositorio.md#s7)).

**Entregables:** versiones publicadas de Sargon, wallets, RDT y ROLA.
**Criterio de éxito:** si se apaga el nodo al que está conectado un wallet, este sigue funcionando con otro sin que el usuario haga nada, y no queda ninguna URL central obligatoria en el código.

### F3 · 2027: el nodo sirve lecturas y adelgaza

**Objetivo:** que cada nodo pueda ser un punto de acceso, con menos disco, y que el historial esté a salvo aunque se pode.

1. En `babylon-node`: N1, N6 y N7 (lecturas por lotes), N5b y después N2-N4.
2. R5-R7 (reducción de disco) y R8 (nodo podado) **con la regla de exportar antes de podar** y N10 ([6.5](06-solucion-recomendada.md#s6-5)).
3. R9: arranque desde un snapshot verificado.
4. Captura de snapshots de gobernanza en consultation (E6).
5. Etapa C0 del capítulo [13](13-xian-con-scrypto.md#s13): medir con el historial de mainnet cuántas transacciones serían entre fragmentos, como dato para la decisión sobre la evolución final.

**Entregables:** versiones del nodo con estas opciones; segmentos de historial con recibos; informe de C0.
**Criterio de éxito:** un validador cabe en 500 GB; un nodo nuevo arranca en horas desde un snapshot verificado; el historial completo está en al menos tres réplicas independientes y verificadas.

### F4 · 2027-2029: lo común que no depende de la decisión

**Objetivo:** margen en 4 GB y lecturas que el wallet pueda verificar, sin comprometer la elección final.

1. R10: actualización de protocolo de la estadística de propuestas por validador.
2. Endpoint de pruebas de Merkle y cliente ligero en Rust y WebAssembly ([6.2](06-solucion-recomendada.md#s6-2), [10.6](10-guia-de-implementacion.md#s10-6)).
3. Diseño de los índices verificables, junto con R10.
4. Usar el informe de C0 (F3) para preparar la decisión de sep-2027.

**R11 no está en esta fase.** Es la etapa A y solo se ejecuta si la gobernanza la elige (sección [8.2](#s8-2)).

**Entregables:** nodo con endpoint de pruebas; cliente ligero en Sargon y en el navegador; diseño de índices verificables; informe de C0.
**Criterio de éxito:** el wallet verifica cada lectura contra las raíces firmadas; un nodo funciona con 4 GB con margen.

### F5 · desde oct-2027: la etapa final elegida

**Objetivo:** ejecutar **una sola** de las tres etapas, con el mismo nivel de detalle en las tres.

- **A · Seguir mejorando Babylon:** R11 (Java a Rust) y ajustes R1-R10 según crezca la red. Capítulo [9](09-nodos-ligeros.md#s9).
- **B · Migrar a Hyperscale:** preparación para mainnet, API de lectura e indexador, wallets, génesis con reclamación verificable y reescritura de dApps (capítulo [11](11-evolucion-hyperscale.md#s11), estrategia M1).
- **C · Fragmentar Babylon con Scrypto:** etapas C1-C6 del capítulo [13](13-xian-con-scrypto.md#s13).

Las tres se comparan con los mismos criterios en la sección [8.2](#s8-2); la forma de decidir está en la [8.3](#s8-3).

**Entregables:** los de la etapa elegida.
**Criterio de éxito:** la etapa elegida funciona sin reintroducir un servicio central ni un punto único de fallo.

<a id="s8-2"></a>

## 8.2 Las tres etapas finales, con el mismo detalle

A, B y C son **excluyentes**: se elige una. Las tres parten del mismo punto (Babylon sin Gateway y con lecturas verificables) y ninguna es «la alternativa» de otra: **A** sigue en la misma red sin fragmentar, **B** migra a una red nueva y **C** fragmenta la red actual conservando Scrypto.

| | **FINAL A · Seguir mejorando Babylon** | **FINAL B · Migrar a Hyperscale** | **FINAL C · Fragmentar Babylon con Scrypto** |
|---|---|---|---|
| **Qué es** | Seguir en Babylon, con el nodo más ligero y en Rust. | Adoptar Hyperscale como red nueva: otra máquina virtual, otras direcciones y sin Scrypto. | Fragmentar Babylon en su propia cadena, conservando Scrypto, direcciones y saldos. |
| **Cómo se llega** | Actualizaciones de protocolo y cambio de implementación del nodo; sin génesis nueva. | Génesis nueva y reclamación verificable de saldos (estrategia M1). | Actualizaciones de protocolo por etapas (C1-C6). |
| **Qué se conserva** | Todo: dApps, direcciones, saldos, historial y API. | La red y los saldos; las claves, con dirección nueva; el historial, aparte. | Todo: dApps, direcciones, saldos e historial. |
| **Qué hay que reescribir** | Nada de las dApps. Se sustituye el núcleo Java del nodo por Rust (R11), por fases. | Todas las dApps y contratos Scrypto, con el SDK de Hyperscale. | Nada de las dApps; algunas con ajustes. Se cambian el motor (lista de accesos), el estado y el consenso. |
| **Qué se reutiliza del informe** | R1-R11 y todo el trabajo de F0–F4. | Indexador, descubrimiento, snapshots, pruebas de Merkle y `LedgerBackend`. | Indexador, descubrimiento, snapshots, pruebas de Merkle y `LedgerBackend`; de Hyperscale, bibliotecas de red y firmas, no el consenso. |
| **Esfuerzo** | ~40-65 personas-mes en total (R1-R11; R1-R10 ya están en F0–F4). | ~110-210 personas-mes, sin contar las dApps. | ~150-280 personas-mes. |
| **Plazo** | 1-3 años. | 2-4 años. | 3-5 años. |
| **Dificultad** | Media a muy alta (R11). | Muy alta. | Muy alta. |
| **Riesgo principal** | R11 es muy grande (30-50 personas-mes) y no añade fragmentación: la capacidad crece solo con optimizaciones. | Hyperscale aún no está en producción y Scrypto no es compatible: obliga a reescribir el ecosistema. | La capacidad final no está demostrada y hay que construir un consenso fragmentado nuevo. |
| **Cuándo tiene más sentido** | La demanda de capacidad crece despacio y no se quiere tocar las dApps. | Se prioriza capacidad máxima y el ecosistema acepta reescribir contratos y direcciones. | Se quiere fragmentar sin red nueva y conservar dApps, direcciones y saldos. |
| **Dónde se detalla** | Capítulo [9](09-nodos-ligeros.md#s9), R11. | Capítulo [11](11-evolucion-hyperscale.md#s11). | Capítulo [13](13-xian-con-scrypto.md#s13). |

El esfuerzo de A incluye R1-R10, que ya se ejecuta en F0–F4; el de B y C no incluye ese trabajo común. Por eso las cifras no se suman entre sí.

La fila «Cuándo tiene más sentido» resume el intercambio de cada opción; **no es una recomendación**: la elección corresponde a la gobernanza, con el informe de C0 y la comparación de la sección [13.11](13-xian-con-scrypto.md#s13-11).

<a id="s8-3"></a>

## 8.3 Cómo se decide y qué pasa si no se decide

**Criterios para decidir (sep-2027):**

- el informe de C0: cuántas transacciones tocarían varios fragmentos con el historial real de mainnet;
- la madurez de Hyperscale: versión, mainnet, API de lectura y wallets;
- el equipo y la financiación disponibles;
- la demanda de capacidad de la red;
- el coste para el ecosistema: reescribir las dApps (B) o no (A y C).

**Qué es común a las tres.** F0–F4 (quitar el Gateway, indexador, descubrimiento en la cadena, snapshots verificados, historial y lecturas verificables) sirve para las tres. Ninguna decisión tira ese trabajo: B y C lo reutilizan y A lo necesita.

**Si no hay decisión.** El trabajo común continúa y la red sigue funcionando sin Gateway, pero no se inicia ninguna etapa final. **A no arranca sola:** que la red siga en Babylon no equivale a haber elegido A, porque A incluye R11 y R11 solo se ejecuta con una decisión explícita.

**Qué no decide este capítulo.** No recomienda una etapa final; ordena el trabajo y hace explícitas las tres opciones, con los mismos criterios para las tres. La comparación completa está en la sección [8.2](#s8-2) y en la [13.11](13-xian-con-scrypto.md#s13-11).

---

[← Índice](../../README.es.md) · [Anterior: Capítulo 7: qué hay que cambiar en cada repositorio para eliminar el Gateway](07-cambios-por-repositorio.md) · [Siguiente: Capítulo 9: nodos más ligeros (RAM y disco) y migración de Java a Rust](09-nodos-ligeros.md)
