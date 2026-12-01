[← Index](../../README.md) · [Previous: Chapter 10: how the Gateway replacement is built: indexer, reads in the node and archive](10-implementation-guide.md) · [Next: Chapter 12: references from other decentralised networks](12-references-other-networks.md)

<a id="s11"></a>

# 11. Final stage B: migrating from Babylon to Hyperscale

> [!IMPORTANT]
> - **Is it possible?** Yes, with conditions: the network and funds can migrate; Scrypto contracts and dApps cannot, they must be rewritten. With the current code (in development) it is not yet possible in production.
> - **Difficulty:** Very high.
> - **Effort and timeline:** ~110-210 person-months excluding dApps; 2-4 years (estimate).

**Purpose of this chapter.** To describe what it would take for Radix to adopt Hyperscale as the final evolution of the network (FINAL B), who would have to do it, and how difficult it would be. The alternatives, keeping improving Babylon (FINAL A) and Xi'an with Scrypto (FINAL C), are compared in section [13.11](13-xian-with-scrypto.md#s13-11).

Sections [11.1](#s11-1) to [11.8](#s11-8) develop the assessment in this chapter's box; section [11.4](#s11-4) has its own.

Hyperscale is open source and the Foundation is in maintenance mode. So if the community decides to adopt it, the community itself will have to adapt the Radix code and lead the migration.

> [!NOTE]
> **Alternative without migrating:** chapter [13](13-xian-with-scrypto.md#s13) describes a third final stage (FINAL C) in which Babylon evolves on its own ledger into a sharded network, as Xi'an promised, **keeping Scrypto**. The three options are compared there.

## Verdict: is it possible to migrate Radix using the Hyperscale code?

**Yes, it is possible, but not directly and not with the code as it stands today.**

| What is migrated | Possible with the Hyperscale code? | Condition |
|---|---|---|
| The network (consensus, validators, nodes) | **Yes** | It is the purpose of `hyperscale-rs`. It needs completing for mainnet, and validators must generate new BLS keys. |
| XRD balances | **Yes** | With a genesis and a verifiable claim contract (strategy M1). Today's genesis already supports fee-token balances. |
| User accounts and keys | **Yes, with a new address** | Hyperscale accepts the same Ed25519 and secp256k1 keys, but addresses change (`account_rdx…` → `account_hs…`). |
| Other tokens, NFTs and stakes | **Yes, with additional development** | Genesis must be extended, or they are reissued through claims; there is no way to import them today. |
| Scrypto contracts and dApps | **No** | Hyperscale lists Scrypto compatibility as a non-goal. Every contract must be rewritten with its SDK. |
| Babylon's history | **Not inside Hyperscale** | It is kept separately, on archive nodes and verifiable distributed storage. |
| Current software (wallets, RDT, ROLA, explorers) | **Not without adaptation** | Different transaction format, addresses and API. Hyperscale does not yet have a read API or an indexer either. |

In short: the **network and funds** can migrate to Hyperscale; **applications** have to be rebuilt. With the current code (a development version, v0.0.6) **it is not yet possible in production**; the work described in sections [11.5](#s11-5) and [11.6](#s11-6) is needed.

```mermaid
flowchart TB
    O["<b>Olympia</b><br/>2021-2023"] -->|"genesis migration<br/>Sep 2023"| B["<b>Babylon</b> · 2023-today<br/>with a central Gateway"]
    B -->|"chapters 6, 9 and 10 · 2027"| BS["<b>Babylon without Gateway</b><br/>4-8 GB nodes"]
    BS -->|"section 6.2"| BV["<b>Babylon with verifiable reads</b>"]
    BV -.->|"FINAL A · chapter 9"| A["<b>A · Keep improving Babylon</b><br/>node in Rust (R11)<br/>1-3 years"]
    BV -.->|"FINAL B · chapter 11"| H["<b>B · Hyperscale</b><br/>new sharded network<br/>2-4 years"]
    BV -.->|"FINAL C · chapter 13"| X["<b>C · Xi'an with Scrypto</b><br/>sharded Babylon<br/>3-5 years"]
    classDef old fill:#eeeeee,stroke:#888,color:#000
    classDef bad fill:#ffd6d6,stroke:#c00,color:#000
    classDef good fill:#d9f7d9,stroke:#080,color:#000
    class O old
    class B bad
    class BS,BV,A,H,X good
```

### Final stage B: what would move from Babylon to Hyperscale

**Is it possible?** Yes, with conditions: the network and funds can migrate with strategy M1 (genesis and verifiable claims), although with the current Hyperscale code, still in development, it is not yet possible in production. **Difficulty:** very high. **Scrypto is not compatible:** contracts and dApps would have to be rewritten. Green: moves directly; yellow: moves with changes; red: does not move.

```mermaid
flowchart LR
    subgraph BAB["Babylon today"]
        B1["Network: consensus and validators"]
        B2["XRD balances"]
        B3["User accounts and keys"]
        B4["Other tokens and NFTs"]
        B5["Scrypto contracts and dApps"]
        B6["Ledger history"]
    end
    subgraph HS["Radix on Hyperscale"]
        H1["New sharded network<br/>validators with new BLS keys"]
        H2["XRD in genesis<br/>and verifiable claims"]
        H3["Same keys<br/>new account_hs… addresses"]
        H4["Reissued by each project<br/>with the same balance proof"]
        H5["Contracts rewritten<br/>with the Hyperscale SDK"]
        H6[("Verifiable archive<br/>outside the network")]
    end
    B1 -->|Yes| H1
    B2 -->|Yes| H2
    B3 -->|Yes, with a new address| H3
    B4 -->|Yes, if the project decides to| H4
    B5 -.->|Not compatible: they must be rewritten| H5
    B6 -.->|Does not enter Hyperscale| H6
    classDef yes fill:#d9f7d9,stroke:#080,color:#000
    classDef partial fill:#fff3c4,stroke:#b58900,color:#000
    classDef no fill:#ffd6d6,stroke:#c00,color:#000
    class B1,B2,H1,H2 yes
    class B3,B4,H3,H4 partial
    class B5,B6,H5,H6 no
```

<a id="s11-1"></a>

## 11.1 What Hyperscale is

Hyperscale is a **sharded** network design: state is split across several shards, each with its own consensus, and capacity grows by adding shards. Its aim is to scale without losing **atomic composability**: a transaction that touches several shards commits on all of them or on none.

| Aspect | Hyperscale (`hyperscale-rs`) |
|---|---|
| Code | `github.com/hyperscalers/hyperscale-rs` and `github.com/hyperscalers/hyperscale-vm`, MIT or Apache-2.0 licence, in Rust |
| Activity | ~4,450 commits in hyperscale-rs, the vast majority from a single developer; latest published release v0.0.6 (Jan 2026); activity up to Nov 2026 |
| Maturity | Both repositories warn: "Work in progress. Do not use." |
| Consensus | Three layers: HotStuff-2 per shard, execution certificates, and a *beacon* chain (one block per 5-minute epoch) that manages validators and shards |
| Sharding | Dynamic: shards split or merge with load (off by default) |
| State model | A single Merkle tree (binary JMT, Blake3); each account and what it owns live on the same shard |
| Execution | Its own WASM virtual machine, with state access **declared before execution** |
| Networking | QUIC via iroh |
| Validator signatures | BLS12-381, with signature aggregation |
| User signatures | Ed25519, secp256k1 (the same as Babylon) and ML-DSA-65 (post-quantum) |
| Tests published by the Foundation | 500,000 TPS sustained in the public test (posted 31 Jan 2026, with more than 100 shards and peaks above 700,000); the closing post (20 Feb 2026) mentions 128 shards and peaks above 800,000. They used the "Hyperscale" code whose author partially published it at `github.com/DanoshiFusermoto/Hyperscale`; the article does not mention `hyperscale-rs`, and that repository publishes no performance figures. |
| Project status (according to radix.wiki, a secondary source, Nov 2026; original RFC on RadixTalk) | `hyperscale-rs` was proposed as the production candidate in a community RFC (20 Apr 2026); only the first of six milestones was funded. On 3 Sep 2026 its developer stopped proposals, grants and engagements with Radix but kept developing the code, and considers Radix one of several candidate networks rather than the only one. The developer has said an upgrade path to Hyperscale exists and that they would guide it. |

```mermaid
flowchart TB
    CLIENT["Wallet or application"]
    BEACON["<b>Beacon chain</b><br/>one block per 5-min epoch<br/>validators and shard topology"]
    subgraph SHARDS["Shards: each with its own HotStuff-2 consensus"]
        S1["Shard 1<br/>accounts with prefix A"]
        S2["Shard 2<br/>accounts with prefix B"]
        S3["Shard N<br/>splits or merges<br/>with load"]
        S1 <-->|"cross-shard transaction:<br/>provision, execute, certify"| S2
    end
    VM["<b>WASM virtual machine</b><br/>state access declared<br/>before execution"]
    EC["<b>Execution certificates</b><br/>validators<br/>sign the result"]
    CLIENT -->|"sends to its<br/>account's shard"| S1
    BEACON --> S1
    BEACON --> S3
    S2 -->|"execute on"| VM
    S2 -->|"produce"| EC
```

<a id="s11-2"></a>

## 11.2 Differences from Babylon that affect migration

| Aspect | Babylon (today) | Hyperscale |
|---|---|---|
| Contracts | Scrypto on Radix Engine | Its own SDK with declared access. **Scrypto compatibility is an explicit non-goal**, with no adaptation layer (`hyperscale-vm/docs/00-overview.md`) |
| Data encoding | SBOR | HBOR |
| Addresses | `account_rdx1…` (30 bytes, Blake2b) | `account_hs1…` (32 bytes, Blake3): **cannot be converted** |
| User keys | Ed25519 and secp256k1 | The same, plus ML-DSA. **Users can keep their current keys**, but their account will have a different address. |
| Validator keys | secp256k1 | BLS12-381: **every validator needs new keys** |
| Fees | Babylon's model, with developer royalties | All fees are burned; validators are paid from a fixed emission; **no royalties** |
| Packages | Immutable, with configurable components | Immutable; upgrades are done by publishing a new version that each user migrates to |
| Genesis | Used to migrate Olympia (balances, stakes, tokens, validators) | Only supports fee-token balances and staking pools; **no import of other tokens, NFTs or components** |
| Client API | Core API, Engine State API (and today the Gateway) | Minimal RPC: node status, submit, preview and transaction status. **No state reads, history or events.** |
| Routing | A single chain | Clients must know which nodes host the shard of each account |

**Conclusion of the comparison:** moving to Hyperscale **is not a protocol update** but a **migration to a new network**, similar to Olympia → Babylon in 2023 but deeper. Applications do not carry over: they have to be rewritten. According to radix.wiki (a secondary source), in August 2026 it was confirmed that a purpose-built virtual machine (`hyperscale-vm`) replaced the earlier work of adapting the Radix Engine to a sharded network.

<a id="s11-3"></a>

## 11.3 Migration strategies

### M1. Genesis migration with verifiable claims (recommended)

> [!IMPORTANT]
> - **Is it possible?** Yes.
> - **Difficulty:** High.
> - **Effort and timeline:** included in the migration's 15-30 person-months (section [11.6](#s11-6), estimate).

> [!NOTE]
> **Reference from other networks:** Cosmos Hub migrated its state into a new genesis (`cosmoshub-3` → `cosmoshub-4`, 2021), and Uniswap's `MerkleDistributor` contract implements claims with a Merkle proof. See chapter [12](12-references-other-networks.md#s12).

1. **Freeze Babylon** at an agreed epoch. `v1.4.0.0` already includes a user-transaction "moratorium" mechanism (commit `8ea6cf97`, "Add support for user transaction moratoriums") that can serve as a basis.
2. **Publish Babylon's final state root** (the validator-signed `state_tree_hash` at the last epoch) and archive the ledger on archive nodes and distributed storage (sections [9.4](09-lighter-nodes.md#s9-4) (R9) and 9.6; a procedure similar to the Olympia archive, section [10.5](10-implementation-guide.md#s10-5)).
3. **Hyperscale genesis** with the XRD balances that can be assigned directly: accounts whose public key is already known because the account has signed at some point.
4. **A claim contract on Hyperscale** for everything else. The user presents:
   - a **Merkle proof** of their balance against Babylon's final root;
   - a signature with the key that controls that account, or the proof of its badge if the account is securified.

   The contract verifies both and delivers the funds to the new account. No operator has to be trusted.
5. **Other tokens and NFTs:** each project decides whether to reissue them on Hyperscale using the same balance proof.

**Why it is the recommended option:**

- it reuses pieces from this report (Merkle proofs and verified snapshots);
- it leaves no one behind, because anyone who has not claimed yet can do so later;
- it does not require trusting a bridge.

```mermaid
flowchart TB
    subgraph BAB["Babylon"]
        direction LR
        F["<b>1.</b> Agreed freeze<br/>transaction moratorium"] --> R["<b>2.</b> Final state root<br/>signed by validators"] --> AR[("Verifiable history<br/>archive")]
    end
    subgraph HS["Hyperscale (optional temporary bridge with Babylon: M2)"]
        direction LR
        G["<b>3.</b> Genesis<br/>XRD for accounts with known keys<br/>validators with new BLS keys"] --> U["New accounts<br/>account_hs…"]
        C["<b>4.</b> Claim contract<br/>Merkle proof + signature"] --> U
        D2["dApps rewritten<br/>with the Hyperscale SDK"]
    end
    BAB -->|"the final root<br/>feeds 3 and 4"| HS
```

```mermaid
sequenceDiagram
    autonumber
    participant U as User with their wallet
    participant A as Babylon archive
    participant C as Claim contract<br/>on Hyperscale
    U->>A: request the Merkle proof of their balance at the final root
    A-->>U: balance + Merkle proof
    Note right of U: sign the claim with their Babylon account key
    U->>C: send balance, proof and signature
    Note left of C: does the proof match the published final root?
    Note left of C: does the signature match the Babylon account?
    alt both checks pass
        C-->>U: deliver the funds to their account_hs… account
    else a check fails
        C-->>U: reject the claim
    end
```

### M2. Coexistence with a bridge

> [!IMPORTANT]
> - **Is it possible?** Yes, as temporary support.
> - **Difficulty:** High.
> - **Effort and timeline:** included in the migration's 15-30 person-months (section [11.6](#s11-6), estimate). The bridge adds a security risk.

Babylon and Hyperscale run at the same time, and a bridge moves XRD and other assets.

- **Advantage:** migration is gradual, with no cut-over day.
- **Drawbacks:**
  - for years there are two networks to maintain, with liquidity split between them;
  - the bridge is an attack target.

  A bridge based on light clients (verifying signed proofs from both networks) is safer than a custodial one.
- **Reasonable use:** as a temporary complement to M1, to give dApps time while they are rewritten.

### M3. Making Scrypto compatible with Hyperscale

> [!IMPORTANT]
> - **Is it possible?** Not with Hyperscale's current design; only by forking it.
> - **Difficulty:** Very high. Not recommended.
> - **Effort and timeline:** not estimated, because it is not recommended.

It means running the Radix Engine inside Hyperscale, or translating Scrypto to its SDK. The full analysis is in section [11.4](#s11-4).

<a id="s11-4"></a>

## 11.4 Can Scrypto be kept with Hyperscale?

> [!IMPORTANT]
> - **Is it possible?** Not with Hyperscale's current design. Only by forking it (strategy M3), and even then with limitations.
> - **Difficulty:** Very high. Not recommended.
> - **Effort and timeline:** the realistic alternative, rewriting contracts, depends on each project.

**Why it is not directly possible:**

- The Hyperscale virtual machine documentation lists "Scrypto or EVM compatibility" as a non-goal, with no adaptation layer (`hyperscale-vm/docs/00-overview.md`). It also rules out running several engines on the same network.
- Scrypto reads state it discovers during execution. Hyperscale requires **declaring beforehand** which state will be read or written, so the transaction can be split across shards; in its SDK, reaching for a key that cannot be declared is a compile error (`hyperscale-vm/docs/01-effects-and-routing.md`).
- The formats differ: SBOR versus HBOR, and different addresses.

**What does carry over, and eases the rewrite:**

- The Hyperscale SDK also uses Rust and a `#[blueprint]` macro, like Scrypto.
- It has native concepts similar to Babylon's: fungible and non-fungible resources, badges and authorisation rules, key-derived virtual accounts, personas, a metadata module with two-way dApp verification, and staking (`hyperscale-vm/docs/07-stdlib-and-upgrades.md`).
- So **business logic and Scrypto developers' knowledge can be reused**, even though the code must be rewritten.

**Realistic options:**

| Option | Is it possible? | Difficulty |
|---|---|---|
| Rewrite each contract with the Hyperscale SDK | Yes | Medium-high per project |
| Tools that help translate simple Scrypto contracts to the Hyperscale SDK | Partly | High |
| Fork Hyperscale to run the Radix Engine (M3) | Only with limitations: those contracts would lose cross-shard composability | Very high |
| Shard Babylon while keeping Scrypto, without Hyperscale (chapter [13](13-xian-with-scrypto.md#s13)): each transaction declares the global entities it uses, which preserves composability across shards | Yes, with conditions | Very high |

<a id="s11-5"></a>

## 11.5 What the community would have to change or build

| Area | Work needed | Difficulty |
|---|---|---|
| **Hyperscale for mainnet** | Replace development values (e.g. `SHARD_CAPACITY=4`, provisional fee ratios); independent security audits; extend formal verification (bounded today); operator tooling (an equivalent of `babylon-nodecli`, *vnode* deployment); decide economic parameters (emission, fees, minimum stake) and make XRD the fee token | Very high |
| **Genesis and claims** | Extend Hyperscale genesis (other resources, stakes) or write the M1 claim contract; a tool to export Babylon's final state with proofs | High |
| **Babylon (exit side)** | Orderly freeze (moratorium), publication of the signed final root, a Merkle-proof endpoint (section [10.6](10-implementation-guide.md#s10-6)), archive nodes | Medium |
| **Hyperscale read API and indexer** | They do not exist today. State reads, events, receipts and history need adding, all shard-aware. The design of this report's light indexer, on-ledger discovery and light client can be reused. A derived global order for the current API (section [13.9](13-xian-with-scrypto.md#s13-9)) and per-shard history export (section [6.5](06-recommended-solution.md#s6-5)) are also needed. | High |
| **Sargon and iOS/Android wallets** | Support for HBOR, the new addresses and transaction envelopes, and shards; coexistence with Babylon during the transition; the claim flow; an address book linking old and new addresses. With the proposed `LedgerBackend` interface (section [10.4](10-implementation-guide.md#s10-4)), Hyperscale would be just another backend. | Very high |
| **Hardware wallet (Ledger)** | A new signing app for the Hyperscale format | Medium |
| **RDT, ROLA and Radix Connect** | New request types and login verification. Radix Connect (relay, WebRTC or iroh) can be reused as the channel. | Medium |
| **dApps** | **Rewrite every contract** with the Hyperscale SDK, redesigning patterns that read undeclared state; no royalties; migrate liquidity (DEXs, lending) | Very high, per project |
| **Explorers, exchanges, custodians, bridges (e.g. Hyperlane)** | Integration with the new network | Medium, per integration |
| **Governance** | Decide whether to adopt, the timeline, funding and parameters; communication to users | High (organisational) |

<a id="s11-6"></a>

## 11.6 Effort and timeline

These are order-of-magnitude estimates for planning, not budgets:

| Block | Estimated effort |
|---|---|
| Harden Hyperscale for mainnet (excluding external audits) | 40-80 person-months |
| Read API, indexer and explorer for Hyperscale | 15-30 person-months |
| Migration: freeze, export, genesis, claims and temporary bridge | 15-30 person-months |
| Sargon, wallets, Ledger, RDT and ROLA | 40-70 person-months |
| **Core total (excluding third-party dApps)** | **~110-210 person-months**, of the order of **2-4 years** with a small team |

**Overall difficulty of the migration to Hyperscale: very high.** It is the largest project in this report.

<a id="s11-7"></a>

## 11.7 Risks

- **Dependence on one person.** Almost all of `hyperscale-rs` was written by a single developer. The community would need to build a team that understands and maintains it.
- **Where the code goes.** Its developer considers Radix one of several candidate networks. If the project evolves in another direction, the community would have to maintain its own fork, which the licence (MIT or Apache-2.0) allows.
- **Maturity.** The project describes itself as in development and not ready for use.
- **Ecosystem.** Every dApp has to be rewritten; some may not be.
- **Users who do not claim.** Claims must stay open for a long time and be simple.
- **Security** of the claim contract and of any bridge.
- **Economics.** The fee model, emission and royalties change, which affects validators and developers.

<a id="s11-8"></a>

## 11.8 How it fits with the rest of the report

1. **Babylon has to keep running for years**, because the migration would take 2 to 4 years. The work to remove the Gateway and lighten nodes (chapter [6](06-recommended-solution.md#s6), chapter [9](09-lighter-nodes.md#s9) and chapter [10](10-implementation-guide.md#s10)) is still needed.
2. **Many pieces are reused:**
   - the clients' `LedgerBackend` interface;
   - on-ledger node discovery;
   - the light indexer;
   - verified snapshots;
   - Merkle proofs and the light client.

   These same pieces are what Hyperscale and M1's claims need.
3. **Decision on R11 (migrating the Babylon node to Rust).** It makes sense to **apply R1-R9**, of moderate cost (R1-R4 in weeks; R5-R9 in months), and **postpone R11 until governance chooses the final stage** (with FINAL C, R11 is replaced by chapter [13](13-xian-with-scrypto.md#s13)'s stage C4), because its effort (30-50 person-months) would compete with the migration. If FINAL A is chosen, or the decision is delayed, R11 is again the route to 4 GB nodes with headroom.
4. **An alternative worth comparing:** Cardano increases its Layer-1 capacity with Leios through a protocol hard fork on the same chain, without migrating to a new network (section [12.2](12-references-other-networks.md#s12-2)). Before deciding, governance should compare migrating to Hyperscale with continuing to improve Babylon on its own chain and with sharding it while keeping Scrypto (chapter [13](13-xian-with-scrypto.md#s13)), whose stage C0 measures with real data how many transactions would cross shards.
5. **Recommendation:** governance should first choose between the three final stages (FINAL A, B or C, section [13.11](13-xian-with-scrypto.md#s13-11)), using the data from chapter [13](13-xian-with-scrypto.md#s13)'s stage C0; if it chooses Hyperscale, with strategy M1 and M2 as temporary support. Meanwhile, keep this report's short-term plan, whose value does not depend on that decision.

---

[← Index](../../README.md) · [Previous: Chapter 10: how the Gateway replacement is built: indexer, reads in the node and archive](10-implementation-guide.md) · [Next: Chapter 12: references from other decentralised networks](12-references-other-networks.md)
