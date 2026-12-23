**(1.4.0)** Vein files only. One line:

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
nearer blocks brighter. They are drawn block by block by the mod's own algorithm, so they are exactly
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

`thickness` and `fill` both make fatter ribbons, in two ways: `thickness` enlarges the pattern, so ribbons
are also further apart; `fill` keeps them where they are and swells them until they touch.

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
