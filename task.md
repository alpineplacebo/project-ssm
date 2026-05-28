# ssm-timer — Task List

UX improvements from review, ordered by impact-per-effort.

## P0 — Ship these

- [ ] **Tab-background recovery.** `requestAnimationFrame` pauses when the tab is backgrounded, so the timer silently desyncs on sleep/wake/tab-switch. Persist the target end-timestamp (not remaining ms) to `localStorage`; recompute `remaining` from `endTime - Date.now()` on every tick and on visibility change. Without this, the timer is wrong exactly when it matters most.
- [ ] **`prefers-reduced-motion` support.** Wrap the ambient glitch `setInterval` and the status-blink animation in a `matchMedia` check. Five lines, zero aesthetic cost, real accessibility win.
- [ ] **Keyboard shortcuts.** Space = start/pause, R = reset, Esc = close modal, Enter in any input = SET. On-theme (terminals are keyboard-first) and the biggest power-user win.

## P1 — Real usability bugs

- [ ] **Constant blink on status indicator.** WCAG 2.2.2 issue and peripheral-vision fatigue. Blink only for ~3s on state change, then settle to steady.
- [ ] **ABORT has no confirmation.** One click wipes a multi-hour timer. First click → `CONFIRM ABORT?` flash for 2s, second click commits. Fits the missile-launch-interlock aesthetic.
- [ ] **INITIATE silently no-ops when time is 0.** Either disable the button visually (greyed border, `cursor: not-allowed`) or flash `STATUS: NO_TIME_SET`. Currently reads as a bug.
- [ ] **Input clamping is broken.** Typing `999` in HH (max 23) is accepted, then `setCustomTime` multiplies it through — `HH=999` becomes ~41 days. Clamp on blur with a visible correction, or reject + shake on SET.
- [ ] **Milliseconds thrash.** 60fps ms display is cool for 5 seconds then becomes visual noise. Show ms only in the last 10 seconds, or switch to centiseconds (10×/sec) throughout.

## P2 — Polish

- [ ] **Audio cue on alarm.** Web Audio API beep on `SYSTEM_COLLAPSE`. No asset needed. Critical for backgrounded tabs.
- [ ] **Lock button label width jumps.** `[ ] UNLOCKED` vs `[X] DECREASE: LOCKED` are different structures. Normalize to `[ ] LOCK: OFF` / `[X] LOCK: ON`.
- [ ] **Discoverability: hold-to-repeat on grid.** Add a small `HOLD TO REPEAT` micro-label near the adjust grid.
- [ ] **Tab order consistency.** Input order is D/H/M/S; grid order is DAY/HR/MIN. Align them for muscle memory.

## Explicitly NOT doing (don't fix — these are features, not bugs)

- ~~Redacted text unreadable until hover~~ — that's the joke.
- ~~`INITIATE`/`HALT`/`ABORT` are non-standard labels~~ — theme cosplay, users figure it out instantly.
- ~~CRT scanlines reduce legibility~~ — genre signature; removing them makes the product worse.
- ~~Pink-on-black contrast~~ — actually passes WCAG AA (~6.4:1 for large text, ~14:1 for green status).
