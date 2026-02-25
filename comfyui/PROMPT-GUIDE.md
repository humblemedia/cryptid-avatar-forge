# John Q Cryptid — Prompt Reference

## Design Summary

A hooded, cloaked figure with an armored faceplate (NOT gas mask), glowing red eyes, a bulky tech backpack, and tattered dark robes. The aesthetic sits between dark fantasy and cyberpunk — not photorealistic, not anime, just clean enough to work in VRChat without looking like a joke.

## Color Palette

- **Primary:** Black / very dark gray (cloak, hood, armor)
- **Eyes:** Glowing red (will be driven by AudioLink bass in VRChat)
- **Circuit accents:** Teal/cyan (added post-TRELLIS in Blender/Unity, driven by AudioLink treble)
- **Backpack lights:** Mixed warm colors (added post-TRELLIS, driven by AudioLink mids)

## What the Prompt Needs to Nail (TRELLIS-critical shapes)

These are the bold shapes that TRELLIS must capture in the 3D mesh:

1. **Pointed hood** — the silhouette reads instantly as "hooded figure"
2. **Long tattered cloak** — hides the humanoid body underneath (rigging forgiveness)
3. **Armored faceplate/helmet** — smooth, dark, NOT a gas mask or respirator
4. **Two distinct glowing eye points** — angular or narrow, not round goggles
5. **Bulky backpack** — boxy, mechanical, antennas sticking up, cables
6. **Dark gauntlets/gloves** — simple hand shapes

## What Gets Added AFTER TRELLIS (don't over-prompt these)

- Teal/cyan circuit trace patterns on cloak → painted on UV map or Poiyomi shader
- Anarchy A symbol on chest → decal/texture overlay
- Glow effects on eyes → Poiyomi emission + AudioLink
- Backpack indicator lights → Poiyomi emission + AudioLink
- Fine surface detail → normal maps in Unity

## Current Positive Prompt

```
full body character, t-pose, arms straight out to sides, standing upright, facing forward,
single character, white background, no shadows, even flat lighting, centered in frame,
hooded figure, dark pointed hood, long dark tattered cloak, smooth armored faceplate helmet
under hood, two glowing red eyes on dark visor, bulky mechanical backpack with antennas and
cables, dark gauntlets, simple bold shapes, solid dark colors, clean silhouette, concept art
style, matte shading
```

## Current Negative Prompt

```
photorealistic, photo, realistic skin, realistic face, gas mask, respirator, multiple
characters, multiple views, collage, text, watermark, signature, blurry, complex background,
gradient background, detailed shadows, ground plane, floor, perspective distortion, cropped
limbs, partial body, fine detail, thin lines, circuit patterns, small text, intricate patterns
```

## Prompt Iteration Notes

- If the cloak is too short, add "full length cloak reaching the ground"
- If the face looks too gas-mask-like, strengthen "smooth visor" and "armored faceplate"
- If TRELLIS struggles with the backpack, try generating front and back views separately
- "concept art style, matte shading" keeps it in the sweet spot between realistic and stylized
- Circuit patterns are explicitly in the negative prompt — we add those later
