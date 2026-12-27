# Getting started

🎬 [Video](VIDEO_1)

## Install

1. Install from Fab into your engine, or drop the `MobileControls/` folder into your project's `Plugins/`.
2. Turn on **Mobile Controls** in Edit → Plugins and restart. The plugin is off by default on purpose: a
   Blueprint-only project that lists it then gets packaged with the plugin's code. Enhanced Input comes
   along automatically.

Nothing runs until a widget is placed. The only project settings are the touch visualizer ones.

## The palette

Everything sits in the **Mobile Controls** palette category: Joystick, Touch Button, Look Drag Zone,
Combo Controller, Prompt Button, Context Action Button and Layout Container. Cinematic Mode and Haptics
are Blueprint nodes, not widgets.

Ready-made art lives in `/MobileControls/Textures`: 49 white textures (joystick bases, handles, buttons,
icons) that take any tint. Three preset layouts live in `/MobileControls/Presets` (see
[Layout Container](10-layout-editor.md)).

## Injection modes

Joystick, Touch Button and Look Drag Zone share one **Input Behavior** dropdown. The widget's own events
(`On Input`, `On Pressed`, `On Delta`...) always fire, whatever you pick.

| Mode | What happens | When to use it |
|---|---|---|
| `Event` (default) | Only the widget's events fire. | You handle everything in Blueprint or C++. |
| `Input` | Presses, releases or moves a real `FKey`, the same path the engine's stock touch joystick uses. | A mapping context or legacy mapping is already bound to a key. |
| `EnhancedInputAction` | Injects straight into an Input Action through the Enhanced Input subsystem. | You want to target an action with no mapping context entry. |

**Two-axis controls (Joystick, Look Drag Zone):** an `Axis2D` action on `Main Target Action` gets X and Y
together. `Alt Target Action` is only for setups with two `Axis1D` actions (Main = X, Alt = Y). The value
sent matches each action's Value Type.

`Invert Main Input` / `Invert Alt Input` flip only what gets injected. The widget's own event values never
change.
