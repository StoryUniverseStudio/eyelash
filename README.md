# Eyelash

Adjustable human eyelashes for Blender, made of real hairs that move with the lids.

![Lashes on an open and a closed eye](images/preview.jpg)

- **Upper and lower lashes,** each a real hair
- **Moves with the lids** when they blink
- **Adjustable:** number, length and curl
- **CC0:** free for anything, with no credit needed

## How to use it

Add an empty hair object, give it the **Eyelash** node group from `Eyelash.blend`, and choose your body under Body. It sits on [Human body](https://github.com/StoryUniverseStudio/human-body) and does nothing without one.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Body | The Human body to sit on |  |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Upper lashes | For each eye | 0 to 300 |
| Lower lashes |  | 0 to 300 |
| Length | Of the longest upper lash | 2 to 16 mm |
| Curl |  | 0 to 2 |
| Hair width |  | 0.02 to 0.3 mm |
| Seed |  | 0 to 1000 |

**Material slots:** Hair.

## Where it comes from

It was made by eye, from general knowledge of how lashes grow.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** updated to the newest asset format. The Blender file is the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.0.0:** first version
