# Joystick

🎬 [Video](VIDEO_2)

Analog stick. A touch sets the origin, the distance from it (clamped to the radius) becomes a 0-1
magnitude, and letting go eases the value back to zero.

**Placing one:** drop a **Joystick** into the Designer and size it. That size is the touch radius unless
`Interaction Radius` says otherwise. Children get a role:

| Role | Count | Behavior |
|---|---|---|
| `Background` | any | Static art at its own size, centered. |
| `Handle` | one | Follows the finger. None = nothing moves (input still works). |
| `RingMarker` | any | Art pinned to a ring's outer edge at a fixed angle, e.g. a "Sprint" icon. |

| Property | Meaning |
|---|---|
| `Axis Mode` | `Full2D` / `XOnly` / `YOnly`. |
| `Dead Zone Percent` | Inner part (0-0.9) that outputs zero. Default 0.15. |
| `Sensitivity` | `Linear` / `Exponential` / `Inverted` / `Custom` (`Sensitivity Curve`). |
| `Snap To Direction` | Rounds the output to the nearest of 8 directions. |
| `Momentum Decay Time` | Seconds to ease back to zero after release. Default 0.15, `0` = instant stop. |
| `Lock Joystick` | `true` (default): fixed center. `false`: floating, the first touch inside the widget becomes the center. |
| `Interaction Radius` | `0` = use the widget's size. Bigger for a floating stick with a large touch zone. |
| `Handle Smoothing` | Seconds the drawn handle takes to catch up (default 0.03, `0` = off). Visual only, the output never sees it. |
| `Rings` | Zones that turn the stick into walk / jog / sprint bands. Radii go up to 300 %, so a Sprint ring can sit past the art. Each ring has its own behavior and `Fire Once` / `Continuous` mode. |
| `Haptic On Press / Ring Reached / Release` | Pulse per event (`None` to skip). Ring reached fires outward only. Plus `Haptic Strength`. |

**Events:** `On Input(Value, RingIndex)` · `On Ring Change(OldRing, NewRing)` · `On Press` / `On Release` ·
`On Ring0Reached` … `On Ring4Reached`.

**Functions:** `Get Input Value` · `Get Current Ring` · `Reset To Center`.
