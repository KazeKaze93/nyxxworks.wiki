# Finishing, Fix and Letter

## Finishing

Picked pictures are upscaled with one of the host's upscalers and gone over by the model, starting from the picture itself. A finished picture replaces its draft in the tray and opens beside it for comparing.

![A draft on the left and the same picture finished on the right](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/finished-compare.jpg)

The finishing settings are summarized in one line beside `Finish`. Pressing it opens the panel: upscaler, scale, strength and details. Changes apply immediately.

![The finishing panel that opens from the tray](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/details-steps.jpg)

## Details

In a full figure, a face or hand gets only a few pixels and comes out vague. With `Details` on, each finished picture gets one more pass: detectors find those areas, and each is repainted large with the picture's prompt and put back. This is what the ADetailer extension does on the A1111 family; here it is part of finishing on every host and needs no extension.

| Step | Detector file name contains | Confidence | Max areas | Strength |
|---|---|---|---|---|
| parts | `ntd11` | 0.8 | 6 | 0.3 |
| face | `face` | 0.3 | 6 | 0.3 |
| hands | `hand` | 0.5 | 2 | 0.4 |

- Detectors are YOLO models (`.pt`, `.onnx`) read through `ultralytics`. NyxxWorks looks where the host keeps them: `models/adetailer` on the A1111 family; the `ultralytics` folders (`bbox`, `segm`) on ComfyUI, including those named in an `extra_model_paths.yaml`. It downloads none.
- A step with no matching file is skipped. With no files at all, or without `ultralytics`, there is no `Details` switch.
- **A detector file runs code when it is loaded. Put only files you trust into those folders.**
- Under `Details` in the panel, each step can be turned off and its confidence and strength adjusted. `As at first` restores the values in the table. Settings are remembered and saved into recipes.
- Each step works on the picture as the previous steps left it. What was found and done is stored with the picture.
- If a detector fails, the picture is kept as finished and the job reports what went wrong.

Tested on reForge and ComfyUI with an SDXL checkpoint: on a small, distant figure, a scribbled face with broken eyes came out clean; on a face that already fills much of the picture there was no gain, only a slightly changed face. Finishing took about twice as long (15 seconds instead of 7 for a face and two hands).

## Fix: anatomy, text, any spot

Send a picked picture to Fix from the tray (`Fix` in the panel above a picture, or `Fix` in the top bar). Fix and Letter are greyed out until a picture is picked. The three tools are switched right beside `Fix` in the top bar. Seed, undo, redo, `Keep` and `Close` are always at the right of that bar.

| Tool | What it does |
|---|---|
| **Anatomy** | The editor of [sd-anatomy-fix](https://github.com/KazeKaze93/sd-anatomy-fix): mark the spot and pick a tool (mask, bones, a fan of five, split, donor, eye, teeth, a posed 3D hand or foot). It draws a draft, and the model blends it in as several variants. |
| **Text** | The editor of [sd-text-fix](https://github.com/KazeKaze93/sd-text-fix): it finds gibberish text on clothes, signs and equipment; click a line, type what it should say, and the model blends the new letters in. |
| **Repaint** | NyxxWorks' own: paint over any spot with the brush, describe what should be there, and the model repaints only that spot as several variants. Nothing outside the spot changes. |

![Repaint: a painted spot, what should be there, and four variants](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/fix-repaint.jpg)

Using Repaint:

1. Paint over the spot with the brush. `Ctrl+Z` takes back a stroke.
2. Describe the spot, not the whole picture: `red balloon`, not `a girl in a park with a red balloon`.
3. Press `Repaint` or `Ctrl+Enter`. The strip of variants appears under the picture.
4. Pick a variant and press `Keep`.

![The Anatomy tool](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/fix-anatomy.jpg)

![The Text tool](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/fix-text.jpg)

The Anatomy and Text tools are documented in full in their own repositories.

- `Keep` puts the result into the tray in place of the picture it was made from; the picture on the sheet stays as it was. `Esc` goes back to Pick.
- NyxxWorks carries its own copies of these tools under its own address. The installed originals are not needed and are not affected; each keeps its own settings. The Text tool's detector models are shared with an installed sd-text-fix, so they are downloaded once.

## Letter

![Letter: a caption and a sound effect placed on a finished picture](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/letter.jpg)

Send a picked picture to Letter from the tray (`Letter` in the panel above a picture, or `Letter` in the top bar). The station is the editor of [sd-comic-lettering](https://github.com/KazeKaze93/sd-comic-lettering): speech bubbles, captions, sound effects, marks and hand-drawn areas, all drawn onto the picture without a model. Its repository documents it in full.

- Text is lettered when you leave the field or press `Ctrl+Enter`.
- `Keep` in the top bar puts the lettered picture into the tray in place of the original. It becomes active once something is lettered.
- Lettering always starts from the newest unlettered version of the picture, so keeping again replaces the letters instead of writing over them.
- Text and placement are stored per picture in the browser, for the last 40 pictures, and come back when you return, also after a page reload. If the picture changed size since (finished after it was lettered), the texts come back but not the positions.
- `Esc` goes back to Pick. Other keys are the editor's own: `V` `B` `P` `E` for the tools, `F` for frames, hold `C` to compare.
- Not included from sd-comic-lettering: automatic lettering of every new image, saving to the host's folders, and the ComfyUI node.

### Fonts

Fonts in `fonts/bundled/` ship with NyxxWorks and are used by the Text tool and Letter. Put your own `.ttf`, `.otf` or `.ttc` files into `fonts/` and reload the page; they come first in the font list.
