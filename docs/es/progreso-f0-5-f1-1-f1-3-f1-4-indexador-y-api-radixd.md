[← Índice](../../README.es.md) · [Capítulo 6: solución recomendada](06-solucion-recomendada.md) · [Capítulo 8: hoja de ruta](08-hoja-de-ruta.md)

<a id="f0-5-f1"></a>

# Progreso · F0.5, F1.1, F1.3 y F1.4: indexador `radixd`, API completa del Gateway y pruebas de carga públicas

> [!IMPORTANT]
> - **Estado:** completadas en diciembre de 2026 (F0.5, F1.1, F1.3 y F1.4).
> - **Desarrollador:** GENKIPOOL.
> - **Repositorio:** [`genkipool/radix-babylon-node-rust`](https://github.com/genkipool/radix-babylon-node-rust) (fases F2 y F3 cerradas; F4 en curso).
> - **Dificultad:** Media, como estimaban los capítulos [6](06-solucion-recomendada.md) y [8](08-hoja-de-ruta.md).
> - **Coste:** 0 EUR de mantenimiento. Desarrollado de forma voluntaria sin financiación.

Este documento recoge los resultados medidos de cuatro tareas de sustitución del Gateway de la [hoja de ruta](08-hoja-de-ruta.md#s8-1): el indexador ligero y la API compatible con el Gateway (**F0.5**, superando el prototipo inicial hasta cubrir las 36 rutas), los índices de historial, NFT, reglas de rol, lockers, titulares y uptime (**F1.1**), el reenvío de transacciones y el modo público endurecido (**F1.3**), y las cachés compartidas junto con las pruebas de carga y abuso (**F1.4**).

## Índice

1. [Hardware de pruebas, fechas y tamaño del ledger](#entorno)
2. [F0.5 · Índice integrado en `radixd` y paridad en vivo con el Gateway](#f0-5)
3. [F1.1 · Las 36 rutas de la Gateway API y sus índices](#f1-1)
4. [F1.3 · Reenvío de transacciones y modo público endurecido](#f1-3)
5. [F1.4 · Cachés, benchmarks de carga y prueba de abuso de 9 horas en mainnet](#f1-4)
6. [Validación real con wallet y dApps](#e2e)
7. [Limitaciones](#limitaciones)

<a id="entorno"></a>

## 1. Hardware de pruebas, fechas y tamaño del ledger

| Equipo (anonimizado) | Papel | Hardware | Estado del ledger en la medición |
|---|---|---|---|
| **Equipo A** | Nodo completo de mainnet + `radixd` | 8 vCPUs, 31 GiB de RAM, SSD ext4 | **25-29 dic 2026**, ~580,3-580,4 millones de versiones de estado (sembrado medido en la versión **580 362 505**). Ledger recomprimido: **325,1 GB** (o **16,4 GB** podado a 30 días); índice de `radixd`: **2-3 GB** |
| **VM de pruebas** | Nodo completo de Stokenet + `radixd` | VM con 8 GB de RAM, SSD | **Dic 2026**, ~40 millones de versiones de estado. Ledger recomprimido: **20,4 GB** (o **8 GB** podado a 30 días); índice de `radixd`: **1 GB** |

<a id="f0-5"></a>

## 2. F0.5 · Índice integrado en `radixd` y paridad en vivo con el Gateway

En lugar de quedarse en un prototipo mínimo, `radixd` implementa un índice RocksDB verificado e integrado en el mismo binario que supervisa el nodo Java:

- **Tamaño frente a la estimación:** **2-3 GB en mainnet** (1 GB en Stokenet), muy por debajo de los 10-50 GB estimados originalmente en el capítulo [6](06-solucion-recomendada.md).
- **Sembrado desde el estado sin reproducir desde génesis:** `radixd index-seed` corre en un proceso hijo y rellena el índice directamente desde el árbol de estado actual del nodo en **75 minutos** en mainnet (en la versión 580 362 505, pico de **1 180 MiB**), devolviendo la memoria al sistema operativo al terminar.
- **Consumo estable y latencia:**

| Métrica | Antes de optimizar (F2 inicial) | Después (F2/F3 cerradas) | Cambio |
|---|---:|---:|---:|
| RSS estable de `radixd` tras sembrar mainnet | 1 240 MiB | **199 MiB** | **−84 %** |
| Retardo del nodo al índice (426 versiones, media / p99) | 0,50 / 1,0 s | **0,10 / 0,2 s** | **−80 %** |
| Falsos HTTP 500 «no sincronizado» en 4 983 sondas | 17 | **0** | **−100 %** |
| Totales de suministro (`total_supply`, `total_minted`, `total_burned`) iguales al Gateway | — | **48 882 / 48 882** recursos de mainnet | 100 % paridad |
| Tiempo de sembrado del índice de mainnet | 102 min | **75 min** (pico 1 180 MiB) | **−26 %** |

- **Paridad en vivo frente al Gateway oficial de mainnet:** se reenviaron **5 073** peticiones grabadas sobre 31 de las 36 rutas, en la misma versión de ledger, al Gateway público de mainnet y a `radixd`:
  - **5 050 respuestas idénticas**;
  - **23 diferencias**, todas explicadas: 13 `manifest_classes` heredadas en transacciones hasta la versión 344 465 (donde `radixd` aplica las reglas actuales), 7 simulaciones dependientes del instante (idénticas al repetirlas) y 3 repartos del límite de IDs de bóvedas en `state/entity/details` (ya igualados al Gateway).
  - **833 peticiones dañadas al azar:** **796** respuestas idénticas y **37** explicadas por las mismas causas o por historial anterior al índice.

<a id="f1-1"></a>

## 3. F1.1 · Las 36 rutas de la Gateway API y sus índices

`radixd` responde a **las 36 rutas** del esquema publicado del Babylon Gateway con el mismo JSON, paginación, lecturas en `at_ledger_state` y códigos de error:

- **Estado y construcción:** `status/gateway-status`, `status/network-configuration`, `transaction/construction`.
- **Estado de entidades y páginas:** `state/entity/details`, `state/entity/page/{fungibles,fungible-vaults,non-fungibles,non-fungible-vaults,non-fungible-vault/ids,metadata,schemas}`, `state/non-fungible/{ids,data,location}`, `state/key-value-store/{keys,data}`, `state/package/page/{blueprints,codes}`, `state/account/page/{resource-preferences,authorized-depositors}`, `state/account-locker/page/vaults`, `state/account-lockers/touched-at`, `state/validators/list`.
- **Extensiones y estadísticas:** `extensions/entities-by-role-requirement/{page,lookup}`, `extensions/resource-holders/page`, `extensions/implicit-requirements/lookup`, `statistics/validators/uptime`.
- **Transacciones y stream:** `transaction/{preview,preview-v2,submit,status,committed-details,subintent-status,account-deposit-pre-validation}`, `stream/transactions` (todos los filtros, cursores y *opt-ins*).
- **Ventana de historial actual:** el índice integrado conserva los últimos **8 000 000** de versiones de estado (~30 días); el historial antiguo desde ficheros Parquet se está conectando en la fase F4 de `radixd` para que los nodos podados respondan el historial completo sin ocupar 800 GB en disco.

<a id="f1-3"></a>

## 4. F1.3 · Reenvío de transacciones y modo público endurecido

- **Reenvío:** `transaction/submit` valida firmas, red y ventana de épocas, entrega la transacción al nodo y la reenvía hasta **5 veces durante 2,5 minutos** mientras siga siendo válida.
- **Modo público (`public_http = true`):** abre una segunda dirección pública con HTTPS (recarga automática de certificados), presupuestos de tiempo de CPU por cliente y por red (`429` con `Retry-After`), reparto equitativo de hilos entre clientes (`503` con `Retry-After` si la cola caduca) y `[index] api_read_threads` limitado por defecto a la mitad de los núcleos para que el tráfico público no ahogue al nodo.

<a id="f1-4"></a>

## 5. F1.4 · Cachés, benchmarks de carga y prueba de abuso de 9 horas en mainnet

### Cachés y rendimiento (Equipo A, nodo completo de mainnet, 8 vCPUs)

Las cachés compartidas calculan una sola vez por versión las respuestas muy consultadas (lista de validadores, transacciones recientes). Medido antes y después de las optimizaciones de F3:

| Prueba | Antes | Después |
|---|---:|---:|
| `state/entity/details` (20 direcciones, 16 conexiones, mediana de 3 pasadas) | 326 pet./s | **384 pet./s** |
| `state/key-value-store/keys` (100 claves, 16 conexiones, mediana de 3 pasadas) | 5 506 pet./s | **8 235 pet./s** |
| Lectura de 100 transacciones de génesis (`stream/transactions`) | sin memoria (6 GB) | **2,6 s** (pico 1,0 GB) |
| Latencia de listas de transacciones, p95 (505 peticiones grabadas) | 125 ms | **65 ms** |
| Rechazo de fecha/versión podada del índice | 95-423 ms | **0,3-0,6 ms** |

### Prueba de abuso de 9 horas en mainnet (27 de diciembre de 2026)

Doce clientes normales (1 petición cada 0,4 s; **952 801** peticiones totales) consultaron de forma continua `public_http` mientras se ejecutaban 11 clases de abuso durante 30 minutos cada una, seguidas de **2 horas con los 11 ataques a la vez** desde 256 redes:

| Escenario de abuso | Clientes normales mediana / p99 (ms) | Pico RAM `radixd` (MiB) |
|---|---:|---:|
| Línea base (sin abuso) | 1 / 45 | 864 |
| Una IP, 64 conexiones, páginas largas | 1 / 5 | 892 |
| 254 IPs de una /24, páginas largas | 7 / 43 | 890 |
| 256 redes, páginas largas | 11 / 153 | 1 010 |
| 256 redes, páginas de 100 transacciones | 3 / 110 | 1 047 |
| 256 redes, cursores inventados / historial antiguo | 2 / 57-65 | 949-1 026 |
| 256 redes, simulaciones grandes / envíos repetidos | 1-2 / 50-66 | 1 026 |
| 256 redes, lectores lentos / emisores lentos | 1 / 43-44 | 1 046-1 084 |
| **Todos los ataques a la vez (2 horas)** | **5 / 41** | **1 117** |
| Recuperación posterior | 1 / 41 | 1 117 |

- Respuesta más lenta a un cliente normal en las 9 horas: **2,6 s**.
- El nodo Java nunca quedó más de **6,8 s** detrás de la red por causa propia; los 1 751 HTTP 500 (0,18 %) se produjeron durante pausas breves de rondas de validadores de mainnet al no haberse configurado la dirección de la System API en el banco de pruebas (verificado corregido con System API configurada en una red privada de 4 validadores).

<a id="e2e"></a>

## 6. Validación real con wallet y dApps

- **Stokenet:** la Radix Wallet oficial de Android revisó, envió y siguió una transferencia a través de `radixd`; una web con Radix dApp Toolkit 2.3.0 conectó por HTTPS público y obtuvo `CommittedSuccess`.
- **Mainnet:** la Radix Wallet oficial de Android (de la tienda de aplicaciones) aceptó la URL HTTPS pública del `radixd` del Equipo A como su Gateway personalizado, mostró los saldos y envió una transferencia. Una copia de `radix-community` apuntando a la misma URL completó el inicio de sesión ROLA, simuló una segunda transferencia, la wallet la firmó y envió, y la web la siguió hasta su confirmación. En ambas transferencias, los saldos y `transaction/committed-details` fueron idénticos a los del Gateway oficial.

<a id="limitaciones"></a>

## 7. Limitaciones

- `radixd` es experimental y aún no ha sido auditado externamente; no usarlo todavía en un validador de mainnet.
- En un nodo podado, las consultas históricas de `stream/transactions` cubren hoy los últimos 8 000 000 de versiones (~30 días), y el uptime de validadores desde génesis o las búsquedas por reglas de rol previas a la poda responden `400` en lugar de dar datos parciales; el historial completo desde archivos Parquet está en curso en la fase F4 de `radixd`.
- Aunque el índice de `radixd` solo consume **0,1-0,2 GiB** en reposo (**1,1 GiB** de pico bajo abuso), el nodo Java subyacente alcanzó **4,25 GiB** (`4 354 MiB`) de pico RSS bajo carga intensa de lecturas; el conjunto cabe holgadamente en **8 GB**, todavía no en 4 GB.

---

[← Índice](../../README.es.md) · [Informe de progreso anterior: F0.2-F0.7 (mediciones, R1-R2 y `radixd`)](progreso-f0-2-a-f0-7-mediciones-r1-r2-y-radixd.md)
