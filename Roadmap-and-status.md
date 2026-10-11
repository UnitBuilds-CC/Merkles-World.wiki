# Roadmap & status

Authoritative version: [`docs/11-roadmap.md`](https://github.com/UnitBuilds-CC/Merkles-World/blob/main/docs/11-roadmap.md).

## Where the project actually is

| Gate | State |
|------|-------|
| Architecture specified | **done** — design level only |
| Engine code | **first code landed** (Phase 0) — `contracts/` + `crates/coords`, no engine runtime yet |
| SPEC conflicts (doc 13) | 9 registered — 4 locked (SPEC-02 → ADR-017; SPEC-01, SPEC-03, SPEC-09 → ADR-029, 2026-10-11), 4 proposals, 1 open (SPEC-07) |
| Open questions | 48 tracked (licensing half of OQ-43 decided 2026-10-11: MIT OR Apache-2.0; OQ-45/46 raised by drafting A-03/A-08; OQ-47/48 by the two sign-offs below) |
| Blocking artifacts A-01…A-09 | A-01 `contracts/coords.rs` **frozen 2026-10-11**; **A-03 `contracts/delta.rs` and A-08 `contracts/tx.rs` drafted 2026-10-11, both DRAFT**; A-09 `contracts/errors.rs` drafted under a DRAFT header; A-02/A-04/A-05/A-06/A-07 unwritten |
| Digest + GPU substrate | **ADR-028 (BLAKE3-256) and ADR-026 (`wgpu`) signed off 2026-10-11** — the two proposed ADRs that gated any engine code; they are the workspace's first external dependencies |
| Research spikes S1–S10 | not run |
| Validation gates | C1–C4 run in CI (x86-64 Linux / x86-64 Windows / ARM64 macOS + a wasm32 compile) |
| Public repo | main published, wiki mirrored, licensed **MIT OR Apache-2.0** |

## Sequencing principle

The design is deep and the temptation is to build the coolest layer first. Resist it: three
contracts gate almost everything downstream, and one research question can invalidate an entire
subsystem. So the order is

```
SPEC/OQ resolution  →  spikes S1–S10  →  contracts/ frozen  →  P0 harness  →  P1 core loop
   (doc 13)             (below)          (doc 12)              (doc 12)         (docs 02–09)
```

## Blocking artifacts

Small, reviewable files that must exist *as artifacts* before implementation. Writing them is how
the open questions get answered, so they are the only thing writable while questions are still open.

| ID | Artifact | Blocked by |
|----|----------|-----------|
| A-01 | `contracts/coords.rs` — `GlobalVoxelPos`, `RegionKey`, `LocalOffset`, `SlabKey`, `SectorKey`, `AabbI64`, octree key derivation, `region_key()` / `local_offset()` | **frozen 2026-10-11.** Was SPEC-01/03/06 + **SPEC-09**: [ADR-029](Decision-log) locks SPEC-09, pins SPEC-01/03, and reclassifies SPEC-06 as doc 03's allocation choice rather than an addressing constraint |
| A-02 | `contracts/ledger-api.wit` — frozen v1 host surface | OQ-34, ADR-013 |
| A-03 | delta record layout — the packed `u64`, region-slot table, epoch header | **drafted 2026-10-11** as `contracts/delta.rs` (DRAFT) on [ADR-029](Decision-log)'s `\|16 slot\|36 intra-region\|12 payload\|`; gate P1.1 already runs against it as `p1_1_delta_record_round_trip`. Its freeze waits on **OQ-45** (what the 12 payload bits *mean*) and on **SPEC-06**'s slab capacity, which spike S2 must measure |
| A-04 | macro field schema + rule library interfaces | OQ-01, OQ-08 |
| A-05 | event tag registry (enumerated, versioned) | OQ-08, gate SM1 / spike S7 |
| A-06 | circuit graph IR + stateful node interface | OQ-02 |
| A-07 | SDF node grammar schema (`.fbs` + interpreter signature) | ADR-012 |
| A-08 | `ActionTx` wire layout | **drafted 2026-10-11** as `contracts/tx.rs` (DRAFT) — doc 10's envelope, split as [ADR-015](Decision-log) splits its wire-delta row: `Target` is the address, `TxPayload` the value, and a slab mutation's address+value *is* an A-03 record. Freeze waits on **OQ-46** (what the ids are, how wide, which scheme signs) and on **OQ-30**/**OQ-23** for the serialized byte format |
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
| **S7** | **Can macro causality propagate — dam in region A dries region B without loading B?** | doc 05, gate SM1 — **the highest-risk spike** |
| S8 | Do the jump methods work — closed forms / matrix exponentiation over Δt? | ADR-005, OQ-09 |
| S9 | What does `wgpu` cost versus raw WebGPU on our pipeline? | ADR-003, ADR-026, OQ-26 |
| **S10** | **What actually invalidates a compiled circuit graph — whole component, or dirty subgraph?** (a real build, 10⁴ nodes, lever flipped, recompiled in measurable time, with the granularity reported) | SPEC-07, OQ-22, doc 06 gates E1/E4 |

**S7 is the one that can invalidate the architecture. Budget it first, not last.** S1, S2 and S10 are
the three that can invalidate a *cost model*, and every "instantaneous" claim in docs 03–06 is a cost
model.

## Phases

- **Phase 0 — Foundations:** workspace, `contracts/` from A-01…A-09, CI (`cargo test`,
  `clippy -D warnings`, `fmt --check`, `cargo deny`, the S6 headless shader check), coordinate
  property tests (gates C1/C2/C3) passing on the three **architectures** C2 names — x86-64, ARM64,
  WASM — which is a smaller set than the four **targets** of the determinism suite below, and the
  camera-relative f32 demo: no precision jitter at `x = 10⁹`. That demo **is** gate C4's run —
  camera-space error ≤ 1 f32 ulp at the declared render radius (doc 02 shows "< 1e-4" is unreachable
  at 4096, so radius and epsilon are declared together, not assumed) — plus a working hot-reload
  loop.
  **Exit:** the P0 pipeline works on a real change, and two agents could implement against the
  frozen contracts without talking.
- **Phase 1 — Engine runtime (domain-agnostic):** ledger & slabs (P1.1–P1.6), renderer (R1–R5),
  macro sim (SM1–SM6, needs S7 ✅), circuits (E1–E6, needs OQ-02 ✅), physics/audio/animation
  (PH1–DE1), WASM host (W1–W5), asset compiler (AS1–AS5).
  **Exit / pitch demo:** a booting engine, a rendered procedural scene, an edit that persists, and
  one deterministic hash matching across all four determinism targets (gate P1.5).
- **Phase 1.5 — Multiplayer** (deferred, ADR-004): `ActionTx` broadcast, prediction/rollback, epoch
  root exchange, bisection repair, one topology chosen (M1–M7). Not before every Phase 1 gate is green.
  **Naming hazard:** "Phase 1.5" (this multiplayer stage) and "gate P1.5" (the determinism gate in
  doc 03, run during Phase 1) collide by accident; neither id is renumbered, so prose should say
  "the P1.5 determinism gate" and "the multiplayer phase".
- **Phase 2 — The game ("Project Genesis"):** content only, through the public API — the official
  game is Mod #1. Vertical slice (one biome, one mob, one tool, one craft, one weather effect) →
  content expansion → ecosystem & events → low-end/browser optimization and prompt-to-mod packaging.

### Phase 0 status — 2026-10-11

Measured locally (x86-64 Windows) and on CI runs `38124937828`, `38150859744` and `38159161144`
(x86-64 Linux, x86-64 Windows, ARM64 macOS), all at `rustc 1.92.0`. Six jobs green on each: three
gate jobs, the `wasm32-unknown-unknown` build, `cargo-deny`, docs integrity. `38150859744` is the run
that covers the ADR-029 sign-off, A-01's freeze and the licence; `38159161144` is the current `main`,
with A-03 and A-08 in the tree.

| Evidence | Result |
|----------|--------|
| `cargo fmt --check`, `clippy --all-targets -D warnings` | clean |
| `cargo test` | `4 passed` (A-09 taxonomy) + `10 passed` (A-03 delta record: P1.1 round trip, ADR-029's field order, the slot table's first-touch order and its 65,536 ceiling, the doc↔contract mirror) + `7 passed` (A-08 `ActionTx`: wire tags, channel per kind, the A-03 seam, `SequenceId`'s total order, the doc 10 mirror) + `11 passed` (C1–C4 gates, SPEC-01 masking, contract↔spec mirror) = **32 passed — the same on all three runners**. That SPEC-01's *masked, never clamped* rule is guarded was checked by injecting a clamp into `DeltaRecord::new`, watching the roll test fail with `x: 4095` against `x: 0`, and reverting it |
| Gate C2 | the six `u64` lattice digests print **bit-identical on x86-64 and ARM64** (`0xa4659597a9d8aeca` … `0x8e6da94e370cbc70`); pinned in `crates/coords/tests/gates.rs` |
| Gate C4 | `max \|f32 − exact\| = 0` at radii 512 / 2048 / 4096 on every runner; casting globals first collapses 4032 of 4096 positions at `10⁹` |
| `cargo deny check all -s` | `licenses ok: 0 errors, 0 warnings, 9 notes` — the 9 notes are one per unused allowance in `deny.toml`, an empty graph never hits them. It was 11 notes until the licence landed: the two extra were workspace members skipped as unlicensed, and members are now license-checked against **MIT OR Apache-2.0** |
| Doc integrity | `18 files, 269 local links, 48 OQ + 9 SPEC + 29 ADR + 9 artifacts + 10 spikes` → no findings. Getting here meant fixing the checker: it opened a quoted region on every apostrophe, so the lifetime ticks in A-03's mirrored block made it swallow real braces and report a phantom imbalance on a block that is character-for-character its contract |

**In the tree:** A-01 `contracts/coords.rs` — **frozen 2026-10-11**; its DRAFT header came off when
[ADR-029](Decision-log) was signed off and locked [SPEC-09](Open-questions). A-03
`contracts/delta.rs` and A-08 `contracts/tx.rs` — **drafted 2026-10-11, both DRAFT**: ADR-029 gave
them a byte layout to be written against, so they are the record and the envelope, mirrored verbatim
into docs 03 and 10 and pinned against drift by `delta_contract_matches_spec_document` and
`tx_contract_matches_spec_document`. Neither freezes while **OQ-45** and **OQ-46** are open: A-03's
payload field is opaque and A-08's identity widths are labelled drafts on purpose. A-09
`contracts/errors.rs` — still **DRAFT**: it waits on the A-02/A-05/A-07 payloads and on A-08
freezing (A-08 now *exists*, so what it owes A-09 is a decision, not a file), and now that A-01 is
frozen, adopting A-01's newtypes for its coordinate payloads is a scheduled migration rather than a
blocked one.

**Still unmet (rest of the Phase 0 exit):** the S6 headless shader check has no CI job (no WGSL
exists to compile, [OQ-41](Open-questions)); the dev-profile hot-reload loop needs `assetc`
(Phase 1); WASM is compiled but never executed, so C2 covers x86-64 + ARM64 execution and WASM
compilation only; **A-02/A-04/A-05/A-06/A-07 are unwritten** — they wait on their own open questions,
while A-03 and A-08 are written but stay DRAFT until OQ-45/OQ-46 and SPEC-06 close.

49 validation gates are defined across the subsystem docs, in families **C** (02), **P1** (03),
**R** (04), **SM** (05), **E** (06), **PH/AU/AN/DE** (07), **W** (08), **AS** (09) and **M** (10);
a milestone is met when its gates pass.

## The Bitwise Determinism Suite

The name AGENTS.md §4 and ADR-017 cite as the acceptance test for anything another machine must
see. It is not a new test framework — it groups gates that already exist, and this table adds no new
gate:

| Part | What it proves | Where it runs |
|------|----------------|---------------|
| C2 | identical hashes for the same `(seed, pos)` on x86-64 / ARM64 / WASM | doc 02, Phase 0 |
| C3 | no precision jitter at `x = 10⁹` (Far Lands regression) | doc 02, Phase 0 |
| C4 | camera-space error ≤ 1 f32 ulp at the declared render radius | doc 02, Phase 0 demo |
| P1.5 | byte-identical epoch roots for one seed + transaction sequence on **N2600 / RTX 3060 / Linux-Mesa / M1-browser** | doc 03, produced by spike S3 |
| W1–W3 | Rust / TypeScript / Python mods over the same WIT surface agree bit-for-bit | doc 08, produced by spike S5 |

**Explicitly not in the suite:** gate R4 (frame hash across `wgpu` backends) is *informational* — a
renderer output is not state, and promoting it to a gate would silently re-adopt the
GPU-authoritative model ADR-017 rejects (doc 04). A frame hash is worth pasting as a diagnostic,
never as proof of correctness.

A feature that produces a value other machines must see is not done until its row here passes.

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
