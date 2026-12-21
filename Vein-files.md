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

## Every option

| Option | Default | Limits | What it does |
|---|---|---|---|
| `ore` | **required** | | Block of the ore, or a [palette](Config-file#palettes) |
| `filler` | **required** | | Block the ore sits in |
| `min_y`, `max_y` | **required** | `-2032` to `2031` | Height range, any size |
| `enabled` | `true` | | `false` = ignored |
| `size` | `1.0` | `0` to `4.5` | Size of each vein, `1.0` = about the veins of one vanilla type |
| `frequency` | `1.0` | `0.1` to `100` | How many veins, [below](#frequency) **(1.5.0)** |
| `ore_amount` | `1.0` | `0` to `5` | Ore vs filler, as for [copper and iron](Config-file) |
| `raw_block_amount` | `1.0` | `0` to `50` | Raw blocks among the ore |
| `raw_block` | the `ore` block | | Block of the raw ore blocks |
| `ore_deepslate` | none | | The ore in deepslate, [below](#ore_deepslate) **(1.4.0)** |
| `seed` | the file name | any text | Decides the ribbons, [below](#seed) **(1.4.0)** |
| `shape` | `"ribbon"` | `"ribbon"`, `"column"`, `"layer"`, `"mass"` | See [Shapes](Shapes) **(1.4.0)** |
| `dimensions` | the Overworld | ids, or `["*"]` | See [Where veins generate](Where-veins-generate#dimensions) **(1.4.0)** |
| `biomes`, `except_biomes` | every biome | ids or `#tags` | See [Where veins generate](Where-veins-generate#biomes) **(1.4.0)** |
| `near` | none | a vein's name, `"copper"`, `"iron"` | Only inside another vein's zones, see [near](Where-veins-generate#near-another-vein) **(1.4.0)** |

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
- **Where veins meet**: a vanilla vein wins over a new one. Between new veins, a vein with
  [`near`](Where-veins-generate#near-another-vein) wins, then the config's slots, then the files in
  alphabetical order.
- **Cost**: each vein adds about **1 to 2% to chunk generation time** (measured on 1.20.1, at 50 to 60
  blocks of height). Past 16 veins the log says so. A dimension that no vein names costs nothing.

## `frequency`

**(1.5.0)** `size` sets how big each vein is, `frequency` how many there are:

```toml
size = 0.2        # small veins...
frequency = 10    # ...ten times as many as vanilla copper's
```

- The blocks are **`frequency` x `size`** times vanilla copper's: 2 here. That product is limited to
  `4.5`, where nearly all the vein heights are vein, so many veins have to be small ones.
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

- To **rename a file** without changing its vein, set `seed` to the old name.
- To **try other ribbons**, change the seed (for the chunks generated afterwards).
- Two veins with the same seed lie on top of each other; the reload report says so.
