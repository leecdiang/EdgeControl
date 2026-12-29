# How EdgeControl handles a swipe

Slide onto the left edge and move up. The trackpad sends a contact, the recognizer decides whether the motion qualifies, then EdgeControl reads the current volume. Only then does the pointer stop moving.

[Gesture thresholds](GestureTuning.md) · [Haptic timing](HapticValidation.md) · [Privacy](SECURITY_AND_PRIVACY.md) · [1.8.6 review](REVIEW_2026-11-04.md)

## From the trackpad to the main actor

| Step | Code | What crosses the boundary |
| --- | --- | --- |
| Read a contact | [C bridge](../EdgeControl/PrivateFrameworks/ECPrivateAPIBridge.c) | Contact ID, normalized X/Y and raw state. The bridge owns the private callback ABI and contact layout. |
| Copy a frame | [TrackpadManager](../EdgeControl/Input/TrackpadManager.swift) | Swift values copied before the callback returns. A serial queue protects the mutable frame and handler state. |
| Queue the event | [TouchFrameMailbox](../EdgeControl/Input/TouchModels.swift) | Up to 32 frames in order. A single consumer yields every eight frames. |
| Recognize a gesture | [GestureEngine](../EdgeControl/Gesture/GestureEngine.swift) | A `TouchFrame` goes in and `EdgeGestureEvent` values come out. The recognizer depends only on Foundation. |
| Start control | [EdgeControlAppModel](../EdgeControl/App/EdgeControlAppModel.swift) | On `.began`, the main actor reads the assigned controller’s current value and starts a session. |

The callback may run on any thread. `TrackpadManager` uses `@unchecked Sendable`, copies the contact data synchronously and serializes access to the Swift state. During shutdown the bridge stops new callbacks, unregisters the handler and waits for calls in progress.

<details>
<summary>How the app selects a trackpad</summary>

Automatic calls `MTDeviceCreateDefault`. Built-in first checks that device, then enumerates the others if needed. External selects the first non-built-in device with a landscape sensor surface. The shape check excludes a known portrait-shaped Magic Mouse surface. If no device qualifies, the menu reports the selected input as unavailable.

The bridge resolves `MTDeviceCreateList`, `MTDeviceIsBuiltIn` and `MTDeviceGetSensorSurfaceDimensions` at runtime. The device list stays alive while the bridge uses an enumerated device. The 96-byte contact layout was checked on macOS 26.5 arm64. Recheck both layout and surface classification on each new hardware and OS combination.

</details>

## Which touches count

The first contact must start inside an entry strip. A touch that starts in the middle stays ineligible even if it later reaches an edge. A second finger blocks recognition until all fingers lift.

During the first 450 ms, the finger must stay in the outer 3% of the pad, move vertically by at least 1.5% of the pad height and keep at least 80% of its vertical path in one direction. Once control starts, the usable strip widens to 8%. Crossing the activation baseline in the opposite direction by more than 0.5% cancels the gesture, even if the crossing took several small steps.

[RecentKeyboardActivityGuard](../EdgeControl/System/RecentKeyboardActivityGuard.swift) asks CoreGraphics how long ago the last key went down. The recognizer receives a Boolean. Recent typing can block a new gesture or a candidate. An active gesture continues. [Touch protection](GestureTuning.md#independent-adjustment-speed-and-false-touch-protection) sets both the typing interval and the entry widths.

## What stays fixed during a gesture

[ContinuousValueMapper](../EdgeControl/Actions/ContinuousValueMapper.swift) adds the total vertical movement, multiplied by the gain, to the initial value. The session keeps its starting speed setting. A successful start freezes the pointer and requests one haptic tick.

- [Volume](../EdgeControl/Actions/VolumeController.swift) keeps the output device, writable channels and initial channel ratios. If the device lacks a master control, the loudest channel sets the reference level. All reads must succeed and return finite values. A partial write failure triggers a rollback attempt.
- [Brightness](../EdgeControl/Display/DisplayBrightnessController.swift) prefers a built-in display. The [built-in backend](../EdgeControl/Display/BuiltInDisplayBackend.swift) keeps the previous display ID if enumeration fails, and clears it when a successful query finds only external screens. It reuses the DisplayServices entry points after a successful lookup and retries failed lookups.
- [External DDC](../EdgeControl/Display/ExternalDDCBackend.swift) is optional. If enabled and eligible, it uses the monitor that answered the initial VCP `0x10` read. An active gesture never switches to another monitor.

## When a callback goes missing

Frame age uses system uptime at receipt. Device timestamps are checked separately. A timestamp may repeat, but moving backward within the same contact cancels control.

| Event | Recovery |
| --- | --- |
| Mailbox overflow or a frame older than 150 ms | End control and wait for a fresh lift. |
| At least 750 ms without a callback during a live touch | Cancel the gesture and restore the pointer. A returning frame checks the gap before it overwrites the last receipt time. |
| Master switch changes or an input rule changes | Discard queued contacts from before the change. An old lift cannot clear the new guard. |
| Display configuration or DDC setting changes | End brightness control before refreshing the backends. A volume gesture can continue. |
| Wake or manual **Rescan** | Reset the session and recognizer, refresh devices and reopen the input bridge. |

The watchdog runs only while enabled contacts are live. It stops on lift or reset. Yielding between batches gives the main actor a chance to handle setting changes. A synchronous hardware call can still occupy the main thread until it returns.

## What the user sees and feels

[HapticEngine](../EdgeControl/Feedback/HapticEngine.swift) uses AppKit by default. [DetentTracker](../EdgeControl/Feedback/DetentTracker.swift) handles step crossings. The latest movement can trigger a deferred tick after cooldown. Ending a gesture, disabling feedback or waking cancels pending feedback. Volume and brightness still work if haptics or [pointer control](../EdgeControl/System/CursorController.swift) are unavailable.

[HUDController](../EdgeControl/UI/HUDController.swift) reuses a click-through, nonactivating panel and updates its SwiftUI model. Brightness follows the target display. Volume uses the screen under the pointer when control starts. Switching among Capsule, Notch and Off preserves the gesture. A preview never writes to a device.

<details>
<summary>Placement, timing and appearance</summary>

The capsule is 144 × 40 pt and expands to 212 × 40 pt for errors. The notch uses the safe top inset and the two auxiliary areas. When there is room, each wing extends 88 pt past the cutout. Without usable cutout geometry, the HUD falls back to a capsule near the top of the visible frame.

Ordinary messages stay for 650 ms and errors for 1.5 s. After dismissal, capsule and reduced-motion windows close after 160 ms. The reversible notch animation gets 650 ms. The capsule clips the AppKit blur and SwiftUI layers to the same shape. Reduce Transparency uses a solid background.

</details>

The [304-point menu](../EdgeControl/UI/MenuBarMenuView.swift) and [Settings](../EdgeControl/UI/SettingsView.swift) share [AppSettings](../EdgeControl/Settings/AppSettings.swift). **Gestures**, **Feedback** and **General** occupy a single reusable window. Sparkle stores the automatic-update preference.

[Hardware checks](LOCAL_VALIDATION_REQUIRED.md) · [Design notes for versions 1.7.6 through 1.8.2](https://github.com/leecdiang/EdgeControl/blob/c69447a7550601f0496b4faf619a46947a983a25/Docs/ARCHITECTURE.md#176-input-and-settings-lifecycle)
