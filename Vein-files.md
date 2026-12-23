A new kind of vein is **one small TOML file** in `config/oreveintweaker/veins/`. As many files as you
want, one vein each; `/oreveintweaker reload` applies them (or a restart).

```toml
# config/oreveintweaker/veins/zinc.toml
size = 1.5
ore = "create:zinc_ore*3, minecraft:copper_ore"
raw_block = "create:raw_zinc_block"
filler = "minecraft:calcite"
min_y = -20
max_y = 60
```

Every start writes **`_example.toml`** in that folder, with every option explained: copy it under
another name and edit the copy. Files starting with `_` are ignored, and this one is rewritten at every
start, so it always matches the installed version.

**See also:** [your first vein, step by step](Your-first-vein) · [each option in pictures](Options-in-pictures) ·
[recipes](Recipes) · [names to copy](Names)

## A file with everything in it

No vein needs all of this: it shows how each option is written. Only `ore`, `min_y` and `max_y` are required, and the
order does not matter.

```toml
# config/oreveintweaker/veins/all_options.toml
enabled = true
seed = "all_options"

# how big, how many, how high
size = 1.5
frequency = 2.0
min_y = -40
max_y = 100

# blocks
ore = "minecraft:emerald_ore*3, minecraft:diamond_ore"
ore_deepslate = "minecraft:deepslate_emerald_ore*3, minecraft:deepslate_diamond_ore"
raw_block = "minecraft:emerald_block"
filler = "minecraft:calcite*3, minecraft:diorite"
ore_percent = 20
raw_percent = 0.2
ore_layout = "core"

# shape: a name, then what this vein changes in it
shape = "column"
stretch = [0.7, 3, 0.7]
thickness = 1.5
fill = 0.1
hollow = 0.2
holes = 0.1
fade = 10

# where
dimensions = ["minecraft:overworld"]
biomes = ["#minecraft:is_mountain", "#minecraft:is_hill"]
except_biomes = ["minecraft:deep_dark"]
near = "copper"

# rock
match_rock = true
ore_by_rock = ["minecraft:tuff = minecraft:deepslate_emerald_ore"]
rocks = ["#minecraft:base_stone_overworld"]
except_rocks = ["minecraft:andesite"]
```

## Every option

| Option | Default | Limits | What it does |
|---|---|---|---|
| `ore` | **required** | | Block of the ore, or a [palette](Config-file#palettes) |
| `filler` | the rock already there | | Block the ore sits in **(1.6.0: was required)** |
| `min_y`, `max_y` | **required** | `-2032` to `2031` | Height range, any size |
| `enabled` | `true` | | `false` = ignored |
| `size` | `1.0` | `0` to `100` | Size of each vein, `1.0` = about the veins of one vanilla type, [below](#big-sizes) **(1.6.0: was 4.5 at most)** |
| `frequency` | `1.0` | `0.1` to `100` | How many veins, [below](#frequency) **(1.5.0)** |
| `ore_percent`, `raw_percent` | | `0` to `100` | What the vein is made of, [below](#what-a-vein-is-made-of) **(1.6.0)** |
| `ore_layout` | `"vanilla"` | `"vanilla"`, `"even"`, `"core"` | Where the ore is in the vein, [below](#what-a-vein-is-made-of) **(1.6.0)** |
| `ore_amount` | `1.0` | `0` to `5` | Ore vs filler, as for [copper and iron](Config-file): the older way to write `ore_percent` |
| `raw_block_amount` | `1.0` | `0` to `50` | Raw blocks among the ore: the older way to write `raw_percent` |
| `raw_block` | the `ore` block | | Block of the raw ore blocks |
| `ore_deepslate` | none | | The ore in deepslate, [below](#ore_deepslate) **(1.4.0)** |
| `seed` | the file name | any text | Decides the ribbons, [below](#seed) **(1.4.0)** |
| `shape` | `"ribbon"` | `"ribbon"`, `"column"`, `"layer"`, `"mass"`, or yours | See [Shapes](Shapes) **(1.4.0; your own: 1.6.0)** |
| `stretch`, `thickness`, `fill`, `hollow`, `holes`, `fade` | the shape's | | Change the shape for this vein, see [Shapes](Shapes#every-value) **(1.6.0)** |
| `match_rock` | `false` | | Uses the ore's own block for each rock, see [Ore by rock](Ore-by-rock) **(1.6.0)** |
| `ore_by_rock` | none | `"rock = ore"` entries | The ore for a rock, by hand, see [Ore by rock](Ore-by-rock) **(1.6.0)** |
| `rocks`, `except_rocks` | every rock | ids or `#tags` | The rocks the vein goes in, see [Ore by rock](Ore-by-rock#only-some-rocks) **(1.6.0)** |
| `dimensions` | the Overworld | ids, or `["*"]` | See [Where veins generate](Where-veins-generate#dimensions) **(1.4.0)** |
| `biomes`, `except_biomes` | every biome | ids or `#tags` | See [Where veins generate](Where-veins-generate#biomes) **(1.4.0)** |
| `near` | none | a vein's name, `"copper"`, `"iron"` | Only inside another vein's zones, see [near](Where-veins-generate#near-another-vein) **(1.4.0)** |

Each [message of the report](Troubleshooting) is explained on its own page.

**A file that is wrong is skipped, never half-applied**, and the [reload report](Config-file#oreveintweaker-reload)
gives the reason. An option the mod does not know (a misspelt name) is ignored, and the report names it.

## How a new vein generates

- It is built by **vanilla's own vein algorithm**, with its own ribbons: it does not follow the copper or
  iron veins. `size = 1` gives about as much vein as one vanilla type ([measured](Precision)).
- **Any height**: `min_y` and `max_y` can be as far apart as you want **(1.4.0; it was cut to 110
  blocks)**. Veins thin out over the 20 blocks at each end, like vanilla ones.
- **Never on top of the ground (1.4.0)**: a vein that reaches the surface stops just under the grass,
  sand or sea floor; hills and mountains keep their veins inside. On a vein set to Y 0..200, 98% of its
  blocks were kept and 93% fewer were left in the open. The rest were opened later by a cave, a ravine
  or a lake, as these open the stone around them. Deeper down, cave walls and floors keep their veins.
- **Never in the bedrock (1.6.0)**: a vein stops 5 blocks before the lowest and highest layers of its
  dimension, where the bedrock is.
- **Caves**: caves and ravines cut through a vein, but some tunnels (the game's *carvers*) only dig the blocks of
  the tag `#minecraft:overworld_carver_replaceables` (`nether_carver_replaceables` in the Nether): stone, copper
  and iron ores are in it, gold or coal ores are not and stay hanging in the tunnel, about 1% of a vein. Add
  your vein's blocks to that tag with a datapack or KubeJS to have them dug.
- **Where veins meet**: a vanilla vein wins over a new one, and one that [looks at the rock](Ore-by-rock) comes
  after all the others. Between new veins, a vein with
  [`near`](Where-veins-generate#near-another-vein) wins, then the config's slots, then the files in
  alphabetical order.
- **Cost**: each vein adds about **1% to chunk generation time per 50 blocks of height**
  ([measured](Precision#cost-160), at `size = 2`) **(1.6.0; it was about 3%)**. Past 16 veins the log says so. A dimension that no vein names costs nothing.

## What a vein is made of

**(1.6.0)** In percent of the vein's blocks, the filler being the rest:

```toml
ore_percent = 24
raw_percent = 1
# so 75% filler
```

| | `ore_percent` | `raw_percent` | Filler |
|---|---|---|---|
| As vanilla | `19.6` | `0.4` | 80% |
| Rich | `40` | `1` | 59% |
| Only ore | `100` | | none |
| Decorative | `0` | | 100% |
| Raw blocks only | `0` | `10` | 90% |

Vanilla's veins are about 20% ore and 0.4% raw blocks. If the two add up to more than 100, they are
brought down to 100 and the reload report says so. `raw_percent` left out is 0.

`ore_layout` says where that ore is:

| Value | |
|---|---|
| `"vanilla"` | richer in the middle of the vein than at its ends, as vanilla's |
| `"even"` | the same everywhere |
| `"core"` | all the ore in the heart of the ribbons (or of a `mass`), the filler around it, like a crust |

[The three side by side](Options-in-pictures#ore_layout).

With `"vanilla"` the share is an average: large veins are a little richer. The older `ore_amount` and
`raw_block_amount` still work, and a file that uses them is unchanged: `ore_amount = 1` is 20% ore,
**`5` is 100%, so the filler never shows** (the reload report now says it). When a file has both, the percentages win.

**Without `filler`**, only the ore is placed and the rock around it stays what it is.

## Big sizes

**(1.6.0)** `size` goes up to 100, and `frequency` x `size` has no limit of its own.

- **Up to 4.5**, as before: the zones where veins are get wider, the ribbons do not change.
- **Above**, the ribbons get thicker, inside zones that stay apart from one another: `size = 20` gives big
  separate veins and not one that fills the world.

  ![size 20](images/size-20.png)

- **Around 270 all the rock is vein**, but the 30% of [holes](Shapes#every-value) of a vanilla ribbon: nothing
  more fits, and the reload report says so. That can be
  useful: [two ores, one vein](Recipes#two-ores-one-vein).

`[copper]` and `[iron]` stay at 4.5: those are vanilla's own ribbons, which the mod does not touch. Turn
them off and write a vein file for bigger ones.

## `frequency`

**(1.5.0)** `size` sets how big each vein is, `frequency` how many there are:

```toml
size = 0.2        # small veins...
frequency = 10    # ...ten times as many as vanilla copper's
```

[Maps of a few pairs](Options-in-pictures#size-and-frequency), and [how to choose](Balancing#which-option-moves-which-count).

- The blocks are **`frequency` x `size`** times vanilla copper's: 2 here. Above `4.5` the ribbons get
  [thicker](#big-sizes) to hold them **(1.6.0; it was the limit)**.
- `frequency = 1` is how every vein worked before: `size` alone, the vein is unchanged.
- The [reload report](Config-file#oreveintweaker-reload) gives the result in plain numbers: **veins per 10 x 10
  chunks, ore per chunk and blocks per vein**,
  to balance veins against each other. They are estimates: within about 20% in measured cases, and up to
  40% too high for many small veins in a large total (`frequency` x `size` above 2.5), where veins start
  to merge into one another ([measured](Precision#frequency-and-the-reports-counts-150)). A taller height range holds more veins,
  though not in proportion: a vein region is taller than most ranges, which cut it rather than lose it.
- How: the mod reads the noise that decides where veins are at a finer or coarser scale, without
  touching the ribbons inside them. A finer scale gives more, smaller vein regions.

## `ore_deepslate`

**(1.4.0)** The ore to use in deepslate, the way vanilla does it: always below Y 0, never from Y 8, a
mix in between. Without it, a vein that crosses Y 0 puts its stone ore in the middle of the deepslate.
Only the ore changes: the raw blocks and the filler are the same at every height.

```toml
ore = "minecraft:coal_ore"
ore_deepslate = "minecraft:deepslate_coal_ore"
```

## `seed`

**(1.4.0)** The seed decides the vein's ribbons and its rolls; left out, it is the file name. A vein
keeps its shape whatever the other files are, so adding or removing a file never moves the others.

- To **rename a file** without changing its vein, set `seed` to the old name:
  ```toml
  # was zinc.toml, now create_zinc.toml
  seed = "zinc"
  ```
- To **try other ribbons**, change the seed (for the chunks generated afterwards).
- Two veins with the same seed lie on top of each other; the reload report says so.
