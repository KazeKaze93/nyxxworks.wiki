# Compose and References

## Compose: the request from cards

![Compose: packs and categories on the left, cards in the middle, the request on the right](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/compose.jpg)

A **card** is one style from a **pack**. A pack is a styles CSV file of the A1111 family (`name`, `prompt`, `negative_prompt`, and in [Style Grid](https://github.com/KazeKaze93/sd-webui-style-organizer) packs also `description` and `category`).

- Left: packs and their categories. Middle: cards, with search over names, descriptions and tags. Right: the request (chosen cards, your own words, and the resulting prompt).
- Cards are tiles grouped by category; each category has a color derived from its name, as in Style Grid. The line under the grid shows what the card under the pointer adds. A card that adds nothing and only holds back (negative only) has a minus before its name.
- Click a card to choose it, click again to remove it. A chosen tile and its chip in the request show its position in the prompt.
- A card is identified by its pack and name together, so the same name in two packs is two different cards.
- `Make a sheet of N` makes the sheet and switches to Pick. The sheet settings are shown in one line above the button; pressing it opens the same form as on Pick.
- Each picture stores the full prompt in its PNG text, plus the names of the cards used.

### How the prompt is assembled

Style Grid's rules are used:

1. Your own words come first, then the cards in the order chosen.
2. A card containing `{prompt}` puts the text before it into that place.
3. A repeated tag is kept once, with the higher weight.
4. A negative tag that the prompt also asks for is dropped.

### Where packs are found

| Host | Packs |
|---|---|
| A1111 family | The host's styles files and every CSV next to them in the host folder (where Style Grid finds them), then `styles/` of NyxxWorks |
| ComfyUI | `style_grid` in ComfyUI's user folder (where the ComfyUI Style Grid keeps them), then `styles/` of NyxxWorks |

Packs are only read, never edited. No pack ships with NyxxWorks; put your own CSV files into `styles/` (CSV files there are git-ignored). They show on Compose before the host's packs.

## Reference pictures

![A reference card in the request: what is followed and its weight](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/references.jpg)

A reference card is a picture the model is asked to follow. Use `Reference pictures` at the top of the list on Compose to add pictures from disk, or open any sheet picture in the large view and press `Use as a reference`. A request follows at most three references, each with a weight.

| Followed for | What carries over |
|---|---|
| Pose | The body pose. Who and where come from the words and cards |
| Character | Who is in the picture: hair, face, how they are drawn. The words set the scene |
| Style | Palette and light |

### What each host and model supports

| | Pose | Character | Style |
|---|---|---|---|
| Forge / reForge, SD and SDXL | Host ControlNet with an `openpose` model | `reference_only`, no model needed | IP-Adapter on the style layers; without one, `reference_only` at full fidelity |
| ComfyUI, SD and SDXL | DWPose (`comfyui_controlnet_aux`) with an `openpose` ControlNet | The model's own attention, no model needed | Not offered |
| ComfyUI, Anima | Reference outlines with Anima's control patch | Anima's IP-Adapter with SigLIP2 | Not offered |
| ComfyUI, Z-Image and FLUX.2 | Not offered | Not offered | Not offered |

- Only what the host and model can do is offered, and the page says how each reference is followed.
- Nothing is downloaded: required models must already be on disk. Exact file names, folders and test results are in [docs/REFERENCES.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/REFERENCES.md).
- Reference pictures are not saved in recipes: a recipe holds no pictures.

### Notes from testing

- **Forge/reForge style:** the IP-Adapter has to fit the checkpoint. On a NoobAI-line checkpoint the standard SDXL adapters gave color casts and stripes instead of the style. `NOOB-IPA-MARK1` is taken first when present and is then used for every SDXL checkpoint, since NyxxWorks cannot tell a checkpoint's line; remove it from the folder to use a standard adapter.
- **ComfyUI pose:** a pose is followed when the words leave room for it. A full-body reference lost to words describing a close view from behind; adding `full body` made it follow exactly.
- **ComfyUI character (SD/SDXL):** the weight is the share of steps the reference is followed for (0.5 is the first half, 1 and above is all of them). Each character reference adds about as much time again as the picture takes without one.
- **Anima:** only models of the published depth (28 blocks) are offered references; models trained further with a different block count are offered none.
