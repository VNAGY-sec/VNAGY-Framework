# VNAGY USB Control Module

Purpose: Monitor and enforce security policies on connected USB devices via the Linux sysfs virtual filesystem (`/sys/bus/usb/devices`).

Inputs:
- Sysfs directory path (default `/sys/bus/usb/devices`) and device attribute files (`idVendor`, `idProduct`, `bDeviceClass`, `serial`, `authorized`, `driver`)
- USB security policy (`UsbDevicePolicyConfig` and `os_api::UsbControlPolicy`) and strict mode flag

Outputs:
- Deterministic list of `UsbDeviceInfo` entries sorted by device identifier
- Explicit `UsbControlResult` errors (`IoError`, `ParseError`, `UnauthorizedDevice`)

State Dependencies:
- `UsbControlState` holding `UsbDevicePolicyConfig` and `strict_mode` without global mutable state

Error Conditions:
- `UnauthorizedDevice` when a device matches a blocked vendor or class under `strict_mode`
- `IoError` when sysfs traversal, bounded reads, or `authorized` writes fail after bounded retries
- `ParseError` when a symlink or invalid sysfs node violates safety invariants

Deterministic Guarantees:
- Deterministic output order sorted by device `id` without randomness or dynamic dispatch
- Bounded attribute reads, bounded device count per scan, and bounded transient I/O retries

Constraints:
- No `unsafe`, no panics in production code, no global mutable state