# agent-memory

Purpose:
Deterministic system memory telemetry evaluation against explicit VNAGY memory policy bounds on Linux.

Inputs:
- MemoryMetrics (physical and swap memory sizes in kibibytes)
- MemoryPolicy or MemoryThresholds (minimum available memory percentage and basis-point bounds)
- Target path or `os_api` memory telemetry snapshot

Outputs:
- `MemoryMetrics` telemetry snapshot
- Explicit `MemoryResult<()>` evaluation outcome (`Ok(())` or `MemoryError`)

State Dependencies:
- Explicit `MemoryState` instance passed via `&mut` or `&self` (no global mutable state)
- `os_api` policy definitions (`MemoryPolicy`) and Linux `/proc/meminfo` or `os_api` telemetry

Error Conditions:
- `MemoryError::IoError`: reading or accessing memory telemetry source failed
- `MemoryError::InvalidFormat`: malformed data, missing required field, or zero `MemTotal`
- `MemoryError::ThresholdViolation`: available memory fell below configured policy threshold

Deterministic Guarantees:
- Identical inputs and explicit policy configuration produce identical telemetry evaluation results
- Bounded memory parsing without unbounded allocations, randomness, or dynamic dispatch
- Zero `unsafe` blocks (`#![forbid(unsafe_code)]`) and zero panics

Constraints:
- Offline-first operation with no network dependencies
- Only structural events (`start`, `stop`, `fail`, `recover`) are emitted at entry points