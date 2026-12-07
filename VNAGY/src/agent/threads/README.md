# Threads Module

Purpose: Monitor active process threads and task execution states from virtual filesystems such as `/proc/[pid]/task`.

Inputs:
- Process identifier (`pid: u32`) and task directory path
- Thread monitoring policy (`ThreadPolicyConfig` and `os_api::ThreadsPolicy`)

Outputs:
- Deterministic list of `ThreadInfo` records (`tid`, `pid`, `comm`, `state`)
- Explicit `ThreadsResult` errors (`IoError`, `ParseError`, `ProcessNotFound`)

State Dependencies:
- `ThreadsState` holding `ThreadPolicyConfig` without global mutable state

Error Conditions:
- `ProcessNotFound` when the target task directory does not exist
- `IoError` when directory traversal or bounded file reads fail after bounded retries
- `ParseError` when `status` lacks a valid `State:` field

Deterministic Guarantees:
- Sorted deterministic output order by `tid` without randomness or dynamic dispatch
- Bounded reads and bounded task entry count per scan

Constraints:
- No `unsafe`, no panics in production code, no global mutable state