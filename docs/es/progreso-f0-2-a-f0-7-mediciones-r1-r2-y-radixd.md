[← Índice](../../README.es.md) · [Capítulo 8: qué va primero, fases F0–F5 y las tres etapas finales](08-hoja-de-ruta.md) · [Capítulo 9: nodos más ligeros](09-nodos-ligeros.md)

<a id="f0-2-f0-7"></a>

# Progreso · F0.2, F0.3, F0.4, F0.6 y F0.7: mediciones, R1-R2, `radixd` y exportación del historial

> [!IMPORTANT]
> - **Estado:** completadas en diciembre de 2026 (F0.2, F0.3, F0.4, F0.6 y F0.7).
> - **Desarrolladores:** GENKIPOOL; **[linuxx5046](https://github.com/linuxx5046)** por el código de ajuste de RocksDB de R1 ([`linuxx5046/babylon-rocksdb-tuning`](https://github.com/linuxx5046/babylon-rocksdb-tuning)).
> - **Repositorios:** [`genkipool/radix-babylon-node-rust`](https://github.com/genkipool/radix-babylon-node-rust) (`radixd` / `radix-cli`, fases F0 y F1 cerradas, F4 en curso) y [`genkipool/babylon-node`](https://github.com/genkipool/babylon-node) (pequeño fork de `babylon-node v1.4.0.0`).
> - **Dificultad:** Baja-media, en línea con el capítulo [9](09-nodos-ligeros.md) y la sección [10.8](10-guia-de-implementacion.md#s10-8).
> - **Coste:** 0 EUR de mantenimiento. Desarrollado de forma voluntaria sin financiación.

Este documento recoge los resultados medidos y entregables de cinco tareas de la fase F0 de la [hoja de ruta](08-hoja-de-ruta.md#s8-1): grabación del Gateway público (**F0.2**), medición real de disco y RAM de nodos de mainnet y Stokenet (**F0.3**), aplicación y medición del ajuste de RocksDB R1 y del perfil ligero R2 (**F0.4**), unificación de la instalación y supervisión del nodo en `radixd` / `radix-cli` en lugar de `babylon-nodecli` (**F0.6**), y validación de la exportación determinista del historial con pruebas criptográficas (**F0.7**). La tarea **F0.5** (indexador y API compatible con el Gateway) se detalla junto con F1.1, F1.3 y F1.4 en su propio [informe de progreso](progreso-f0-5-f1-1-f1-3-f1-4-indexador-y-api-radixd.md).

## Índice

1. [Hardware de pruebas, fechas y tamaño del ledger](#entorno)
2. [F0.2 · Grabación del Gateway público](#f0-2)
3. [F0.3 · Medición base de disco, RAM y velocidad del nodo oficial](#f0-3)
4. [F0.4 · R1 (ajuste de RocksDB) y R2 (perfil ligero) en Stokenet y mainnet](#f0-4)
5. [F0.6 · Gestor unificado del nodo (`radixd` / `radix-cli`)](#f0-6)
6. [F0.7 · Experimento de exportación determinista del historial (N10a y Parquet)](#f0-7)
7. [Limitaciones](#limitaciones)

<a id="entorno"></a>

## 1. Hardware de pruebas, fechas y tamaño del ledger

Todas las mediciones se tomaron en nodos reales con `babylon-node v1.4.0.0` (oficial o el fork `genkipool/babylon-node`). Como el ledger crece de forma continua (~85 millones de versiones de estado al año en mainnet), cada bloque indica la fecha exacta de la medición y el tamaño del ledger en esa fecha.

| Equipo (anonimizado) | Papel | Hardware | Estado del ledger en la medición base |
|---|---|---|---|
| **Equipo A** | Nodo completo de mainnet | 8 vCPUs, 31 GiB de RAM, SSD ext4 | **5-7 dic 2026**, ~575 millones de versiones de estado (época ~364 877). BD oficial: **817,8-818,6 GB** con índices del nodo / **659,2 GB** sin índices. En la exportación de fin de diciembre (**30 dic 2026**): **580 771 405** versiones |
| **Equipo B** | Validador de Stokenet | 1 CPU, 7,7 GiB de RAM, SSD | **5-7 dic 2026**, ~39,8-40,0 millones de versiones de estado. BD oficial: **34,1-34,91 GB** recién sincronizado con índices / **49,2 GB** sin compactar y sin índices |

<a id="f0-2"></a>

## 2. F0.2 · Grabación del Gateway público

Antes de modificar nada, se capturaron peticiones reales y respuestas completas (incluidos los errores) de los Gateways públicos oficiales los días **5 y 7 de diciembre de 2026**, cubriendo **32 de las 36** rutas publicadas de la Gateway API:

| Red | Peticiones grabadas | Respuestas de error conservadas |
|---|---:|---:|
| **Mainnet** | 4 874 | 157 |
| **Stokenet** | 4 982 | 755 |

- Las respuestas de error se guardaron a propósito para que las pruebas de conformidad comprueben que `radixd` rechaza igual que el Gateway.
- Las simulaciones (`preview`) se grabaron con transacciones de prueba nunca enviadas (una válida, una que gasta más de lo disponible y una rechazada por las reglas de depósito de la cuenta).
- Las 4 rutas no grabadas en este lote (`/transaction/submit`, `/state/entity/page/schemas`, `/extensions/entities-by-role-requirement/page` y `/extensions/implicit-requirements/lookup`) se probaron directamente después en F3 de `radixd`.
- En F3 se reenviaron en vivo **5 073** peticiones grabadas sobre 31 rutas, en la misma versión de ledger, al Gateway público de mainnet y a `radixd` ([detalle](progreso-f0-5-f1-1-f1-3-f1-4-indexador-y-api-radixd.md#f0-5)).
- Las herramientas reutilizables de medición y prueba están en `genkipool/radix-babylon-node-rust`: `bench/collect.py`, `bench/summarize.py`, `bench/load.sh` y `testdata/gateway-mainnet`.

<a id="f0-3"></a>

## 3. F0.3 · Medición base de disco, RAM y velocidad del nodo oficial

Medido en el nodo Java oficial `v1.4.0.0` sin cambios (5-7 de diciembre de 2026), antes de aplicar ninguna modificación de este proyecto:

### Memoria, CPU, disco y ficheros abiertos

| Métrica | Equipo A (mainnet) | Equipo B (Stokenet) |
|---|---:|---:|
| Memoria (RSS), con índices del nodo | **22,1-22,4 GiB** | **4,5-5,2 GiB** |
| Memoria (RSS), sin índices del nodo | **17,8 GiB** | **3,5 GiB** |
| CPU en reposo (sin peticiones API), con índices | 0,03 núcleos | 0,02 núcleos |
| CPU, media de los 5 min más activos en prueba de carga Core API | 3,9 núcleos | 0,37 núcleos |
| Latencia media de commit, en reposo, con índices | 38 ms | 3,3 ms |
| Tamaño de la base de datos en disco, con índices | **817,8 GB** (5 dic) / **818,6 GB** (7 dic) | **34,1 GB** (6 dic) / **34,91 GB** (7 dic) |
| Tamaño de la base de datos en disco, sin índices | **659,2 GB** (5 dic) | **49,2 GB** (5 dic, tras 83 días activo) |
| Descriptores de ficheros abiertos, con índices | **62 526-62 563** | **1 805-1 872** |

- **Adónde va el disco en mainnet:** en los 659,2 GB del Equipo A sin índices, el estado vivo del ledger (de donde salen los saldos actuales) ocupa **6,7 GB (1 %)**; solo `transaction_receipts` ocupa **393,7 GB**. Con los índices del nodo activados (818,6 GB), `local_transaction_executions` añade **132,6 GB** y `committed_transaction_identifiers` ocupa **123,2 GB**.
- **Corroboración con mediciones comunitarias independientes:** estos datos cuadran con mediciones previas de la comunidad: Daffy (~493 GB sin / ~600 GB con índice de cambios de cuenta, nov-2026), StakeSafe (~455 GB sin los dos índices de API, 25-oct-2026) y [`dazligth`](https://github.com/genkipool/radix-decentralization-roadmap/pull/1) (730,4 GiB ≈ 784 GB en 53 139 ficheros SST el 10-oct-2026 en ~562,3 M de versiones, con 16,25 GiB de núcleo de estado = 2,2 %). El paso de ~784 GB (octubre) a 818,6 GB (diciembre) es coherente con dos meses de rondas en mainnet.
- **Rendimiento base de la Core API** (máx. pet./s con 0 errores en 1/8/32/64 clientes simultáneos; p99 entre paréntesis): estado de la red **36 271 pet./s** (2,0 ms) en A / **12 092** (11,2 ms) en B; saldo de un token **46 493 pet./s** (1,6 ms) / **12 091** (10,5 ms); 100 transacciones del ledger **441 pet./s** (323 ms) / **96** (1 232 ms); primeras 50 transacciones de una cuenta **46 pet./s** (1 571 ms) / **676** (135 ms).
- **Sincronización de Stokenet desde génesis** (Equipo B, con índices): **39,8 millones de versiones en 13 h 36 min** (~813 versiones/s).

<a id="f0-4"></a>

## 4. F0.4 · R1 (ajuste de RocksDB) y R2 (perfil ligero) en Stokenet y mainnet

### R1 · Ajuste de RocksDB (código de [linuxx5046](https://github.com/linuxx5046))

R1 se implementó en `genkipool/babylon-node` usando el parche de ajuste de RocksDB de **[`linuxx5046/babylon-rocksdb-tuning`](https://github.com/linuxx5046/babylon-rocksdb-tuning)** (compresión zstd en todos los niveles, bloques de 64 KiB en las 22 *column families* de archivo, una sola caché LRU compartida, WAL acotado en directorio propio, rotación acotada de logs y recompresión completa opcional autoverificada).

Resultados de la recompresión completa verificada (**7 de diciembre de 2026**):

| Métrica | Mainnet antes | Mainnet tras R1 | Stokenet antes | Stokenet tras R1 |
|---|---:|---:|---:|---:|
| Tamaño de `state_manager` | 818,6 GB | **325,1 GB (−60 %)** | 34,91 GB | **20,44 GB (−41 %)** |
| Ficheros SST vivos | 62 104 | **1 340 (−98 %)** | 1 586 | **97 (−94 %)** |
| Descriptores abiertos | 42 058 | **1 786 (−96 %)** | — | — |
| Duración de la recompresión | — | **2 h 17 min** | — | **6 min 24 s** |

Desglose por *column family* en mainnet (Equipo A, 7 dic 2026, ~575 M de versiones):

| Column family | Antes de R1 | Tras R1 | Cambio |
|---|---:|---:|---:|
| `transaction_receipts` | 394,1 GB | **54,8 GB** | **−86 %** |
| `local_transaction_executions` | 132,6 GB | **27,9 GB** | **−79 %** |
| `raw_ledger_transactions` | 19,5 GB | **9,1 GB** | **−53 %** |
| `committed_transaction_identifiers` | 123,2 GB | **101,4 GB** | −18 % |
| `transaction_accu_tree_slices` | 52,6 GB | **49,1 GB** | −7 % |
| `receipt_accu_tree_slices` | 52,6 GB | **49,1 GB** | −7 % |
| `ledger_transaction_hashes` | 23,9 GB | **21,4 GB** | −10 % |

- **Por qué R1 real duplica las estimaciones sobre muestras:** recomprimir una muestra suelta de SST existentes había sugerido un techo del ~30 %; la compactación real CF a CF con bloques de 64 KiB y zstd logró **−60 %** en mainnet (en línea con la medición propia de `linuxx5046` de 759 → 301 GB y la del PR oficial `radixdlt/babylon-node#1077` de 781,4 → 322,9 GB).
- **Laboratorio de compresión (`radixd-lab/db-lab`, copia de Stokenet, 7 dic 2026):** se probaron diccionarios zstd de 64 KiB (−2,8 % adicional global, −15,9 % en muestra de recibos de mainnet, +4-5 µs de p50 en caliente), bloques de 256 KiB (×3-3,5 más lentos en caliente, descartados) y BlobDB (+6 % más grande, descartado). Se mantienen bloques de 64 KiB.
- **Más allá de R1 — poda a 30 días medida en `genkipool/babylon-node`:** podar el historial antiguo dejando 30 días reduce el ledger en disco a **16,4 GB en mainnet** y **8 GB en Stokenet** (diciembre de 2026).

### R2 · Perfil ligero de Java (ajustes por defecto de `radixd`)

`radix-cli init` configura un *heap* de Java de 2 GiB, 512 MiB de memoria directa, 512 MiB de caché compartida de RocksDB, AppCDS (`[java] class_data_archive`), caché validada de actualizaciones de protocolo y consulta de IP externa fuera de la ruta síncrona de arranque:

| Métrica | Antes (perfil oficial) | Tras R2 | Cambio |
|---|---:|---:|---:|
| Memoria nodo completo mainnet (RSS + swap, 24 h, 9-10 dic 2026, 1 440 muestras) | 9,19-9,27 GiB (tope heap 16 GB) | **2,91-2,96 GiB** (heap 2 GiB, tendencia −0,1 MiB/h) | **−68 %** |
| Memoria validador Stokenet (RSS, 7 días, 15-22 dic 2026, 2 016 muestras, `memory.max` 4,5 GiB) | no medido | **4,05 GiB** de media (días 2-7), pico **4,40 GiB**, 0 OOM | cabe en cgroup de 4,5 GiB |
| Tiempo de arranque mainnet (tras el primer arranque, Equipo A) | 25,6 s | **1,89 s** | **−93 %** |
| Tiempo de arranque Stokenet (tras el primer arranque, Equipo B, 1 CPU) | 4,8-11,4 s | **3,24 s** | **−33 % a −72 %** |

Nota: el objetivo de máquina completa de 4 GB **todavía no se cumple con Java** bajo carga intensa de lecturas (el nodo Java de mainnet alcanzó **4,25 GiB** (`4 354 MiB`) de pico mientras los clientes leían muchas transacciones, y el validador de Stokenet promedió 4,05 GiB). Con Java el mínimo práctico es un servidor de **8 GB**; el objetivo holgado de 4 GB sigue siendo la meta del Bloque B (nodo en Rust, R11).

<a id="f0-6"></a>

## 5. F0.6 · Gestor unificado del nodo (`radixd` / `radix-cli`)

En lugar de mantener un parche de perfil sobre `babylon-nodecli`, la instalación, configuración y supervisión del nodo se unificaron en un solo binario en Rust — **`radixd` / `radix-cli`** (fase F1 de `radix-babylon-node-rust`, cerrada):

- **Un binario, un fichero de configuración (`radixd.toml`):** `init`, `run`, `import` (toma el relevo de un nodo instalado con `babylon-nodecli` conservando claves y datos), `status`, `doctor`, `node`, `config`, `api`, `storage`, `update` (con vuelta atrás automática si la nueva versión no arranca sana), `ledger snapshot create|verify|fetch` (con manifiesto y verificación de hashes), `systemd` y servidor local `mcp` con 11 herramientas.
- **Unidad systemd endurecida:** puntuación de exposición de `systemd-analyze security --offline=yes` reducida de **7,5 (EXPOSED)** a **1,6 (OK)** (sin *capabilities*, sistema de ficheros de solo lectura salvo carpetas de datos, llamadas al sistema y familias de direcciones restringidas).
- **Pruebas de fallos:** tres cortes con `SIGKILL` durante escrituras (el nodo retomó siempre desde la última versión confirmada), recuperación automática tras llenar el disco al liberar espacio y salto de reloj de +10 minutos sin afectar al ritmo de sincronización.

<a id="f0-7"></a>

## 6. F0.7 · Experimento de exportación determinista del historial (N10a y Parquet)

Para demostrar que los nodos podados pueden borrar historial antiguo sin perder verificabilidad (secciones [6.5](06-solucion-recomendada.md#s6-5) y [10.8](10-guia-de-implementacion.md#s10-8)):

- **Verificación criptográfica de raíces (N10a, 7-8 dic 2026):** se recalcularon las raíces de acumuladores de transacciones y recibos a partir de los datos exportados en Stokenet y en la **época 364 877 de mainnet** (versiones 575 337 052 → 575 337 728, 676 versiones): **0 bytes de diferencia**, raíces idénticas a las pruebas de época firmadas por los validadores.
- **Prototipo Parquet en Stokenet (7 dic 2026):** 40 segmentos de 1 000 000 de versiones (versiones 1-40 000 000) exportados en **9,0 GB** (~15 s/segmento). `export verify` verificó los 40 SHA-256, versiones consecutivas y coincidencia byte a byte con N10a.
- **Exportación completa `export run` de mainnet (30 dic 2026):** exportadas las **580 771 405** transacciones en **11 h 09 min 37 s**, total **157,6 GB** en Parquet. Las tablas auxiliares de consulta (`export tables`, 8 índices) y de detalle (`export details`), junto con los espejos públicos en Hugging Face / archive.org y las consultas históricas desde nodo podado, están en curso en la fase F4 de `radixd` (tarea F1.8 de esta hoja de ruta).

<a id="limitaciones"></a>

## 7. Limitaciones

- `radixd` es experimental, aún no ha pasado una auditoría externa y todavía no tiene un binario oficial publicado en *releases* (hay que compilarlo desde el código fuente). **No usarlo todavía en un validador de mainnet.**
- La caché de actualizaciones de protocolo, la consulta no bloqueante de IP externa, el ajuste R1 de RocksDB y la poda de historial están en `genkipool/babylon-node`, todavía no en el repositorio oficial `radixdlt/babylon-node`.
- La prueba de 7 días en Stokenet tuvo un tope `memory.max` de 4,5 GiB y mostró una deriva de +0,24 MiB/h en los días 2-7; la prueba de resistencia de 7 días en mainnet forma parte de la fase F7 de `radixd`.

---

[← Índice](../../README.es.md) · [Siguiente informe de progreso: F0.5, F1.1, F1.3 y F1.4 (indexador y API de `radixd`)](progreso-f0-5-f1-1-f1-3-f1-4-indexador-y-api-radixd.md)
