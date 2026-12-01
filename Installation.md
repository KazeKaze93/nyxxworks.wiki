# Installation

## Requirements

| | |
|---|---|
| Host | AUTOMATIC1111, Forge or reForge; or ComfyUI |
| Models | SD and SDXL checkpoints on both hosts. ComfyUI also supports Anima, Z-Image and FLUX.2 klein 4B (see [[ComfyUI]]) |
| Python packages | `numpy`, `scipy`, `opencv-python`, `Pillow` 9.2 or newer. Both hosts already ship them |
| Node.js | Not needed. The page ships prebuilt |
| Optional | `ultralytics` and detector models, for the Details step of finishing. It comes with ADetailer on the A1111 family and with the Impact Pack in ComfyUI. `onnxruntime` for the Text tool's detector, which also works without it |

## AUTOMATIC1111 / Forge / reForge

1. Open `Extensions` → `Install from URL`.
2. Paste `https://github.com/KazeKaze93/nyxxworks` and press `Install`.
3. Restart the web UI.

Or from a terminal:

```
cd extensions
git clone https://github.com/KazeKaze93/nyxxworks.git
```

## ComfyUI

```
cd ComfyUI/custom_nodes
git clone https://github.com/KazeKaze93/nyxxworks.git
```

Restart ComfyUI. NyxxWorks adds no nodes for workflows: it is a page of its own beside the graph.

## Updating

Run `git pull` in the `nyxxworks` folder, restart the host, then refresh the browser page. If the page still looks old, hard-refresh it (Ctrl+F5).

## Where things are kept

| What | Where |
|---|---|
| Pictures, their index, the last settings, recipes, reference cards | `data/` inside the extension folder, or the folder named by `NYXXWORKS_DATA` |
| Your own card packs | `styles/` of NyxxWorks, alongside the host's packs |
| Your own fonts | `fonts/` |
| Lettering text and placement per picture | The browser, for the last 40 pictures |

- Every picture is a full PNG with its generation parameters in A1111-family format, about 1.3 MB at SDXL size.
- Pick shows the newest 12 sheets. Drafts of older sheets are deleted automatically when the host starts and each time a new sheet begins.
- Picked pictures, and everything finished, fixed or lettered from them, are never deleted, even when their sheet is old. Statistics still counts deleted drafts.
- The oldest sheet on Pick says how many of its drafts the next sheet will delete. `Statistics` ends with `On disk`: file count, space used, the folder path with a copy button, and `Open folder` when the page is opened on the machine the host runs on (not on the A1111 family started with `--hide-ui-dir-config`).
- Deleting the extension folder deletes `data/` with it. To keep pictures separate from the extension, point `NYXXWORKS_DATA` at another folder.

## Sharing one library between hosts

Give both hosts the same data folder: set the environment variable `NYXXWORKS_DATA` before starting each one, or link the extension folder into both. They then share one library and one set of reference cards, and can run at the same time: each re-reads the index when the other changes it, and only one writes at a time.

This was tried with reForge and ComfyUI running together: a pick made in one showed in the other, and two sheets made at the same moment were both kept.

Next: [[Getting Started]].
