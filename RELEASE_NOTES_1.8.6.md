Switching between Capsule, Notch and Off now keeps your gesture going. If the trackpad stops sending events, EdgeControl releases the pointer and waits for you to lift your finger before starting another adjustment.

Download the **DMG** for a manual install. Sparkle uses the signed ZIP and `appcast.xml` for updates. The app uses an ad hoc signature and hasn’t been notarized by Apple.

## What changed

- The input watchdog runs only while contacts are active and enabled. It stops on lift, disable or reset. A new frame can no longer hide a gap in callbacks.
- After a quick toggle or a change to gesture settings, queued touches and old lift events can no longer start a new gesture. EdgeControl also discards timestamps that move backward within a touch.
- The input queue gives the main actor a chance to run every eight frames. Frame order, overflow handling and cancellation stay the same.
- The display code reuses resolved DisplayServices functions. The audio path skips duplicate property queries, and the UI skips repeated error notifications and redundant capsule layout.
- The HUD cancels pending show and hide tasks when the mode changes. The capsule window closes sooner after fading out. The notch keeps its reversible spring animation.

Haptic patterns, tick spacing and gesture sensitivity are unchanged. Sparkle updates use the existing Ed25519 signing identity.

## Testing

The build passed 174 XCTest cases, eight update-feed tests and concurrent DisplayServices loader tests. The Release build includes arm64 and x86_64. Haptic feel, multi-display behavior and energy use still need testing on hardware.

[Validation record](https://github.com/leecdiang/EdgeControl/blob/main/VALIDATION_1.8.6.md) · [Code review](https://github.com/leecdiang/EdgeControl/blob/main/Docs/REVIEW_2026-11-04.md)
