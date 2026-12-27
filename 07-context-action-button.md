# Context Action Button

🎬 [Video](VIDEO_7)

One button that changes with what the player stands next to: Open on a door, Use on a vending machine,
Pick up on a chest. Hidden when nothing is in range.

- **Context Action component:** add it to the actor, set the label, icon, `Range` and hold time.
  Events `On Used(User)` and `On Focus Changed(bFocused)` (for outlines), `Set Action Enabled`.
- Or from any Blueprint: `Show Context Action(Source, Action, OnUsed)` / `Hide Context Action(Source)`.
- `Pick Mode`: Nearest, or Camera Facing (within `Max Facing Angle`). No flicker between two things side
  by side.
- Per-thing hold-to-use, with a ring that fills and drains.
- `Placement`: Fixed (a HUD spot, editable in the layout editor) or Over Object (floats over the thing).

**Events:** `On Action Used(Source, Label)` · `On Action Changed(Source, Label)` (Source None = hidden).
**Functions:** `Use Action` (for a key or gamepad button) · `Cancel Hold` · `Is Action Shown` ·
`Get Action Source` · `Get Shown Action`.
