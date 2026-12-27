# Look Drag Zone

🎬 [Video](VIDEO_4)

Invisible "drag anywhere to turn the camera" surface. Sends the movement since the last frame, with no
center and no radius. Drop it over the area that should drag (e.g. the right half of the screen).

| Property | Meaning |
|---|---|
| `Sensitivity` | Value sent for a drag across the full screen height. Default 50, so the same swipe turns the same amount on any resolution. `Set Sensitivity` at runtime for a settings slider. |
| `Fling Decay Time` | Seconds the camera keeps turning after a fast release. Default 0.01, `0` = off. |
| Injection block | Same as the Joystick. `Invert Alt Input` is the usual "invert look" toggle. |

**Events:** `On Delta(Delta)` (every frame while dragging or flinging, plus one final zero) · `On Press` /
`On Release`. **Functions:** `Get Current Delta` · `Cancel Drag`.
