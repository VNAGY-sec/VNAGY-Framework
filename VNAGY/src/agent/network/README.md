# Network Module

## Purpose
Monitors network interfaces, throughput counters, promiscuous mode state, and policy compliance deterministically on Linux targets using `os_api` telemetry and policy definitions.

## Inputs
* Network interface telemetry snapshots (`NetworkTelemetry` / `NetworkInterfaceStats`) obtained from `os_api::network_info::get_network_telemetry`.
* Subsystem network policy (`os_api::NetworkPolicy`) and local interface policy (`NetworkInterfacePolicy`).
* Interface telemetry records (`name`, `ip_address`, `state_str`, `promiscuous`) passed to deterministic validation and evaluation methods.

## Outputs
* Validated `NetworkInterfaceInfo` records and `NetworkResult<()>` policy evaluation outcomes.
* Explicit `NetworkError` variants distinguishing I/O failures (`IoError`), invalid input/configuration (`InvalidConfiguration`), and security policy violations (`SecurityViolation`).
* Minimal structured lifecycle events (`start`, `stop`, `fail`, `recover`).

## State Dependencies
* Holds explicit `NetworkInterfacePolicy`, per-tick throughput limits (`max_rx_bytes_per_tick`, `max_tx_bytes_per_tick`), and strict enforcement mode (`strict_halt`) inside `NetworkState` with no global mutable state.

## Error Conditions
* `NetworkError::IoError`: Underlying OS telemetry read or platform I/O failure reported by `os_api::network_info`.
* `NetworkError::InvalidConfiguration`: Malformed input fields, empty/oversize strings, invalid IP format, or invalid policy thresholds.
* `NetworkError::SecurityViolation`: Forbidden promiscuous interface state or per-tick traffic threshold breach under active policy enforcement.

## Deterministic Guarantees
* Pure parsing and policy evaluation functions operate deterministically on identical inputs without randomness, dynamic dispatch (`dyn`), or `unsafe` blocks.
* All input lengths, string allocations, and interface counts are bounded by explicit constants.

## Constraints
* Compiled with `#![forbid(unsafe_code)]`, zero dynamic dispatch (`dyn`), zero `unwrap`/`expect`, and zero synthetic `panic!` calls in production or tests.
* Linux target required for live `/proc/net/dev` and `/sys/class/net` telemetry via `os_api`.