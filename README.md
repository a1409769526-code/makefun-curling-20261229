# makefun-curling-20261229

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/a1409769526-code/makefun-curling-20261229/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/a1409769526-code/makefun-curling-20261229/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

**Button & Brush — Curling Club.** A complete, original, offline curling
match in one HTML file: you (crimson) against the Northlight AI (gold) over
four ends, six stones a side in every end, on a top-down sheet with the
house, hog and back lines, a magnified house inset, and the end, hammer
🔨 and score always on screen.

![Sweeping a draw toward the house, brush trail on the ice](screenshots/1-sweep.jpg)
![Aiming with the curling dashed line and weight meter](screenshots/2-aim.jpg)

## How to play

- **Deliver:** drag back from your stone at the hack. The dashed line is
  the true predicted path — it curls. The meter names the weight:
  guard, draw, hit, or takeout. Release to throw.
- **Turn:** **Q** / **E** choose out-turn or in-turn before you deliver;
  the curl bites harder as the stone slows, exactly when it matters.
- **Sweep 🧹:** hold **SPACE** (or scrub the mouse ahead of the stone)
  while it slides. Sweeping halves the friction and straightens the line,
  leaving a visible polished brush trail and ice spray — rescue a light
  draw or hold a takeout on line. Northlight sweeps its own stones too.
- **Rules that bite:** stones stopping short of the hog line are removed,
  through the back line and out, granite-on-granite takeouts are elastic,
  and only the closest team's stones count each end.
- **Hammer 🔨:** last stone of the end. Score and you hand it over; blank
  the end and you keep it. Tied after four ends? One extra end decides.
- **Northlight AI** calls its shots — draw to the button, guard its
  counting stone, freeze onto yours, corner-guard a lead, or take you out
  — on Club or Pro difficulty, with a hammer draw when it counts.
- WebAudio rink sound (slide rumble, brush hiss, granite clack, end
  chime), callouts, counting-stone readout with distance to the button,
  per-end score strip, stones-left pips, pause/mute/restart/help.

Keys: **Q/E** turn · **SPACE** sweep · **P** pause · **M** mute ·
**R** restart · **H** help. Mouse works for aiming and sweeping.

## Run it

Open `game/index.html` in a desktop browser — no server, no network, no
assets. Or produce the entry dossier exactly as the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node.js 22.18 or later for `main.ts`; the game itself is plain HTML/CSS/JS.
`game/index.html?test=1` runs the built-in physics self-test (draw,
takeout, counting, hog-line removal, sweeping) and reports 5/5.

## Screenshots

1. `screenshots/1-sweep.jpg` — sweeping a draw, brush trail, both teams in the house, end/hammer/score on screen
2. `screenshots/2-aim.jpg` — aiming: curling predicted path, weight meter, guard stones
3. `screenshots/3-end.jpg` — end card: score, per-end strip, hammer passing
4. `screenshots/4-title.jpg` — title screen with rules and difficulty

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
