# Haptics

🎬 [Video](VIDEO_9)

Our own haptic layer. The nodes sit under **MobileControls → Haptics** in the Blueprint menu.

- `Play Haptic Pulse(Pulse, Strength)`: Tick, Tap, Thump, Double, Buzz, Success, Fail.
- `Play Haptic Pattern(Steps, Strength)`: your own steps (strength, length, pause).
  `Get Haptic Pulse Steps` copies a built-in pulse as a starting point.
- `Set Haptics Enabled` / `Set Haptic Strength` (global, saving them is your game's job), `Stop Haptics`,
  `Is Haptic Playing`. A new pulse replaces the one playing; app pause stops it.
- Every control has its own pulse dropdowns and `Haptic Strength`.

Platforms: Android uses real amplitude on phones that support amplitude control; on others, strength
shortens the pulse instead. iOS maps each step to the closest system feedback type (no intensity yet).
