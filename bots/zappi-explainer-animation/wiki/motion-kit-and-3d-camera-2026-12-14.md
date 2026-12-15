# Motion kit and 3D depth camera (notes from the box, 2026-12-15)

Copied from three text files on the box on 2026-12-15 (Asia/Yerevan): `/workspace/zappi-motion-kit/README.md`, `/workspace/zappi-showcase-film/README.md` and `/workspace/zappi-showcase-film/motion/CAMERA3D.md`. Files dated 2026-12-14. The code, tokens, prompt kit, checklists and stills are not copied. The skill `zappi-motion-system` (sections 5 to 8) carries the rules from this work.

Copy rule in these notes: the older film used the word "pot". Edgar's rule is "Agent Wallet" in scripts and on-screen copy.

---

## Part 1. Motion kit README

Built 2026-12-14 (Yerevan time, UTC+4). Nothing here was rendered. Nothing was pushed, posted or installed.

| File | What it is |
| --- | --- |
| `ASTRA-PROMPT-KIT.md` | Copy-paste prompts for GPT-6.3 Astra (ChatGPT Work or Codex): what to attach, system prompt, steps A storyboard, B code, C critique, D fix, E hero shot, and the hand-back list |
| `STORYBOARD-TEMPLATE.md` | Beat grid: time, beat, camera move, depth focus, UI action, sound cue, copy |
| `CRITIQUE-CHECKLIST.md` | Pass/fail checks (R contract, Z tokens, T timing, C camera, D depth, X quality, S seam, A sound, K copy) |
| `HYPERFRAMES-NOTES.md` | Fit with our seek contract, plug-in options, install steps (not run), licence, risks |
| `SKILL-UPDATES.md` | Proposed full text for `zappi-motion-system` and `explainer-video-render` (also in `proposed-skills/`) |
| `tokens/` | `tokens.json`, `tokens.css`, `tokens.js`, `TOKENS-GAPS.md`, `build-tokens.mjs`, `validate-tokens.mjs` |

Not in this folder (referenced by path): `/workspace/zappi-showcase-film/motion/camera3d.js` and `CAMERA3D.md` (another helper's work), `scene.src.html`, `scene-3d.src.html`.

---

## Part 2. Showcase film README

### Zappi showcase film · "Money for humans and agents" (20s, 1:1)
- `node serve.mjs` → http://localhost:5173/scene.html (scrub bar; `?t=7.5` opens at a time; `?render=1` hides the bar)
- `node render.mjs` key beat stills → `stills/` · `node render.mjs --beats` one still per beat → `stills/beats/`
- `node render.mjs --full [--music track.mp3 --music-offset 0]` → `out/zappi-showcase-20s.mp4` (1440×1440, 60fps, UI clicks)
- `node seam.mjs` checks t=0 vs t=19.98 pixels and forward/backward seek determinism
Scene is served over http (ES module import map → local `node_modules/animejs`), fonts are local woff2 in `fonts/`.

## 3D depth camera variant (build only, no render)
- `motion/camera3d.js` motion-system module · spec `motion/CAMERA3D.md`
- `scene-3d.src.html` → `node bundle-3d.mjs` → standalone `scene-3d.html` (Play / Pause, scrub, Depth view, Sound)
- `node verify-3d.mjs` desktop + iPhone checks, 3 screenshots in `stills/3d-check-*.png`, seam hash

---

## Part 3. 3D depth camera spec

### 3D depth camera · Zappi motion system

Status: draft for the `zappi-motion-system` skill. Not yet added to the skill.
Code: `motion/camera3d.js` (Anime.js 5). Live preview: `scene-3d.html`.

## What it does
- Puts the UI on 5 named depth planes inside a CSS perspective stage.
- Moves a camera with small tilts, a focus push-in, and an "exploded" view that separates the planes and re-stacks them.
- Seek-safe: every move is a from→to tween on one state object. `apply()` turns the state into transforms. Call it after every seek.

## Stage
| Setting | Value |
| --- | --- |
| Stage | 720×720 CSS px (render at 2×) |
| `perspective` | `1400px` on the stage |
| `perspective-origin` | stage center (`360px 360px`) |
| Camera | `transform-style: preserve-3d`, origin `0 0`, rotation about the stage center |
| Max tilt | `14deg` on either axis (`TILT_MAX`) |

## Depth planes (`DEPTH`, px toward the viewer)
| Name | z | Holds |
| --- | --- | --- |
| `bg` | 0 | Well / backdrop plate |
| `surface` | 14 | Sheet, captions |
| `content` | 30 | Text, rows, fields, headline |
| `action` | 50 | Balance, buttons (what you press) |
| `overlay` | 64 | Cursor, toasts, top sheets |

- `NUDGE` = 2px: row content sits 2px above its own row background, so the two never share a plane.
- `EXPLODE` = 3: in the exploded view each plane is 3× further from `bg` (0 / 42 / 90 / 150 / 192 px).
- Markup: `data-z` is relative to the parent plane. Use names: `data-z="content"`, `data-z="action-content"` (child of a content plane), `data-z="action-content-2"` (also undo a 2px nudge).
- `data-lift="<px>"` gives a surface a soft shadow: `0 0.3h 0.9h rgba(52,52,51, 0.04 + min(0.05, h/1000))`, h = lift × depth factor, whole px. Shadows grow when planes separate.

## Named poses (`POSE`)
| Pose | rx | ry | Use |
| --- | --- | --- | --- |
| `open` | 8° | −10° | First and last frame (loop seam) |
| `front` | 3° | −3° | Hold while the cursor taps |

## Moves (`cam.moves.*`, times in seconds, durations in `CAMERA3D_MS`)
| Move | Duration | Easing | Notes |
| --- | --- | --- | --- |
| `tilt(at, pose)` | 1500ms | `emphasized` `(0.2,0,0,1)` | Slow orbit across a hold |
| `drift(at, pose)` | 1600ms | `emphasized` | Slow move on a readable result |
| `settle(at, pose = front)` | 600ms | `out-quart` `(0.25,1,0.5,1)` | Must end before the cursor arrives (press − 860ms) |
| `pushIn(press, target)` | in 420ms, hold 480ms after the 70ms press, out 640ms | `out-quart` | 1.08× in log space toward the control. Re-aims at press − 340ms while still at 1.0× |
| `explode(at, pose = {rx:−10, ry:14})` | 1250ms | `emphasized` | Depth 1× → 3×. Seen from above so near planes clear the text above them |
| hold while exploded | 750ms | `out-quart` drift | Keep it readable |
| `restack(at, pose = front)` | 600ms | product spring `spring({mass:1, stiffness:460, damping:30}).stretch(600)`; pose on `out-quart` | Planes land with the product spring (≈4.6% overshoot) |
| `assemble(at, from = 2.4)` | 1200ms | `out-expo` `(0.16,1,0.3,1)` | A new scene's planes fly in. Start while the scene is still invisible |
| `liftAway(at, to = 2.2)` | 320ms | `out-quart` | Planes lift apart as a scene fades out |
| `resetDepth(at)` | 1ms cut | linear | Only while nothing is visible |

Taps keep the skill's pacing: 560ms arrive, 300ms hesitate with a 2px settle, 70ms `in(2)` press to 0.97 (bar) or 0.84 (mark), product-spring release. See `PRESS`.

## Reference beat sheet (scene-3d.html, 20s, 120 BPM)
| Time | Move |
| --- | --- |
| 0.00 | Pose `open`, headline lines at two depths (+0 / +36px) |
| 0.50–2.00 | `tilt` to rx 6°, ry 6° |
| 2.20–3.40 | `assemble` keys from 2.4×; `tilt` to rx 10°, ry −8° over 3.4s |
| 6.00–6.60 | `settle` to `front` |
| 7.50 | `pushIn` Send |
| 9.50–10.75 | `explode` to rx −10°, ry 14° |
| 10.75–11.50 | Exploded hold, ry → 11° |
| 11.50–12.10 | `restack` to rx 3°, ry 2° |
| 13.00 | `pushIn` Approve |
| 14.20–15.80 | `drift` to rx 7°, ry 9° |
| 16.00 | `liftAway` + `settle` to rx 3°, ry −4° (1000ms); `resetDepth` at 16.45 |
| 18.00 | `pushIn` Join |
| 19.20–19.90 | `settle` to `open` (seam) |

## Do
- Put opacity on flat leaves only. Opacity below 1, `overflow: hidden` and `filter` flatten a `preserve-3d` container, and the depth pops when the fade ends.
- Keep `data-z` wrappers free of other transform tweens. Animate a child inside them.
- Add moves in time order per property. The module throws on an overlap.
- Call `cam.assertSeam()` after the last move. Every property must end where it started.
- Hold `front` (≤ 3°) during taps, so the cursor sits on its target.
- Check the seam with a pixel hash: t = 0, t = DURATION and the last frame must match.

## Don't
- No `will-change`, no blur, no glows, no camera blur, no subframe blending.
- No tilt above 14°. No continuous spin. One exploded moment per film.
- No camera move while the cursor arrives or hesitates.
- No depth cuts (`resetDepth`, `assemble` start) while their planes are visible.
- No `requestAnimationFrame`, timers or `Math.random` in the film clock. The preview may use rAF only to call `seek`.
- The preview "Depth view" toggle is for review only. Never use it in `?render=1`.

## Swapping to shared tokens
`DEPTH`, `POSE`, `CAMERA3D_MS`, `PRESS` and the easings sit in one constants block at the top of `camera3d.js`. When `zappi-motion-kit/tokens/tokens.js` exists, import them from there and keep the names.
