---
name: japanese-fantasy-background-art
description: >-
  Use when generating, editing, extracting or reviewing 2.5D Japanese fantasy
  mobile game environments and modular background assets (shrines, torii,
  bridges, cherry trees, water, mountains, sky), so every asset keeps the same
  camera, palette and style.
---
# Japanese Fantasy Game Background Art

**Purpose:** Generate consistent, modular 2.5D environments and background assets for a colorful Japanese fantasy mobile game.

## 1. Core Art Direction

Create a vibrant, stylized Japanese fantasy world with a polished 2.5D game-art appearance.

The visual language combines:
- Stylized 3D forms with clean, illustrative surfaces.
- Soft cel shading and controlled tonal variation.
- Rounded, organic silhouettes.
- Simplified architectural geometry.
- Rich, saturated colors.
- Carefully layered environmental depth.
- Clear silhouettes and readable shapes at mobile-screen scale.

The result should feel like a polished mobile adventure game, not a realistic photograph, traditional painting, or generic AI fantasy illustration.

## 2. Color Palette

| Element | Color direction |
|---|---|
| Sky | Bright cyan and azure |
| Water | Saturated turquoise and cobalt blue |
| Mountains | Layered blue and indigo |
| Cherry blossoms | Warm pink, rose and coral |
| Tree trunks | Deep reddish brown |
| Foliage | Teal, emerald and forest green |
| Architecture | Vermillion and warm red |
| Walkways | Warm cream, sand and peach |
| Lanterns | Warm ivory and golden yellow |
| Rocks | Muted slate, blue-gray and earthy brown |

Colors should be vibrant but balanced. Avoid muddy colors, excessive contrast, and unnecessary gradients.

## 3. Shape Language

### Organic elements
- Cherry blossom canopies use rounded clusters.
- Bushes use compact overlapping foliage masses.
- Trees have expressive, simplified branching structures.
- Rocks use broad, faceted polygonal surfaces.
- Clouds use soft, rounded silhouettes.
- Waterfalls use clean, flowing geometric shapes.

### Architecture
- Japanese shrine roofs have clear, recognizable silhouettes.
- Torii gates use simple structural geometry.
- Railings use straight, consistent beams and supports.
- Lanterns use compact geometric bodies and warm light panels.
- Stairs use broad, clearly separated horizontal steps.

Avoid excessive small details. Large, readable shapes should define the environment.

## 4. Camera and Perspective (most important rule)

Maintain a consistent elevated 2.5D game camera.

- Portrait-oriented mobile composition.
- Slightly elevated, top-down viewing angle.
- Strong depth between foreground and background.
- Near objects appear larger than distant objects.
- Horizontal and longitudinal structures must follow the same perspective.
- Symmetrical architectural elements must remain symmetrical in world space.
- Ground planes must preserve their original trapezoidal projection.

### Perspective preservation rules
1. Never independently estimate the angle of an existing structure.
2. Never rotate, skew or stretch an existing asset to make it fit.
3. Never change the camera angle between modular components.
4. Preserve actual source endpoints and projected widths.
5. Keep railings, floor lines, stairs and architectural structures aligned.
6. When reconstructing a scene, use the approved master image as the geometry reference.

Do not create a new perspective simply because it looks more attractive.

## 5. Environmental Composition

Build backgrounds using distinct depth layers.

- **Layer 01 Foreground:** bushes and flowering plants, rocks and decorative vegetation, foreground branches, entrance details.
- **Layer 02 Playable environment:** bridge platforms, walkways and tiled surfaces, railings and lanterns, stairs and interactive areas.
- **Layer 03 Midground:** islands, waterfalls, shrine structures, trees and secondary vegetation.
- **Layer 04 Background:** mountains, large water surfaces, clouds, distant landscape.
- **Layer 05 Sky:** bright blue atmosphere, soft clouds, consistent ambient lighting.

Maintain separation between layers so the environment can be animated and reconstructed.

## 6. Lighting and Shading

Use: soft directional lighting, subtle ambient occlusion, clean cel-shaded transitions, simple faceted surfaces, warm highlights on architectural elements, gentle depth shading.

Avoid: photorealistic rendering, harsh black shadows, excessive bloom, heavy surface textures, noisy details, overly glossy materials.

Lighting must remain consistent across all assets.

## 7. Asset Production Rules

- Isolate one component at a time.
- Use transparent RGBA PNG.
- Keep the original camera angle.
- Preserve the original proportions.
- Include complete silhouettes.
- Avoid neighboring objects.
- Use minimal internal detail.
- Prefer clean, closed shapes suitable for SVG tracing.

For extraction from an existing master image, use source-pixel masking rather than generating a replacement. Never invent hidden geometry without explicitly identifying it as reconstructed.

### Recommended asset structure

```text
environment/
  background/
    sky.png
    mountains.png
    clouds.png
    water.png
  nature/
    cherry_tree.png
    bushes.png
    rocks.png
    flowers.png
  architecture/
    shrine.png
    torii_gate.png
    bridge_floor.png
    left_railing.png
    right_railing.png
    lantern.png
    entrance_stairs.png
```

## 8. Complexity Control

Use a medium-low detail density. Prioritize, in order:
1. Strong silhouette.
2. Correct perspective.
3. Clear geometry.
4. Consistent palette.
5. Simple shading.
6. Minimal decorative detail.

A component should remain recognizable at about 100–200 pixels on a mobile screen. Do not add detail merely to make an image look more sophisticated.

## 9. Generation Workflow

1. Identify the master camera angle.
2. Establish the environment's main composition.
3. Define foreground, midground and background.
4. Establish the major architectural geometry.
5. Apply the established color palette.
6. Add vegetation and decorative elements.
7. Check perspective consistency.
8. Check visual balance at mobile scale.
9. Separate modular components when required.
10. Validate the final image against the approved reference.

Do not proceed to detailed decoration until the composition and perspective are correct.

## 10. Reusable Generation Prompt

"Create a polished stylized 2.5D Japanese fantasy mobile game environment. Use vibrant azure skies, rich blue water, layered distant mountains, rounded pink cherry blossom trees, lush teal and emerald vegetation, warm cream architectural surfaces, vermillion Japanese structures and softly illuminated lanterns.

Use clean, readable geometric silhouettes, simplified stylized 3D forms, soft cel shading, subtle ambient occlusion and controlled color transitions.

Maintain a consistent elevated game-camera perspective with accurate spatial depth, coherent architectural geometry and clear foreground, midground and background separation.

The environment must feel like a cohesive, professionally art-directed mobile game world. Keep details controlled, shapes readable and proportions consistent.

Follow the approved master reference for camera angle, perspective, geometry, composition and scale. Do not redesign existing structures."

## 11. Negative Prompt

Avoid: photorealism; anime character illustrations; flat 2D backgrounds; uncontrolled isometric perspective; incorrect vanishing points; warped architectural geometry; asymmetrical structures where symmetry is required; bulky or oversized components; excessive foliage detail; noisy textures; random decorative objects; inconsistent lighting; unnecessary gradients; unrequested shadows; checkerboard backgrounds; cropped architectural silhouettes.

## 12. Quality Control Checklist

- [ ] Camera angle matches the approved environment.
- [ ] Perspective is consistent across all structures.
- [ ] Architectural proportions are correct.
- [ ] Colors match the established palette.
- [ ] Foreground and background have clear separation.
- [ ] Shapes remain readable at mobile scale.
- [ ] Lighting is consistent.
- [ ] No unnecessary decorative details.
- [ ] Modular components can be separated.
- [ ] No unintended distortion or perspective drift.

**Golden rule:** Perspective and geometry come before decoration. Consistency comes before complexity. Every new asset must look as though it belongs to the same game world.
