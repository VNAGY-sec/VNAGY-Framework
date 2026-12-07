# Kernel Control Module

Purpose:
Deterministically evaluate and enforce live Linux kernel security parameters under VNAGY policies without dynamic dispatch or global mutable state.

Inputs:
- `SystemPolicyBundle` and `KernelControlPolicy` from `os_api`
- `KernelParameter` definitions (`name`, `sysctl_path`, `expected_value`, `required_state`)
- Live parameter values from `/proc/sys` or explicit slice inputs

Outputs:
- `KernelParameterReport` records (`parameter_name`, `current_value`, `is_compliant`, `event_kind`)
- `KernelControlError` variants distinguishing transient I/O errors from policy and format violations

State Dependencies:
- Explicit `KernelPolicy` and `KernelState` instances passed by mutable or shared reference (`&mut` / `&`)
- Read-only access to `/proc/sys` virtual filesystem entries

Error Conditions:
- `InputOutputError` (transient I/O interruption, resource unavailability, or read failure)
- `InvalidParameterFormatError` (empty/malformed parameter name, path, value, or oversize input)
- `PolicyViolationError` (live parameter violates required value under strict enforcement)
- `ParameterNotFoundError` (parameter identifier missing from active policy)

Deterministic Guarantees:
- Identical inputs and system states produce identical outputs and error variants without randomness or dynamic allocation loops.
- Bounded buffer reads (`MAX_SYSCTL_BYTES`) and explicit `EINTR` handling prevent panics and unbounded memory growth.

Constraints:
- No `unsafe` code, no global mutable state, no dynamic dispatch, and no heap allocations inside hot evaluation paths.
- Compatible with Linux (`glibc` and `musl`), Yocto read-only rootfs, and constrained stacks.