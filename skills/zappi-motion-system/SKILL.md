---
name: zappi-motion-system
description: >-
  Use when writing or reviewing Zappi Anime.js 5 showcase scripts, motion specs,
  beat-grid briefs, or editable HTML films (easings, product spring, press
  scales, human tap pacing, focus zoom, 60fps Playwright film workflow),
  including music-led chat-UI promo films (push-in camera, slates, logo reveal).
  Also use it to prepare or review a film that an AI model (GPT-6.3 Astra)
  writes as code, to use the Zappi design and motion tokens, or to add the 3D
  depth camera.
---
# Zappi Motion System (Anime.js 5 & Showcase Films)

Superminimal product motion for Zappi showcases: warm paper, ink, Geist, one job on screen.

Source of truth: `.agents/skills/motion-system/` in `edogbeatz/zappi-www` (`SKILL.md`, `easing.md`, `springs.md`, `film.md`).
Motion kit: `zappi-motion-kit/` (box: `/workspace/zappi-motion-kit/`). It holds the tokens, the Astra prompt kit, the storyboard template and the critique checklist. See sections 5 to 8.
Film vault (second brain): `/workspace/zappi-film-brain/`. It holds the storyboards, decisions, tokens, copy rules and references. See sections 10 and 11.
Scope split: Landing-page product-sheet vignettes (contacts, Grokbot, swap, key wave) stay on GSAP in `.agents/skills/preview-motion/SKILL.md` and `components/home/preview-motion.ts`. Do not add a second spring to a vignette. Use this skill for shared curves, Anime.js 5 animations, and rendered showcase films.

## 1. Visual style

- Canvas: `--background` (`#fbfaf9`). Text and controls: `--foreground` (`#343433`). Cards: white. Muted wells: `--muted` (`#f2f0ed`).
- Semantic color: at most one, and only if the product already uses it: `--success` = completed yes; `--warning` = zap in the wordmark; code wells may use `--palette-void`. A film does not invent an accent.
- Typography: Geist (`font-weight: 500` on display headings and balances, tight tracking).
- Radii: start at `--radius` (`12px`), outer well `16px`. Nested corners share a center (`inner = outer − padding`).
- Icons: one stroke, same weight on every state.
- Interaction feel: hover and color use `ease-out-quart` and the duration scale; release uses the product spring; press-in is `70ms`, `in(2)`.
- Loop and reduced motion: the sheet returns to the pose it opened with; reduced motion keeps that opening frame.

**Banned:**
- Bouncy springs (`bounce` above the product value), elastic eases, back eases, and the unused `--ease-spring` bezier
- Particle bursts, glows, gradients on chrome
- Text blur, backdrop blur, camera blur, subframe blending (`tmix`)
- `will-change` on a layer the camera scales
- Dead time or a tour of unrelated components

## 2. Easings and durations (Anime.js 5 & CSS)

Tokens live in `app/globals.css`. Default for color, opacity, and small moves is `out-quart` (`--default-transition-timing-function`).

**Critical Anime.js 5 rule:** Anime.js 5 does not accept cubic-bezier strings — `ease: 'cubicBezier(...)'` plays as linear. Always import `cubicBezier` from `'animejs'`. Also do not substitute `outExpo` or `out(4)`; Anime.js 5 changed the Expo curve, so match the exact bezier:

| Token | Cubic bezier | Anime.js 5 | Use |
| --- | --- | --- | --- |
| `--ease-out-quart` | `0.25, 1, 0.5, 1` | `cubicBezier(0.25, 1, 0.5, 1)` | Default: hover, fade, color |
| `--ease-out-expo` | `0.16, 1, 0.3, 1` | `cubicBezier(0.16, 1, 0.3, 1)` | Fast arrival that settles |
| `--ease-emphasized` | `0.2, 0, 0, 1` | `cubicBezier(0.2, 0, 0, 1)` | Slow start, arrives with weight |
| `--ease-spring` | `0.5, 1.6, 0.4, 1` | **Do not use** | Unused bezier overshoot; use product spring |

**Press-in exception:** `70ms`, Anime.js `in(2)` (quad in, same family as GSAP `power2.in`). Full-width control scales to `0.97` (`BAR_PRESS_SCALE`). Small mark scales to `0.84` (`MARK_PRESS_SCALE`).

**Durations (milliseconds):** Anime.js 5 defaults to milliseconds (`duration: 0.42` is <1ms, not 0.42s). Set `engine.timeUnit = 's'` only for a whole film already written in seconds.

| Token | ms | Use |
| --- | --- | --- |
| `--duration-instant` | 75 | Press-in is 70ms, next to this step |
| `--duration-fast` | 150 | Hover and color (`transition-fast`) |
| `--duration-base` | 200 | Short fade |
| `--duration-slow` | 300 | Field focus (background and ring) |
| `--duration-slower` | 500 | Crossfade of two icons |

**CSS conflict guard:** `@utility transition-fast` (150ms, `--ease-out-quart`) includes `transform`. Any element scaled by Anime.js or GSAP must set `transition: none`. Keep `motion-reduce:transition-none` on controls.

## 3. Product spring

One shared product spring across Zappi:

```js
import { spring } from 'animejs'
const productSpring = spring({ mass: 1, stiffness: 460, damping: 30 })
```

- Matches `createSpringEase(460, 30)` in `components/home/preview-motion.ts`.
- Derived values: damping ratio `0.70`, bounce `0.301` (`1 − damping ratio`), perceived duration `293ms` (`2π / sqrt(stiffness)`), settling duration `720ms` (includes Anime.js 200ms rest window), overshoot `4.6%`.
- Never call `spring()` with no arguments (defaults to bounce `0.5`, too bouncy). Never use deprecated `createSpring()`.
- **Timing a release:** `settlingDuration` is read-only. Use `.stretch(ms)` to keep the curve shape and finish at a chosen beat (e.g. `productSpring.stretch(420)` for the 420ms vignette release). Do not also pass `duration` on that `animate()` call; the spring replaces it.
- **Where used:** releases, cursor release, row slides, thread reveals, swap. Press-in is not a spring; fades can stay on `out-quart`.
- **Multiple targets:** sum one spring per target change so the value is a pure function of time (seek-safe): `value(t) = start + sum((target_i − target_i−1) * step(t − change_i))`.
- **Drags:** while pointer is down, value follows pointer directly; on release, start a new spring from the release value.
- **Leading/trailing edges:** tab indicator and toggle knob edges use the same spring with staggered start times so the leading edge pulls ahead of the trailing edge.
- **Scrubbing / seek rule:** omit `onComplete` on springs inside a scrubbed film (it writes state). Seeking the parent timeline is the clock — never drive a rendered film with `requestAnimationFrame`.

## 4. Showcase film workflow (editable HTML → verified video)

### Step 1: Collect only missing inputs
Ask only for what is not already fixed:
1. **The product action** — one job, with a readable hold on the result.
2. **Format and duration** — if not the established Agent Wallet loop default (`1440×1440`, `60fps`, `14s`, `120 BPM`, `7 bars`, `28 beats`).
3. **Sound** — silent, UI sounds only, or music (music must name the track and its license; `120 BPM` is the default grid).

Do not ask for a song catalog, a color palette, or a list of unrelated components.

### Step 2: Show the beat-grid state list first
Before writing any code, present the state list mapped to the beat grid and wait for approval as the brief.
- Every beat does something useful: a press, drag, settle, or readable hold. No fidgeting to fill a beat.
- Over-craft the opening 2–3s hook; keep the rest calm and readable.
- One shape when the action is a morph (same shape changing size and radius). Swapping text needs its own exit and enter (opacity + short move) so two labels never share the frame.
- **Human tap pacing:** add a `250–350ms` hover/hesitate pause before every press (`0.97` bar / `0.84` mark, `70ms` `in(2)`, spring release) so actions feel human rather than robotic.
- **Subtle camera focus-follow:** ease a gentle `1.06–1.10×` zoom toward the active control on tap (and back out) in log space with no `will-change`, so the film feels alive instead of like a flat slide deck.
- Exact loop seam: last frame matches the first frame in both cursor position **and velocity**.

### Reference Agent Wallet loop grid (1440×1440, 60fps, 14s, 120 BPM, UI sounds, no music)
- `0–2s`: Agent Wallet button, click, limit slider, grab
- `2–4s`: `$20`, then `$30` at `2.0`, `$40` at `2.5`, release, request capsule
- `4–6s`: Example `$8` data API request, oversized Approve (~73% of square), press
- `6–8s`: Release, loader, green check complete at `8.0` (~43% of square; represents permission, not a settled payment — must not look like reversing a payment)
- `8–10s`: Approved. Agent can now send. Readable result
- `10–12s`: Check retracts to the Agent Wallet. Closing line enters ("Money for humans and agents")
- `12–14s`: Closing, cursor returns, opening button, exact seam

### Step 3: Build & render
1. **One editable HTML file** using Anime.js 5 and a paused timeline. `seek(t)` sets every visible property deterministically. No CSS transitions, no timers, no internal clock. Expose `window.seek(t)`, `window.__seek`, `window.DURATION`, `window.CLICKS`, `window.TIME` and `window.ready` (contract: `explainer-video-render` section 1).
2. **Parameterized timing constants:** define every beat duration and keyframe offset as named constants built from tokens (section 5) so re-cutting length (e.g. 14s ↔ 20s) reflows the whole timeline cleanly.
3. **Eases & springs:** imported `cubicBezier(...)` helpers and `productSpring` (use `.stretch(ms)` to fit a beat). No `onComplete` on scrubbed springs.
4. **Sound placement:** lock UI click sounds to beat transients (`start = visualTime − peakOffset`). When music is added, measure the downbeat, start on it, and tune UI click pitches to the track's key. Clicks-only (zero music) remains a valid minimal finish.
5. **Beat-frame QA first:** render one frame per beat with Playwright and inspect for off-grid timing, crowding, or phone-size readability before rendering the full video.
6. **Full render:** Playwright at 60fps, one sample per frame (`i / 60` for `i = 0 .. duration * 60 − 1`; do not append a duplicate first frame). No subframe blending and no `tmix`.
7. **Verify:** confirm duration, resolution, and 60fps with `ffprobe` and show stills.

## 5. Tokens (one source for color, type, space, motion)

Every Zappi film reads its values from `zappi-motion-kit/tokens/`: `tokens.json` (W3C-style, each token names its source file and line), `tokens.css` (CSS variables) and `tokens.js` (ES module for Anime.js).

- Groups: color (palette, light, dark), typography (family, weight, ui roles, film roles), space, radius, border, shadow, motion (duration, delay, easing, spring, press, film, camera, camera3d), depth, audio.
- **Rule:** no raw hex, no raw milliseconds, no invented easing, spring, size or radius in a scene. Use `var(--token)` in CSS and `tokens.js` in tweens. Build easings with `makeEases({ cubicBezier, spring })`.
- A value with no token goes in a `PROPOSALS` block in the script, with a reason. It is also listed for Edgar. It is not a token until Edgar agrees.
- Lint: `node zappi-motion-kit/tokens/validate-tokens.mjs <scene.html>`.
- The tokens come from `edogbeatz/zappi-www` (`app/globals.css`, `components/home/preview-motion.ts`, `video/website/*`). Gaps are in `tokens/TOKENS-GAPS.md`. Rebuild with `node tokens/build-tokens.mjs` when the repo changes.
- Tokens beat this skill if they differ. Then fix the skill.

## 6. Astra workflow (an AI model writes the film)

Edgar runs GPT-6.3 Astra himself, in ChatGPT Work or Codex. No agent calls it. The pattern is: storyboard, code, render, give the video back to the model for critique, fix.

1. **Storyboard.** Fill `STORYBOARD-TEMPLATE.md` (time, beat, camera move, depth focus, UI action, sound cue, copy). Edgar approves it.
2. **Code.** Edgar attaches `tokens.js`, `tokens.css`, `camera3d.js`, `CAMERA3D.md`, the storyboard and the checklist. He pastes the system prompt and the step B prompt from `ASTRA-PROMPT-KIT.md`.
3. **Hand back.** Edgar sends the HTML file and Astra's notes. The reviewer checks it against `CRITIQUE-CHECKLIST.md`. Blockers: contract, tokens, seam, copy.
4. **Critique and fix.** Astra watches the render (video and sound) and scores itself. Then the fix prompt. Repeat until no blocker fails.
5. **Render and verify** only when Edgar says so (section 4, steps 5 to 7).

Rules for the prompt and the review:
- The storyboard is the source of truth for timing and copy. Astra adds no copy, number or claim.
- Astra claims a check only if it ran it. Otherwise it writes "not run".
- One hero shot may use persistent mode. Give it a pass/fail target.
- Copy rules: follow standing rule 11 in `context/standing-rules.md` (Spark and USDB are allowed; never Orchestra, Flashnet or Nest). Use only the words the storyboard gives. Swap copy is "Swap between Bitcoin and dollars".

## 7. 3D depth camera

Spec: `motion/CAMERA3D.md`. Code: `motion/camera3d.js` (in `/workspace/zappi-showcase-film/` for now). It is a draft from this project.

- 5 named depth planes (px): `bg` 0, `surface` 14, `content` 30, `action` 50, `overlay` 64. Put `data-z` on containers. A child's value is relative to its parent plane.
- Moves: `tilt`, `drift`, `settle`, `pushIn`, `explode`, `restack`, `assemble`, `liftAway`, `resetDepth`. Add them in time order per property.
- Limits: tilt 14° or less; front pose (3° or less) while the cursor taps; no camera move while the cursor arrives or hesitates; one exploded moment per film; opacity on flat leaves only; no `will-change`, blur or glow.
- Seek-safe: after every seek call `cam.apply()`. After the last move call `cam.assertSeam()`.
- Use the 3D camera when depth is the point (layers, "separate Agent Wallet"). Use the 2D focus zoom (section 4) when it is not.

## 8. Review

Score every film file with `CRITIQUE-CHECKLIST.md` (sections R contract, Z tokens, T timing, C camera, D depth, X quality, S seam, A sound, K copy). Any FAIL in R, S, K or Z blocks. Mark a check "not checked" when it needs a render that has not run. Do not guess.

## 9. Promo film mode (chat-UI product promo)

Use when Edgar wants a longer, music-led promo where the real UI tells the story (style reference: the Grok Bot travel promo, https://x.com/bot/status/2123121401762918718, 36s, 1920×1080). Copy the *structure and camera language*, never the other product's colors, fonts or copy. Zappi's visual style (section 1), easings (section 2) and product spring (section 3) still win.

Note: "pot" is now "Agent Wallet" in all scripts and on-screen copy.

### Defaults (ask only if Edgar wants different)
- `1920×1080` (also cut `1080×1920` for Stories if asked), `60fps`, `20–36s`, `120 BPM` grid (one beat = 0.5s, one bar = 2s).
- Sound: a licensed music bed, no voiceover, no UI click sounds. Without a licensed track, render silent or clicks-only and say so. Never use a track whose licence you cannot show.

### Structure
1. **Hook (0–3s):** extreme close-up of a prompt field; the request types out letter by letter with a blinking caret, then the camera pulls back to the phone.
2. **Act scenes (4–8s each):** phone frame centred on a soft canvas (`--muted` well on `--background`; no invented blue). Inside the app there are no cuts, only camera moves.
3. **Slates between acts:** hard cut on a downbeat to a plain `--background` slate with one short line in Geist 500, `--foreground` ink. Hold 1.5–2s. Two to four words ("Set a limit.").
4. **Payoff:** the result card holds readably (at least 1.5s), then the scene's UI cards spread into a calm collage (product spring, no particles, no glow) behind one line.
5. **End:** closing line slate, then the Zappi mark scales in with the product spring and the wordmark slides out from behind it through a mask. Hold the logo for the last 2s.

### Camera language
- **Push-in to detail:** from full phone to a crop where the bezel leaves frame, in 0.4–0.5s, `--ease-emphasized` (`cubicBezier(0.2, 0, 0, 1)`), scaled in log space, no `will-change`. This replaces the 1.06–1.10× focus-follow for promo mode only.
- **Read-pan:** once pushed in, pan down the content like a scroll over 1–1.5s with `out-quart`, landing on the button that gets pressed.
- **Pull-back:** reverse push-in, same ease, 0.4s, right after the press settles.
- No camera blur, no motion blur, no `tmix`.

### UI moves
- Typing: fixed characters per frame (seeded, no `Math.random()`), caret blinks on a 0.5s beat.
- Chat bubbles and cards: enter with the product spring from their anchor corner (scale 0.92→1 plus fade). Never bouncier than the product spring.
- Thinking state: one dot pulsing on the beat, ink colour.
- Taps: start as a soft ink ripple on touch screens; use the cursor only for desktop scenes. Keep the 250–350ms hesitate before every press and the press scales from section 3.

### Pacing
- Every tap, push-in, bubble and hard cut lands on a beat; big changes on a bar downbeat.
- Each beat holds 1–2s; never two new things in the same half-beat.
- Show the beat-grid state list first and wait for Edgar's approval (section 4, step 2), then render stills per beat before the full render.

### Copy rules
- Example amounts and names are labelled synthetic in the brief; never real balances.
- Product copy may and should say Spark, and may say USDB. Text never says Orchestra, Flashnet or Nest. Partner logos (Spark, Flashnet) may show on the marketing site (zappi.money). Dollars = USDB. Network id `spark` is labelled "Spark". Only claims Edgar or the product source gave.

## 10. Process: storyboard frames first, then tools

Edgar's words (2026-12-17): "the good part is to do frames first like raskadrovka and then understand what are we going to use for the best results may be back and forth a bit".

1. **Storyboard frames first.** Make still keyframes, one per beat (6 to 12). Under each frame write: the time range, what the viewer sees, the exact copy, the camera move, the tokens, the sound cue, and the tool options. Use STORYBOARD-TEMPLATE.md. Save the storyboard in the vault (section 11). Stills only. This is not a video render.
2. **Back and forth.** Show the frames to Edgar. Change, cut or merge beats as he asks. Repeat until Edgar OKs the frames.
3. **Pick the tool for each beat**, after the frames are agreed. Options: GPT-6.3 Astra (Edgar runs it), our own renderer (Anime.js 5 scene, section 4), the CSS 3D depth camera (section 7), a ported React Bits look (section 12), a WebGL2 shader layer, or an optional Metal layer from Edgar's Mac (section 13).
4. **Then code** (section 4, step 3, and section 6).
5. **Then stills, then video.** Render video only after Edgar OKs the storyboard frames and says go.

No code and no render before Edgar OKs the frames. The beat-grid state list in section 4, step 2, is part of this storyboard step.

## 11. Second brain: the film vault

- The vault is `/workspace/zappi-film-brain`. Edgar asked for a second brain on 2026-12-17. It holds the storyboards (Films/<slug>/Storyboard.md and its frames), Decisions.md, Tokens.md, Copy rules.md, Process.md and References.md.
- Read the vault before you storyboard or change a film. The vault Decisions.md is the log of what Edgar decided.
- Log every decision there with the date (Yerevan time, UTC+4) and its source. Quote Edgar's own words when a decision comes from him.
- Local git only. Sync (Obsidian Sync or a private GitHub repo) is Edgar's later pick.
- No secrets in the vault.

## 12. React Bits (free and Pro): a source of looks

- Treat React Bits as a source of looks, not as drop-in code. Pick an effect from an agreed storyboard frame.
- Read the component source as a reference for the look: the motion idea, the shapes and the timing feel.
- Port the effect to a small seekable module. Drive it with film time t: effect.seek(t), or tweens on the scene's paused Anime.js timeline. Set shader time to t.
- Replace its colours, radii, durations and easings with Zappi tokens. Use a fixed seed, not Math.random(). No requestAnimationFrame, timer or CSS transition inside the module.
- Do not run the React Bits React components with their own free clock. They use requestAnimationFrame, performance.now(), timers, scroll, pointer input or CSS transitions, so the film cannot jump to an exact frame.
- Check a port with the seam hash and a revisit seek (seek t, seek other times, seek t again: same pixels).
- Licence limits (our reading, not legal advice; licences opened 2026-12-17): keep Pro source, and ported Pro code, out of public repos. The free library also names "a ported version" as redistribution. Do not show component source in a video. The finished video is fine to publish.
- Shortlist (opinion): Count Up, Counter, Split Text, Animated List, Status Mark, Stepper, Card Swap, Aurora or Silk backgrounds, and Pro Device. Blur Text conflicts with the no-blur rule.
- Research: `/workspace/zappi-motion-kit/research/REACTBITS-THREEJS.md`.

## 13. Hybrid camera and shader layers

**Camera: hybrid.**
- Keep the CSS 3D depth camera (section 7) for UI cards and text.
- Use WebGL2 (Three.js is allowed) only for backgrounds, particles and shaders. Put the layer behind the UI. Drive it with film time t, never with a clock.
- Three.js CSS3DRenderer uses the same DOM 3D transforms, so it does not fix soft text.
- Three.js with the UI as textures is not recommended for UI and text. It adds a pipeline and a sharpness test has not been done.

**Shaders on the box.**
- WebGL2 runs in our headless Chromium with default flags, and it is deterministic when time = t.
- WebGPU canvas is blank there, even with --enable-unsafe-webgpu. Only offscreen render plus readback works. For the readback, bytesPerRow must be a multiple of 256 (1440 × 4 = 5760 is not). The offscreen path was deterministic.
- Dither (about ±0.5 level of noise) helps gradients. Dither makes PNG frames larger and screenshots slower, so use it only on gradient or shader areas (opinion).
- A shader layer follows section 1: no glow, no blur, no gradient on chrome. Use it only on a beat whose agreed storyboard needs it. Edgar picks the beats.

**Apple Metal (optional, on Edgar's Mac).**
- Metal shaders are allowed as an optional layer rendered on Edgar's Mac (Edgar said so on 2026-12-17: "shader i got mac").
- Render the Metal layer as a frame-stepped, deterministic image sequence keyed to t (for example SwiftUI ImageRenderer or an offline Metal loop). Then composite the frames on the box.
- Never use a screen recording.
- Check the composite with the seam hash and a revisit seek.

Research: `/workspace/zappi-motion-kit/research/METAL-HIFPS.md`.

## 14. Frame rate and the X export

- X is the main channel (Edgar, 2026-12-17: "the videos are going to be on x mostly").
- Master and exports are 60fps, or lower if X's verified limit needs it. X's developer docs say the frame rate "must be 60 FPS or less" and recommend 30 or 60 FPS (opened 2026-12-17).
- 120fps is only for slow-motion sources. Make the 120fps source, then down-convert to 60fps for delivery. 120fps costs about 2x the frame rendering.

**X export preset** (from the X developer docs, opened 2026-12-17):
- Container MP4. Video H.264 High Profile, progressive scan, closed GOP, pixel format yuv420p (only 4:2:0 is supported).
- Frame rate 60fps (limit: 60 FPS or less).
- Size: recommended 1280×720 landscape, 720×1280 portrait, 720×720 square. The docs also say dimensions "must be between 32x32 and 1280x1024", and that subscribed users can upload 1080p and get 1080p playback. See the risk below.
- Bitrate: the docs recommend a "Minimum Video Bitrate" of 5,000 kbps. Keep the current CRF 16 encode if its bitrate is at least that. Check with ffprobe.
- Audio: AAC LC, mono or stereo, at least 128 kbps (the current 192k is fine).
- Duration: at least 0.5 s, at most 20 minutes (default accounts) or 6 hours (Premium or verified). File size: at most 512 MB (default) or 16 GB (Premium or verified).
- Aspect ratio between 1:3 and 3:1. Pixel aspect ratio 1:1.

ffmpeg (proposal, not run):
```bash
ffmpeg -i out/<slug>.mp4 -c:v libx264 -profile:v high -preset slow -crf 16 -pix_fmt yuv420p -r 60 -flags +cgop -c:a aac -b:a 192k -movflags +faststart out/<slug>-x.mp4
```

Risk: the 1440×1440 showcase is larger than 1280×1024 on both sides. How X treats it on upload is UNVERIFIED. A 720×720 square export fits the recommended size. Edgar picks the export size.

Sources: https://docs.x.com/x-api/media/quickstart/best-practices and https://docs.x.com/x-api/media/introduction (both opened 2026-12-17). The X help center (https://help.x.com/en/using-x/x-videos) returned HTTP 403 on 2026-12-17, so any help-center value is UNVERIFIED.

## 15. Motion blur

- Motion blur and subframe blending (tmix) stay banned until Edgar decides.
- Measured cost (2026-12-17, stills only): 8 samples took about 8x one frame (548 ms for one output frame on scene.html, 934 ms on scene-3d.html). The blur was subtle on our scenes.
