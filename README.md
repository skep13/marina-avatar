# Marina avatar

The look and motion work behind [Marina](https://github.com/skep13/marina)'s
VRM avatar.

![Marina](renders/cover.png)

## Contents

| Folder | |
| --- | --- |
| [`outfit/`](outfit/) | Builds her current look from a VRoid Studio export |
| [`previews/`](previews/) | Design previews of the snowflake jumper and necklace |
| [`renders/`](renders/) | Cover render and transparent cut-outs for editing |
| [`motion/`](motion/) | Captures from tuning her standing, idle and talking motion |

## Building the model

```bash
python3 outfit/assemble.py path/to/export.vrm ../marina/app/models/model.vrm
```

`assemble.py` swaps in the textures from `outfit/tex/`:
- a navy jumper with white snowflakes, over a black turtleneck
- a silver snowflake necklace
- lip gloss and orange/blue heterochromia
- strand-textured hair, with cel shading and a thin outline turned on

It also carries her hair clips over from the model it replaces. Needs only
Python 3: it edits the `.vrm` (glTF) directly.

The VRoid export itself isn't included.

MIT licensed.
