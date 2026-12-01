# NyxxWorks

NyxxWorks is an image generation interface organized around the path of a picture rather than a prompt form. You make a sheet of cheap drafts, pick the best ones, and spend the expensive passes only on those: upscaling, going over faces and hands, fixing what the model got wrong, and lettering. A whole way of working can be saved as a recipe file and handed to someone else.

It is for people who generate images with Stable Diffusion hosts and want a draft-pick-finish workflow, style cards from CSV packs, and fixing and lettering tools in one place.

**Supported hosts:** one repository, two hosts, with the same stations in both:

- AUTOMATIC1111, Forge and reForge, as an extension
- ComfyUI, as a page of its own beside the graph (it adds no workflow nodes)

**Status:** in development. Every station works on both hosts; known gaps are listed in [[Troubleshooting]].

![A sheet of drafts with three picked, one finished and fixed, another lettered](https://raw.githubusercontent.com/KazeKaze93/nyxxworks/main/docs/images/hero.jpg)

## Pages

- [[Installation]]: requirements, installing, updating, the data folder, sharing one library between hosts
- [[Getting Started]]: opening the page, the first sheet, picking, the large view, the queue
- [[Compose and References]]: building the request from cards, reference pictures
- [Finishing, Fix and Letter](Finishing-Fix-and-Letter): finishing and details, the Anatomy, Text and Repaint tools, lettering
- [Compare, Recipes and Statistics](Compare-Recipes-and-Statistics): sheets with axes, recipe files, usage statistics
- [[ComfyUI]]: what differs on ComfyUI, supported model families
- [[Troubleshooting]]: common problems and current limits

## Links

- [Releases](https://github.com/KazeKaze93/nyxxworks/releases)
- [Discussions](https://github.com/KazeKaze93/nyxxworks/discussions)
- [Issues](https://github.com/KazeKaze93/nyxxworks/issues)
- [README](https://github.com/KazeKaze93/nyxxworks/blob/main/README.md)

## For developers

Developer documentation lives in the repository, not in this wiki:

- [docs/ARCHITECTURE.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/ARCHITECTURE.md): layers, repository layout, how a job travels from a click to a picture, the data folder
- [docs/API.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/API.md): the HTTP routes of the page
- [docs/DEVELOPMENT.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/DEVELOPMENT.md): building the page, tests, conventions, running both hosts on scratch data
- [docs/REFERENCES.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/REFERENCES.md): reference pictures in full
- [docs/COMFYUI.md](https://github.com/KazeKaze93/nyxxworks/blob/main/docs/COMFYUI.md): ComfyUI in full
- [SOURCES.md](https://github.com/KazeKaze93/nyxxworks/blob/main/SOURCES.md): what was copied from which repository and commit
