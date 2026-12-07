# Process Cycles Module

Purpose: Deterministic inspection of process lifecycle states and evaluation against explicit process cycle policies.

## Inputs
- Active process snapshots (`&[ProcessInfo]`)
- `ProcessCyclePolicyConfig` / `os_api::ProcessCyclesPolicy`

## Outputs
- `Vec<ProcessInfo>`
- `ProcessCycleResult<()>`

## State Dependencies
- Explicit `ProcessStateMonitor` instance (`policy`, `strict_mode`)

## Error Conditions
- `ProcessCycleError::IoError`
- `ProcessCycleError::InvalidPid`
- `ProcessCycleError::PolicyViolation`

## Deterministic Guarantees
- Identical inputs and policy configuration produce identical outputs without global mutable state or randomness.

## Constraints
- No unsafe code, no dynamic dispatch, no background threads, and no implicit fallbacks.