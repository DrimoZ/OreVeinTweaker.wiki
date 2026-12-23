What each option does, **one at a time**, everything else staying the same. The pictures are drawn by the mod's own
algorithm, block by block: they are what generates, before caves cut through.

Orange is the ore, pale yellow the raw blocks, blue grey the filler. **Side views** are 256 blocks wide and 32 deep,
Y -40 to 60. **Maps** are seen from above, 1024 x 1024 blocks (64 x 64 chunks). **Slices** are one block thick, 96
blocks wide.

The limits and defaults are in [Vein files](Vein-files#every-option).

## `size` and `frequency`

`size` = how big each vein is. `frequency` = how many there are. Maps of the same land:

| `size = 1`, `frequency = 1` | `size = 4` |
|---|---|
| ![](images/map-base.png) | ![](images/map-size4.png) |
| **`frequency = 4`** | **`size = 0.25`, `frequency = 4`** |
| ![](images/map-freq4.png) | ![](images/map-small.png) |

`frequency = 4` at `size = 1` puts them so close that they touch: the whole land is crossed by veins.

The last map has the same number of blocks as the first: four times as many veins, each four times smaller. The two
others both have about four times the blocks.

| You want | `size` | `frequency` |
|---|---|---|
| Something to find on nearly every trip | `0.1` | `10` |
| Vanilla's rhythm | `1` | `1` |
| A rare jackpot, worth a map marker | `10` | `0.1` |
| Less of everything | `0.5` | `1` |

## `size`, from the side

| `0.5` | `1` |
|---|---|
| ![](images/size-half.png) | ![](images/size-1.png) |
| **`4`** | **`12`** |
| ![](images/size-4.png) | ![](images/size-12.png) |

Up to 4.5 there is more of the same ribbons; above, the ribbons get [thicker](Vein-files#big-sizes).

## `ore_percent` and `raw_percent`

| `ore_percent = 10` | `ore_percent = 40`, `raw_percent = 5` | `ore_percent = 100` |
|---|---|---|
| ![](images/percent-10.png) | ![](images/percent-40.png) | ![](images/percent-100.png) |

## `ore_layout`

The same vein with 30% of ore:

| `"vanilla"` | `"even"` | `"core"` |
|---|---|---|
| ![](images/layout-vanilla.png) | ![](images/layout-even.png) | ![](images/layout-core.png) |

`"core"` is easiest to notice on [thick shapes](Shapes#a-library-of-shapes): you meet the crust first, then dig to
the ore.

## `shape`

| `"ribbon"` | `"column"` |
|---|---|
| ![](images/shape-ribbon.png) | ![](images/shape-column.png) |
| **`"layer"`** | **`"mass"`** |
| ![](images/shape-layer.png) | ![](images/shape-mass.png) |

## `thickness`

Makes the whole pattern of ribbons bigger: they are thicker, longer, and fewer.

| `0.5` | `1` | `4` |
|---|---|---|
| ![](images/thickness-half.png) | ![](images/thickness-1.png) | ![](images/thickness-4.png) |

## `fill`

Swells the ribbons where they are, until they touch. At `1` there are no ribbons any more. Here with `size = 2`.

| `0.037` (vanilla) | `0.15` | `0.5` |
|---|---|---|
| ![](images/fill-1.png) | ![](images/fill-15.png) | ![](images/fill-50.png) |

For the same `size`, a fuller vein is a smaller one: the blocks are the same, closer together.

## `hollow`

Empties the middle of the ribbons. Slices, with `fill = 0.4` and `holes = 0`:

| `0` | `0.4` | `0.8` |
|---|---|---|
| ![](images/hollow-0.png) | ![](images/hollow-40.png) | ![](images/hollow-80.png) |

## `holes`

Blocks left out at random. Slices of a big vein:

| `0`: solid | `0.3`: vanilla | `0.8`: scattered |
|---|---|---|
| ![](images/holes-0.png) | ![](images/holes-30.png) | ![](images/holes-80.png) |

## `stretch`

`[x, y, z]`, `y` being up.

| `[0.3, 6, 0.3]`: needles | `[6, 0.3, 6]`: sheets | `[6, 6, 0.3]`: curtains |
|---|---|---|
| ![](images/stretch-needles.png) | ![](images/stretch-sheets.png) | ![](images/stretch-curtains.png) |

## `fade`

How far from its top and bottom the vein starts to thin out. Here with `shape = "mass"` and `size = 6`:

| `0`: cut straight | `20`: vanilla | `50` |
|---|---|---|
| ![](images/fade-0.png) | ![](images/fade-20.png) | ![](images/fade-50.png) |

## `seed`

The same options with another text: another place, other ribbons, the same quantities.

| `seed = "one"` | `seed = "two"` | `seed = "three"` |
|---|---|---|
| ![](images/seed-one.png) | ![](images/seed-two.png) | ![](images/seed-three.png) |

## Options without a picture

| Option | Example | See |
|---|---|---|
| `ore_deepslate` | `ore_deepslate = "minecraft:deepslate_coal_ore"` | [Vein files](Vein-files#ore_deepslate) |
| `match_rock`, `ore_by_rock` | `match_rock = true` | [Ore by rock](Ore-by-rock) |
| `rocks`, `except_rocks` | `rocks = ["minecraft:tuff"]` | [Only some rocks](Ore-by-rock#only-some-rocks) |
| `dimensions` | `dimensions = ["minecraft:the_nether"]` | [Dimensions](Where-veins-generate#dimensions) |
| `biomes`, `except_biomes` | `biomes = ["#minecraft:is_ocean"]` | [Biomes](Where-veins-generate#biomes) |
| `near` | `near = "coal"` | [Near another vein](Where-veins-generate#near-another-vein) |
