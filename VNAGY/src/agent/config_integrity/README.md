# config_integrity

Purpose:
Verify configuration file and digest integrity deterministically against reference digests using `os_api` policies and `hash_verification` streaming digests.

Inputs:
- `ConfigState` snapshot
- `ConfigIntegrityPolicy` configuration
- `ConfigRecord` or target file path with expected hexadecimal digests and optional byte limit

Outputs:
- `ConfigOutcome` (`Valid` or `Corrupted`) and updated immutable `ConfigState`
- `ConfigResult` with explicit `ConfigError` variants on validation, policy, size, or verification failure

State Dependencies:
- `os_api::ConfigIntegrityPolicy` and `os_api::file_info` metadata/bounded read interface
- `hash_verification` single-pass streaming digest functions and `HashAlgorithm`

Error Conditions:
- `ConfigError::InvalidInput`: empty or invalid record identifier, non-hex or wrong-length digest, or zero byte limit
- `ConfigError::InvalidPolicy`: checksum length below 64 hex characters, odd checksum length, or unsupported multi-hash length
- `ConfigError::SizeLimitExceeded`: target file size exceeds the configured byte limit
- `ConfigError::VerificationFailed`: file metadata read, non-regular/symlink check, or digest stream computation failed

Deterministic Guarantees:
- Identical inputs produce identical outcomes, error variants, and `ConfigState` transitions without randomness or global mutable state
- Digest comparison executes in constant time over decoded bytes and sensitive byte buffers are zeroized after use

Constraints:
- No `unsafe` code, no dynamic dispatch, no hidden fallbacks, and no network access
- No cryptographic primitive reimplementation outside `hash_verification`