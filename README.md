# ImageGenColab

A Google Colab notebook for running **ComfyUI + SDXL + InstantID** on a Tesla T4 GPU, aimed at photorealistic generation of the same fictional character across different scenes.

## Quick start

1. Open [ComfyUI_InstantID_T4_Colab.ipynb](ComfyUI_InstantID_T4_Colab.ipynb).
2. In Google Colab, choose **Runtime → Change runtime type → T4 GPU**.
3. Run the notebook cells from top to bottom.
4. Open the temporary ComfyUI link printed by the final cell.
5. Load an InstantID example workflow and use a clean face reference image.

[**Open notebook in Google Colab**](https://colab.research.google.com/github/the-nightcore/imagegencollab/blob/main/ComfyUI_InstantID_T4_Colab.ipynb)

## What's included

- ComfyUI installation
- `cubiq/ComfyUI_InstantID` custom nodes
- Juggernaut XL v9 SDXL checkpoint
- InstantID adapter and ControlNet weights
- InsightFace `antelopev2`
- Download of upstream example workflow JSON files
- Low-VRAM launch settings and temporary Cloudflare Quick Tunnel

## T4 notes

A Colab T4 has 15 GB VRAM. Start at **768×1024**, batch size **1**, 25–30 steps and CFG 4–5. Lower resolution if you encounter CUDA out-of-memory. Generation speed and stability depend on the current Colab image and available RAM/disk.

## Privacy and safety

The notebook exposes ComfyUI through a temporary Quick Tunnel URL. Anyone who obtains that URL may access the session. Do not share it or upload sensitive/private images. Stop the runtime when finished. Colab's `/content` storage is temporary and downloads may need to be repeated after a runtime reset.

## Important limitations

InstantID improves face identity consistency but does not guarantee an identical face in every image. Pose, occlusion, expression, lighting and face size affect similarity. The notebook retrieves upstream workflow examples rather than embedding a custom hand-built workflow, so the upstream example format may change.

## Upstream projects and model licenses

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- [ComfyUI InstantID](https://github.com/cubiq/ComfyUI_InstantID)
- [InstantX InstantID weights](https://huggingface.co/InstantX/InstantID)
- [Juggernaut XL v9](https://huggingface.co/RunDiffusion/Juggernaut-XL-v9)
- [InsightFace antelopev2 archive](https://huggingface.co/MonsterMMORPG/tools)

Review each project's license and model terms before commercial use. This repository contains setup code and download instructions, not model weights.
