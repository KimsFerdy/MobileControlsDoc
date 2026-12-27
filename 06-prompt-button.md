# Prompt Button (quick-time events)

🎬 [Video](VIDEO_6)

The widget's rectangle is the prompt area. Call `Start Prompt` (uses the Designer settings, previewed in
the Designer) or `Start Custom Prompt(Settings)`.

- **Modes:** Tap, Hold (the fill drains if you let go early), Mash (optional decay), Sequence.
- **Sequence layout:** One At A Time (the target jumps) or All At Once (a keypad code, tap in order,
  no hint on the next key).
- **Placement:** Fixed, Random In Area, or Follow Actor (hides while the actor is behind the camera).
- **Wrong taps** on empty screen: Fail, Cost Time or Ignore. Taps on the joystick, buttons, look-drag or
  your UMG buttons never count.
- Optional slow motion during the prompt, always restored. The clock runs in real time and freezes while
  the game is paused (`Pause With Game`).
- Hiding or removing the widget mid-prompt cancels it with no events.

**Events:** `On Success(ReactionTime, TimeLeft)` · `On Miss` · `On Timeout` · `On Wrong Tap` ·
`On Progress(Done, Needed)`. **Functions:** `Cancel Prompt` · `Is Prompt Active` · `Get Time Left` ·
`Get Progress` · `Get Current Step` · `Get Last Result`.

Keep the prompt area inside the picture during Cinematic Mode: the letterbox draws over the HUD.
