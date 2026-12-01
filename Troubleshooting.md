# Troubleshooting

| Symptom | What to do |
|---|---|
| No `NyxxWorks` button on the host page | Restart the web UI after installing, then hard-refresh the page (Ctrl+F5). The page itself is at `/nyxxworks/ui` |
| The page looks old after an update | Hard-refresh the page (Ctrl+F5) |
| `Fix` and `Letter` in the top bar are grey | They work on a picked picture: pick one on a sheet first |
| No `Details` beside `Finish` | `ultralytics` is not installed, or the host's detector folder has no file with `face`, `hand` or `ntd11` in its name |
| The model list is empty on the A1111 family | The host found no checkpoint in its checkpoints folder. Check the folder, or the links to it, and restart the host |
| A reference kind is not offered | The host or model cannot follow it, or a file it needs is not on disk. See [[Compose and References]] and [docs/REFERENCES.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/REFERENCES.md) |
| ComfyUI: a job says a text encoder or VAE is missing | A model loaded in parts needs both beside it. See the model table on [[ComfyUI]] |

## Current limits

- Compose has no card previews, no pack editing, no Style Grid `{sg:...}` wildcards and no favorites.
- AUTOMATIC1111 / Forge / reForge offer only checkpoints. The host also lists diffusion models that other programs keep under its checkpoints folder, which it cannot load; NyxxWorks leaves those out.
- Reference pictures: no style references in ComfyUI; none at all with Z-Image and FLUX.2; with Anima only models of the published depth (28 blocks).
- Not supported in ComfyUI: FLUX.2 klein 9B and FLUX.2 dev, FLUX.1, Lumina Image 2.0, Qwen Image, video models.
- With models loaded in parts, the Anatomy tool's Guide has no ControlNet to follow, and SDXL LoRAs do nothing.
- Tested with two SDXL checkpoints of the NoobAI line, two Anima models, Z-Image Turbo and FLUX.2 klein 4B. Plain SD 1.5 checkpoints were not tried.

If your problem is not listed, open an [issue](https://github.com/KazeKaze93/nyxxworks/issues) or ask in [Discussions](https://github.com/KazeKaze93/nyxxworks/discussions).
