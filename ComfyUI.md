# ComfyUI

On ComfyUI, NyxxWorks is a page served at `/nyxxworks/ui`, beside the graph. It adds no nodes for workflows.

- `Open NyxxWorks` in the `Extensions` menu and in the command search shows it over the graph in the same browser tab. `← comfyui` at its far left hides it, and the graph is as you left it.
- While NyxxWorks is shown it takes the keyboard, so Delete or Ctrl+Z never reach the graph underneath.
- A NyxxWorks pass waits its turn in ComfyUI's own queue as one node, `NyxxWorks (internal)`, which is not meant for workflows. A NyxxWorks job and your own workflow never run at once, and ComfyUI's stop button stops a NyxxWorks pass too.
- The checkpoint shown as "loaded now" is the one NyxxWorks used last.

**What works:** sheets, sheets with axes, "more like this", finishing with details, the three Fix tools, reference pictures, and everything that needs no model (the library, Compose with cards, Letter, recipes, statistics).

## Models

**Checkpoints** from ComfyUI's `checkpoints` folders: SD and SDXL, loaded whole.

**Models loaded in parts**, for the families NyxxWorks knows how to assemble. Such a model is a file in the `diffusion_models` folders; its family is detected from the file header (which tensors it has and their sizes), not from its name. NyxxWorks loads a text encoder and a VAE beside it, as ComfyUI's own workflow for that family does; if one is missing, the job says which.

| Family | Text encoder (`text_encoders`) | VAE (`vae`) | Form defaults |
|---|---|---|---|
| Anima | `qwen_3_06b...` | `qwen_image_vae...` | 30 steps, CFG 4.5, `euler`, `simple` |
| Z-Image | `qwen_3_4b...` | `ae` | 25 steps, CFG 4, `res_multistep`, `simple`; a file with `turbo` in its name: 8 steps, CFG 1 |
| FLUX.2 klein 4B | `qwen_3_4b...` | `flux2-vae...` | 4 steps, CFG 1, `euler`; a file with `base` in its name: 20 steps, CFG 5 |

- All families default to 1024 by 1024.
- FLUX.2 has its own schedule, set by the picture size, so the form's scheduler is not used with it.
- When such a model is picked, the form takes these values; picking a checkpoint afterwards brings the usual ones back.
- Not supported (not listed): FLUX.2 klein 9B and FLUX.2 dev, FLUX.1, Lumina Image 2.0, Qwen Image, video models.

## Differences from ComfyUI's own nodes

- `<lora:name:weight>` tags in a prompt are removed and the LoRAs loaded, since ComfyUI does not read such tags.
- A pass over an existing picture (finishing, Fix tools) runs the share of steps equal to its strength, as on the A1111 family: 25 steps at strength 0.4 run 10 steps. ComfyUI's own nodes would run all 25.
- Fix tools repaint a spot like the A1111 family's "only masked": a square around the spot is enlarged, repainted and put back, so nothing outside the spot changes.
- The Anatomy tool's Guide and the Text tool's letter-edge guide use ControlNet models from ComfyUI's `controlnet` folders; the Anatomy tool's soft edges use ComfyUI's Differential Diffusion.
- Repaint uses the checkpoint the picture was made with. Anatomy and Text use the one NyxxWorks used last; after a ComfyUI restart that is the first in the list until a sheet is made.

## Card packs and detectors

- Packs come from the ComfyUI Style Grid (`sd-comfyui-style-organizer`) when it is installed: `style_grid` in ComfyUI's user folder, plus `styles/` of NyxxWorks. Without it, only `styles/`.
- Detectors for Details come from the `ultralytics` folders (`bbox`, `segm`), including those named in `extra_model_paths.yaml`. `ultralytics` itself comes with the Impact Pack.

## What was tested

- With each family: a sheet, the same seed giving the same picture, finishing to 1536 by 1536, face and hand details, repainting a spot.
- A sheet picture took about 3 seconds with FLUX.2 klein 4B, 6 with Z-Image Turbo, and 12 to 17 with Anima.
- An Anima LoRA via a `<lora:...>` tag worked. SDXL LoRAs do nothing with the other families.
- Only Z-Image Turbo and the distilled klein 4B were tried, not the base models.
- With any of the three families, the Anatomy tool's Guide has no ControlNet to follow.
- In a ComfyUI with fifteen node packs installed (including the Impact Pack, rgthree, KJNodes and the ComfyUI builds of Style Grid, sd-anatomy-fix, sd-text-fix and sd-comic-lettering), everything loaded and NyxxWorks worked beside the originals.

Reference pictures on ComfyUI are covered in [[Compose and References]]. Full details: [docs/COMFYUI.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/COMFYUI.md).
