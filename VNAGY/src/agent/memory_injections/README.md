# Memory Injections Module

Purpose: Detect memory mapping anomalies and injection indicators from Linux process memory maps deterministically.

## Inputs
- Memory map byte stream or path (default `/proc/self/maps`) bounded by configured byte and line limits.
- Explicit `MemoryInjectionState` configuration (`strict_halt`, maximum line limit).

## Outputs
- Structured `InjectionReport` entries and explicit `MemoryInjectionResult` values.

## State Dependencies
- Explicit `MemoryInjectionState` instance passed via `&self` or `&mut self`; no global mutable state.

## Error Conditions
- `MemoryInjectionError::IoError` for bounded read or I/O failures.
- `MemoryInjectionError::InvalidConfiguration` for malformed memory map entries or invalid limits.
- `MemoryInjectionError::AnomalyDetected` when `strict_halt` is enabled and an injection anomaly is found.

## Deterministic Guarantees
- Identical inputs produce identical outputs without randomness, dynamic dispatch, or `unsafe` code.

## Constraints
- Offline-first Linux and Yocto compatible; bounded memory usage; minimal structural logging (`start`, `stop`, `fail`, `recover`).