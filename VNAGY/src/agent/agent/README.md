# agent-core

Purpose:
Deterministic evaluation of agent payloads against policies and explicit local state transitions.

Inputs:
* `AgentPayload` (`stress_value`, `tick_id`)
* `AgentState` (`current_signal`, `stress_counter`)
* `AgentPolicy` (`max_stress_threshold`, `poll_interval_ms`)[cite: 186, 187, 205]

Outputs:
* `AgentResult<AgentState>` with updated `AgentSignal` (`Ok`, `Stress`, `Fault`) and `stress_counter`[cite: 183, 184, 186, 187]

State Dependencies:
* Explicit caller-owned `AgentState` and `AgentPolicy`; no global mutable state[cite: 184, 186]

Error Conditions:
* `InvalidPayload` on invalid policy or zero `tick_id`
* `StateTransitionError` on threshold overflow
* `PipelineFailure` for downstream bridge or cryptographic failures[cite: 183, 184]

Deterministic Guarantees:
* Identical inputs produce identical outputs without randomness, hidden state, or `unsafe` code[cite: 184, 186, 187]

Constraints:
* No network access, no dynamic execution, and no direct filesystem/USB/cryptographic implementation inside `agent-core`[cite: 184, 185, 187]