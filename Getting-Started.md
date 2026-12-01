# Getting Started

## Opening NyxxWorks

- **A1111 family:** press `NyxxWorks` at the end of the host's row of tabs. NyxxWorks covers the host page in the same browser tab; the button at its far left hides it again, and the host page underneath is as you left it. You can also open `/nyxxworks/ui` on the host's address as a separate page; that also works when the host runs with `--nowebui`.
- **ComfyUI:** run the command `Open NyxxWorks` (in the `Extensions` menu and in the command search). It covers the graph the same way. Or open `/nyxxworks/ui` on ComfyUI's address.

## First sheet

1. On **Pick**, press the request at the left of the line under the top bar to open the form. Write a prompt, close the form, and press `Make a sheet` (`Ctrl+Enter` in the prompt does the same).
2. Click the drafts worth keeping. They go to the tray at the bottom and stay there, also after a restart.
3. Press `Finish` in the tray. Each picked draft is upscaled and gone over by the model, and replaces its draft in the tray.
4. Point at a picture in the tray and send it to `Fix` or `Letter` from the small panel above it. `Keep` in the top bar puts the result back into the tray.

## Stations

The top bar follows the usual order of work: **Compose › Pick › Fix › Letter**, with **Compare** beside them and `Recipes` and `Statistics` at the right.

- NyxxWorks reopens on the station it was left on. The first time it opens on Compose, or on Pick if there are sheets already.
- The far-left button hides NyxxWorks over the host page and loses nothing. On `/nyxxworks/ui` as a separate page it leaves instead, and asks first while a job runs or a tool holds unkept work.
- While a tool holds unkept work, closing or reloading the host page brings up the browser's own confirmation.

## Pick: sheets and choosing

![Pick: the request in one line, sheets with picked and rejected drafts, the tray at the bottom](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/pick.jpg)

| | |
|---|---|
| **The request** | One line above the sheets. Pressing its text opens the form: prompt, negative, size, steps, CFG, sampler, schedule, seed and count. The checkpoint can be the loaded one or another of the host's. A LoRA is found by typing part of its name and is added to the prompt as a tag. |
| **Picking** | Click or `Space` picks, `X` rejects, arrow keys move between pictures. `?` at the right of the line lists the keys. |
| **Tiles** | Three sizes: `S`, `M`, `L`. A sheet's heading shows its time, your own words, and how many were picked and rejected. |
| **More like this** | `M` on a picture makes a sheet of similar pictures: the same seed with a variation seed for each. A slider sets how different they may be. |
| **Large view** | `V` or a double click. The wheel zooms, dragging moves, `1 : 1` shows pixels one to one. Beside it is how the picture was made (your words, the cards in order, the settings). `C` keeps the picture on the left; the arrows then bring others beside it, always showing the same spot at the same size. |
| **Importing** | A PNG dropped on the page joins the library, and its embedded settings fill the form. |
| **The queue** | One job at a time; the rest wait. A requested sheet appears at once with a dashed tile for each picture to come. A cancelled job ends after the picture currently being made. |

![A picture in the large view](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/viewer.jpg)

![Two drafts side by side, zoomed and moved together](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/viewer-compare.jpg)

Changing the checkpoint changes it for the host too, as picking it on the host page would.

## The tray

Picked pictures stay in the tray, grouped by what was done to them last: `draft`, `finished`, `fixed`, `lettered`. From there they go on to finishing, fixing and lettering: see [Finishing, Fix and Letter](Finishing-Fix-and-Letter).
