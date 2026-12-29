# Tuning edge gestures

The measurements below come from one MacBook Air. The current settings are in [AppSettings.swift](../EdgeControl/Settings/AppSettings.swift) and [EdgeGestureTypes.swift](../EdgeControl/Gesture/EdgeGestureTypes.swift).

## Test machine

- MacBook Air, Apple Silicon (arm64)
- macOS 26.5.2
- Xcode 26.6, Swift 6.3.3

## Current values

The traces showed where fingers first touched the pad. The 450 ms deadline, 3% pre-activation corridor and 0.80 directionality threshold came later, to filter out ordinary swipes. Try those three settings on several trackpad sizes using the [hardware checklist](LOCAL_VALIDATION_REQUIRED.md).

| Parameter | Standard value | Source | Why |
| --- | ---: | --- | --- |
| `leftEntryStripWidth` | 0.008 | `EdgeGestureTypes.swift` | Deliberate left-edge births measured x ≈ 0.0–0.0018; resting-palm births during typing measured x ≈ 0.007–0.010. |
| `rightEntryStripWidth` | 0.015 | `EdgeGestureTypes.swift` | Right-edge births measured x ≈ 0.985–1.0, so the right strip remains wider. |
| `entryCorridor` | 0.03 | `EdgeGestureTypes.swift` | Before activation, remaining within 3% of the edge prevents a horizontal swipe from moving inward and becoming eligible later. |
| `controlCorridor` | 0.08 | `EdgeGestureTypes.swift` | After activation, 8% preserves comfortable vertical control; leaving it cancels the session. |
| `minimumInwardTravel` | 0.0 | `EdgeGestureTypes.swift` | See "Inward travel" below. |
| `outwardRejectionTravel` | 0.004 | `EdgeGestureTypes.swift` | The [recognizer](../EdgeControl/Gesture/GestureEngine.swift) rejects movement toward the outside edge by more than 0.4% of the pad width from the starting point. |
| `minimumVerticalMove` | 0.015 | `EdgeGestureTypes.swift` | 1.5% of trackpad height must be covered within the entry deadline for activation ("obvious vertical motion"). |
| `directionalityRatio` | 0.80 | `EdgeGestureTypes.swift` | At least 80% of the pre-activation vertical path must remain in one direction; deliberate traces measured about 0.9+, palm jitter about 0.5–0.6. |
| `entryTimeout` | 0.450 s | `EdgeGestureTypes.swift` | See "Entry deadline" below. |
| Active reversal deadband | 0.005 | `GestureEngine.swift` | Opposite-side displacement beyond 0.5% cancels against the committed activation direction; smaller baseline noise is tolerated. |

## Independent adjustment speed and false-touch protection

Speed changes the gain once a gesture starts. EdgeControl keeps the selected multiplier for that gesture. The presets are Precise (`0.50×`), Standard (`0.70×`) and Fast (`0.95×`). Older sensitivity values map to the nearest preset, with cutoffs at `0.600` and `0.825`.

Touch protection sets the pause after typing and the width of each starting area.

| Profile | Typing window | Left strip | Right strip |
| --- | ---: | ---: | ---: |
| Strong | 600ms | 0.006 | 0.012 |
| Standard | 350ms | 0.008 | 0.015 |
| Light | 200ms | 0.010 | 0.019 |

Recent typing can block a new touch until all fingers lift. Typing during an active adjustment lets it continue. Changing touch protection while a finger is down ends that gesture. The profiles use the same movement thresholds. To tune them, count both accidental activations and missed swipes on each device.

## Inward travel (0.008 → 0.0)

Early builds required 0.8% inward travel before vertical movement counted. In the traces, the sensor often reported a constant x of 0.0 on the left or 1.0 on the right. The largest inward movement was just 0.11%. Several left-edge swipes timed out at 250 ms with zero reported inward movement.

The recognizer now checks four things.

1. The first contact falls inside the left or right entry strip.
2. The finger stays within 3% of the edge until activation.
3. Outward motion from the starting point stays within 0.4% of the pad width.
4. Within 450 ms, the finger moves vertically by 1.5% of the pad height, with at least 80% of its vertical travel in one direction.

In the live test, a finger that started inside the pad and then moved to the edge only moved the pointer. The same contact stayed ineligible until lift.

## Entry deadline (250 → 350 → 600 → 800 → 450 ms)

Sequential tuning from live traces of natural slide-ins:

- 250 ms rejected gestures whose vertical push started at 256–331 ms.
- 350 ms recovered 288–331 ms cases but still rejected a 620 ms dwell-then-push.
- 600 ms rejected a 620 ms dwell (the finger rested at the edge before pushing).
- 800 ms accepted the observed dwell-then-push pattern (real vertical motion started ~620 ms after birth, then covered 40% of the height decisively).
- 450 ms accepted the 256–331 ms swipes and filtered out the 620 ms pause.

The deadline applies only to the start of a gesture. Once the adjustment begins, it can continue for as long as the finger stays in the active area.

## Candidate and active corridors

The candidate and active phases deliberately use different widths. A candidate that goes beyond 3% is terminally rejected until lift, preventing an ordinary inward/horizontal swipe from later turning vertical. After activation, the wider 8% corridor remains available for comfortable adjustment. Synthetic tests cover both rejection at 3.1% and continued Active operation at 6%.

## Distinguishing a swipe from jitter (0.75 → 0.80)

The reference traces separated palm jitter (~0.5–0.6) from deliberate slides (~0.9+) cleanly. Raising the threshold to 0.80 also rejects a borderline 0.75 oscillating path. This requirement applies only before activation; deliberate fine adjustment remains available after the session is Active.

## Active zero-cross cancellation

After an upward start, you can lower the value again by sliding back toward the starting height. Moving more than 0.5% of the pad height below that baseline cancels the gesture. The same rule works in reverse for a downward start. Measuring from the baseline catches a reversal even when each individual step is tiny.

## Haptic feedback

- Light feedback ticks every 4%. Standard and Strong tick every 2% (50 steps across the full range). See [haptic tests](HapticValidation.md).
- Hysteresis 0.008 prevents re-crossing the same boundary from micro-jitter.
- Pulse cooldown 30 ms: preserves denser 2% feedback at normal swipe speed while rate-limiting very fast movement.

## Value mapping

[ContinuousValueMapper](../EdgeControl/Actions/ContinuousValueMapper.swift) computes `initialValue + deltaY × 2.0 × speedMultiplier` and clamps the result to [0, 1]. At Standard speed, moving through half the trackpad height changes the value by up to 70 percentage points.

In the original hardware test, a gain of 1.15 covered about 55% of the range from the midpoint. Diang reported “滑到最低后不是 0”. With a gain of 2.0, one downward swipe reached 0.000 (screen black) and an upward swipe reached 1.000.

## Polarity (y-axis)

On the test Mac, y = 0 was the bottom of the trackpad. One upward swipe raised the volume from 30 to 59. Swiping down lowered it again. Repeat this check when adding a new trackpad or macOS version.
