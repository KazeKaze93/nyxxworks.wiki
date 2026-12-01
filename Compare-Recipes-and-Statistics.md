# Compare, Recipes and Statistics

## Compare: sheets with axes

![A sheet with axes: three outfit cards across, three kinds of light down, one seed](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/compare.jpg)

Every picture on a sheet with axes has the same seed and settings, and differs only by its position on one or two named axes: for example, three outfits by three kinds of light, rather than nine random seeds.

| Axis | Values |
|---|---|
| Text added to the prompt | One piece per line. A line with only `-` adds nothing: the baseline picture |
| Chosen cards of a category | The cards of that category chosen on Compose, one at a time instead of all together. Cards of other categories are in every picture |
| CFG, Steps, Sampler | One value per line |

- The request is the same as on Compose and Pick.
- An axis has at most 12 values; a sheet at most 36 pictures.
- The sheet is a table: first axis across, second axis down. Pictures are picked, rejected and opened large as on Pick, and `C` in the large view keeps one beside the next, zoomed together. The same sheet also appears on Pick as a plain sheet.
- `Tiles` at the right of the sheet heading has two sizes. `Whole sheet` shrinks tiles so every row and column fits at once; `Large` makes them as wide as the columns allow, with column and row headings staying in view while scrolling.

## Recipes

![Recipes: the current request on the left, saved recipes on the right](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/recipes.jpg)

A recipe is a way of working saved as one file: your own words, the cards, the model and settings, how picked pictures are finished, and optionally the Compare axes.

- **Save** the request currently in the forms, with a name and a note. Or open a picture in the large view and press `Save as a recipe` to keep how that picture was made, seed included.
- **Use** fills the forms and switches to Pick. It does not generate anything by itself.
- **Download** gives the recipe as a `.nyxx.json` file. **Open a recipe file**, or drop one on the page, to import it.

### Sharing recipes

- Cards are written into the file in full, so a recipe works for someone without your packs: a card they lack, or have with different content, is written into the prompt instead.
- A model, sampler or upscaler they do not have is replaced by theirs.
- A sampler or schedule that the other kind of host calls by another name (for example `Euler a` and `euler_ancestral`) is kept under this host's name, for the pairs the name table knows.
- The page reports each replacement or rename.
- A recipe file is plain JSON and is read as a description only: anything in it that is not part of a recipe is dropped on import.

On the same host, a recipe with a seed reproduces the same picture. The very first picture after the host starts can differ very slightly from later ones of the same request; that is host warm-up, with or without a recipe.

## Statistics

![Statistics: how often each card and setting value was used and picked](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/statistics.jpg)

`Statistics` counts, over every picture on the sheets, how often each card and each setting value was used, and how often the picture was then picked or rejected.

- Cards used four times or more and never picked are listed at the top.
- Imported pictures are not counted, and finishing or fixing a picture does not count as a second pick.
- A setting gets a table when the sheets have more than one value of it; single-value settings are listed in a box.
- With both hosts on one library, a checkpoint is counted by its file, and a sampler or schedule that ComfyUI names differently is counted under the A1111-family name (`euler_ancestral` as `Euler a`). The name mapping comes from the A1111-family host's own lists, so it works once such a host has run on the data folder; unknown names are counted as they are.
- The page ends with `On disk` (see [[Installation]], "Where things are kept").
