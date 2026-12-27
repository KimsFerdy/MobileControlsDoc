# Layout editor (Layout Container)

🎬 [Video](VIDEO_10)

Player-editable HUD. A Canvas Panel subclass with control IDs, save and load, and an edit mode.

**Setup:** use a **Layout Container** as your HUD's canvas, place the controls in it, and give each one a
unique `Control ID` on its slot.

**Edit mode:** `Set Edit Mode Enabled(true)`. The player taps a control to select it and drags to move it.
`Editable Control Types` picks what can be edited. Size and opacity are Blueprint calls you bind to your
own sliders:

- `Select Control` / `Clear Selection` / `Get Selected Control`, `On Selection Changed(ControlID, Scale, Opacity)`.
- `Set Selected Scale` (0.5x to 2.0x, grows from the center) / `Set Selected Opacity` (0.2 to 1.0) and their getters.
- `Reset Layout`: back to what the designer placed.
- `Mirror Layout`: left-handed flip, keeps scale and opacity. Twice = back to normal.

| Function | What it does |
|---|---|
| `Save As Layout(SlotName, UserIndex)` / `Open Layout` / `Delete Layout` | SaveGame slots (position, scale, opacity, enabled). |
| `Get All Saved Layouts(UserIndex)` | Slot names written by `Save As Layout`, on every platform. |
| `Open Layout Asset(LayoutAsset)` / `Save As Layout Asset(TargetAsset)` | Designer-made presets as Data Assets. |
| `Override Layout(Entry)` / `Get Current Layout` | One control, or the live arrangement. |
| `Export Layout To Json` / `Import Layout From Json` | Plain JSON for sharing (a code, a server blob). Garbage is rejected without moving anything. |

An entry whose `Control ID` matches nothing is skipped. Presets are made per HUD: the shipped
`LA_MC_Default`, `LA_MC_Shooter` and `LA_MC_ActionRPG` match the demo HUD's IDs (`Move`, `Look`, `Fire`,
`Aim`, `Jump`, `Crouch`, `Reload`, `Ability`, `Dodge`, `Interact`). Bake your own with
`Save As Layout Asset`.
