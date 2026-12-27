# Changelog

## 1.1 (new Fab listing, not live yet)

**Clean break.** Renamed from Pro Virtual Joystick System to Mobile Controls: new module, `MC` class prefix,
new asset paths, no redirects. A 1.0 project has to place its controls again.

- **Prompt Button:** quick-time events. Tap, Hold, Mash and Sequence (one at a time or a keypad code),
  fixed, random or follow-actor targets, wrong-tap rules, optional slow motion.
- **Context Action Button:** one button that shows Open, Use or Pick up for whatever is in range, by
  distance or camera facing, with hold-to-use. Context Action component or Show/Hide nodes.
- **Cinematic Mode:** controls fade out and let go, letterbox, hold-to-skip button inside the safe zone.
  Prompts stay usable during a cutscene.
- **Haptics:** our own layer. 7 pulses, custom patterns, global on/off and strength, a dropdown on every
  control. Real amplitude on Android phones that support it.
- **Layout editor:** tap to select, drag to move, Scale (0.5x-2.0x) and Opacity sliders from Blueprint,
  Reset, left-handed Mirror. Replaces the 1.0 corner-drag resize.
- **Touch visualizer:** dots under every finger, for videos. Project setting.
- **Texture kit:** 49 white, tintable textures (bases, handles, buttons, icons) and 3 preset layouts.
  The 1.0 textures are gone.
- **Touch feel:** button Touch Padding, joystick Handle Smoothing, rings past the art edge (up to 300 %).
- **Look Drag Zone:** `Sensitivity` (was `Sensitivity Multiplier`) is now the value for a drag across the
  screen height, default 50, so it feels the same on every resolution.
- **Enhanced Input:** one Axis2D action now gets X and Y from a joystick or look-drag.
- **Fixes:** a button no longer stays pressed when the touch is cut off (app pause, capture lost, widget
  removed). New `Cancel Press` and `Cancel Drag` nodes. Combo Controller: a short combo that starts a longer
  one no longer fires mid-sequence; threshold default 150 → 300 ms. Momentum decay now eases the value, not
  only the handle.
- **Packaging:** `EnabledByDefault` is off, so a Blueprint-only project that turns the plugin on gets packaged
  with its code.
- **Engines:** 5.4 to 5.9, each built strict on Win64 (Editor, Development, Shipping).

## 1.0

First Fab release as Pro Virtual Joystick System: Joystick, Button, Combo Controller, Layout Container,
Look-Drag Zone.
