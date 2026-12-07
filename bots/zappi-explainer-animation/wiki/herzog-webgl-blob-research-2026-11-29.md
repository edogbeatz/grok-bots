# Research: web shader like Leander Herzog’s blob video

**Source post:** [https://x.com/lennyjpg/status/2126746822773518824](https://x.com/lennyjpg/status/2126746822773518824)  
**Posted:** 22:35, 28 Nov 2026, Asia/Yerevan (18:35 UTC). No caption. 40-second video (2560×1424).  
**Research date:** 29 Nov 2026, Asia/Yerevan. Research only; no posting or contact.

The video is a tight cluster of flat, vivid, cell-like blobs on solid black. Colors do not blend. Thin black gaps sit between neighbours. Blobs squish, grow, shrink and slide; small ones squeeze between large ones; the whole cluster drifts around the centre. Isolated blobs are nearly circular. Packed ones become beans, teardrops and rounded polygons. No UI is visible.

---

## (a) What Herzog says about the piece

He did describe the medium, but not the algorithm.

When Josh Sideris asked “How'd you make that? I want to know,” Herzog replied at 18:14, 29 Nov 2026, Asia/Yerevan:

> “It's a realtime animation, made with code. Using webgl running in the browser.”

- Reply: [https://x.com/lennyjpg/status/2127043504241103317](https://x.com/lennyjpg/status/2127043504241103317)
- Question: [https://x.com/joshsideris/status/2127042633780646353](https://x.com/joshsideris/status/2127042633780646353)

Earlier the same night, after a comment about “elegant blobs,” he replied “🙏 healing from triangles” ([https://x.com/lennyjpg/status/2126801015701745847](https://x.com/lennyjpg/status/2126801015701745847)). That is a joke, not a method note. It may hint that this is a fragment-shader / SDF look rather than a triangle mesh, but that reading is **UNVERIFIED**.

The original post has no caption and no technical text. The full reply thread was searched with `conversation_id:2126746822773518824` (14 posts: the original, 11 replies, 2 from Herzog). Nobody in the thread, including Herzog, named Voronoi, metaballs, a physics engine, Shadertoy, or a repo. Three quote-posts also added no technique info. His later posts through 29 Nov 2026 do not explain this clip further.

**Site, GitHub, Shadertoy, fxhash, Instagram:**

- Bio links to [https://www.leanderherzog.ch](https://www.leanderherzog.ch) (also [https://leanderherzog.ch/](https://leanderherzog.ch/)). The piece is not listed there under a matching title. *Soft Hands* (2026) is a different work: a monochrome 1-million-point WebGL 2 piece at [https://leanderherzog.ch/2026/softhands/](https://leanderherzog.ch/2026/softhands/). *Semiflex*, *Membrane* and *Igel* were checked and do not match this look.
- GitHub [https://github.com/lennyjpg](https://github.com/lennyjpg) has only the old ReCode_Project repo and unrelated gists. No shader for this piece.
- Shadertoy account [https://www.shadertoy.com/user/lennyjpg](https://www.shadertoy.com/user/lennyjpg) exists (165 shaders; about text points at leanderherzog.ch). The listing is a JavaScript app, so titles could not be enumerated reliably. **UNVERIFIED** whether any of those 165 shaders is this November 2026 video. It is probably a new study: untitled on X, and not on his site yet.
- fxhash profile URLs did not load this turn (connection / 500). His known fxhash series (Returns, Agglo, Gerhard, Richter, and others) are older and are not this blob piece. **UNVERIFIED** live fxhash page.
- [https://www.instagram.com/lennyjpg/](https://www.instagram.com/lennyjpg/) returns HTTP 200, but the public page is a JavaScript app and no matching post turned up in search. **UNVERIFIED** on Instagram.

**Not found:** a title for the piece, source code, a Shadertoy or GitHub upload of this exact animation, or any statement of the algorithm beyond “realtime / code / WebGL in the browser.”

A reply by @bpodchezertsev said it “Looks so Colgravey,” almost certainly meaning animator Felix Colgrave (an aesthetic comparison, not a technique). Golan Levin replied with `#blobclub` only.

---

## (b) Most likely technique, and alternatives

Herzog confirmed WebGL in the browser. He did not confirm Voronoi, SDFs, or physics. What follows is an inference from the video, marked as such.

**Most likely (inferred, UNVERIFIED as his actual code): a small particle sim plus a 2D bounded Voronoi / power diagram, drawn in a fragment shader.**

Why this fits:

- There are a few dozen blobs, not an infinite tiled field. The background is empty black. Isolated blobs are finite circles. That means each site has a radius cap, not a classic unbounded grid Voronoi.
- Packed blobs flatten and take the space between neighbours, but they never overlap or mix colors. That is nearest-site (or weighted / power) coloring, not a merged field.
- The black gutters have fairly even width. That is the usual “distance to Voronoi edge” test (or an inset from the radical axis), as in Inigo Quilez’s border-distance method. A plain F2−F1 gap would vary in width.
- Outlines are smooth, not sharp polygons. A modest smooth-min or a rounded inset on the cell SDF would fillet the corners. Soft-body outlines would also do this.
- The cluster stays together, members squeeze past each other, and they do not pass through one another. Independent `sin(time)` seed motion in a pure shader usually mills in place or lets sites cross. A short CPU (or GPU) packing step — soft collision so centres stay at least `r_i + r_j` apart, plus a weak pull toward the group centre — explains the motion much better. WebGL can still do all of the drawing.

A practical split: JavaScript (or a sim pass) moves N sites with radii and colors; a fullscreen fragment shader assigns each pixel to the nearest weighted site, discards a gap near cell borders, and discards pixels outside every site’s inflated radius.

**Alternatives:**

1. **Pure fragment shader with animated seeds, no physics.** Closest public recipes are Quilez’s animated Voronoi demos. Easy to write, but it is harder to get a single coherent cluster that drifts and never lets sites cross. Possible, less likely.
2. **2D soft-body / pressure blobs (mass-spring rings, or circle packing drawn as deformed meshes) in canvas or WebGL.** Charlotte Dann’s write-up is the clearest public path. This can look very close, especially the squish. The perfectly flat fills and very even gaps in the video look a bit more like an SDF / Voronoi gap test than stroked polylines, but this is still a strong alternative. Herzog’s “WebGL” line does not rule it out.
3. **Classic metaballs (sum of radial fields, one iso-surface).** Poor match. Metaballs merge and usually blend or share an outline when they touch. These blobs keep separate colors and a black gap. A “metaball field colored by the nearest seed, with a gap threshold” is just bounded Voronoi under another name.
4. **Lloyd relaxation alone.** Unlikely as the main engine. Lloyd evens out cell sizes; this piece keeps a stable mix of tiny and huge blobs.
5. **Plain circle packing with no Voronoi.** Isolated shapes would fit, but packed shapes would stay circular. In the video, packed shapes become amoebas that fill the gaps.

**Confidence:** medium on the hybrid (packing + bounded rounded Voronoi in WebGL). High that it is not classic merging metaballs. The exact implementation is **UNVERIFIED**.

---

## (c) Best public links

Every URL below was opened this turn (HTTP 200, or Shadertoy confirmed via an official embed / preview image where the HTML app is behind Cloudflare). Dead or unverified IDs were dropped (for example Shadertoy `ll2Bzd` and `MsfGzr` are live but are not this look).

1. [https://iquilezles.org/articles/voronoilines/](https://iquilezles.org/articles/voronoilines/) — Quilez’s article on the exact distance to Voronoi cell borders; this is how you get even-width black gaps instead of a messy F2−F1 stroke.
2. [https://www.shadertoy.com/view/ldl3W8](https://www.shadertoy.com/view/ldl3W8) — Official companion demo, “Voronoi - distances,” with moving seeds and constant-width borders. Embedded from the article above. Preview image was live.
3. [https://iquilezles.org/articles/smoothvoronoi/](https://iquilezles.org/articles/smoothvoronoi/) — Smooth Voronoi: replace `min` of distances with a smooth-min so cells become rounded blobs instead of faceted polygons.
4. [https://www.shadertoy.com/view/ldB3zc](https://www.shadertoy.com/view/ldB3zc) — Official “Smooth Voronoi” demo linked from that article. Side-by-side sharp vs rounded cells. Preview image was live.
5. [https://iquilezles.org/articles/smin/](https://iquilezles.org/articles/smin/) — The smooth-minimum operators (`smin`) used to fillet SDF unions and, with care, to round cell corners. Includes live Shadertoy links.
6. [https://thebookofshaders.com/12/](https://thebookofshaders.com/12/) — Book of Shaders, cellular / Worley noise chapter. The clearest step-by-step intro to “distance to the nearest of a set of points,” with a browser editor.
7. [https://www.ronja-tutorials.com/post/028-voronoi-noise/](https://www.ronja-tutorials.com/post/028-voronoi-noise/) — Unity/HLSL tutorial that still maps cleanly to GLSL: nearest cell, a second pass for edge distance, and flat color plus a border.
8. [https://2pha.com/demos/threejs/shaders/voronoi_with_borders.html](https://2pha.com/demos/threejs/shaders/voronoi_with_borders.html) — A ready three.js port of Quilez’s border-distance shader, useful if the web stack is three.js rather than raw WebGL.
9. [https://charlottedann.com/article/soft-blob-physics](https://charlottedann.com/article/soft-blob-physics) — Soft-blob physics: Voronoi as a starting tessellation, then perimeter particles, springs, and a pressure / target-area model. The best public write-up of the non-pure-shader path.
10. [https://jamie-wong.com/2014/08/19/metaballs-and-marching-squares/](https://jamie-wong.com/2014/08/19/metaballs-and-marching-squares/) — Classic 2D metaballs (sum of fields). Useful as a contrast: this is what merging blobs look like, and why that model is a weak fit here.

**Also useful, not in the top ten:**

- [https://iquilezles.org/articles/distfunctions2d/](https://iquilezles.org/articles/distfunctions2d/) — 2D SDF catalogue (circle and friends), if sites are drawn as bounded disks.
- [https://lygia.xyz/generative/voronoi](https://lygia.xyz/generative/voronoi) — Drop-in `voronoi()` helper for GLSL / WGSL. Note LYGIA’s Prosperity / Patron licence is not a blanket MIT grant.
- [https://github.com/d3/d3-delaunay](https://github.com/d3/d3-delaunay) — Fast JS Delaunay / Voronoi, if cell polygons are built on the CPU instead of in a shader.

No good no-code tool was found that actually produces this exact packed, gapped, flat-color look. Shadertoy is the practical playground. Blender’s Smooth F1 Voronoi is related but is not a web shader.

---

## (d) How to rebuild it

**Outline**

1. Keep a list of N sites (a few dozen). Each has a position, a radius, and a flat color.
2. Each frame, in JavaScript or a sim pass: separate overlapping sites (`dist < r_i + r_j + extraGap`), add a weak pull toward the cluster centroid, integrate, so the group drifts and members squeeze past each other.
3. Upload the sites to a fullscreen fragment shader (uniform array, or a small data texture).
4. For each pixel, find the nearest and second-nearest site using a weighted distance `length(p - pos) - radius`. The radius is slightly inflated so packed cells meet and fill the gaps; isolated sites stay circular.
5. Color by the nearest site’s id only. Do not blend colors.
6. Paint black if the pixel is outside every inflated radius, or if the distance to the cell border is below a gap threshold. Prefer the exact bisector distance from Quilez, not raw F2−F1, so the gutter stays even.
7. Optional: a small smooth-min on the border distances, or a shrink-then-expand on the cell SDF, to round the corners. Do not smooth-min the disks themselves, or the blobs will merge like metaballs.

**Minimal GLSL sketch (fragment idea, under 40 lines).** Positions would be packed uniforms or a texture; the constants here are only a stand-in.

```glsl
// Weighted, bounded Voronoi with an even black gap.
// Sites: pos.xy, radius in pos.z (already inflated), color in col[i].
float smin(float a, float b, float k) {
    float h = clamp(0.5 + 0.5 * (b - a) / k, 0.0, 1.0);
    return mix(b, a, h) - k * h * (1.0 - h);
}

void main() {
    vec2 p = (gl_FragCoord.xy - 0.5 * uRes) / uRes.y;
    float d1 = 1e5, d2 = 1e5;
    int id = 0;
    for (int i = 0; i < N; i++) {
        float d = length(p - uPos[i].xy) - uPos[i].z;
        if (d < d1) { d2 = d1; d1 = d; id = i; }
        else d2 = min(d2, d);
    }
    float edge = 0.5 * (d2 - d1);   // upgrade to Quilez exact bisectors for even width
    if (d1 > 0.0 || edge < uGap) {
        fragColor = vec4(0.0);      // outside, or in the gutter
        return;
    }
    fragColor = vec4(uCol[id], 1.0);
}
```

To fillet corners, compute the exact edge distance as a true SDF and offset it (shrink by a corner radius, then draw the gap against that). Leave color assignment on the hard nearest site.

---

## Sources checked and left unused

- Soft Hands, Semiflex, Membrane, Igel on leanderherzog.ch: live, but not this piece.
- Shadertoy previews for `ll2Bzd`, `MsfGzr`, `4djSRW`: live, wrong look, not cited above.
- fxhash and Instagram: not confirmed as hosting this clip.
