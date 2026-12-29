# Security and privacy

## Runtime data flow

Touch contacts are processed in memory and reduced to identifier, normalized coordinates, timestamp, and phase. Release builds do not persist or transmit traces. Debug builds can print normalized values and an opt-in raw ABI dump for local hardware tuning. Both Swift and C diagnostics are compile-gated by `EDGE_DEBUG_LOGGING`; the Release configuration excludes them.

The recent-typing guard asks Quartz only for the elapsed time since the last key-down event, and does not query while EdgeControl's master switch is off. It installs no event tap or global monitor, never receives a key code or text value, and stores no keyboard activity. This design still requires a clean-account check on each target macOS version to confirm that no TCC prompt appears.

## Updates

EdgeControl works without an account and sends no analytics or touch data. Sparkle checks GitHub for updates and downloads new builds. Automatic checks start enabled. In **Settings → General**, switch off **Automatic updates** or use **Check now** for a manual check.

## Permissions

The app has an empty entitlement file and declares no TCC usage descriptions. The 1.3.0 baseline ran without prompts for Accessibility, Input Monitoring, Screen Recording or Full Disk Access. Confirm prompt behavior on a clean account for each target macOS version and record the OS, build and hardware.

## Private macOS interfaces

Private frameworks are not hard-linked. Dynamic lookup protects startup when frameworks or symbols are absent, but it does not guarantee ABI compatibility when a symbol exists. The C bridge is the trust boundary for raw memory and function-pointer calls.

The private haptic backend is disabled unless the local process environment explicitly sets `EDGE_ENABLE_UNVALIDATED_PRIVATE_HAPTIC=1`. Do not ship with that override until its signatures, lifetime, and pattern values are corrected and validated.
