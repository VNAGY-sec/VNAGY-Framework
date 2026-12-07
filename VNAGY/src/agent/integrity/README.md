# integrity

Purpose: Deterministic cryptographic integrity verification of files and monitored assets.

Inputs:
- `path_str: &str`
- `algorithm: IntegrityAlgorithm`
- `asset: &MonitoredAsset`
- `mode: StrictnessMode`
- `hash: &str`
- `info: &FileInfo`
- `policy: IntegrityPolicy`
- `strict_mode: bool`

Outputs:
- `IntegrityResult<String>`
- `IntegrityResult<MultiHashDigest>`
- `IntegrityResult<VerificationReport>`
- `IntegrityResult<FileInfo>`
- `IntegrityResult<()>`
- `bool`
- `IntegrityState`
- `&IntegrityPolicy`

State Dependencies:
- `IntegrityState` (`policy`, `strict_mode`)
- `hash_verification` (`compute_file_hash_stream`, `compute_multi_hash_stream`, `HashAlgorithm`, `MultiHashDigest`)
- `os_api` (`get_file_metadata`)

Error Conditions:
- `IntegrityError::AssetAccessError`
- `IntegrityError::VerificationFailure`
- `IntegrityError::BaselineViolation`
- `IntegrityError::AssetNotFound`

Deterministic Guarantees:
- Identical inputs and state produce identical outputs and error variants.
- Digest comparisons execute in constant time.
- Asset stream reads enforce an explicit maximum byte size limit.

Constraints:
- `#![forbid(unsafe_code)]`
- No global mutable state.
- No dynamic dispatch or runtime code generation.