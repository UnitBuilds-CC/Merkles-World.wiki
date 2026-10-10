# Roadmap & status

Authoritative version: [`docs/11-roadmap.md`](https://github.com/UnitBuilds-CC/Merkles-World/blob/main/docs/11-roadmap.md).

## Where the project actually is

| Gate | State |
|------|-------|
| Architecture specified | **done** — design level only |
| Engine code | **none** |
| SPEC conflicts (doc 13) | 7 of 8 open, 1 locked (SPEC-02 → ADR-017) |
| Open questions | 43 tracked |
| Blocking artifacts A-01…A-09 | not written |
| Research spikes S1–S9 | not run |
| Public repo | main published, wiki mirrored |

## Sequencing principle

The design is deep and the temptation is to build the coolest layer first. Resist it: three
contracts gate almost everything downstream, and one research question can invalidate an entire
subsystem. So the order is

```
SPEC/OQ resolution  →  spikes S1–S9  →  contracts/ frozen  →  P0 harness  →  P1 core loop
   (doc 13)             (below)          (doc 12)              (doc 12)         (docs 02–09)
```

## Blocking artifacts

Small, reviewable files that must exist *as artifacts* before implementation. Writing them is how
the open questions get answered, so they are the only thing writable while questions are still open.

| ID | Artifact | Blocked by |
|----|----------|-----------|
| A-01 | `contracts/coords.rs` — `GlobalVoxelPos`, `RegionKey`, `LocalOffset`, `SlabKey`, octree key derivation | SPEC-01/03/06 |
| A-02 | `contracts/ledger-api.wit` — frozen v1 host surface | OQ-34, ADR-013 |
| A-03 | delta record layout — packed `u64`, region-slot table, epoch header | SPEC-03, gate P1.1 |
| A-04 | macro field schema + rule library interfaces | OQ-01, OQ-08 |
| A-05 | event tag registry (enumerated, versioned) | OQ-08, gate G1 |
| A-06 | circuit graph IR + stateful node interface | OQ-02 |
| A-07 | SDF node grammar schema (`.fbs` + interpreter signature) | ADR-012 |
| A-08 | `ActionTx` wire layout | SPEC-03, doc 10 |
| A-09 | error taxonomy + determinism violation codes | doc 12 |

## Spikes (throwaway, timeboxed)

| ID | Question | Feeds |
|----|----------|-------|
| S1 | Can SDF raymarching hold 60 FPS at our content budgets? | doc 04, ADR-026 |
| S2 | Is slab-allocator throughput real (10⁶ writes/sec, `p99 < 1 µs`, sub-ms Merkle pass)? | doc 03 |
| S3 | Are BLAKE3 roots bit-identical across targets (N2600 / RTX 3060 / Linux-Mesa / M1-browser)? | ADR-017/028 |
| S4 | FlatBuffers → GPU zero-copy upload actually work? | doc 09 |
| S5 | wasmtime + WIT determinism across Rust/TS/Python? | doc 08 |
| S6 | Headless WGSL validation harness in CI | doc 12, ADR-003 |
| **S7** | **Can macro causality propagate — dam in region A dries region B without loading B?** | doc 05 — **the highest-risk spike** |
| S8 | Do the jump methods work — closed forms / matrix exponentiation over Δt? | ADR-005, OQ-09 |
| S9 | What does `wgpu` cost versus raw WebGPU on our pipeline? | ADR-026, OQ-26 |

**S7 is the one that can invalidate the architecture. Budget it first, not last.**

## Phases

- **Phase 0 — Foundations:** workspace, `contracts/` from A-01…A-09, CI (`cargo test`,
  `clippy -D warnings`, `fmt --check`, `cargo deny`, headless shader check), coordinate property
  tests on three targets, camera-relative f32 demo with no jitter at `x = 10⁹`, working hot-reload
  loop. **Exit:** two agents could implement against the frozen contracts without talking.
- **Phase 1 — Engine runtime (domain-agnostic):** ledger & slabs (P1.1–P1.6), renderer (R1–R5),
  macro sim (SM1–SM6, needs S7 ✅), circuits (E1–E6, needs OQ-02 ✅), physics/audio/animation
  (PH1–DE1), WASM host (W1–W5), asset compiler (AS1–AS5).
  **Exit / pitch demo:** a booting engine, a rendered procedural scene, an edit that persists, and
  one deterministic hash matching across three targets.
- **Phase 1.5 — Multiplayer** (deferred, ADR-004): `ActionTx` broadcast, prediction/rollback, epoch
  root exchange, bisection repair, one topology chosen (M1–M7). Not before every Phase 1 gate is green.
- **Phase 2 — The game ("Project Genesis"):** content only, through the public API — the official
  game is Mod #1. Vertical slice (one biome, one mob, one tool, one craft, one weather effect) →
  content expansion → ecosystem & events → low-end/browser optimization and prompt-to-mod packaging.

49 validation gates are defined across the subsystem docs; a milestone is met when its gates pass.

## Timeline honesty

Every number the source conversation produced is an **unvalidated LLM estimate**, kept only because
a plan needs a shape. Proof of concept "1 month", playable core "3–6 months / 1.5–2 accelerated",
Minecraft-level diversity "9–15 months / 4–5 accelerated".

The accelerations (reuse an existing runtime, WGSL headless auto-testing, agent orchestration
discipline, noise-tree content bootstrapping, single-player-first) are **risk removals, not time
savings** — removing a risk you were about to hit is not the same as finding weeks you didn't spend.

**Planning position: commit to the gates, not the dates.** Nobody declares a milestone met by
elapsed time; the first honest schedule comes out of P0/P1 gate data. Expect the accelerated numbers
to be optimistic by a lot — three subsystems are novel (macro causality, stateful compiled-graph
circuits, SDF frame budget), each pillar has one unproven claim, and agent-written GPU code is a
debugging situation none of the estimates priced in.

## What we will NOT do

- Start content work before the lighting/shading contract exists (OQ-10).
- Add multiplayer before Phase 1 is green.
- Re-open locked ADRs in code — re-open them in the decision log first.
- Let a benchmark target be "whatever the current code happens to hit".
