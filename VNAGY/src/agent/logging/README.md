# agent-logging

Purpose:
Deterministic, memory-bounded structural event buffering and formatting for VNAGY system integrity monitoring.

Inputs:
- StructuralEvent (start, stop, fail, recover), component identifier, and explicit timestamp
- Bounded buffer capacity or `os_api::policies::LoggingPolicy`

Outputs:
- Canonical single-line structural event records (`event=<kind> module=agent_logging ...`)
- Drained `LogRecord` batches and `LoggingError` variants

State Dependencies:
- Explicit `LoggingState` instance passed via `&mut` (no global mutable state)

Error Conditions:
- `LoggingError::InvalidConfiguration`: capacity is zero or exceeds `MAX_ALLOWED_CAPACITY`
- `LoggingError::InvalidInput`: empty/oversize identifier or timestamp, or forbidden control characters
- `LoggingError::BufferOverflow`: buffer reached configured capacity (backpressure signal)
- `LoggingError::IoError`: explicit output writer write or flush failure

Deterministic Guarantees:
- Identical inputs and explicit state transitions produce identical outputs without randomness
- Pre-allocated bounded buffer prevents unbounded heap growth during stress bursts
- Zero `unsafe` blocks, zero panics, and zero dynamic dispatch

Constraints:
- Only structural events (`start`, `stop`, `fail`, `recover`) are permitted; debug logs are forbidden
- Offline-first operation with explicit I/O sinks and no ambient clock or network dependencies