# Zappi showcase film notes

Copied from the box folder `/workspace/zappi-showcase-film/README.md` on 2026-12-07. The film source, fonts, and stills stay on the box and are not in this repo.

# Zappi showcase film · "Money for humans and agents" (20s, 1:1)
- `node serve.mjs` → http://localhost:5173/scene.html (scrub bar; `?t=7.5` opens at a time; `?render=1` hides the bar)
- `node render.mjs` key beat stills → `stills/` · `node render.mjs --beats` one still per beat → `stills/beats/`
- `node render.mjs --full [--music track.mp3 --music-offset 0]` → `out/zappi-showcase-20s.mp4` (1440×1440, 60fps, UI clicks)
- `node seam.mjs` checks t=0 vs t=19.98 pixels and forward/backward seek determinism
Scene is served over http (ES module import map → local `node_modules/animejs`), fonts are local woff2 in `fonts/`.
