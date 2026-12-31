[← Index](../../README.md) · [Chapter 6: recommended solution](06-recommended-solution.md) · [Chapter 8: roadmap](08-roadmap.md)

<a id="f0-5-f1"></a>

# Progress · F0.5, F1.1, F1.3 and F1.4: `radixd` indexer, full Gateway API and public load tests

> [!IMPORTANT]
> - **Status:** completed in December 2026 (F0.5, F1.1, F1.3 and F1.4).
> - **Developer:** GENKIPOOL.
> - **Repository:** [`genkipool/radix-babylon-node-rust`](https://github.com/genkipool/radix-babylon-node-rust) (phases F2 and F3 closed; F4 in progress).
> - **Difficulty:** Medium, as chapters [6](06-recommended-solution.md) and [8](08-roadmap.md) estimated.
> - **Cost:** 0 USD of maintenance. Developed voluntarily without funding.

This document records the measured results for four Gateway-replacement tasks of the [roadmap](08-roadmap.md#s8-1): the light indexer and Gateway-compatible API (**F0.5**, exceeding the initial prototype to cover all 36 routes), the history, NFT, role-rule, locker, holder and uptime indexes (**F1.1**), transaction resubmission and hardened public mode (**F1.3**), and shared caches plus load and abuse testing (**F1.4**).

## Contents

1. [Test hardware, dates and ledger sizes](#environment)
2. [F0.5 · `radixd` embedded index and live parity with the Gateway](#f0-5)
3. [F1.1 · All 36 Gateway API routes and indexes](#f1-1)
4. [F1.3 · Transaction resubmission and hardened public mode](#f1-3)
5. [F1.4 · Caches, load benchmarks and 9-hour mainnet abuse test](#f1-4)
6. [Real wallet and dApp validation](#e2e)
7. [Limitations](#limitations)

<a id="environment"></a>

## 1. Test hardware, dates and ledger sizes

| Machine (anonymised) | Role | Hardware | Ledger state at measurement |
|---|---|---|---|
| **Machine A** | Mainnet full node + `radixd` | 8 vCPUs, 31 GiB RAM, ext4 SSD | **25-29 Dec 2026**, ~580.3-580.4 million state versions (seeding measured at version **580,362,505**). Recompressed ledger: **325.1 GB** (or **16.4 GB** pruned to 30 days); `radixd` index: **2-3 GB** |
| **Test VM** | Stokenet full node + `radixd` | 8 GB RAM VM, SSD | **Dec 2026**, ~40 million state versions. Recompressed ledger: **20.4 GB** (or **8 GB** pruned to 30 days); `radixd` index: **1 GB** |

<a id="f0-5"></a>

## 2. F0.5 · `radixd` embedded index and live parity with the Gateway

Rather than stopping at a minimal prototype, `radixd` implements a verified embedded RocksDB index inside the same binary that supervises the Java node:

- **Size vs estimate:** **2-3 GB on mainnet** (1 GB on Stokenet), far below the 10-50 GB originally estimated in chapter [6](06-recommended-solution.md).
- **State-seeding without genesis replay:** `radixd index-seed` runs in a child process and populates the index directly from the node's current state tree in **75 minutes** on mainnet (at version 580,362,505, peak **1,180 MiB**), releasing seed memory to the OS upon completion.
- **Steady-state footprint and latency:**

| Metric | Before optimisation (F2 early) | After (F2/F3 closed) | Change |
|---|---:|---:|---:|
| Steady-state `radixd` RSS after mainnet seeding | 1,240 MiB | **199 MiB** | **−84 %** |
| Tip lag from node to index (426 versions, mean / p99) | 0.50 / 1.0 s | **0.10 / 0.2 s** | **−80 %** |
| False "not synced" HTTP 500s in 4,983 probes | 17 | **0** | **−100 %** |
| Supply totals (`total_supply`, `total_minted`, `total_burned`) matching Gateway | — | **48,882 / 48,882** mainnet resources | 100 % parity |
| Mainnet index seeding time | 102 min | **75 min** (peak 1,180 MiB) | **−26 %** |

- **Live parity against the official mainnet Gateway:** **5,073** recorded requests across 31 of the 36 routes were replayed at the same ledger version against both the public mainnet Gateway and `radixd`:
  - **5,050 identical answers**;
  - **23 differences**, all accounted for: 13 legacy `manifest_classes` on transactions up to version 344,465 (where `radixd` applies current rules), 7 time-dependent previews (identical on retry), and 3 `state/entity/details` vault-id cap distributions (since aligned to match the Gateway).
  - **833 randomly corrupted requests:** **796** identical answers, **37** explained by the same causes or pre-index history.

<a id="f1-1"></a>

## 3. F1.1 · All 36 Gateway API routes and indexes

`radixd` serves **all 36 routes** of the published Babylon Gateway schema with matching JSON, pagination, `at_ledger_state` reads and error codes:

- **Status & construction:** `status/gateway-status`, `status/network-configuration`, `transaction/construction`.
- **Entity state & pages:** `state/entity/details`, `state/entity/page/{fungibles,fungible-vaults,non-fungibles,non-fungible-vaults,non-fungible-vault/ids,metadata,schemas}`, `state/non-fungible/{ids,data,location}`, `state/key-value-store/{keys,data}`, `state/package/page/{blueprints,codes}`, `state/account/page/{resource-preferences,authorized-depositors}`, `state/account-locker/page/vaults`, `state/account-lockers/touched-at`, `state/validators/list`.
- **Extensions & statistics:** `extensions/entities-by-role-requirement/{page,lookup}`, `extensions/resource-holders/page`, `extensions/implicit-requirements/lookup`, `statistics/validators/uptime`.
- **Transactions & stream:** `transaction/{preview,preview-v2,submit,status,committed-details,subintent-status,account-deposit-pre-validation}`, `stream/transactions` (all filters, cursors and opt-ins).
- **Current history window:** the embedded index keeps the last **8,000,000** state versions (~30 days); older history from Parquet files is being wired in `radixd` F4 so pruned nodes can answer full history without keeping 800 GB on disk.

<a id="f1-3"></a>

## 4. F1.3 · Transaction resubmission and hardened public mode

- **Resubmission:** `transaction/submit` validates signatures, network and epoch window, submits to the node, and retries up to **5 times over 2.5 minutes** while the transaction remains valid.
- **Public mode (`public_http = true`):** opens a separate public listener with HTTPS (hot-reloaded certificates), per-client and per-network CPU-time work budgets (`429` with `Retry-After`), fair thread sharing across clients (`503` with `Retry-After` on queue timeout), and `[index] api_read_threads` capped at half the machine's cores by default so heavy API traffic cannot starve the node.

<a id="f1-4"></a>

## 5. F1.4 · Caches, load benchmarks and 9-hour mainnet abuse test

### Caches and throughput benchmarks (Machine A, mainnet full node, 8 vCPUs)

Shared caches compute hot responses once per ledger version (validator list, newest transactions). Measured before and after F3 optimisations:

| Benchmark | Before | After |
|---|---:|---:|
| `state/entity/details` (20 addresses, 16 connections, median of 3 runs) | 326 req/s | **384 req/s** |
| `state/key-value-store/keys` (100 keys, 16 connections, median of 3 runs) | 5,506 req/s | **8,235 req/s** |
| Reading 100 genesis transactions (`stream/transactions`) | OOM at 6 GB | **2.6 s** (1.0 GB peak) |
| Transaction list latency, p95 (505 recorded requests) | 125 ms | **65 ms** |
| Refusal of pruned time/version | 95-423 ms | **0.3-0.6 ms** |

### 9-hour mainnet abuse test (27 December 2026)

Twelve normal clients (1 request every 0.4 s; **952,801** total requests) ran continuously against `public_http` while 11 abuse classes ran for 30 minutes each, followed by **2 hours of all 11 attacks combined** from 256 networks:

| Abuse scenario | Normal clients median / p99 (ms) | Peak `radixd` RAM (MiB) |
|---|---:|---:|
| Baseline (no abuse) | 1 / 45 | 864 |
| Single IP, 64 connections, long pages | 1 / 5 | 892 |
| 254 IPs in one /24, long pages | 7 / 43 | 890 |
| 256 networks, long pages | 11 / 153 | 1,010 |
| 256 networks, 100-tx pages | 3 / 110 | 1,047 |
| 256 networks, made-up / old-history cursors | 2 / 57-65 | 949-1,026 |
| 256 networks, large previews / repeated submits | 1-2 / 50-66 | 1,026 |
| 256 networks, slow readers / slow senders | 1 / 43-44 | 1,046-1,084 |
| **All attacks at once (2 hours)** | **5 / 41** | **1,117** |
| Post-abuse recovery | 1 / 41 | 1,117 |

- Slowest single normal-client response across the 9 hours: **2.6 s**.
- The Java node stayed within **6.8 s** of the network tip throughout; the 1,751 HTTP 500s (0.18 %) all occurred during brief mainnet validator round stalls when the test harness had not passed the System API address (verified fixed with System API configured on a 4-validator private network).

<a id="e2e"></a>

## 6. Real wallet and dApp validation

- **Stokenet:** official Android Radix Wallet reviewed, submitted and tracked a transfer via `radixd`; a web page using Radix dApp Toolkit 2.3.0 connected through the public HTTPS endpoint and received `CommittedSuccess`.
- **Mainnet:** the official Android Radix Wallet from the app store accepted the public HTTPS URL of Machine A's `radixd` as its custom Gateway, displayed balances, and sent a transfer. A copy of `radix-community` pointed at the same URL completed ROLA login, previewed a second transfer, had the wallet sign and submit it, and tracked it to commit. For both transfers, balances and `transaction/committed-details` matched the official Gateway identically.

<a id="limitations"></a>

## 7. Limitations

- `radixd` is experimental and has not been externally audited yet; do not run it on a mainnet validator.
- On a pruned node, historical `stream/transactions` queries currently cover the last 8,000,000 versions (~30 days), and validator uptime since genesis / pre-pruning role-requirement lookups return `400` rather than partial data; full history from Parquet archives is in progress in `radixd` F4.
- While the `radixd` index itself uses only **0.1-0.2 GiB** steady-state (**1.1 GiB** peak under abuse), the underlying Java node reached **4.25 GiB** (`4,354 MiB`) peak RSS under heavy read load; total memory fits comfortably in **8 GB**, not yet in 4 GB.

---

[← Index](../../README.md) · [Previous progress report: F0.2-F0.7 (measurements, R1-R2 and `radixd`)](progress-f0-2-to-f0-7-measurements-r1-r2-and-radixd.md)
