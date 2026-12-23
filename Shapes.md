**(1.4.0)** Vein files only. Four shapes are built in, [nine more](#a-library-of-shapes) are here to paste, and you can
[make your own](#your-own-shapes). One line:

```toml
shape = "column"
```

| Shape | What you get |
|---|---|
| `ribbon` (default) | vanilla's: thin ribbons winding through a wide zone |
| `column` | the same ribbons stood upright: pillars, 3x taller and 2x thinner |
| `layer` | the same ribbons laid flat: wide sheets, 3x wider and 2x flatter |
| `mass` | no ribbons: the zone itself filled, as solid blobs, like a deposit |

Each picture is a side view of one vein at `size = 1`, Y -40 to 60: 256 blocks wide, 32 deep, the
nearer blocks brighter, ore and filler alike in orange. They are drawn block by block by the mod's own algorithm, so they are exactly
what generates. In game, [strip](Strip-and-keys) shows them the same way.

| `ribbon` | `column` |
|---|---|
| ![ribbon](images/shape-ribbon.png) | ![column](images/shape-column.png) |
| **`layer`** | **`mass`** |
| ![layer](images/shape-layer.png) | ![mass](images/shape-mass.png) |

## Your own shapes

**(1.6.0)** A shape is a file too, in `config/oreveintweaker/shapes/`: `tube.toml` is `shape = "tube"`.
`/oreveintweaker reload` re-reads them with the veins, so you can edit, reload, look at new chunks and
start again.

```toml
# config/oreveintweaker/shapes/tube.toml
stretch = [1, 4, 1]
thickness = 2
fill = 0.3
hollow = 0.6
holes = 0
fade = 5
```
```toml
# config/oreveintweaker/veins/quartz_tubes.toml
shape = "tube"
size = 3
ore = "minecraft:quartz_block"
min_y = -50
max_y = 60
```

A file named `ribbon`, `column`, `layer` or `mass` **replaces that shape** for every vein that uses it, and
starts from its values: `column.toml` with the one line `thickness = 2` is the column, thicker. Every start
writes `_example.toml` there, ignored like the one of the veins.

A vein can also change any value for itself, next to its `shape` or without one:

```toml
# config/oreveintweaker/veins/thick_copper.toml
shape = "column"
thickness = 2.5
holes = 0
ore = "minecraft:copper_ore"
min_y = -20
max_y = 100
```

## Every value

A vein is a **zone**, and **ribbons** winding through it.

| Value | Vanilla | Limits | What it does |
|---|---|---|---|
| `stretch` | `[1, 1, 1]` | `0.05` to `20` | Everything bigger along each axis, `[x, y, z]`, `y` being up. `column` is `[0.5, 3, 0.5]`, `layer` is `[3, 0.5, 3]`, `[4, 4, 0.5]` makes walls |
| `thickness` | `1` | `0.1` to `20` | Ribbons that much thicker, longer too, and fewer |
| `fill` | `0.037` | `0.001` to `1` | The part of the zone the ribbons take. `1` = all of it: no ribbons, as `mass` |
| `hollow` | `0` | `0` to `0.95` | The part of a ribbon's width left empty in the middle: a tube |
| `holes` | `0.3` | `0` to `0.95` | The part of the blocks left out at random. `0` = solid |
| `fade` | `20` | `0` to `500` | Over how many blocks the vein thins out at the top and bottom of its heights. `0` = cut straight |

| `tube`, the file above | `thickness = 3` | `stretch = [4, 4, 0.5]` |
|---|---|---|
| ![tube](images/shape-tube.png) | ![thick](images/shape-thick.png) | ![walls](images/shape-walls.png) |

[Each value on its own, in pictures](Options-in-pictures#thickness).

`thickness` and `fill` both make fatter ribbons, in two ways: `thickness` enlarges the pattern, so ribbons
are also further apart; `fill` keeps them where they are and swells them until they touch.

## A library of shapes

**(1.6.0)** Paste one in `config/oreveintweaker/shapes/` under its name, and write `shape = "that name"` in a vein.
The pictures are that shape alone, with the `size` given under them.

### `needle`: fine spikes

```toml
# config/oreveintweaker/shapes/needle.toml
stretch = [0.3, 6, 0.3]
fill = 0.06
holes = 0
```

### `trunk`: thick pillars, solid

```toml
# config/oreveintweaker/shapes/trunk.toml
stretch = [0.6, 5, 0.6]
thickness = 2.5
fill = 0.15
holes = 0
```

### `tower`: a deposit stood on end

```toml
# config/oreveintweaker/shapes/tower.toml
stretch = [0.5, 3, 0.5]
fill = 1
holes = 0
```

| `needle`, size 2 | `trunk`, size 4 | `tower`, size 4 |
|---|---|---|
| ![](images/lib-needle.png) | ![](images/lib-trunk.png) | ![](images/lib-tower.png) |

### `seam`: a flat bed, as coal really lies

```toml
# config/oreveintweaker/shapes/seam.toml
stretch = [3, 0.2, 3]
fill = 1
holes = 0.05
fade = 4
```

### `lens`: a flattened deposit

```toml
# config/oreveintweaker/shapes/lens.toml
stretch = [2, 0.5, 2]
fill = 1
holes = 0
```

### `curtain`: tall thin walls

```toml
# config/oreveintweaker/shapes/curtain.toml
stretch = [5, 5, 0.4]
fill = 0.06
holes = 0.1
```

| `seam`, size 3 | `lens`, size 4 | `curtain`, size 3 |
|---|---|---|
| ![](images/lib-seam.png) | ![](images/lib-lens.png) | ![](images/lib-curtain.png) |

### `cloud`: ore scattered through a zone

No ribbon and nine blocks out of ten left as they were: grains of ore in the rock, as real low-grade deposits.

```toml
# config/oreveintweaker/shapes/cloud.toml
fill = 1
holes = 0.9
```

### `lace`: a net of thin veinlets

```toml
# config/oreveintweaker/shapes/lace.toml
thickness = 0.4
fill = 0.05
holes = 0
```

### `shells`: hollow, winding chambers

```toml
# config/oreveintweaker/shapes/shells.toml
thickness = 2
fill = 0.5
hollow = 0.7
holes = 0
```

| `cloud`, size 1 | `lace`, size 2 | `shells`, size 3 |
|---|---|---|
| ![](images/lib-cloud.png) | ![](images/lib-lace.png) | ![](images/lib-shells.png) |

### Changing a built-in shape for every vein

A file named after one starts from it, so it only says what changes:

```toml
# config/oreveintweaker/shapes/layer.toml
holes = 0
fade = 5
```

### Making your own

Start from the closest one and change **one value at a time**: [each value in pictures](Options-in-pictures#thickness).

| You want | Change |
|---|---|
| fatter, and further apart | `thickness` up |
| fatter, in the same place | `fill` up |
| a solid lump | `fill = 1`, `holes = 0` |
| something to walk along inside | `thickness` up, then `hollow` up |
| taller | the middle number of `stretch` up, the two others down |
| a clean cut at the top and bottom | `fade = 0` |
| more blocks | none of these: `size` or `frequency` |

## `size` means the same for every shape

At the same `size`, every shape places about as many blocks. `column` and `layer` read the vein noises
stretched, which moves where the values are but not how often they occur.

A vanilla vein fills only 2.6% of its zone (its ribbons, with holes), while a `mass` fills all of it,
so a mass's zone is made smaller to match: at `size = 1` you get **fewer, smaller blobs, but solid
ones**. In a small area you may find none; over a large one there are as many blocks as a ribbon vein.

Measured with the real algorithm at 3 million random points per vein, against `ribbon` at the same
size:

| Size | `column` | `layer` | `mass` |
|---|---|---|---|
| 0.5 | | | -6% |
| 1 | +2% | +3% | -3% |
| 2 | | | -6% |

A mass loses a little more to the 20 blocks where every vein thins out at its ends, so the shorter its
height range, the further below. Below `size = 0.4`, a mass reaches the end of the measured table and
stays a little bigger than asked.

This holds for your own shapes too: a fuller, thicker or stretched vein does not have more blocks, it has
them elsewhere. To have more, raise `size` or `frequency`. [Measured](Precision#free-sizes-and-shapes-160).

## Heights

- A tall `column` needs a tall height range to show: in 40 blocks of height, a pillar is cut by the
  thinning at both ends.
- A `layer` reads best with `min_y` and `max_y` 30 to 60 blocks apart.
