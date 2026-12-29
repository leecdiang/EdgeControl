# Security and privacy

## Runtime data flow

Touch contacts are processed in memory and reduced to identifier, normalized coordinates, timestamp, and phase. Release builds do not persist or transmit traces. Debug builds can print normalized values and an opt-in raw ABI dump for local hardware tuning. Both Swift and C diagnostics are compile-gated by `EDGE_DEBUG_LOGGING`; the Release configuration excludes them.

The [typing guard](../EdgeControl/System/RecentKeyboardActivityGuard.swift) asks Quartz how long ago a key went down. It receives no key codes or text and stores no typing history. Turning off the master switch stops these queries.

## Updates

EdgeControl works without an account and sends no analytics or touch data. Sparkle checks GitHub for updates and downloads new builds. Automatic checks start enabled. In **Settings → General**, switch off **Automatic updates** or use **Check now** for a manual check.

## Permissions

The app has an empty entitlement file and declares no TCC usage descriptions. The 1.3.0 baseline ran without prompts for Accessibility, Input Monitoring, Screen Recording or Full Disk Access. Confirm prompt behavior on a clean account for each target macOS version and record the OS, build and hardware.

## Private macOS interfaces

The [C bridge](../EdgeControl/PrivateFrameworks/ECPrivateAPIBridge.c) looks up private frameworks and symbols at runtime. A missing symbol leaves the corresponding feature unavailable. A change to the memory layout or calling convention can still break a function that loads successfully.

The private haptic backend is disabled unless the local process environment explicitly sets `EDGE_ENABLE_UNVALIDATED_PRIVATE_HAPTIC=1`. Do not ship with that override until its signatures, lifetime, and pattern values are corrected and validated.
