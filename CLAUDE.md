# AlphaLearn

A hippo-themed alphabet game for a 3-year-old. A grown-up picks a level and a secret letter, and the child finds that letter 5 times in a row.
There are two versions on the same home screen: the **hippo game** (Easy 4 / Hard 6 tiles) and the **rhino game** (8 tiles). The original hippo-only version is tagged `v1-hippo`.

- **Live:** https://ekru222.github.io/AlphaLearn/
- **Repo:** https://github.com/ekru222/AlphaLearn (public; GitHub Pages serves `main` from the repo root)

It's plain HTML/CSS/JS: no build step, no dependencies, no frameworks. Keep it that way so GitHub Pages can serve the folder as-is.

## Files

| Path | What it is |
|---|---|
| `index.html` | All screens: parent, child, finish, start overlay, water decorations |
| `style.css` | Toddler look: pastel sky, clouds, water, tiles, stars, hippo animations |
| `game.js` | Everything else: game flow, tile choice, synth sounds, clips, speech, lip sync, music |
| `sounds/sounds.js` | Sound config (`window.ALPHALEARN_SOUNDS`). A plain script, not JSON, so it loads on `file://` too |
| `sounds/help/HippoHelp.m4a` | The user's recorded help; plays when the parent-screen hippo is tapped |
| `sounds/letters/LetterPrompt.m4a` | The user's recorded "Find the letter…" |
| `sounds/robot/A.wav`…`Z.wav` | Robot voice saying each letter (Windows "Zira" voice, silence trimmed) |
| `sounds/wrong/fart1-7.mp3` | Fart sounds, one picked at random (wrong answer in the hippo game, right answer in the rhino game). 4-7 are CC0 from freesound.org: 523467, 26793, 555418, 94989 |
| `sounds/music/theme.mp3` | Background theme song (6 MB) |
| `sounds/correct/`, `sounds/finish/` | Empty for now (only a README). With empty lists, the built-in synth ta-da plays |
| `manifest.webmanifest`, `icon.svg` | Add-to-home-screen support |

## Game flow

1. **Parent screen:** "Grown-ups: pick a level!" with **🦛 Easy (4 tiles)**, **🦛 Hard (6 tiles)** or **🦏 Rhino (8 tiles)**.
   - Picking Rhino swaps the character to the rhino on every screen (`setCharacter`). Going home switches it back to the hippo.
   - Picking a level reveals the A–Z keypad. Typing a letter on the keyboard is ignored until a level is picked.
   - The hippo here is a button: tapping it plays `HippoHelp` with lip sync. A "Tap me!" bubble shows above it.
   - A 🎵 Music on/off toggle sits on this screen. The choice is saved in localStorage.
2. **Choosing a letter** (typed or tapped) calls `startGame(letter)`, which plays 5 rounds of the **same letter**.
   - The tiles are reshuffled every round, and a star bar shows progress.
3. **Each round:** `LetterPrompt.m4a` plays, then `robot/<L>.wav` plays on the **same `<audio>` element**. The 🔊 bubble replays both.
4. **Tile choices** (`buildChoices`): only letters from A up to the target are used, and the target appears at least once.
   - When there aren't enough earlier letters (A–C in Easy, A–E in Hard), distractors repeat. For "A", every tile is A.
5. **Wrong answer:** a random fart, the tile wobbles and greys out, and the hippo "toots" with a green puff. The child keeps trying.
   - **Rhino game:** wrong answers are silent (wobble and grey-out only).
6. **Right answer:** a correct clip if configured, otherwise the synth ta-da. The tile glows, the hippo jumps and a star is added.
   - **Rhino game:** the fart (`wrong` clips) plays on the right answer instead, with the green puff.
   - After about 2.4s the next round starts automatically.
   - After round 5 the **Finish screen** shows: "You did it! 🎉", 5 stars and a dancing hippo. "Play again" returns to step 1.
7. While a round or the finish screen is showing, keyboard input is ignored, so toddler key-mashing does nothing. 🏠 returns to step 1.

## Rhino game (game.js / style.css)

- `RHINO_MODE = 8`; `isRhino()` branches in `onTile`.
- `RHINO_SVG` uses the same class names as `HIPPO_SVG` (blink, arm-wave, mouth-open/closed), so every animation and the lip sync work unchanged.
- Its colors come from the `--hippo*` CSS variables, which `body.rhino` switches to greys. The peeking water hippos turn grey too.
- The 8-tile grid is `.grid.eight`: 4×2 in landscape, 2×4 in portrait. The tile colors `--t7` and `--t8` were added.

## Audio system (game.js)

- **`playClip(url, hooks, reuse)`** is the single helper for playing a sound file. It resolves `true` once the clip is playing and `false` if it can't play, so callers can fall back.
  - Hooks: `onPlaying(el)`, `onEnded()` (fires on any stop), `onComplete(el)` (natural end only).
  - Only one clip plays at a time; starting a new one stops the old one.
- **Fallbacks:**
  - Right answer → synth `playTada`; wrong answer → synth `playFart`.
  - Finish → synth ta-da twice.
  - Robot letter → the browser voice (`speakPrompt`).
- **The phone rule:** phones only allow sound that starts directly from a tap.
  - Anything that plays *after* another sound ends must reuse the already-allowed `<audio>` element (the `reuse` param).
  - Do not call `speechSynthesis.speak` from a timer or an `ended` event. This was the "robot letter never plays on the live site" bug.
- **Lip sync:** each recording is fetched and decoded once to build a loudness track (60 values per second, `buildEnvelope` / `loadEnvelope`).
  - While the clip plays, the mouth follows it, so it stays shut in pauses.
  - Tuning: `OPEN_AT = 0.15`. Lower opens the mouth more easily; higher keeps it shut more.
  - It needs http(s), because `fetch` fails on `file://`. There, and for the browser voice, the mouth uses the steady CSS open-close animation.
- **Theme music:**
  - Loops at `musicVolume` (0.2) and drops to 30% of that while someone is talking (`duckMusic`). It pauses when the tab is hidden.
  - It tries to autoplay on load. If the browser blocks it, the "▶ Tap to start" overlay appears, and any first tap or keypress starts it.
- **`sounds/sounds.js` options:**
  - `correct`, `wrong`, `finish`: lists of files; one is picked at random, never the same one twice in a row.
  - `prompt`, `help`, `music`, `musicVolume`.
  - `letterPrompts`: optional per-letter recordings (`letters/G.mp3|wav|m4a`). Off by default because it looks for every letter and causes 404s.
- **Formats:** mp3, wav and m4a all work.

## Running locally

```bash
cd /mnt/c/Users/ekru2/AlphaLearn && python3 -m http.server 8000   # then open http://localhost:8000
```
Use the server rather than double-clicking `index.html`: lip sync and some audio checks need http.

## Deploying (use Windows, not WSL)

The WSL sudo password is unknown, and WSL has no `gh` or GitHub login. Windows has git and `gh`, already logged in as `ekru222`. From WSL, run them through `powershell.exe`:

```bash
powershell.exe -NoProfile -Command 'Set-Location C:\Users\ekru2\AlphaLearn; git add -A; git commit -q -F "$env:TEMP\msg.txt"; git push'
```

- PowerShell mangles complex quoting and git pathspecs. For anything non-trivial, write a `.ps1` file or a commit-message file to `C:\Users\ekru2\AppData\Local\Temp` and run it with `-File` or `-F`.
- PowerShell shows git's progress output as a red "NativeCommandError". That's harmless.
- Pages rebuilds about a minute after a push. Check it with `gh api repos/ekru222/AlphaLearn/pages/builds/latest`.

## Testing notes

- Run headless Edge from WSL with `"/mnt/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new ...`.
- With `--virtual-time-budget`, **CSS animations freeze on their first frame** (tiles and stars look invisible) and **media never fires `playing`**.
  - For screenshots, inject `.tile,.star{animation:none!important}`.
  - For audio tests, run Edge in real time (`timeout 15 msedge --headless=new --user-data-dir=<temp> URL`) and have the page `fetch("/__log/...")`. Then read the events from the http.server log.
- Headless windows can't be narrower than about 500px. Test portrait at about 600×1000.
- Put temporary test pages in the project root (Edge can't read WSL paths) and delete them afterwards.
- `--force-prefers-reduced-motion` doesn't help.

## Regenerating robot letters

The letters come from Windows `System.Speech` (voice "Microsoft Zira Desktop"; "David" is the male option).
- Generate them with SSML `<say-as interpret-as="characters">`. `AppendTextWithHint` fails from PowerShell and writes empty files.
- Settings: 22050 Hz, 16-bit mono, rate -10%, pitch +15%.
- Then trim leading and trailing silence (2% of peak, 30 ms pad) so the letter follows the prompt immediately.

## User preferences

- A toddler is the player: big targets, no hover-only cues, nothing that a mashed key can break.
- Parent-facing text stays short.
- The user records their own audio and drops it in `C:\Users\ekru2\Downloads`. Move it into `sounds/` and wire it up in `sounds/sounds.js`.
- Celebrations are expected to grow later. The hooks are `onTile` (right answer) and `showFinish`.
