# resiliency

Purpose:
Deterministic offline store-and-forward telemetry buffering within explicit capacity bounds.

Inputs:
- `buffer_dir` (`PathBuf`)
- `ResiliencyPolicyConfig` or `os_api::ResiliencyPolicy`
- `BufferedTelemetryItem` (`id`, `payload`)
- `online_transport_ok` (`bool`) and offline state flag

Outputs:
- `ResiliencyResult<()>` for dispatch and item push operations
- `ResiliencyResult<Option<BufferedTelemetryItem>>` for bounded item pop operations
- `ResiliencyResult<usize>` for flushed item count

State Dependencies:
- Explicit `ResiliencyState` instance passed via `&self` or `&mut self` (no global mutable state)
- Target local buffer directory on filesystem

Error Conditions:
- `ResiliencyError::IoError` on filesystem read, write, metadata, or removal failures
- `ResiliencyError::CapacityExceeded` when incoming payload exceeds remaining capacity
- `ResiliencyError::StateError` on invalid item ID, symlink rejection, or invalid state transition

Deterministic Guarantees:
- Identical inputs and filesystem state produce identical outputs and error variants
- Zero panics, zero `unsafe` blocks, and bounded integer arithmetic

Constraints:
- No network access inside module logic
- No dynamic dispatch or background thread spawning inside module logic
- No silent fallbacks (`unwrap_or`, `unwrap_or_default`)