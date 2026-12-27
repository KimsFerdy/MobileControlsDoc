# FAQ, gotchas and troubleshooting

## FAQ

**Do I need C++?**
No. Every widget is set up in the UMG Designer, every feature has Blueprint nodes and events. Full C++ source is included.

**Does it work with my input setup?**
Each control fires its own events, presses a real key your mappings already use, or injects into an Enhanced Input action. See [Injection modes](01-getting-started.md#injection-modes).

**Does it replace the engine's touch interface?**
Yes. Set Project Settings > Input > Default Touch Interface to None so the stock joystick doesn't draw on top.

**I own Pro Virtual Joystick System 1.0.**
Your 1.0 copy stays yours. 1.1 is a new product with new class names and no redirects, so 1.0 setups get placed again.

**Which platforms?**
Develop on Windows, Linux or Mac. Ship to Windows, Linux, Mac, Android and iOS. Tested by us on Windows and Android (Galaxy Note 8).

**Gamepad or keyboard?**
Combos count real key presses, the Context Action Button has `Use Action`, and `Skip Cinematic` can go on any button.

## Gotchas

**Test on a real phone before you ship.** Mouse feel in PIE isn't touch feel.
- **Injected Enhanced Input skips the mapping context's modifiers.** With the Third Person template's
  `IA_Look`, turn on `Invert Alt Input` so a drag up looks up.
- **Rings use the real finger distance**, not the shaped output, so a ring's drawn edge and its firing
  edge always agree.
- **`PressedKeys` on the Combo Controller** only holds real keys for buttons in `Simple`/`Hold` mode with
  `Input` behavior. Other setups report an empty key.
- **Stretched anchors** are skipped by drag and mirror. Use point anchors for HUD controls.
- **A full-screen Look Drag Zone** means no tap is ever a Prompt miss (every tap lands on the zone).

## Troubleshooting

**Enhanced Input injection moves only one axis.** Use one `Axis2D` action on `Main Target Action`, or two
`Axis1D` actions on Main and Alt. Don't put an `Axis1D` on Main alone for a 2D stick.

**A combo never fires.** Check `Combo Window Ms` fits how fast you press, and that each `Sequence` slot is
really set (a button needs "Is Variable" to show up in the picker).

**The rings feel out of sync.** `Interaction Radius` changed after the rings were tuned. Ring percents are
relative to the radius.

**A saved layout skips a control.** Its `Control ID` has to match the slot's `Control ID` exactly.

**A packaged Blueprint-only game has no controls.** Turn the plugin on in Edit → Plugins so the project
lists it. A plugin dropped into `Plugins/` without that gets packaged without its code.
