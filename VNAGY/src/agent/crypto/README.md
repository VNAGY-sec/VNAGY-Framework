# crypto

Purpose:
Provides ChaCha20-Poly1305 AEAD encryption and decryption, BLAKE3 key derivation, deterministic nonces, replay checks, and zeroized key handling[cite: 189, 192].

Inputs:
* `SecureMasterKey` and non-empty `context_seed` byte slice for key derivation[cite: 192]
* `device_id` (`u32`), `sequence_number` (`u64`), plaintext byte slice (`MIN_DATA_LENGTH..=MAX_PLAINTEXT_LENGTH`), and `CryptoState`[cite: 192, 194, 195]
* `CryptoPayload` (`ciphertext`, `nonce`, `sequence_number`) and `HardwareSoftwareCryptoContext` for verification[cite: 192, 195]

Outputs:
* `CryptoResult<SecureMasterKey>`, `CryptoResult<(Vec<u8>, [u8; 12])>`, `CryptoResult<Vec<u8>>`, and `CryptoResult<(Vec<u8>, CryptoState)>`[cite: 191, 192, 194]

State Dependencies:
* Explicit caller-owned `CryptoState` (`signal`, `operation_count`, `last_sequence_number`) and `HardwareSoftwareCryptoContext`; no global mutable state[cite: 192, 194]

Error Conditions:
* `InvalidInput` on empty seed, zero `device_id`, empty/oversized buffers, or `getrandom` failure[cite: 191, 192, 195]
* `VerificationFailed` on AEAD authentication failure, invalid nonce, or plaintext shorter than `MIN_DATA_LENGTH`[cite: 191, 192, 195]
* `ReplayDetected` when `sequence_number <= state.last_sequence_number`[cite: 191, 192, 194, 195]
* `MemoryLockFailed` when `mlock` fails on Linux[cite: 191, 192]
* `NonceExhausted` when `sequence_number == u64::MAX`[cite: 191, 192]

Deterministic Guarantees:
* Identical inputs produce identical keys, nonces, ciphertexts, plaintexts, and `CryptoState` transitions without randomness in verification or hidden state[cite: 192, 194]

Constraints:
* No network access, no dynamic dispatch or runtime code execution, explicit size bounds (`MAX_PLAINTEXT_LENGTH`, `MAX_CIPHERTEXT_LENGTH`), and zeroization of sensitive key material[cite: 189, 192, 195]