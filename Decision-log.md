# Decision log

Authoritative version with full context, consequences and re-open triggers:
[`docs/decisions.md`](https://github.com/UnitBuilds-CC/Merkles-World/blob/main/docs/decisions.md).
This page is the skimmable index.

**Statuses:** `locked` = implement as written · `locked-contingent` = decided, but depends on a spike
result or an open question · `proposed` = our recommendation, needs sign-off.

A decision is changed by amending its ADR, never by quietly coding around it.

## Foundation

| ADR | Decision | Status | Rejected instead |
|-----|----------|--------|----------------|
| 001 | Two-phase project: domain-agnostic engine runtime first, then the game as **Mod #1** | locked | one codebase with game rules compiled in; generic engine + separate private mod API |
| 002 | Rust for the engine core | locked | C++ (memory-safety bug classes), Java (the trap Minecraft later rewrote out of) |
| 003 | WebGPU + WGSL as the rendering API and shader language | locked | hand-written Vulkan, raw D3D12/Metal |
| 004 | Single-player first; multiplayer consensus deferred | locked | building co-op into the prototype |
| 016 | 64-bit Hierarchical Double-Origin Coordinate System (HDCS): `i64` global, `f32` camera-relative | locked | `f64` world coords, `f32` everywhere |
| 017 | **Determinism boundary: simulation in Rust/WASM, the GPU never authoritative** | **locked — highest priority** | GPU-authoritative world state |
| 025 | Contract-first agent swarm: read-only `contracts/`, Architect + CI-gatekeeper roles | locked | free-for-all file ownership, human review of every line |

## State & the ledger

| ADR | Decision | Status | Rejected instead |
|-----|----------|--------|----------------|
| 005 | Stateless view-time evaluation: `S = f(pos, epoch) ⊕ M_local` | locked-contingent (on S7/S8) | a per-tick global hash chain (`O(N)` replay) |
| 006 | Localized octree Merkle roots, one per region | locked | one global root per tick |
| 007 | Sleep/epoch compaction of the delta mask, LSM-tree analogy | locked-contingent | compact every N minutes; never compact |
| 008 | Slab allocator with bump-pointer reset → `O(1)` edits and `O(1)` mass free | locked | per-edit heap allocation; copy-on-write chunk arrays |
| 009 | Tiered slabs: L1 VRAM hot / L2 RAM cold, LRU eviction + background micro-checkpoints | locked | forcing a sleep to free memory; unbounded VRAM growth |
| 015 | FlatBuffers + bitpacked `u64` deltas for runtime/ledger data | locked | Cap'n Proto; JSON at runtime |
| 028 | BLAKE3-256 as the ledger digest | proposed | SHA-256 (slow, no benefit here); non-crypto hashes |

## Rendering & content

| ADR | Decision | Status | Rejected instead |
|-----|----------|--------|----------------|
| 011 | Assets are code: SDF raymarching, no meshes, no textures | locked | mesh + PNG pipeline |
| 012 | Shape/material **node grammar** interpreted by one master shader | locked | one hand-written shader per entity; a visual node editor at runtime |
| 024 | Spatial BVH mapped to slabs for SDF culling | locked | evaluating every SDF for every ray |
| 026 | Reuse an existing GPU runtime (`wgpu`); do not hand-write low-level plumbing | **proposed** (source was self-contradictory; measured by S1/S9) | hand-written Vulkan; adopting a mesh-based voxel engine |
| 014 | Universal authoring formats compiled on save; **RON canonical**, JSON accepted | locked | JSON at runtime; binary-only authoring |

## Simulation, logic, physics

| ADR | Decision | Status | Rejected instead |
|-----|----------|--------|----------------|
| 010 | Circuits as compiled graph topologies evaluated analytically `f(I, t)` | locked-contingent (on OQ-02) | cellular-automaton redstone propagation; "no electricity feature" |
| 013 | WASM (Component Model + WIT) as the modding and logic ABI | locked | Lua/JS embedding; native DLL plugins |
| 018 | Physics by analytic SDF gradient queries (`N = ∇SDF(p)`) | locked | hidden mesh colliders; VRAM readback to CPU |
| 019 | Animation by domain deformation / time-warping | locked | bone rigs and skinned meshes |
| 020 | Audio occlusion by SDF sphere tracing from source to ear | locked | pre-baked sound zones; mesh raycasts |

## Multiplayer

| ADR | Decision | Status | Rejected instead |
|-----|----------|--------|----------------|
| 021 | Transmit signed **intent streams** (`ActionTx`), never world state | locked | authoritative server streaming chunk bytes |
| 022 | WebRTC datachannels / QUIC with split reliable + unreliable channels | locked | one reliable channel for everything |
| 023 | Desync detection by 32-byte epoch root exchange + Merkle bisection repair | locked-contingent (on S3) | per-action server validation; whole-world checksum |
| 027 | Epoch-scoped transaction pool (quorum-or-timer commit) | proposed | per-player epochs (worlds diverge) |

## Reading order

If you only read three: **ADR-017** (what the GPU may and may not decide — the whole verification
story depends on it), **ADR-005 + ADR-006** (why the world is a function with local roots, not a
hash chain), **ADR-011 + ADR-012** (why there is no art pipeline, which is what makes the mod story
and the agent swarm possible).
