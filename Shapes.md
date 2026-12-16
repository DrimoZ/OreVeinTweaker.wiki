# Shapes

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

## Heights

- A tall `column` needs a tall height range to show: in 40 blocks of height, a pillar is cut by the
  thinning at both ends.
- A `layer` reads best with `min_y` and `max_y` 30 to 60 blocks apart.
