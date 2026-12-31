[← Index](../../README.md) · [Previous: Chapter 7: what must change in each repository to eliminate the Gateway](07-per-repository-changes.md) · [Next: Chapter 9: lighter nodes (RAM and disk) and the Java to Rust migration](09-lighter-nodes.md)

<a id="s8"></a>

# 8. What comes first: phases F0-F5, the 2027 decision and the three final stages

> [!IMPORTANT]
> - **Is it possible?** Only partly before 31 Dec 2026: the critical subset of the light indexer can have a prototype if work starts now; the rest of the plan arrives in 2027 and later years.
> - **Difficulty:** Medium for the short-term schedule; very high for verifiable reads (F4) and for the final stage that is chosen (F5).
> - **Effort and timeline:** dates assume a dedicated team of about 4-5 full-time people (an assumption of this report); with fewer people, timelines lengthen.
> - **What this chapter settles:** the order of the common work (F0-F4) and the moment, in Sep 2027, when governance chooses **one** of the three final stages: A, B or C (section [8.2](#s8-2)).

```mermaid
gantt
    title Indicative order of work (assumes a dedicated team of 4-5 people)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Urgent
    Olympia archive                          :done, 2026-11-05, 4d
    Light indexer prototype                  :done, 2026-11-05, 55d
    Measure disk and RAM; R1-R2 RocksDB and 4 GB profile :done, 2026-11-10, 50d
    History export experiment                :done, 2026-11-15, 45d
    End of Gateway funding                   :milestone, 2026-12-31, 0d
    section Parity
    Full indexes and explorers               :2027-01-01, 60d
    Clients with failover and discovery      :2027-02-01, 90d
    History segments v1 and public mirrors   :2027-01-15, 75d
    section Node
    Indexes inside babylon-node              :2027-03-01, 270d
    R3-R4 validators without API indexes     :2027-01-15, 45d
    R5-R8 pruning with export-then-prune (N10) :2027-03-01, 150d
    R9 verified snapshot bootstrap           :2027-04-01, 180d
    R10 protocol update                      :2027-07-01, 120d
    section Common
    Verifiable reads and light client        :2027-09-01, 540d
    section Decision and chosen stage
    C0 measurement with mainnet history      :2027-01-01, 240d
    Decision between FINAL A, B and C        :milestone, 2027-09-30, 0d
    FINAL A · R11 and node tuning            :2027-10-01, 600d
    FINAL B · migration to Hyperscale        :2027-10-01, 1095d
    FINAL C · Xi'an with Scrypto (C1-C6)     :2027-10-01, 1460d
```

| Phase | Indicative dates | Content | Result |
|---|---|---|---|
| **F0** | Nov-Dec 2026 | **Verifiable archive of the Olympia ledger** ([2.2](01-02-current-situation.md#s2-2)), before it is switched off. **Confirm and publish the per-column-family size of a mainnet node** (there is already a first measurement contributed by Daffy, a community member: ~493 GB). R1-R2 (RocksDB and 4 GB profile). `radix-lite-indexer` prototype with the critical subset: status, submit, preview, balances, NFTs, metadata, subintents, validators. `babylon-nodecli` profile. Conformance tests against the public Gateway. History export experiment ([10.8](10-implementation-guide.md#s10-8)). | Today's wallets, RDT and ROLA work by changing only the URL |
| **F1** | Jan-Feb 2027 | History, NFT-location and role-rule indexes. Explorer indexes (holders, statistics, search). Resubmission. Public mode. Snapshots. R3-R4 (validators without API indexes; receipts without previous values). Indexer cache and load test of a public read node ([6.4](06-recommended-solution.md#s6-4)). Validator `api_endpoints` convention. First release of `radix-explorer`. History segment format v1 and first public mirrors ([6.5](06-recommended-solution.md#s6-5)). | Parity with what clients use. Explorers without the Gateway. Several node operators serving data with the indexer. |
| **F2** | Feb-Apr 2027 | Clients: lists with failover and discovery (Sargon, wallets, RDT, ROLA, extension, SDK). Resubmission in Sargon. Fixes (`BaseUrlInterceptor`, hard-coded mainnet, hard-coded services). | No central default provider |
| **F3** | 2027 | Stage C0 of chapter [13](13-xian-with-scrypto.md#s13) (measurement with mainnet history), before the decision on the final evolution. `babylon-node`: N1, N6, N7, N5b, then N2-N4. R5-R8 (disk reduction and pruned node, with the export-then-prune rule and N10) and R9 (verified snapshot bootstrap). Snapshot capture in consultation. | Every node is an access point; the indexer becomes optional |
| **F4** | 2027-2029 | **Common work that does not depend on the decision:** R10 (per-validator proposal statistics), Merkle-proof endpoint and light client ([6.2](06-recommended-solution.md#s6-2), [10.6](10-implementation-guide.md#s10-6)) and design of the verifiable indexes. **R11 is not here:** it is stage A and only runs if A is chosen (section [8.2](#s8-2)). | Access without trusting the node; the base is ready for A, B or C |
| **F5** | From Oct 2027 | **The chosen final stage, one only:** **A** keep improving Babylon (R11 and R1-R10 tuning, chapter [9](09-lighter-nodes.md#s9)); **B** migrate to Hyperscale (chapter [11](11-hyperscale-evolution.md#s11)); **C** shard Babylon with Scrypto (chapter [13](13-xian-with-scrypto.md#s13), stages C1-C6). They are compared in section [8.2](#s8-2). | One final evolution, decided with the C0 report |

<a id="s8-1"></a>

## 8.1 The phases step by step

Each phase gives its goal, the steps in order, what is delivered and how to know it is finished. **F0-F4 are common work: they do not depend on which final stage is chosen. Only F5 changes with the decision.**

The usual confusion is to treat A as a phase before the decision. It is not: **A, B and C are the three options of F5** and are compared in section [8.2](#s8-2).

**How each goal advances across the phases:**

| Goal | F0 | F1 | F2 | F3 | F4 (common) | F5 (chosen stage) |
|---|---|---|---|---|---|---|
| 1. Remove the Gateway | Prototype of the critical subset | Parity with what clients use | Clients with no central URL | Reads inside the node (E2) | — | A: Babylon's current API; B: Hyperscale's new API; C: per-shard API |
| 2. Network access that depends on no one | History experiment | Several operators; replicated segments | On-ledger discovery and failover | Every node is an access point; export, then prune | Verifiable reads | A: kept; B: must be built; C: per-shard reads |
| 3. Lighter nodes | Measure; R1-R2 | R3-R4 | — | R5-R9 | R10 and verifiable reads | A: R11; B: Hyperscale node; C: stage C4 |
| 4. Everything on Layer 1 | — | `api_endpoints` on ledger | — | — | R10; verifiable indexes | A: same Layer 1; B: new Layer 1; C: same Layer 1, sharded |
| 5. Preserve history | Olympia archive; history experiment | Segments v1 and public mirrors | — | N10 and export, then prune | — | A: unchanged; B: separate archive; C: per-shard export |
| 6. Final evolution | — | Stage C0 starts (Jan 2027) | — | C0 report (Aug 2027) | — | Decision (Sep 2027) and one of A, B or C |

### F0 · Nov-Dec 2026: save what is urgent and prove the replacement

**Goal:** that nothing is lost if the Gateway is switched off on 31 Dec 2026, and that a tested replacement exists for the essentials.

1. **Olympia archive** ([10.5](10-implementation-guide.md#s10-5)): obtain a copy, export, seal with several signatures and publish on IPFS, BitTorrent and Arweave.
   - **Status: completed on 8 Nov 2026** (copy, export, publication on Hugging Face and archive.org, explorer and verification against the Babylon genesis). Sealing with several signatures and the IPFS, BitTorrent and Arweave replicas are left out, by the maintainer's decision. Details in the [progress report](progress-f0-1-olympia-archive-and-explorer.md).
2. **Record the public Gateway:** real requests and responses for the chapter [2](01-02-current-situation.md#s2) routes, with varied addresses, for the conformance tests ([10.1](10-implementation-guide.md#s10-1)). This is only possible while it is still running.
   - **Status: completed on 7 Dec 2026** (4,874 mainnet and 4,982 Stokenet requests recorded across 32/36 routes; 5,073 replayed live in F3). Details in the [progress report](progress-f0-2-to-f0-7-measurements-r1-r2-and-radixd.md#f0-2).
3. **Measure:** per-column-family size (`raw_db_size`) and real RAM of a mainnet node, confirming the contributed measurement (~493 GB).
   - **Status: completed on 7 Dec 2026** (official `v1.4.0.0` mainnet ~575M versions: 817.8-818.6 GB with indexes / 659.2 GB without, 22.1-22.4 GiB RSS with indexes / 17.8 GiB without, per-CF split and Core API throughput). Details in the [progress report](progress-f0-2-to-f0-7-measurements-r1-r2-and-radixd.md#f0-3).
4. **RocksDB tuning (R1) and reduced-memory profile (R2) on Stokenet and mainnet:** RocksDB memory/compression limits and the lighter profile, with a long-running test.
   - **Status: completed on 22 Dec 2026** on both Stokenet and mainnet (R1 using [`linuxx5046/babylon-rocksdb-tuning`](https://github.com/linuxx5046/babylon-rocksdb-tuning): mainnet 818.6 → 325.1 GB, −60 %; Stokenet 34.91 → 20.44 GB, −41 %; R2: mainnet 2.91-2.96 GiB over 24 h, Stokenet 4.05 GiB avg over 7 days under 4.5 GiB `memory.max`). Details in the [progress report](progress-f0-2-to-f0-7-measurements-r1-r2-and-radixd.md#f0-4).
5. **`radix-lite-indexer` prototype** with the critical subset: state, submission with resubmission, preview, balances, NFTs, metadata, subintents and validators ([10.1](10-implementation-guide.md#s10-1)).
   - **Status: completed on 28 Dec 2026** (exceeded: full `radixd` embedded index of 2-3 GB on mainnet, all 36 Gateway API routes, 5,050/5,073 identical answers vs live mainnet Gateway, validated with Android Radix Wallet and `radix-community`). Details in the [progress report](progress-f0-5-f1-1-f1-3-f1-4-radixd-indexer-and-api.md#f0-5).
6. **`babylon-nodecli` profile** to deploy node and indexer together.
   - **Status: completed on 22 Dec 2026** (unified into `radixd` / `radix-cli` with `radixd.toml`, `import`, verified snapshots, rollback on failed update and hardened systemd unit). Details in the [progress report](progress-f0-2-to-f0-7-measurements-r1-r2-and-radixd.md#f0-6).
7. **History experiment** ([10.8](10-implementation-guide.md#s10-8)): two exporters next to two nodes, checking that their segments are identical.
   - **Status: completed on 30 Dec 2026** (determinism verified cryptographically against signed epoch proofs and byte-for-byte via N10a on Stokenet and mainnet epoch 364,877 with 0 byte diffs; Stokenet 40M-version Parquet prototype 9.0 GB; full mainnet `export run` 580,771,405 tx = 157.6 GB; two-node cross-operator replica comparison moves to F1.8). Details in the [progress report](progress-f0-2-to-f0-7-measurements-r1-r2-and-radixd.md#f0-7).

**Deliverables:** Olympia archive sealed and replicated; prototype published; measurements published; history experiment report.
**Success criterion:** the Android and iOS wallets, the RDT and ROLA work on Stokenet and mainnet pointed at the prototype, and the conformance tests for the critical subset pass.

### F1 · Jan-Feb 2027: parity and several operators

**Goal:** cover everything clients and explorers use, with several independent operators.

1. History, NFT-location, role-rule, locker and emission indexes (indexes a-g, section [7.1](07-per-repository-changes.md#s7-1)).
   - **Status: completed on 28 Dec 2026** in `radixd` (all 36 Gateway API routes; recent 8M-version window in index while F4 wires older Parquet history). Details in the [progress report](progress-f0-5-f1-1-f1-3-f1-4-radixd-indexer-and-api.md#f1-1).
2. Explorer indexes: holders, statistics and search (h-j) and the first release of `radix-explorer`.
3. Transaction resubmission and public mode with limits ([10.1](10-implementation-guide.md#s10-1)).
   - **Status: completed on 28 Dec 2026** in `radixd` (5 retries over 2.5 min; `public_http` with per-client/per-network work budgets, `429`/`503` + `Retry-After` and TLS hot-reload). Details in the [progress report](progress-f0-5-f1-1-f1-3-f1-4-radixd-indexer-and-api.md#f1-3).
4. Indexer cache and a **load test** of a public read node ([6.4](06-recommended-solution.md#s6-4)).
   - **Status: completed on 28 Dec 2026** in `radixd` (shared caches, 384 req/s on 20-entity details, 8,235 req/s on KVS keys, 9-hour mainnet abuse test from 256 networks with 1-11 ms median for normal clients). Details in the [progress report](progress-f0-5-f1-1-f1-3-f1-4-radixd-indexer-and-api.md#f1-4).
5. Index snapshots, so that a new operator does not have to index from genesis.
6. R3-R4 in `babylon-node`: validators without API indexes and receipts without previous values ([9.4](09-lighter-nodes.md#s9-4)).
7. The `api_endpoints` convention in validator metadata ([10.2](10-implementation-guide.md#s10-2)).
8. **Segment format v1** and the first public mirrors on at least two stores run by different operators ([6.5](06-recommended-solution.md#s6-5)).

**Deliverables:** complete indexer; reference explorer; load-test results; first public segments.
**Success criterion:** at least three independent operators serve the API format reliably, and no client needs the public Gateway any more.

### F2 · Feb-Apr 2027: clients with no default provider

**Goal:** wallets, dApps and tools find nodes by themselves and switch between them without intervention.

1. `LedgerBackend` interface in Sargon, with a bootstrap list, on-ledger discovery and failover ([10.4](10-implementation-guide.md#s10-4)).
2. Transaction resubmission in Sargon as well.
3. The same in the RDT, ROLA, the Connector Extension and the SDK.
4. Pending fixes: `BaseUrlInterceptor`, hard-coded mainnet and hard-coded services (chapter [7](07-per-repository-changes.md#s7)).

**Deliverables:** published releases of Sargon, the wallets, the RDT and ROLA.
**Success criterion:** if the node a wallet is connected to goes down, the wallet keeps working with another without the user doing anything, and no mandatory central URL remains in the code.

### F3 · 2027: the node serves reads and slims down

**Goal:** every node can be an access point, with less disk, and history stays safe even with pruning.

1. In `babylon-node`: N1, N6 and N7 (batch reads), N5b, then N2-N4.
2. R5-R7 (disk reduction) and R8 (pruned node) **with the export-then-prune rule** and N10 ([6.5](06-recommended-solution.md#s6-5)).
3. R9: bootstrapping from a verified snapshot.
4. Governance snapshot capture in consultation (E6).
5. Stage C0 of chapter [13](13-xian-with-scrypto.md#s13): measure on mainnet history how many transactions would cross shards, as input for the decision on the final evolution.

**Deliverables:** node releases with these options; history segments with receipts; C0 report.
**Success criterion:** a validator fits in 500 GB; a new node starts in hours from a verified snapshot; the full history is in at least three independent, verified replicas.

### F4 · 2027-2029: the common work that does not depend on the decision

**Goal:** headroom in 4 GB and reads the wallet can verify, without prejudging the final choice.

1. R10: protocol update for per-validator proposal statistics.
2. Merkle-proof endpoint and light client in Rust and WebAssembly ([6.2](06-recommended-solution.md#s6-2), [10.6](10-implementation-guide.md#s10-6)).
3. Design of the verifiable indexes, together with R10.
4. Use the C0 report (F3) to prepare the Sep 2027 decision.

**R11 is not in this phase.** It is stage A and only runs if governance chooses it (section [8.2](#s8-2)).

**Deliverables:** node with a proof endpoint; light client in Sargon and in the browser; design of the verifiable indexes; C0 report.
**Success criterion:** the wallet verifies every read against the signed roots; a node runs in 4 GB with headroom.

### F5 · From Oct 2027: the chosen final stage

**Goal:** carry out **one only** of the three stages, with the same level of detail for all three.

- **A · Keep improving Babylon:** R11 (Java to Rust) and R1-R10 tuning as the network grows. Chapter [9](09-lighter-nodes.md#s9).
- **B · Migrate to Hyperscale:** mainnet readiness, read API and indexer, wallets, genesis with verifiable claims and dApp rewrites (chapter [11](11-hyperscale-evolution.md#s11), strategy M1).
- **C · Shard Babylon with Scrypto:** stages C1-C6 of chapter [13](13-xian-with-scrypto.md#s13).

The three are compared on the same criteria in section [8.2](#s8-2); how to decide is in [8.3](#s8-3).

**Deliverables:** those of the chosen stage.
**Success criterion:** the chosen stage works without reintroducing a central service or a single point of failure.

<a id="s8-2"></a>

## 8.2 The three final stages, with the same detail

A, B and C are **mutually exclusive**: one is chosen. All three start from the same point (Babylon without the Gateway and with verifiable reads) and none is "the alternative" to another: **A** stays on the same network without sharding, **B** moves to a new network and **C** shards the current network while keeping Scrypto.

| | **FINAL A · Keep improving Babylon** | **FINAL B · Migrate to Hyperscale** | **FINAL C · Shard Babylon with Scrypto** |
|---|---|---|---|
| **What it is** | Stay on Babylon, with a lighter node in Rust. | Adopt Hyperscale as a new network: another virtual machine, other addresses and no Scrypto. | Shard Babylon on its own chain, keeping Scrypto, addresses and balances. |
| **How it is reached** | Protocol updates and a change of node implementation; no new genesis. | New genesis and verifiable claim of balances (strategy M1). | Protocol updates in stages (C1-C6). |
| **What is kept** | Everything: dApps, addresses, balances, history and API. | The network and the balances; keys, with a new address; history, separately. | Everything: dApps, addresses, balances and history. |
| **What must be rewritten** | Nothing in the dApps. The Java core of the node is replaced by Rust (R11), in phases. | All dApps and Scrypto contracts, with the Hyperscale SDK. | Nothing in the dApps; some need adjustments. The engine (access list), the state and consensus change. |
| **What is reused from the report** | R1-R11 and all the work of F0-F4. | Indexer, discovery, snapshots, Merkle proofs and `LedgerBackend`. | Indexer, discovery, snapshots, Merkle proofs and `LedgerBackend`; from Hyperscale, networking and signature libraries, not consensus. |
| **Effort** | ~40-65 person-months in total (R1-R11; R1-R10 are already in F0-F4). | ~110-210 person-months, excluding the dApps. | ~150-280 person-months. |
| **Timeline** | 1-3 years. | 2-4 years. | 3-5 years. |
| **Difficulty** | Medium to very high (R11). | Very high. | Very high. |
| **Main risk** | R11 is very large (30-50 person-months) and adds no sharding: capacity grows only through optimisations. | Hyperscale is not in production yet and Scrypto is incompatible: the ecosystem must be rewritten. | Final capacity is not demonstrated and a new sharded consensus must be built. |
| **When it makes most sense** | Capacity demand grows slowly and the dApps must not be touched. | Maximum capacity is the priority and the ecosystem accepts rewriting contracts and addresses. | Sharding is wanted without a new network, keeping dApps, addresses and balances. |
| **Where it is detailed** | Chapter [9](09-lighter-nodes.md#s9), R11. | Chapter [11](11-hyperscale-evolution.md#s11). | Chapter [13](13-xian-with-scrypto.md#s13). |

A's effort includes R1-R10, which are already done in F0-F4; B's and C's do not include that common work. The figures therefore do not add up.

The "When it makes most sense" row summarises each option's trade-off; **it is not a recommendation**: the choice belongs to governance, with the C0 report and the comparison in section [13.11](13-xian-with-scrypto.md#s13-11).

<a id="s8-3"></a>

## 8.3 How the decision is made and what happens without one

**Criteria for deciding (Sep 2027):**

- the C0 report: how many transactions would touch several shards with real mainnet history;
- Hyperscale's maturity: version, mainnet, read API and wallets;
- the team and funding available;
- the network's capacity demand;
- the cost to the ecosystem: rewriting the dApps (B) or not (A and C).

**What is common to all three.** F0-F4 (removing the Gateway, indexer, on-ledger discovery, verified snapshots, history and verifiable reads) serves all three. No decision throws that work away: B and C reuse it and A needs it.

**If there is no decision.** The common work continues and the network keeps running without the Gateway, but no final stage starts. **A does not start on its own:** the network staying on Babylon is not the same as having chosen A, because A includes R11 and R11 only runs with an explicit decision.

**What this chapter does not decide.** It does not recommend a final stage; it orders the work and makes the three options explicit, with the same criteria for all three. The full comparison is in section [8.2](#s8-2) and in [13.11](13-xian-with-scrypto.md#s13-11).

---

[← Index](../../README.md) · [Previous: Chapter 7: what must change in each repository to eliminate the Gateway](07-per-repository-changes.md) · [Next: Chapter 9: lighter nodes (RAM and disk) and the Java to Rust migration](09-lighter-nodes.md)
