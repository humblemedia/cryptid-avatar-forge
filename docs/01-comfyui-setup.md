# Stage 1: ComfyUI Setup Guide

## Prerequisites

- ComfyUI Desktop App (or portable install) running
- **Desktop App note:** The API runs on port **8000** by default (not 8188). Your instance may auto-increment — check your actual port.
- NVIDIA GPU with at least 10GB VRAM (RTX 3080 or better)
- ComfyUI Manager installed (for easy node installation)

## Custom Nodes to Install

Install these via ComfyUI Manager → Install Custom Nodes:

| Node Package | Purpose | Required? |
|---|---|---|
| **comfyui_controlnet_aux** (Fannovel16) | OpenPose preprocessor for T-pose reference | Yes |
| **ComfyUI-Inspyrenet-Rembg** or **comfyui-rembg** | Background removal for TRELLIS-ready output | Yes |
| **ComfyUI_IPAdapter_plus** | Character consistency across generations | Later (Stage 1b) |

## Models to Download

### SDXL Checkpoint (pick one)

For VRChat-friendly output (clean, not photorealistic), good options include:

- **Illustrious XL** — Strong anime/character generation, huge LoRA ecosystem
- **WAI-Illustrious-SDXL** — Community fine-tune, very popular for characters
- **NoobAI XL** — Another solid character-focused option
- Any SDXL checkpoint you prefer — the workflow is checkpoint-agnostic

Place in: `ComfyUI/models/checkpoints/`

### ControlNet Model

- **thibaud/controlnet-openpose-sdxl-1.0** (Recommended)
  - Download `OpenPoseXL2.safetensors` from: https://huggingface.co/thibaud/controlnet-openpose-sdxl-1.0
  - For lower VRAM: use the fp16 variant from https://huggingface.co/r3gm/controlnet-openpose-sdxl-1.0-fp16

Place in: `ComfyUI/models/controlnet/`

### T-Pose Reference Image

You need an OpenPose skeleton image in T-pose. Options:

1. Use the included `reference-images/tpose_skeleton.png` (TODO: we'll generate this)
2. Create one with an online OpenPose editor
3. Generate one using the OpenPose preprocessor node on any T-pose photo

Place in: `ComfyUI/input/` (or load via the workflow's LoadImage node)

## Loading the Workflow

1. Open ComfyUI
2. Drag and drop `comfyui/workflows/cryptid-tpose-generator.json` into the canvas
3. Update the placeholder values:
   - **SDXL Checkpoint node**: Select your checkpoint from the dropdown
   - **ControlNet Loader node**: Select `OpenPoseXL2.safetensors` (or your ControlNet model)
   - **T-Pose Skeleton Reference node**: Select your T-pose skeleton image
   - **LoRA node**: Select a LoRA or bypass the node if not using one
4. Hit Queue Prompt

## What the Workflow Does

```
SDXL Checkpoint → LoRA (optional) → KSampler
                                         ↑
Positive Prompt (TRELLIS-optimized) → ControlNet Apply ← OpenPose T-Pose
Negative Prompt (anti-realism)     →        ↑
                                      ControlNet Model
                                         ↓
                                    VAE Decode → Save Raw
                                         ↓
                                   Remove Background → Save TRELLIS-Ready
```

The positive prompt is pre-loaded with TRELLIS-optimized language: clean silhouette, flat lighting, centered, white background. The negative prompt blocks photorealism, complex backgrounds, and common failure modes.

## Output

Two images are saved:
- `cryptid_tpose_raw_00001.png` — Full generation with background
- `cryptid_tpose_nobg_00001.png` — Background removed, ready for TRELLIS upload

## Next Step

Upload `cryptid_tpose_nobg` to [TRELLIS.2 on HuggingFace](https://huggingface.co/spaces/JeffreyXiang/TRELLIS) to generate the 3D mesh (GLB). See `docs/02-trellis-conversion.md`.

## VRAM Notes

- Full workflow runs comfortably on 10GB VRAM
- TRELLIS.2 requires 16GB+ VRAM for local execution — use the free HuggingFace space instead
- If running tight on VRAM, use the fp16 ControlNet variant and enable `--lowvram` in ComfyUI
