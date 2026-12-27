# Touch Button

🎬 [Video](VIDEO_3)

Press, hold, long press, tap combos or several triggers on one button. Works like an Overlay: stack any
images and text inside it, they never steal the touch.

| Button Mode | Shape |
|---|---|
| `Simple` | `Simple Trigger`: `OnPress`, `OnRelease` or `Hold` (key held as long as the finger is). `Long Press Threshold Ms` fires `On Long Pressed` (0 = off). |
| `Hold` | Fires only after `Hold Threshold Ms`. `SingleShot` or `MultiShot` (`Shoot Amount`, spread across the hold or as a burst). |
| `Combo` | Tap counts (single, double, triple...), each with its own key or action. `Combo Confirm Threshold Ms` = gap between taps. |
| `Multiple` | Several triggers on one button, e.g. tap = throw, hold 800 ms = aim. |

- `Cooldown Ms` blocks new presses for every mode while it counts down.
- `Touch Padding` (default 12, up to 64) grows the touch area past the art for fat fingers.
- Haptics: press (Tap), long press (Thump), combo reached (Double), release and combo canceled (None).

**Events:** `On Pressed` / `On Released` (every mode) · `On Long Pressed` · `On Repeat(ShotIndex)` ·
`On Combo Reached(TapCount)` / `On Combo Canceled` · `On Sub Behavior Triggered(Index, BehaviorName)`.

**Functions:** `Is Pressed` · `Cancel Press` (lets go without firing release-side taps) · `Is On Cooldown` ·
`Get Cooldown Remaining Ms`.

A press gets canceled on its own when the touch is cut off: app paused or sent to the background, capture
lost, widget removed.
