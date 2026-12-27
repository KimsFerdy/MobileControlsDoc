# Combo Controller

🎬 [Video](VIDEO_5)

Invisible widget that watches sequences of Touch Buttons already on screen (`Dodge → Fire`) and fires
when one is done. The watched buttons stay normal buttons.

- Add entries to `Combos`: a `Combo Name` and an ordered `Sequence` of buttons, picked in the Designer.
  The same button can show up in many combos or many controllers.
- `Combo Window Ms` (default 600): max gap between presses before the attempt resets.
- `Combo Activation Threshold Ms` (default 300): when a short combo is the start of a longer one
  (`Jab` = Fire, `Flurry` = Fire Fire Fire), the short one waits this long for the next press. Any press
  that carries on the longer combo restarts the wait. `0` = fire the shortest match right away.
- A button set to `Input` or `EnhancedInputAction` is followed through its real key or action, so a
  keyboard or gamepad press counts too, with no double counting.

**Events:** `On Combo Reached(ComboName, PressedKeys)` · `On Combo Canceled(PressedKeys)` ·
`On Combo Progress(PressedKeys)` · `On Combo End`. Haptic: Success on reached.
