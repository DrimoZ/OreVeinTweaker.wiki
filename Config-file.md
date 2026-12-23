`config/oreveintweaker-common.toml` tunes the two vanilla veins, **`[copper]`** and **`[iron]`**, and
holds the settings of the [census](Census) and [strip](Strip-and-keys) commands. It reloads by itself
when you save it, while the game runs.

**New veins are not in this file**: each one is [its own small file](Vein-files).

A section looks like this. Keep only what you change, or all of it: an option that is missing is written back with its
default.

```toml
[copper]
    enabled = true
    size = 1.5                              # half as much vein again
    ore_amount = 1.0
    raw_block_amount = 2.0                  # twice the raw blocks
    ore = "minecraft:copper_ore"
    raw_block = "minecraft:raw_copper_block"
    filler = "minecraft:granite*3, minecraft:diorite"
    dimensions = []
    biomes = []
    except_biomes = ["#minecraft:is_ocean"]
```

More of them: [recipes for copper and iron](Recipes#copper-and-iron).

## `[copper]` and `[iron]`

| Option | Default | Limits | What it does |
|---|---|---|---|
| `enabled` | `true` | | `false` = the vein never generates; plain stone or deepslate is left in its place |
| `size` | `1.0` | `0` to `4.5` | Vein volume. `2.0` = about twice (thicker and more frequent), `0.5` = about half, `0` = none |
| `ore_amount` | `1.0` | `0` to `5` | Ore vs filler. `2.0` = twice the ore, `0` = filler only, `5.0` = only ore |
| `raw_block_amount` | `1.0` | `0` to `50` | Raw ore blocks among the ore. `5.0` = five times as many, `0` = none, `50` = nearly every ore |
| `ore` | copper ore / deepslate iron ore | | Block used as ore: any block id from any mod, or a [palette](#palettes) |
| `raw_block` | raw copper / raw iron block | | Block used as raw ore block |
| `filler` | granite / tuff | | Block the ore sits in |
| `dimensions` | `[]` | | Narrows down where vanilla makes them, see [Where veins generate](Where-veins-generate#dimensions) **(1.4.0)** |
| `biomes` | `[]` | | Biomes they generate in, by id or `#tag` **(1.4.0)** |
| `except_biomes` | `[]` | | Biomes they never generate in; wins over `biomes` **(1.4.0)** |

`[]` means no limit.

**Size and richness together.** Vanilla's veins hold about 1 ore for 4 filler blocks. What a few settings give:

| `size` | `ore_amount` | Vein blocks | Ore |
|---|---|---|---|
| `1` | `1` | as vanilla | as vanilla |
| `2` | `1` | x2 | x2 |
| `2` | `0.5` | x2 | as vanilla, more spread out |
| `0.5` | `2` | x0.5 | as vanilla, more packed |
| `1` | `5` | as vanilla | x5: no filler left |
| `1` | `0` | as vanilla | none |

These are round figures, the [measured ones](Precision) are a few percent away.

**Order of effects.** `size` decides where veins are. Inside a vein, `ore_amount` decides ore vs
filler, then `raw_block_amount` decides which ore becomes a raw block. Finally the blocks are swapped
for `ore`, `raw_block` and `filler`. The mod never rewrites vanilla's algorithm: it shifts the input
that decides the vein's size, and re-rolls each block vanilla places.

Vanilla puts copper veins from Y 0 to 50 and iron veins from Y -60 to -8, in the Overworld. Those
heights are vanilla's and do not change; a [new vein](Vein-files) can go anywhere.

## Palettes

`ore`, `raw_block` and `filler` (and every block option of a vein file) can list several blocks, with a
weight after `*` (1 when left out):

```toml
ore = "create:zinc_ore*3, minecraft:copper_ore"   # three zinc for one copper
```

```toml
ore = "minecraft:iron_ore*97, minecraft:diamond_ore*3"                        # 3% diamond
filler = "minecraft:tuff*6, minecraft:smooth_basalt*3, minecraft:calcite"     # a mixed rock
filler = ["minecraft:tuff*6", "minecraft:smooth_basalt*3"]                    # vein files: a list works too
```

Weights that add up to 100 read as percentages. The blocks are mixed one by one, not in patches. A single block behaves exactly as a list of one.

## Blocks that do not exist

A block id that does not exist (a typo, a mod that is not installed) is left out of its list, and
`/oreveintweaker reload` and the log name it under the vein. A list left with nothing keeps the vanilla
block. A typo in a name never breaks generation.

An entry that is not written properly (a weight that is not a positive number, for example) is
different: in a vein file, the whole file is skipped and the reload says why.

## `/oreveintweaker reload`

Operators (permission level 2). Re-reads this file, every [vein file](Vein-files) and [shape](Shapes#your-own-shapes) without a restart,
and gives one line per vein with its settings, then what went wrong, if anything:

```
> /oreveintweaker reload
4 new veins on, folder: config/oreveintweaker/veins
  copper: size 1, ore x1, raw x1
  iron: off
  gold: Y -60..-10, about 0.28 veins per 10x10 chunks, 4.4 ore per chunk, 7800 blocks per vein, size 1, ore x1, raw x1
  coal: Y -60..49, frequency 20, about 3.1 veins per 10x10 chunks, 25 ore per chunk, 4100 blocks per vein, size 0.1, ore x1, raw x1
  zinc: Y -20..60, about 0.27 veins per 10x10 chunks, 13 ore per chunk, 24000 blocks per vein, size 1.5, ore x1, raw x1
    not in this game, left out: create:zinc_ore, create:raw_zinc_block (a list with nothing left uses minecraft:stone)
  gems: Y 0..40, about ... (the counts), size 1, ore x1, raw x1, biomes minecraft:desrt
    unknown option 'colour', ignored (see _example.toml)
  SKIPPED broken.toml: no shape named "colum", only ribbon, column, layer, mass (a file that is wrong in shapes/ is not one)
  gems: not in this world, never matches: biome minecraft:desrt
```

**The counts (1.5.0)** are estimates, to balance veins against each other: veins per 10 x 10 chunks, ore
(and raw) blocks per chunk, vein blocks per vein. They are what the vein generates before caves, lakes and
the surface open it, and before `near` and `biomes` restrict it. [Measured](Precision#frequency-and-the-reports-counts-150): within
about 20% of what the vein really places, up to 40% for many small veins in a large total and for `layer`.

The same report goes to the log at start. Dimension and biome names are checked against the world at
server start and on every reload.

## `[census]` and `[strip]`

```toml
[census]
    blocks = ["minecraft:calcite", "minecraft:tuff"]
```

- `[census] blocks`: other blocks to count, see [Census](Census#counting-other-blocks).
- `[strip]`: what strip keeps and removes, and its height range, see [Strip and keys](Strip-and-keys).

## The three slots `[extra_1]` to `[extra_3]`

Older configs added new veins here. They still work, with the options above plus `min_y` and `max_y`,
off by default. **Only [vein files](Vein-files) get the newer options** (`seed`, `ore_deepslate`,
`shape`, `near`, percentages, rocks), and the reload report says so next to a slot that is on. For anything new, use a vein
file: no limit on their number, and one file per vein is easier to read and to share.

| Slot | Ore | Filler | Height |
|---|---|---|---|
| `extra_1` | deepslate gold ore | smooth basalt | Y -60 to -10 |
| `extra_2` | coal ore | andesite | Y 0 to 60 |
| `extra_3` | deepslate redstone ore | calcite | Y -60 to -20 |
