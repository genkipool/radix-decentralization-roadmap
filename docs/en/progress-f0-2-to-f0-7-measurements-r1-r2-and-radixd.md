[← Index](../../README.md) · [Chapter 8: what comes first, phases F0-F5 and the three final stages](08-roadmap.md) · [Chapter 9: lighter nodes](09-lighter-nodes.md)

<a id="f0-2-f0-7"></a>

# Progress · F0.2, F0.3, F0.4, F0.6 and F0.7: measurements, R1-R2, `radixd` and history export

> [!IMPORTANT]
> - **Status:** completed in December 2026 (F0.2, F0.3, F0.4, F0.6 and F0.7).
> - **Developers:** GENKIPOOL; **[linuxx5046](https://github.com/linuxx5046)** for the R1 RocksDB tuning code ([`linuxx5046/babylon-rocksdb-tuning`](https://github.com/linuxx5046/babylon-rocksdb-tuning)).
> - **Repositories:** [`genkipool/radix-babylon-node-rust`](https://github.com/genkipool/radix-babylon-node-rust) (`radixd` / `radix-cli`, phases F0 and F1 closed, F4 in progress) and [`genkipool/babylon-node`](https://github.com/genkipool/babylon-node) (small fork of `babylon-node v1.4.0.0`).
> - **Difficulty:** Low-medium, in line with chapter [9](09-lighter-nodes.md) and section [10.8](10-implementation-guide.md#s10-8).
> - **Cost:** 0 USD of maintenance. Developed voluntarily without funding.

This document records the measured results and deliverables for five tasks of phase F0 of the [roadmap](08-roadmap.md#s8-1): recording the public Gateway (**F0.2**), measuring real disk and RAM of mainnet and Stokenet nodes (**F0.3**), applying and measuring RocksDB tuning R1 and the lighter profile R2 (**F0.4**), unifying node installation and supervision in `radixd` / `radix-cli` instead of `babylon-nodecli` (**F0.6**), and validating deterministic history export with cryptographic proofs (**F0.7**). Task **F0.5** (indexer and Gateway-compatible API) is detailed together with F1.1, F1.3 and F1.4 in its own [progress report](progress-f0-5-f1-1-f1-3-f1-4-radixd-indexer-and-api.md).

## Contents

1. [Test hardware, dates and ledger sizes](#environment)
2. [F0.2 · Recording the public Gateway](#f0-2)
3. [F0.3 · Baseline disk, RAM and speed of the official node](#f0-3)
4. [F0.4 · R1 (RocksDB tuning) and R2 (lighter profile) on Stokenet and mainnet](#f0-4)
5. [F0.6 · Unified node manager (`radixd` / `radix-cli`)](#f0-6)
6. [F0.7 · Deterministic history export experiment (N10a and Parquet)](#f0-7)
7. [Limitations](#limitations)

<a id="environment"></a>

## 1. Test hardware, dates and ledger sizes

Every measurement below was taken on real nodes running `babylon-node v1.4.0.0` (official or the `genkipool/babylon-node` fork). Because ledger size grows continuously (~85 million state versions per year on mainnet), every table gives the measurement date and the ledger size on that date.

| Machine (anonymised) | Role | Hardware | Ledger state at baseline measurement |
|---|---|---|---|
| **Machine A** | Mainnet full node | 8 vCPUs, 31 GiB RAM, ext4 SSD | **5-7 Dec 2026**, ~575 million state versions (epoch ~364,877). Official DB: **817.8-818.6 GB** with node indexes / **659.2 GB** without indexes. At late-Dec export (**30 Dec 2026**): **580,771,405** versions |
| **Machine B** | Stokenet validator | 1 CPU, 7.7 GiB RAM, SSD | **5-7 Dec 2026**, ~39.8-40.0 million state versions. Official DB: **34.1-34.91 GB** freshly synced with indexes / **49.2 GB** uncompacted without indexes |

<a id="f0-2"></a>

## 2. F0.2 · Recording the public Gateway

Before modifying anything, real requests and complete responses (including error responses) were captured from the official public Gateways on **5 and 7 December 2026**, covering **32 of the 36** published Gateway API routes:

| Network | Recorded requests | Error responses kept |
|---|---:|---:|
| **Mainnet** | 4,874 | 157 |
| **Stokenet** | 4,982 | 755 |

- Error responses were kept intentionally so conformance tests verify that `radixd` produces the same rejections as the Gateway.
- Transaction previews were recorded using never-submitted test transactions (one valid, one overspending, and one rejected by account deposit rules).
- The 4 routes not recorded in this batch (`/transaction/submit`, `/state/entity/page/schemas`, `/extensions/entities-by-role-requirement/page`, and `/extensions/implicit-requirements/lookup`) were later tested directly in `radixd` F3.
- In F3, **5,073** recorded requests across 31 routes were replayed live at the same ledger version against both the public mainnet Gateway and `radixd` ([details](progress-f0-5-f1-1-f1-3-f1-4-radixd-indexer-and-api.md#f0-5)).
- Reusable measurement and test scripts live in `genkipool/radix-babylon-node-rust`: `bench/collect.py`, `bench/summarize.py`, `bench/load.sh`, and `testdata/gateway-mainnet`.

<a id="f0-3"></a>

## 3. F0.3 · Baseline disk, RAM and speed of the official node

Measured on the unmodified official Java node `v1.4.0.0` (5-7 December 2026) before applying any change of this project:

### Memory, CPU, disk and open files

| Metric | Machine A (mainnet) | Machine B (Stokenet) |
|---|---:|---:|
| Memory (RSS), with node indexes | **22.1-22.4 GiB** | **4.5-5.2 GiB** |
| Memory (RSS), without node indexes | **17.8 GiB** | **3.5 GiB** |
| CPU, idle (no API requests), with indexes | 0.03 cores | 0.02 cores |
| CPU, busiest 5-min average during Core API load test | 3.9 cores | 0.37 cores |
| Mean commit latency, idle, with indexes | 38 ms | 3.3 ms |
| Database size on disk, with node indexes | **817.8 GB** (5 Dec) / **818.6 GB** (7 Dec) | **34.1 GB** (6 Dec) / **34.91 GB** (7 Dec) |
| Database size on disk, without node indexes | **659.2 GB** (5 Dec) | **49.2 GB** (5 Dec, after 83 days uptime) |
| Open file descriptors, with node indexes | **62,526-62,563** | **1,805-1,872** |

- **Where the disk goes on mainnet:** in Machine A's 659.2 GB without indexes, the live state of the ledger (from which current balances come) takes **6.7 GB (1 %)**; `transaction_receipts` alone takes **393.7 GB**. With node indexes enabled (818.6 GB), `local_transaction_executions` adds **132.6 GB** and `committed_transaction_identifiers` takes **123.2 GB**.
- **Corroboration with independent community measurements:** these figures align with earlier community readings — Daffy (~493 GB without / ~600 GB with account change index, Nov 2026), StakeSafe (~455 GB without the two API indexes, 25 Oct 2026), and [`dazligth`](https://github.com/genkipool/radix-decentralization-roadmap/pull/1) (730.4 GiB ≈ 784 GB across 53,139 SST files on 10 Oct 2026 at ~562.3M versions, with 16.25 GiB state-only core = 2.2 %). The growth from ~784 GB (Oct) to 818.6 GB (Dec) is consistent with two months of mainnet rounds.
- **Core API baseline throughput** (max req/s with 0 errors across 1/8/32/64 concurrent clients, p99 in brackets): network state **36,271 req/s** (2.0 ms) on Machine A / **12,092** (11.2 ms) on Machine B; single-token balance **46,493 req/s** (1.6 ms) / **12,091** (10.5 ms); 100 ledger transactions **441 req/s** (323 ms) / **96** (1,232 ms); first 50 account transactions **46 req/s** (1,571 ms) / **676** (135 ms).
- **Stokenet sync from genesis** (Machine B, with indexes): **39.8 million versions in 13 h 36 min** (~813 versions/s).

<a id="f0-4"></a>

## 4. F0.4 · R1 (RocksDB tuning) and R2 (lighter profile) on Stokenet and mainnet

### R1 · RocksDB tuning (code by [linuxx5046](https://github.com/linuxx5046))

R1 was implemented in `genkipool/babylon-node` using the RocksDB tuning patch from **[`linuxx5046/babylon-rocksdb-tuning`](https://github.com/linuxx5046/babylon-rocksdb-tuning)** (zstd compression on all levels, 64 KiB blocks on the 22 archival column families, a single shared LRU block cache, a bounded WAL in its own directory, bounded info-log rotation, and optional verified one-shot full recompression).

Verified full recompression results (**7 December 2026**):

| Metric | Mainnet before | Mainnet after R1 | Stokenet before | Stokenet after R1 |
|---|---:|---:|---:|---:|
| `state_manager` DB size | 818.6 GB | **325.1 GB (−60 %)** | 34.91 GB | **20.44 GB (−41 %)** |
| Live SST files | 62,104 | **1,340 (−98 %)** | 1,586 | **97 (−94 %)** |
| Open file descriptors | 42,058 | **1,786 (−96 %)** | — | — |
| Recompression duration | — | **2 h 17 min** | — | **6 min 24 s** |

Per-column-family breakdown on mainnet (Machine A, 7 Dec 2026, ~575M versions):

| Column family | Before R1 | After R1 | Change |
|---|---:|---:|---:|
| `transaction_receipts` | 394.1 GB | **54.8 GB** | **−86 %** |
| `local_transaction_executions` | 132.6 GB | **27.9 GB** | **−79 %** |
| `raw_ledger_transactions` | 19.5 GB | **9.1 GB** | **−53 %** |
| `committed_transaction_identifiers` | 123.2 GB | **101.4 GB** | −18 % |
| `transaction_accu_tree_slices` | 52.6 GB | **49.1 GB** | −7 % |
| `receipt_accu_tree_slices` | 52.6 GB | **49.1 GB** | −7 % |
| `ledger_transaction_hashes` | 23.9 GB | **21.4 GB** | −10 % |

- **Why real R1 beats earlier sample estimates:** recompressing an isolated sample of existing SST files had suggested a ~30 % ceiling; full CF-by-CF compaction with 64 KiB blocks and zstd actually achieved **−60 %** on mainnet (consistent with `linuxx5046`'s own 759 → 301 GB measurement and upstream PR `radixdlt/babylon-node#1077`'s 781.4 → 322.9 GB).
- **Compression lab (`radixd-lab/db-lab`, Stokenet copy, 7 Dec 2026):** tested 64 KiB zstd dictionaries (extra −2.8 % overall, −15.9 % on mainnet receipts sample, +4-5 µs warm p50), 256 KiB blocks (×3-3.5 slower warm p50, rejected), and BlobDB (+6 % larger, discarded). Blocks remain at 64 KiB.
- **Beyond R1 — 30-day pruning measured in `genkipool/babylon-node`:** pruning old history down to 30 days reduces the ledger on disk to **16.4 GB on mainnet** and **8 GB on Stokenet** (December 2026).

### R2 · Lighter Java profile (`radixd` default settings)

`radix-cli init` configures a 2 GiB Java heap, 512 MiB direct memory, 512 MiB shared RocksDB block cache, AppCDS (`[java] class_data_archive`), a validated cache of protocol updates, and external IP detection moved off the synchronous start path:

| Metric | Before (stock profile) | After R2 | Change |
|---|---:|---:|---:|
| Mainnet full node memory (RSS + swap, 24 h, 9-10 Dec 2026, 1,440 samples) | 9.19-9.27 GiB (16 GB heap limit) | **2.91-2.96 GiB** (2 GiB heap, −0.1 MiB/h trend) | **−68 %** |
| Stokenet validator memory (RSS, 7 days, 15-22 Dec 2026, 2,016 samples, 4.5 GiB `memory.max`) | not measured | **4.05 GiB** avg (days 2-7), **4.40 GiB** peak, 0 OOM kills | fits in 4.5 GiB cgroup |
| Mainnet start-up time (after first start, Machine A) | 25.6 s | **1.89 s** | **−93 %** |
| Stokenet start-up time (after first start, Machine B, 1 CPU) | 4.8-11.4 s | **3.24 s** | **−33 % to −72 %** |

Note: the 4 GB total-machine goal is **not yet met with Java** under heavy concurrent read load (the mainnet Java node peaked at **4.25 GiB** (`4,354 MiB`) while clients read many transactions, and the Stokenet validator averaged 4.05 GiB). With Java, the practical minimum is an **8 GB** machine; the 4 GB target with headroom remains the goal of Block B (Rust node, R11).

<a id="f0-6"></a>

## 5. F0.6 · Unified node manager (`radixd` / `radix-cli`)

Instead of maintaining a separate profile patch on top of `babylon-nodecli`, node installation, configuration and supervision were unified into a single Rust binary — **`radixd` / `radix-cli`** (phase F1 of `radix-babylon-node-rust`, closed):

- **Single binary, single config (`radixd.toml`):** `init`, `run`, `import` (migrates an existing `babylon-nodecli` node preserving keys and data), `status`, `doctor`, `node`, `config`, `api`, `storage`, `update` (with automatic rollback if the node does not return healthy), `ledger snapshot create|verify|fetch` (with manifest and hash verification), `systemd`, and a local 11-tool `mcp` server.
- **Hardened systemd unit:** `systemd-analyze security --offline=yes` exposure score dropped from **7.5 (EXPOSED)** to **1.6 (OK)** (no capabilities, read-only filesystem except data folders, restricted syscalls and address families).
- **Fault-injection tests:** three `SIGKILL` crashes during writes (node resumed from last committed version every time), disk-full recovery once space was freed, and a +10-minute clock jump (sync rate unaffected).

<a id="f0-7"></a>

## 6. F0.7 · Deterministic history export experiment (N10a and Parquet)

To verify that pruned nodes can delete old history without losing verifiability (section [6.5](06-recommended-solution.md#s6-5) and [10.8](10-implementation-guide.md#s10-8)):

- **Cryptographic root verification (N10a, 7-8 Dec 2026):** recalculated transaction and receipt accumulator roots from exported data on Stokenet and on **mainnet epoch 364,877** (versions 575,337,052 → 575,337,728, 676 versions): **0 byte differences**, roots match the validators' signed epoch proofs identically.
- **Stokenet Parquet prototype (7 Dec 2026):** 40 segments of 1,000,000 versions (versions 1-40,000,000) exported in **9.0 GB** (~15 s/segment). `export verify` confirmed all 40 SHA-256 hashes, consecutive versions, and byte-for-byte match against N10a.
- **Mainnet full `export run` (30 Dec 2026):** exported all **580,771,405** transactions in **11 h 09 min 37 s**, total **157.6 GB** in Parquet. Auxiliary query tables (`export tables`, 8 indexes) and detail tables (`export details`), plus public Hugging Face / archive.org mirrors and pruned-node historical queries, are in progress in `radixd` F4 (corresponding to roadmap task F1.8).

<a id="limitations"></a>

## 7. Limitations

- `radixd` is experimental, has not been externally audited yet, and has no official published release binary yet (it must be built from source). **Do not run it on a mainnet validator yet.**
- The protocol-update cache, non-blocking external IP lookup, R1 RocksDB tuning and history pruning live in `genkipool/babylon-node`, not yet in upstream `radixdlt/babylon-node`.
- The 7-day Stokenet run had a 4.5 GiB `memory.max` cgroup limit and showed +0.24 MiB/h drift on days 2-7; a 7-day mainnet endurance test is part of `radixd` F7.

---

[← Index](../../README.md) · [Next progress report: F0.5, F1.1, F1.3 and F1.4 (`radixd` indexer and API)](progress-f0-5-f1-1-f1-3-f1-4-radixd-indexer-and-api.md)
