# Namespaces Module

Purpose:
Deterministically inspect, parse, and validate Linux isolation namespace descriptors against a static isolation policy.

Inputs:
- NamespaceType descriptors and /proc/self/ns symlink targets.
- NamespacePolicyConfig specifying required isolated namespace types and strict halt mode.

Outputs:
- NamespaceInfo records containing namespace type, inode identifier, and normalized link target.
- NamespaceResult indicating validation pass or explicit NamespaceError.

State Dependencies:
- Explicit NamespaceState instance passed via reference or mutable reference.

Error Conditions:
- NamespaceError::IoError when reading namespace links fails.
- NamespaceError::InvalidConfiguration when link format, prefix, or inode is invalid.
- NamespaceError::IsolationViolation when required namespace isolation is missing.

Deterministic Guarantees:
- Identical inputs and policy state always produce identical outputs with no randomness or global mutable state.

Constraints:
- No unsafe code, no dynamic dispatch, no global mutable state, and structural logging only.