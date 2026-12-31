# Powder coat

Powder-coated steel for Blender and Cycles in seven finishes, with chips, scuffs and rust.

This repository has materials only, with no models.

![Rods and plates in white, brown, beige, silver, grey and two blacks](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Powder coat.blend` | None. It works at any distance |

## How to use it

1. Link or append the material you want:

| Material | For |
|---|---|
| **Black powder coat** | Smooth black |
| **Black textured powder coat** | Fine, sandy black. Also passes for moulded plastic |
| **Grey**, **Beige**, **Brown** and **White powder coat** | Other smooth finishes |
| **Silver powder coat** | Smooth and metallic, as on appliance doors |

2. Your model needs a UV map called `UVMap`, where 1 unit is 1 metre.

Chips only appear where `wear` is high, so models without it stay clean apart from light scuffs. For brushed-on paint, use [Worn paint](https://github.com/StoryUniverseStudio/paint-worn).

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them.

| Attribute | Shows |
|---|---|
| `wear` | Chipped edges, showing steel and a little rust |
| `cavity`, `grime` | Dirt in hollows, or spread out |
| `damp` | Wet surfaces |

**To change it,** append the material and change the settings on its **Powder coat** node: colour, shine, sandy texture, chips, scuffs, rust and how metallic it is.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Where the look comes from

It was made by eye, from general knowledge of coated steel furniture and shelving. It isn't matched to any brand or colour chart.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The pictures use [Metal bar](https://github.com/StoryUniverseStudio/metal-bar) and [Metal sheet](https://github.com/StoryUniverseStudio/metal-sheet).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** the script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The materials are the same
- **1.1.0:** added Silver powder coat and the Metallic setting. The other finishes look the same
- **1.0.0:** first version
