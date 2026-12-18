---
name: explainer-video-render
description: >-
  Use when making a short product explainer video from code: an HTML scene
  (GSAP, or Anime.js 5 for Zappi) seeked frame by frame in headless Chromium,
  rendered to PNG frames, then muxed with music and UI click sounds into an MP4
  with ffmpeg. Also use it to review a scene that an AI model wrote before
  rendering.
---
# Explainer video: scene → frames → mp4

Deterministic, code-only motion. No screen recording, no real-time capture: every frame is a seek, so renders are identical every run.

## Folder layout (one folder per video, e.g. `videos/<slug>/`)
- `scene.html` — the animated scene (one per cut; variants like `scene-minimal.html` are fine)
- `render.mjs` — the renderer (stills mode by default, `--full` for the mp4)
- `fonts/` — local `.woff2` files referenced with `@font-face` and `font-display: block` (never a CDN font)
- `audio/bed.mp3` — the music bed (only with a licence you can show)
- `stills/` — review stills, committed
- `out/<slug>.mp4` — the finished cut
- Frames go to a temp dir (`/tmp/<slug>-frames`), never committed.

## 1. The scene contract
`scene.html` is a static page that animates nothing on its own. It must expose:
- `window.DURATION` — length in seconds
- `window.CLICKS` — `{ name: seconds }` for every on-screen tap, used for the click sounds
- `window.seek(t)` — puts the page in its exact state at time `t` (GSAP: `tl.seek(t, true)` on a paused timeline; Anime.js 5: `tl.seek(ms)`, then apply any state outside the timeline, such as the 3D camera `cam.apply()`)
- `window.__seek` — alias of `window.seek`
- `window.TIME` — named beat times (Zappi films)
- `window.fontReady` — true when the fonts are loaded
- optional `window.__hf = { duration, seek }` — the page contract of the HyperFrames engine (see `zappi-motion-kit/HYPERFRAMES-NOTES.md`)
- `window.ready = true` — set only after `document.fonts.ready` resolves and the timeline is built
- optional `?t=<seconds>` query to open at a time, for quick checks

Build with a single paused timeline (GSAP: `gsap.timeline({ paused: true })`; Zappi films use Anime.js 5, see `zappi-motion-system`), absolute times, and small helpers (`move` the cursor, `hover`, `press` at `CLICKS.x`, `morph` between screens). End with `tl.set({}, {}, DURATION)` so the timeline length is exact. Use `immediateRender: false` on `fromTo` steps that start later. No `Date.now()`, `Math.random()` without a seed, CSS transitions, or video elements, since they break seeking.

Use fake, clearly synthetic data in every scene (names, numbers, health values). Never real user data.

## 2. Stills first (always)
Run `node render.mjs` with no flag:
- launch Playwright Chromium headless, viewport at half the target size with `deviceScaleFactor: 2` (e.g. 960×600 → 1920×1200, 720×720 → 1440×1440)
- `goto` the file URL, `waitForFunction(() => window.ready === true)`, check `document.fonts.check("500 64px <Font>")` is true
- seek to each key moment (every click, every screen change, start and end) and screenshot into `stills/t-<time>.png`

Look at the stills before rendering. Fix layout, text, fonts and timing here; it's seconds instead of minutes.

## 3. Full render (`--full`)
- Frames: for `i` in `0 … DURATION*fps`, `seek(i/fps)` then `screenshot` to `f%05d.png`. 60 fps is the default.
- Motion blur (optional): render at `60*4` fps and blend with `tmix=frames=4:weights='1 1 1 1',fps=60`. **Not for Zappi films.** `zappi-motion-system` bans subframe blending and `tmix`.
- Audio: trim the bed to the cut, `atrim=start=<offset>:duration=<DURATION>,asetpts=PTS-STARTPTS`, fade in 0.05 s and out over the last 2 s, `volume=0.8`. Use `atempo` only to fit a tempo on purpose.
- Clicks: one synthesized tick per `CLICKS` entry, `-f lavfi -t 0.06 -i aevalsrc=0.18*sin(2*PI*2600*t)*exp(-t*110)|…:s=48000`, `adelay` to its time in ms, then `amix=inputs=N:normalize=0` with the bed.
- Encode: `-c:v libx264 -pix_fmt yuv420p -crf 16 -preset slow -c:a aac -b:a 192k -t <DURATION> -movflags +faststart`.
- Delete the temp frames dir afterwards.

Get ffmpeg from `ffmpeg-static` and Playwright from the repo's own `package.json` (pinned), never hard-coded `node_modules/.pnpm` paths. Install Chromium with `npx playwright install chromium`.

## 4. Prove it
Before calling a cut done, report:
- `ffprobe` output: duration matches `DURATION` ±1 frame, resolution, 60 fps, h264 + aac
- 3–5 stills from the final mp4 (`ffmpeg -ss <t> -frames:v 1`) at the key clicks
- fonts loaded (`fontReady: true`), no console errors from the page
- render time and file size

## Rules
- One video per folder; one scene per cut; keep scenes self-contained (inline CSS, local fonts, local GSAP copy or a pinned npm import).
- Brand, colors, fonts and copy come from the product's own design source, never from another product's scenes. For Zappi the design source is the token kit (`zappi-motion-kit/tokens/`): no raw hex, no raw ms.
- No medical, financial or performance claims in on-screen copy unless the product owner supplied them.
- Commit stills and the final mp4; never commit raw frames.

## 5. Scenes written by an AI model (Astra)

For a Zappi film that GPT-6.3 Astra wrote, review before any render. Edgar runs Astra and sends back the HTML file and its notes. Use `zappi-motion-kit/`:

1. **Contract and tokens first (no render).** Check section 1 of this skill, then `node zappi-motion-kit/tokens/validate-tokens.mjs <scene.html>`. Fix or return the file on any raw hex, raw ms, or hidden constant.
2. **Checklist.** Score the file with `CRITIQUE-CHECKLIST.md`. Mark render-only checks "not checked". Blockers: contract (R), tokens (Z), seam (S), copy (K).
3. **Stills before video.** When Edgar allows a render, run the stills pass (section 2) and send the beat stills back to the model for critique. Then the full render (section 3).
4. **Video back to the model.** The model can watch the MP4 and hear the clicks. Ask for a per-second critique with the checklist IDs. Fix, then render again. The render must stay deterministic.
5. **Prove it** (section 4). Add: seam hash of frame 0 and the last frame, token lint result, checklist score sheet.

Prompts, template and checklist: `ASTRA-PROMPT-KIT.md`, `STORYBOARD-TEMPLATE.md`, `CRITIQUE-CHECKLIST.md`. Render only when Edgar says so.

## 6. Process: storyboard frames first, then tools

1. **Storyboard frames first.** Make still keyframes, one per beat. Under each frame write: the time, what the viewer sees, the exact copy, the camera move, and the tool options. Save the storyboard where the project keeps its notes. For Zappi this is the film vault, `/workspace/zappi-film-brain` (see `zappi-motion-system` section 11). Stills only. This is not a video render.
2. **Back and forth.** Show the frames to the owner. Change, cut or merge beats as they ask. Repeat until the owner OKs the frames.
3. **Pick the tool for each beat**, after the frames are agreed (for example our own renderer, an AI model that writes the scene, a 3D camera, a ported effect, or a shader layer).
4. **Then code** the scene (section 1).
5. **Then stills** (section 2), **then the full render** (section 3), only when the owner says so.

No code and no video render before the owner OKs the storyboard frames. Log decisions in the project's notes with the date and the source.

## 7. Effects from UI libraries (for example React Bits)

- Treat a UI effect library as a source of looks, not as drop-in code.
- Port the chosen effect to a small seekable module. Drive it with film time `t`: `effect.seek(t)`, or tweens on the scene's paused timeline. Set shader time to `t`.
- Use the product's tokens for colours, sizes, durations and easings. Use a fixed seed. No `requestAnimationFrame`, timer or CSS transition inside the module.
- Do not run library components (for example React components) that keep their own free clock. Timers, `requestAnimationFrame`, scroll, pointer input and CSS transitions break seeking.
- Check a port with the seam hash and a revisit seek (seek `t`, seek other times, seek `t` again: same pixels).
- Licence: read the library's licence before you port. Keep licensed source out of public repos if the licence says so. A finished video is normally fine to publish, but check. This is not legal advice. For React Bits (free and Pro), see `zappi-motion-system` section 12.

## 8. Shader layers, 3D and Metal

- **Camera: hybrid.** Keep DOM/CSS 3D for UI and text. Use WebGL2 (Three.js is allowed) only for backgrounds, particles and shaders, behind the UI, driven by `t`. Three.js `CSS3DRenderer` uses the same DOM 3D transforms, so it does not fix soft text.
- **WebGL2** runs in headless Chromium with default flags, and it is deterministic when time = `t`.
- **WebGPU** canvas is blank in our headless Chromium. Only offscreen render plus readback works, and it is deterministic. For the readback, `bytesPerRow` must be a multiple of 256.
- A canvas layer must draw from `t` inside `seek(t)`, before the screenshot. It must not animate on its own.
- **Apple Metal** shaders are allowed as an optional layer rendered on a Mac, when the owner allows it (for Zappi, Edgar said so on 2026-12-17). Render the layer as a frame-stepped, deterministic image sequence keyed to `t`. Then composite the frames with ffmpeg or in the scene. Never use a screen recording.
- **Frame sequences from outside:** name them `f%05d.png`, use the same fps and size as the film, and check the frame count equals `DURATION*fps`.

## 9. Frame rate, motion blur and the X export

- 60 fps is the default for the master and for exports. X is the main channel for Zappi films, and X's developer docs say the frame rate "must be 60 FPS or less" (opened 2026-12-17).
- 120 fps is only for slow-motion sources. Down-convert to 60 fps for delivery: `ffmpeg -i master-120.mp4 -vf fps=60 ...`. 120 fps costs about 2x the frame rendering.
- Motion blur and subframe blending (`tmix`) stay banned for Zappi films until the owner decides. Measured cost (2026-12-17): 8 samples cost about 8x one frame.

**X export preset** (from the X developer docs, opened 2026-12-17):
- MP4. H.264 High Profile, progressive scan, closed GOP (`-flags +cgop`), `yuv420p` (only 4:2:0 is supported).
- 60 fps or less.
- Recommended size: 1280×720 landscape, 720×1280 portrait, 720×720 square. The docs also say dimensions "must be between 32x32 and 1280x1024", and that subscribed users can upload 1080p. A larger master may need a scaled export. How X treats a larger file is UNVERIFIED.
- The docs recommend a "Minimum Video Bitrate" of 5,000 kbps. Check the export bitrate with `ffprobe`.
- Audio: AAC LC, mono or stereo, at least 128 kbps.
- Duration: 0.5 s to 20 minutes (default accounts) or 6 hours (Premium or verified). File size: up to 512 MB (default) or 16 GB (Premium or verified).
- Aspect ratio between 1:3 and 3:1. Pixel aspect ratio 1:1.

```bash
ffmpeg -i out/<slug>.mp4 -c:v libx264 -profile:v high -preset slow -crf 16 -pix_fmt yuv420p -r 60 -flags +cgop -c:a aac -b:a 192k -movflags +faststart out/<slug>-x.mp4
```
(Proposal, not run.)

Sources: https://docs.x.com/x-api/media/quickstart/best-practices and https://docs.x.com/x-api/media/introduction (opened 2026-12-17). The X help center returned HTTP 403 on 2026-12-17, so help-center values are UNVERIFIED.

## 10. Copy

- Follow the product's current copy rules.
- Zappi (standing rule 11, 2026-12-14): product copy may say Spark and USDB. It must never say Orchestra, Flashnet or Nest. The network id `spark` is labelled "Spark". Swap copy is exactly "Swap between Bitcoin and dollars."
