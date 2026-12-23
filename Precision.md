The multipliers were calibrated against measurements of vanilla generation, then checked in game, two
ways:

- the **volume** of the vein region, which `size` is calibrated on: the mod logs it at every world load
  in its development build (`vein volume vs vanilla with the current config: copper x1.95`);
- the **blocks placed**, counted over 576 fresh chunks (24 x 24) of one world, the same terrain for every
  row (copper and iron veins together).

| Setting | Volume | Blocks placed |
|---|---|---|
| `size = 0.5` | x0.51 | x0.46 |
| `size = 2` | x1.95 | x2.00 |
| `size = 3` | x2.92 | x2.97 |
| `size = 4.5` | x4.33 | x4.49 |
| `ore_amount = 2` | | x1.86 the ore |
| `raw_block_amount = 5` | | x4.55 the raw blocks |
| new vein, `size = 1` | x1.00 vanilla copper (noise sample, all heights) | see below |

Measured on 1.20.1. On 26.1 the volume figures are the same, and the blocks placed come out at x1.88 for
`size = 2` and x4.26 for `size = 4.5`: its terrain has fewer veins to begin with, so the blocks counted
differ even though the calibration is identical. Read the rows as "about": another seed moves them by a
few percent (the raw blocks are rare, a few hundred over the whole sample). Bigger veins are also
slightly richer at their core, as vanilla ones are: that is how the generator works.

## Why `size` is not a plain multiplier inside

Scaling vanilla's vein toggle linearly gets it badly wrong: `size = 0.5` removed 97% of the veins. The
mod uses a measured table of how much of the vein heights each toggle threshold covers, so `size = 2`
really means twice the volume.

## Counts in one area say little on their own

Veins are long ribbons, so a 16 x 16 chunk area holds only a few of them: over six such areas of one
world, vanilla copper veins went from 1 to 53,818 blocks, and a new vein's blocks, against copper's, from
x0.22 to x25 (x0.32 over the six together). That is why every row above compares a setting with the
default on the **same** terrain.

It is also why a new vein counted over a single small area can look several times thinner than copper
without being so. Measured on the noise itself, over 300,000 points, a new vein at `size = 1` comes out
at x0.80 of copper's volume and x1.01 of iron's: it reads the noise at iron's heights, where it is a
little weaker than at copper's.

## Newer measurements (1.4.0)

| What | Result |
|---|---|
| [Shapes](Shapes) against `ribbon`, same size, 3 million points | column +2%, layer +3%, mass -3% (size 1) and -6% (sizes 0.5 and 2) |
| [`near`](Where-veins-generate#near-another-vein), twin vein with the same seed | 41% of the twin's blocks in a size 4.5 master's zones, 42% predicted |
| [Biomes](Where-veins-generate#biomes), fresh world | a plains-only vein only in plains, an all-but-plains vein never in plains |
| [Surface](Vein-files#how-a-new-vein-generates), vein set to Y 0..200 | 98% of its blocks kept, 93% fewer left in the open |
| New veins and vanilla's vein noises | read directly, equal to vanilla's to the bit at every development start |

## `frequency` and the report's counts (1.5.0)

Test veins counted with `OVT_FREQTEST`: separate vein regions in 4 areas of 2048 x 2048 blocks, and the
blocks the real algorithm places at 2 million points of each vein's heights, against the
[reload report](Config-file#oreveintweaker-reload). The block volume is `frequency` x `size` in every case
(x1.01, x2.00, x1.97, x0.50, x2.44, x3.84 for products 1, 2, 2, 0.5, 2.5, 4).

| Vein | Veins per 10 x 10 chunks, report / counted | Ore per chunk, report / placed |
|---|---|---|
| Y -60..49, size 1 | 0.33 / 0.37 | 12 / 11.9 |
| Y -60..49, size 2, frequency 0.25, ore x0.5 | 0.058 / 0.061 | 3 / 2.84 |
| Y -60..49, size 0.5, frequency 4, ore x2 | 1.1 / 1.28 | 51 / 53.2 |
| Y -60..49, size 0.1, frequency 20 | 3.1 / 3.32 | 25 / 26.2 |
| Y -60..49, size 2, frequency 2 | 0.46 / 0.33 | |
| Y -60..49, size 0.05, frequency 50 | 4.8 / 3.0 | |
| Y -60..-20, size 1 | 0.28 / 0.31 | 3.1 / 2.99 |
| Y -60..-20, size 0.1, frequency 10 | 1.1 / 1.20 | 3.1 / 3.55 |
| Y -60..-10, size 1 | 0.28 / 0.33 | 4.4 / 3.54 |
| Y -60..250, size 1 | 0.49 / 0.50 | 39 / 37.5 |
| Y 0..400, size 1 | 0.57 / 0.61 | 52 / 46.6 |
| Y -60..49, `mass`, size 1 | 0.062 / 0.078 | 11 / 10.2 |
| Y -60..49, `column`, size 3 | 0.48 / 0.58 | 39 / 40.0 |
| Y -60..49, `layer`, size 1 | 0.037 / 0.061 | 12 / 12.3 |

The vein count rests on a measured table of vein regions by noise scale and threshold, 8 to 271 regions a
cell: the large totals (size 2 with frequency 2, size 0.05 with frequency 50) sit where it has the fewest,
and the `layer` count on only 40 regions. Ore per chunk is the vein's share of its heights times vanilla's
1 ore for 4 filler blocks, scaled by `ore_amount`.

## Free sizes and shapes (1.6.0)

Blocks the real algorithm places at 2 million points of each vein's heights, Y -60..49, against the
[reload report](Config-file#oreveintweaker-reload), and separate vein regions counted as above.

| Vein | Veins per 10 x 10 chunks, report / counted | Ore per chunk, report / placed |
|---|---|---|
| `size = 5` | 0.17 / 0.17 | 64 / 65.5 |
| `size = 10` | 0.17 / 0.16 | 130 / 130 |
| `size = 20` | 0.17 / 0.19 | 260 / 259 |
| `thickness = 3`, size 1 | 0.33 / 0.35 | 12 / 10.8 |
| `stretch = [4, 4, 0.5]`, size 1 | 0.17 / 0.16 | 12 / 11.4 |
| `fill = 0.3`, `holes = 0`, size 1 | 0.14 / 0.14 | 11 / 9.6 |
| `tube` of the [Shapes](Shapes#your-own-shapes) page, size 1 | 0.19 / 0.13 | 14 / 12.5 |

`ore_percent = 40` with `"core"` places 39.9% to 40.0% ore, in a tube and in a `mass`. A `frequency` x `size` of
450 fills 70% of the rock: all of it, but the 30% of holes.

Every vein file of 1.5.0 tested (12, covering its options) places the same blocks in 1.6.0, compared at a million
points each.

## The recipes and ordinary ore

[What vanilla gives](Balancing#what-vanilla-gives) was counted over 256 fresh chunks of the Overworld and of the Nether
(1.20.1, large veins off), and the [pack of eight veins](Recipe-packs#every-vanilla-ore-as-veins) over 576 of the Overworld,
with the [datapack](Balancing#only-veins-no-scattered-ore) that removes ordinary ore. The same datapack without any vein left
none of the sixteen ores of the Overworld in 256 chunks.

[Two files with one seed](Recipes#two-ores-one-vein), over 400 chunks: with rocks, 8,650 copper ores from Y -6 to 50 and
8,265 gold ones from Y -50 to 7; with a biome, gold in that biome only, iron only outside it, and as many of the two
together as the vein has alone, to the block.

Every vein and shape file of this wiki is read by the mod itself before it is published, and the counts under the
recipes are its own report.

## Cost (1.6.0)

400 fresh chunks of the same place, on 1.20.1 without other mods, 8 veins of `size = 2` from Y -50 to 60:

| Veins | Time per chunk | Per vein |
|---|---|---|
| none | 72.8 ms | |
| 8 | 82.8 and 83.6 ms | +1.3 ms: 0.8% per 50 blocks of height |
| 8 with `match_rock` | 85.4 and 87.7 ms | +1.7 ms: 1.1% per 50 blocks of height |

Before 1.6.0 skipped the places where a vein cannot be, the same 8 veins took 111 and 108 ms. The blocks are the
same: on 21 veins and 150 chunks each, not one block of a vein was in a skipped place.

In a pack whose terrain and structures take longer, the same milliseconds are a smaller share.
