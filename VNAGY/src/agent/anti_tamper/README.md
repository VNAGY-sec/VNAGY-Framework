# Anti-Tamper Module (`anti_tamper`)

Purpose:
Enforces deterministic offline-first integrity and tamper verification using explicit policies and constant-time digest checks.

Inputs:
- AntiTamperState
- AntiTamperPolicy
- IntegrityRecord
- ReferenceDigests
- VerificationState

Outputs:
- TamperSignal
- AntiTamperState
- AntiTamperResult

State Dependencies:
- anti_tamper::state::AntiTamperState
- hash_verification::state::VerificationState
- os_api::policies::AntiTamperPolicy

Error Conditions:
- AntiTamperError::SignatureMismatch
- AntiTamperError::InvalidBuffer
- AntiTamperError::InvalidPolicy
- AntiTamperError::BudgetExceeded
- AntiTamperError::TelemetryError

Deterministic Guarantees:
- Identical inputs produce identical TamperSignal, AntiTamperState, and AntiTamperResult values without randomness or dynamic dispatch.
- Digest verification executes in constant time with zero silent fallbacks and explicit error classification.

Constraints:
- No unsafe code blocks, no global mutable state, no dynamic loading, and no silent fallbacks.
- Operates offline-first using explicit interfaces to `os_api` and `hash_verification`.