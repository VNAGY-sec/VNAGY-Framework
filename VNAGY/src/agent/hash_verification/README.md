# Hash Verification Module (`hash_verification`)

Purpose:
Deterministic single-pass streaming cryptographic digest computation and manifest integrity verification.

Inputs:
- Byte slices and file paths
- ManifestEntry and StrictnessMode
- VerificationState
- HashVerificationPolicy

Outputs:
- MultiHashDigest
- VerificationReport
- VerifyResult

State Dependencies:
- hash_verification::state::VerificationState
- os_api::policies::HashVerificationPolicy
- os_api::file_info::read_file_bounded

Error Conditions:
- HashVerificationError::IoError
- HashVerificationError::InvalidFormat
- HashVerificationError::BudgetExceeded
- HashVerificationError::AssetNotFound
- HashVerificationError::HashMismatch
- HashVerificationError::InvalidPolicy

Deterministic Guarantees:
- Evaluates SHA-256, SHA3-256, and BLAKE3 in a single bounded pass without randomness or dynamic dispatch.
- Compares digests in constant time and enforces strict byte and entry budgets.

Constraints:
- No unsafe code blocks, no global mutable state, no dynamic loading, and no silent fallbacks.
- Operates offline-first with fixed chunk buffers and explicit error propagation.