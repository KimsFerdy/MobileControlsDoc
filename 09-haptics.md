# Haptics

🎬 [Video](VIDEO_9)

Our own haptic layer. The nodes sit under **MobileControls → Haptics** in the Blueprint menu.

- `Play Haptic Pulse(Pulse, Strength)`: Tick, Tap, Thump, Double, Buzz, Success, Fail.
- `Play Haptic Pattern(Steps, Strength)`: your own steps (strength, length, pause).
  `Get Haptic Pulse Steps` copies a built-in pulse as a starting point.
- `Set Haptics Enabled` / `Set Haptic Strength` (global, saving them is your game's job), `Stop Haptics`,
  `Is Haptic Playing`. A new pulse replaces the one playing; app pause stops it.
- Every control has its own pulse dropdowns and `Haptic Strength`.

**Where it plays:** `Set Haptic Output` / `Get Haptic Output`. **Auto** (default) uses a connected
controller when there is one and the phone otherwise; **Phone**, **Controller** and **Both** force it. Saving
the choice is your game's job.

- **Phone:** Android uses real amplitude on phones that support amplitude control; on others, strength
  shortens the pulse instead. iOS maps each step to the closest system feedback type (no intensity yet).
- **Controller:** rumbles through the player controller's force feedback, on PC and on a phone with a
  controller plugged in. Light steps run the small motors, strong steps (0.8 and up) the big ones too, and
  every step lasts at least 60 ms so the motor spins up. A controller that
  reports no motors to Android can't rumble.
