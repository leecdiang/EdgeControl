# Haptic feedback

EdgeControl asks AppKit for a pulse when a gesture starts, then marks changes in volume or brightness with small ticks. The interval depends on the setting in **Feedback**.

| Strength | AppKit pattern | Step size | Hardware check |
| --- | --- | ---: | --- |
| Light | `.alignment` | 4% | Try on both trackpad types |
| Standard | `.alignment` | 2% | Felt on the built-in trackpad |
| Strong | `.generic` | 2% | Check the second pulse on both trackpad types |

The [haptic engine](../EdgeControl/Feedback/HapticEngine.swift) uses timing and patterns to vary the feel. AppKit exposes no amplitude control. The [step tracker](../EdgeControl/Feedback/DetentTracker.swift) uses 0.008 hysteresis to avoid repeated ticks at a boundary.

## What to feel for

On 16 August 2026, the activation tap was easy to feel on an Apple Silicon MacBook Air running macOS 26.5.2 (Xcode 26.6). The menu-bar app had no key window. Calling `NSHapticFeedbackManager.defaultPerformer.perform(.alignment, performanceTime: .now)` triggered feedback without a [permission prompt](SECURITY_AND_PRIVACY.md#permissions).

1. Try a slow swipe at each strength. At a steady value, the ticks should stop. Reaching either endpoint should trigger one last request.
2. In Strong mode, lift immediately after the first tap. Repeat across sleep and wake. The second pulse is scheduled 12 ms later and should cancel when the gesture ends or the engine resets.
3. Repeat on an external Force Touch trackpad. Record the device, macOS version, system preferences and which taps you felt. AppKit reports no confirmation from the actuator.

## Why a tick could go missing

On 1 November 2026, a four-frame test exposed a problem in the 1.7.5 cooldown logic. A crossing during the 30 ms cooldown advanced the step counter even though the engine had skipped the request.

| Time | Value | Before the fix | After the 1.7.5 fix |
| ---: | ---: | --- | --- |
| 0 ms | 0.500 | Activation pulse | Activation pulse |
| 10 ms | 0.550 | Skipped, counter advanced | Skipped, counter unchanged |
| 40 ms | 0.551 | No pulse | Second pulse requested |
| 80 ms | 0.552 | No pulse | No duplicate |

The fix advanced the counter and cooldown together when an available backend received a request. Four [regression tests](../EdgeControlTests/HapticEngineTests.swift) covered this case, a return to the previous step, gesture end and an unavailable backend.

Since 1.7.7, the engine also keeps the latest pending value during cooldown. At slow speeds, a quarter-step of net movement can trigger feedback after 120 ms (Standard and Strong) or 180 ms (Light). A pending value expires 100 ms after movement stops. The engine drops a Strong follow-up more than 42 ms after the first request.

## Private actuator experiment

The macOS 26.5 framework scan found none of the four symbols `MTActuatorCreateFromDevice`, `MTActuatorOpen`, `MTActuatorActuate` and `MTActuatorClose`. On that system, `TrackpadActuatorBackend.isAvailable` returned false and EdgeControl used AppKit. The private backend stays disabled by default. The [hardware checklist](LOCAL_VALIDATION_REQUIRED.md) tracks the remaining device tests.
