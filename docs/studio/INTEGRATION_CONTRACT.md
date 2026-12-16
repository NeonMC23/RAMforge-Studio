# RAMforge Studio — RAMforge integration contract

Status: foundation strategy, 2026-12-16. No new API is implemented by this
document.

## 1. Current RAMforge interfaces (audited)

RAMforge currently exposes three usable integration surfaces:

### A. Official CLI

`ramforge` provides a broad command set including `inspect`, `plan`,
`recommend`, `adaptive-plan`, `adaptive-calibrate`, `adaptive-apply`,
`forecast`, `quality-compare`, `intelligence-plan`, `calibration-advise`,
`onboard`, `profiles`, `test`, `evidence`, `scenarios`, `kv`, `schedule`,
`optimize`, `optimize-continuous`, `supervisor`, `soak`, `endurance`,
`residency`, `io`, `orchestrate`, `execution`, `memory`, `moe`, `support`,
`calibrate`, `storage`, `residency-plan`, `serve`, `benchmark`,
`calibrate-hw`, and `staging-cycle`.

Many commands accept `--json`; several also read/write JSON request/report
files and persistent performance profile stores. This is currently the broadest
machine-consumable surface, but its compatibility is not yet formally versioned
as a Studio contract.

### B. Local JSON-lines service (`ramforge serve --stdio`)

`service_server` deliberately keeps a transport-independent core over
`InferenceService` and exposes a local-process JSON-lines adapter on
stdin/stdout. A client sends one JSON object per line with an optional `id` and
`command`; generation streams `token` events followed by `done`, `cancelled` or
`error`.

Currently accepted commands:

| Command | Purpose |
|---|---|
| `capabilities` | Runtime/service capabilities |
| `status` | Service lifecycle/status |
| `memory` | GPU/memory observability result |
| `architecture` | Plan architecture/provenance |
| `hierarchy` | Memory hierarchy/placement/feasibility observation |
| `load` | Load the configured model and create a session |
| `session` | Create/refresh a session |
| `generate` | Generate with prompt/max_tokens/temperature/top_k/top_p |
| `cancel` | Cooperative cancellation flag |
| `unload` | Unload model |

This is an intentional local-process transport, not a network server, and its
schema is not yet versioned/stabilized for external applications.

### C. Rust library crates

`ramforge-core`, `ramforge-runtime` and `ramforge-cli` publish Rust APIs
including planning/intelligence types, `InferenceService`, persisted execution
plans, profiling/calibration, and operational primitives. These are useful for
Rust-native integration but are not yet a documented semver-stable external API;
coupling Studio directly to internal modules would create avoidable lockstep
churn.

## 2. API strategy

The CLI must not be Studio's only long-term integration mechanism, and Studio
must not link RAMforge internals. The realistic progression is:

### Phase A — Adapter over existing surfaces (start here)

Studio defines its own `RamforgeBackend` adapter with:

- capability/version probing (`ramforge --version`, `support`/capability JSON,
  `serve --stdio` `capabilities`/`status`);
- structured invocation of documented CLI commands with `--json`, explicit
  timeout/cancellation and captured stderr;
- optional persistent `serve --stdio` session for load/generate/cancel/unload
  streaming;
- explicit schema/version checks and clear `unsupported` errors instead of
  guessing fields;
- provenance capture (binary version/commit, backend/device, plan/profile,
  timestamps, raw artifact paths).

This works today without premature runtime API development. Studio integration
tests should use small fixtures/fakes and avoid requiring large models in CI.

### Phase B — Versioned contract and local daemon (only when justified)

When long-lived multi-client sessions, concurrent requests, structured
capabilities/plugins or streaming job progress require more than process-scoped
stdio, RAMforge should add a versioned local interface. Candidate options:

- extend the existing transport-independent service core with a Unix-domain
  socket JSON-lines/JSON-RPC transport; or
- a local HTTP/JSON API with explicit version prefix.

Selection should be based on demonstrated needs (concurrency, lifecycle,
backpressure, access control), not novelty. Requirements for any chosen
transport:

- local-only by default (no implicit network exposure); explicit opt-in for
  remote access and authentication if ever supported;
- versioned capability discovery and additive evolution;
- stable error codes, cancellation and streaming semantics;
- schema fixtures/tests in RAMforge;
- no Studio symbols or Studio dependency in RAMforge.

### Phase C — Stable library/SDK surface if needed

If Rust-native embedding becomes a concrete requirement, promote a small,
documented API surface (types + versioned persistence schemas) rather than
exposing all internal modules. Studio still talks only through the adapter.

## 3. Contract rules

1. **No reverse dependency:** RAMforge never imports Studio. Studio depends on
   RAMforge interfaces only.
2. **Version and negotiate:** adapters probe versions/capabilities and reject
   incompatible contracts explicitly; never silently guess.
3. **Machine-readable first:** every Studio-facing operation/report has a JSON
   schema and stable identifiers; human text is not parsed when JSON exists.
4. **Explicit failures:** unsupported models/backends/options return typed errors,
   never silent fallback.
5. **Cancellation/lifecycle:** long-running generation and jobs have bounded
   timeouts and cancellation; process/session cleanup is deterministic.
6. **Provenance is part of the contract:** results record RAMforge/forgeCORE
   versions/commits, hardware/backend, model identity and configuration.
7. **Preserve existing CLI/stdio behavior:** contract work must be additive or
   versioned; existing runtime behavior and roadmap remain owned by RAMforge.
8. **No premature API server:** implement the daemon/API only when Studio
   workflows prove concrete requirements.

## 4. Minimum data exchanged with Studio

- model identity/inspection facts and execution support;
- machine/device/backend capability facts;
- plan/runtime profile and effective config;
- execution/benchmark/calibration results with stats and provenance;
- lifecycle state, errors, cancellation and streaming generation events;
- optional persisted evidence/artifact references.

These align with existing RAMforge plan/inspection/benchmark/runtime-status
JSON outputs and service events, minimizing new runtime surface.
