# `cpu-analysis` — VNAGY CPU Analysis Subsystem

A deterministic Rust module for evaluating processor load and tracking accumulated stress (leaky-bucket model) in basis points (`0..=10000`) based on telemetry and policy definitions from `os_api`[cite: 384, 385, 386, 388, 390].

## Overview and Safety Guarantees

The module enforces strict safety and documentation rules[cite: 388, 389]:
* `#![forbid(unsafe_code)]` in both the library (`src/lib.rs`) and binary entry point (`src/main.rs`)[cite: 388, 389].
* `#![warn(missing_docs)]` for public types, functions, and fields[cite: 388, 389].
* Deterministic saturating integer arithmetic (`saturating_add`, `saturating_sub`, `saturating_mul`) for stress tracking in basis points (`0..=10000`)[cite: 390].

## Module Structure

* **`Cargo.toml`**: Defines the `cpu-analysis` library (`src/lib.rs`) and binary target (`src/main.rs`) depending on local `os_api` (`../../integration/os_api`) and `thiserror`[cite: 386].
* **`src/lib.rs`**: Public module interface re-exporting `CpuModuleError`, `CpuModuleResult`, `CpuState`, `evaluate_cpu_telemetry`, and `CpuSignal`[cite: 388].
* **`src/types.rs`**: Defines `CpuSignal` (`Normal`, `Warning`, `Critical`)[cite: 391].
* **`src/errors.rs`**: Defines `CpuModuleError` (`TelemetryUnavailable`, `PolicyViolation`, `ParsingFailed`) and `CpuModuleResult<T>`[cite: 387].
* **`src/state.rs`**: Implements `CpuState`, basis-point load derivation (`derive_usage_basis_points`), leaky-bucket stress updates (`compute_next_stress_basis_points`), signal classification (`classify_stress_signal`), `evaluate_cpu_telemetry`, and unit tests[cite: 390].
* **`src/main.rs`**: Minimal local runner that loads `CpuPolicy::default_strict()`, reads telemetry via `os_api::get_cpu_telemetry()`, runs a single evaluation cycle, updates `CpuState`, and prints the output[cite: 385, 389].

## How Evaluation Works

1. **Policy and Telemetry Validation (`evaluate_cpu_telemetry`)**:
   * Calls `policy.validate()`; invalid policy parameters return `CpuModuleError::PolicyViolation`[cite: 385, 390].
   * Verifies `telemetry.core_count > 0`; otherwise returns `CpuModuleError::TelemetryUnavailable`[cite: 390].
   * Verifies `telemetry.load_1m` is finite and non-negative (`is_finite()` and `>= 0.0`); otherwise returns `CpuModuleError::ParsingFailed`[cite: 390].
2. **Load Derivation in Basis Points (`0..=10000`)**:
   * Normalizes `load_1m` across logical cores (`core_count.max(1)`) into a bounded `0..=10_000` basis-point range[cite: 390].
3. **Leaky-Bucket Stress and Signal Classification**:
   * When derived usage is `<= policy.warning_basis_points`, stress decays by `policy.stress_decay_basis_points` (using `saturating_sub`)[cite: 385, 390].
   * When derived usage exceeds `policy.warning_basis_points`, excess load scales into a basis-point increment added to current stress up to `10_000`[cite: 390].
   * Resulting stress is classified against `policy.stress_critical_basis_points` (`CpuSignal::Critical`) and `policy.stress_warning_basis_points` (`CpuSignal::Warning`), defaulting to `CpuSignal::Normal`[cite: 385, 390, 391].

## Usage

Run unit tests:

```bash
cargo test