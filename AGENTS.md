# Powder coat: notes for AI agents

Powder-coated steel for Blender and Cycles in seven finishes, with chips, scuffs and rust. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Powder coat.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Black powder coat', 'Black textured powder coat', 'Grey powder coat', 'Beige powder coat', 'Brown powder coat', 'White powder coat', 'Silver powder coat']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Black powder coat**, **Black textured powder coat**, **Grey powder coat**, **Beige powder coat**, **Brown powder coat**, **White powder coat**, **Silver powder coat**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `wear`, `cavity`, `grime`, `damp`.
- **Chips need `wear`.** The Chips setting decides how much of the worn area is bare.

## Change it

The script is `powder-coat/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
