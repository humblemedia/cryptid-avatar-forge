# cryptid-avatar-forge

A fully documented pipeline for creating VRChat avatars using AI — no traditional 3D modeling required.

## Pipeline Overview

| Stage | Tool | What Happens |
|---|---|---|
| 1. Image Generation | ComfyUI (local) | Generate TRELLIS-optimized T-pose character images using SDXL + ControlNet |
| 2. 3D Mesh | TRELLIS.2 (HuggingFace) | Convert 2D image to 3D mesh (GLB) |
| 3. Cleanup | Blender | Fix geometry, UV, materials |
| 4. Rigging | Mixamo | Auto-rig with humanoid skeleton |
| 5. Avatar Setup | Unity + VRChat SDK | Configure for VRChat upload |
| 6. Effects | Poiyomi + AudioLink + VRCFury | Eye color menu, AudioLink reactivity, screenspace effects |

## Requirements

- NVIDIA GPU with 10GB+ VRAM (RTX 3080 or similar)
- ComfyUI (Desktop App or portable)
- Blender 3.6+
- Unity 2022.3 LTS + VRChat Creator Companion
- Free HuggingFace account (for TRELLIS.2)

## Getting Started

Start with [docs/01-comfyui-setup.md](docs/01-comfyui-setup.md) to set up the image generation workflow.

## Project Structure

```
cryptid-avatar-forge/
├── comfyui/
│   ├── workflows/          # ComfyUI workflow JSONs
│   └── reference-images/   # T-pose skeletons, style references
├── docs/                   # Step-by-step guides for each stage
├── blender/                # Blender scripts and cleanup guides
└── unity/                  # Unity project configs, shader presets
```

## Status

Work in progress. Currently building Stage 1 (ComfyUI image generation).

## License

MIT
