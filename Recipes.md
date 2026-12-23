Files to paste, by what you want. Bigger sets are on two other pages:

- **[Recipes for mods](Recipe-mods)**: Create, Mekanism, Immersive Engineering, Powah, Mineralogy and others;
- **[Whole packs](Recipe-packs)**: every vanilla ore as veins, a new Nether, ores by region...

**How to use one.** A block that starts with `# config/oreveintweaker/veins/name.toml` is a [vein file](Vein-files): make
that file. The parts with `[copper]` or `[iron]` go in the same section of `config/oreveintweaker-common.toml`, in place of the
same key. Then `/oreveintweaker reload`, and new chunks.

The line under each vein is what the game's report says of it: how many there are, and how much ore they add
([what vanilla gives](Balancing#what-vanilla-gives), to compare).

**On this page:** [copper and iron](#copper-and-iron) · [one vein per ore](#one-vein-per-ore) ·
[veins with a look](#veins-with-a-look) · [in one place only](#in-one-place-only) ·
[several ores together](#several-ores-together) · [not ores](#not-ores)

## Copper and iron

In `config/oreveintweaker-common.toml`.

**No large veins at all**
```toml
[copper]
    enabled = false
[iron]
    enabled = false
```

**Rarer but richer iron**: fewer veins, each one worth finding.
```toml
[iron]
    size = 0.5
    ore_amount = 2.0
```

**Huge copper veins**, for a building or tech pack.
```toml
[copper]
    size = 3.0
```

**Decorative only**: the granite and tuff ribbons stay, the ore goes.
```toml
[copper]
    ore_amount = 0.0
[iron]
    ore_amount = 0.0
```

**Raw blocks as a prize**: ten times as many, the rest unchanged.
```toml
[iron]
    raw_block_amount = 10.0
```

**Copper veins become zinc veins** (Create).
```toml
[copper]
    ore = "create:zinc_ore"
    raw_block = "create:raw_zinc_block"
```

**Copper with a little gold in it**: one ore in twenty.
```toml
[copper]
    ore = "minecraft:copper_ore*19, minecraft:gold_ore"
```

**A mixed rock around the iron**
```toml
[iron]
    filler = "minecraft:tuff*6, minecraft:smooth_basalt*3, minecraft:calcite"
```

**Copper under the oceans only**: a reason to dive.
```toml
[copper]
    size = 3.0
    biomes = ["#minecraft:is_ocean"]
```

**No iron vein in the deep dark**, so that ancient cities stay a trap and not a mine.
```toml
[iron]
    except_biomes = ["minecraft:deep_dark"]
```

## One vein per ore

Each of these stands alone. For all of them at once, balanced with one another, take
[this pack](Recipe-packs#every-vanilla-ore-as-veins).

**Gold veins at iron's heights**
```toml
# config/oreveintweaker/veins/gold.toml
ore = "minecraft:deepslate_gold_ore"
raw_block = "minecraft:raw_gold_block"
filler = "minecraft:smooth_basalt"
min_y = -60
max_y = -10
```
*About 0.28 veins per 10x10 chunks, 4.4 ore per chunk, 7,800 blocks per vein.*

**Coal veins that turn to deepslate coal below Y 0** (1.4.0)
```toml
# config/oreveintweaker/veins/coal.toml
ore = "minecraft:coal_ore"
ore_deepslate = "minecraft:deepslate_coal_ore"
raw_block = "minecraft:coal_block"
filler = "minecraft:andesite"
min_y = -30
max_y = 60
```
*About 0.32 veins per 10x10 chunks, 9.8 ore per chunk, 16,000 blocks per vein.*

**Redstone low down**, in dark basalt that makes the red stand out.
```toml
# config/oreveintweaker/veins/redstone.toml
ore = "minecraft:deepslate_redstone_ore"
filler = "minecraft:basalt"
ore_percent = 30
min_y = -60
max_y = -15
size = 0.6
frequency = 2
```
*About 0.48 veins per 10x10 chunks, 6.8 ore per chunk, 4,800 blocks per vein.*

**Many small lapis pockets** (1.6.0): solid, scattered, all ore.
```toml
# config/oreveintweaker/veins/lapis_pockets.toml
shape = "mass"
size = 0.1
frequency = 8
ore_percent = 100
ore = "minecraft:lapis_ore"
ore_deepslate = "minecraft:deepslate_lapis_ore"
min_y = -40
max_y = 40
```
*About 0.21 veins per 10x10 chunks, 30 ore per chunk, 14,000 blocks per vein.*

**A diamond lode**: very rare, very deep, and worth a base next to it (1.6.0).
```toml
# config/oreveintweaker/veins/diamond_lode.toml
shape = "mass"
size = 1.5
frequency = 0.5
ore = "minecraft:deepslate_diamond_ore"
filler = "minecraft:blackstone"
ore_percent = 6
ore_layout = "core"
min_y = -58
max_y = -10
```
*About 0.036 veins per 10x10 chunks, 0.69 ore per chunk, 32,000 blocks per vein.*

**Emerald pillars in the mountains** (1.4.0)
```toml
# config/oreveintweaker/veins/mountain_emerald.toml
shape = "column"
biomes = ["#minecraft:is_mountain"]
ore = "minecraft:emerald_ore"
ore_deepslate = "minecraft:deepslate_emerald_ore"
filler = "minecraft:calcite"
min_y = -20
max_y = 160
```
*About 1.6 veins per 10x10 chunks, 22 ore per chunk, 7,100 blocks per vein.*

**Shallow iron for the first days**: small, frequent, close to the grass.
```toml
# config/oreveintweaker/veins/starter_iron.toml
size = 0.1
frequency = 12
ore = "minecraft:iron_ore"
filler = "minecraft:granite"
ore_percent = 35
min_y = 40
max_y = 110
```
*About 1.6 veins per 10x10 chunks, 15 ore per chunk, 2,800 blocks per vein.*

## Veins with a look

**A real coal seam** (1.6.0): a flat black bed that runs for hundreds of blocks. Its shape is
[here](Shapes#seam-a-flat-bed-as-coal-really-lies).
```toml
# config/oreveintweaker/shapes/seam.toml
stretch = [3, 0.2, 3]
fill = 1
holes = 0.05
fade = 4
```
```toml
# config/oreveintweaker/veins/coal_seam.toml
shape = "seam"
size = 0.4
frequency = 5
ore = "minecraft:coal_ore"
raw_block = "minecraft:coal_block"
filler = "minecraft:tuff"
ore_percent = 70
raw_percent = 2
min_y = 10
max_y = 70
```
*About 0.015 veins per 10x10 chunks, 54 ore per chunk, 500,000 blocks per vein.*

![A coal seam](images/recipe-seam.png)

**Giant iron pillars, ore inside and crust outside** (1.6.0): a showpiece, with more iron than all of vanilla's. Lower `size` in a
pack where iron matters.
```toml
# config/oreveintweaker/veins/iron_pillars.toml
shape = "column"
thickness = 3
holes = 0
size = 20
frequency = 0.15
ore_percent = 35
raw_percent = 5
ore_layout = "core"
ore = "minecraft:iron_ore"
ore_deepslate = "minecraft:deepslate_iron_ore"
raw_block = "minecraft:raw_iron_block"
filler = "minecraft:tuff"
min_y = -60
max_y = 120
```
*About 0.11 veins per 10x10 chunks, 130 ore per chunk, 300,000 blocks per vein.*

![Iron pillars](images/recipe-pillars.png)

**Amethyst tubes** (1.6.0): a shape of your own, hollow and upright.
```toml
# config/oreveintweaker/shapes/geode_tube.toml
stretch = [1, 5, 1]
thickness = 2.5
fill = 0.25
hollow = 0.6
holes = 0
```
```toml
# config/oreveintweaker/veins/amethyst.toml
shape = "geode_tube"
size = 2
ore = "minecraft:amethyst_block"
filler = "minecraft:calcite"
ore_percent = 50
ore_layout = "even"
min_y = -50
max_y = 50
```
*About 0.26 veins per 10x10 chunks, 54 ore per chunk, 42,000 blocks per vein.*

![Amethyst tubes](images/recipe-amethyst.png)

**Copper dust** (1.6.0): no vein to follow, but whole regions where the stone is full of copper.
```toml
# config/oreveintweaker/veins/copper_dust.toml
shape = "mass"
holes = 0.93
size = 0.7
ore = "minecraft:copper_ore"
ore_percent = 100
min_y = 0
max_y = 90
```
*About 0.24 veins per 10x10 chunks, 32 ore per chunk, 14,000 blocks per vein.*

![Copper dust](images/recipe-dust.png)

**Quartz veinlets in granite only** (1.6.0): white threads through the pink rock, and nowhere else.
```toml
# config/oreveintweaker/veins/quartz_threads.toml
thickness = 0.4
fill = 0.08
holes = 0
size = 4
ore = "minecraft:quartz_block"
ore_percent = 100
rocks = ["minecraft:granite"]
min_y = -20
max_y = 120
```

**The mother lode** (1.6.0): one enormous gold vein for a whole country. Give players a map, or a rumour.
```toml
# config/oreveintweaker/veins/mother_lode.toml
size = 20
frequency = 0.1
ore = "minecraft:gold_ore"
ore_deepslate = "minecraft:deepslate_gold_ore"
raw_block = "minecraft:raw_gold_block"
filler = "minecraft:diorite"
ore_percent = 15
raw_percent = 0.5
min_y = -50
max_y = 50
```
*About 0.017 veins per 10x10 chunks, 18 ore per chunk, 670,000 blocks per vein.*

## In one place only

**Gold sheets under the deserts** (1.4.0)
```toml
# config/oreveintweaker/veins/desert_gold.toml
shape = "layer"
biomes = ["minecraft:desert", "#minecraft:is_badlands"]
ore = "minecraft:gold_ore"
ore_deepslate = "minecraft:deepslate_gold_ore"
filler = "minecraft:sandstone"
min_y = -10
max_y = 40
```
*About 0.029 veins per 10x10 chunks, 6.1 ore per chunk, 110,000 blocks per vein.* (before the biomes)

**Ice and diamonds under the snow**
```toml
# config/oreveintweaker/veins/frozen_diamond.toml
shape = "column"
biomes = ["minecraft:snowy_plains", "minecraft:ice_spikes", "minecraft:snowy_taiga", "minecraft:frozen_peaks"]
ore = "minecraft:diamond_ore"
filler = "minecraft:packed_ice*3, minecraft:blue_ice"
ore_percent = 4
size = 1.5
min_y = 0
max_y = 100
```
*About 1.1 veins per 10x10 chunks, 3.4 ore per chunk, 7,400 blocks per vein.* (before the biomes)

**Prismarine under the seas**
```toml
# config/oreveintweaker/veins/sea_lantern.toml
biomes = ["#minecraft:is_ocean"]
ore = "minecraft:sea_lantern"
filler = "minecraft:prismarine*2, minecraft:dark_prismarine"
ore_percent = 8
size = 2
min_y = -20
max_y = 40
```
*About 0.2 veins per 10x10 chunks, 4.9 ore per chunk, 30,000 blocks per vein.* (before the biomes)

**Ancient debris deposits in the Nether** (1.4.0)
```toml
# config/oreveintweaker/veins/nether_debris.toml
dimensions = ["minecraft:the_nether"]
shape = "mass"
size = 0.5
ore = "minecraft:ancient_debris"
filler = "minecraft:blackstone"
min_y = 8
max_y = 40
```
*About 0.029 veins per 10x10 chunks, 0.57 ore per chunk, 10,000 blocks per vein.*

**Quartz arches in the Nether**, over the lava sea.
```toml
# config/oreveintweaker/veins/nether_quartz.toml
dimensions = ["minecraft:the_nether"]
ore = "minecraft:nether_quartz_ore"
raw_block = "minecraft:quartz_block"
filler = "minecraft:smooth_basalt"
ore_percent = 35
raw_percent = 2
size = 2
min_y = 32
max_y = 120
```
*About 0.22 veins per 10x10 chunks, 37 ore per chunk, 45,000 blocks per vein.*

**Amethyst in obsidian, inside the End islands**
```toml
# config/oreveintweaker/veins/end_crystal.toml
dimensions = ["minecraft:the_end"]
ore = "minecraft:amethyst_block"
filler = "minecraft:obsidian*3, minecraft:crying_obsidian"
ore_percent = 25
size = 3
min_y = 5
max_y = 80
```
*About 0.11 veins per 10x10 chunks, 32 ore per chunk, 120,000 blocks per vein.*

**In every dimension at once**, mods' ones included.
```toml
# config/oreveintweaker/veins/everywhere_glow.toml
dimensions = ["*"]
ore = "minecraft:glowstone"
ore_percent = 100
size = 0.3
min_y = 10
max_y = 60
```
*About 0.22 veins per 10x10 chunks, 5.8 ore per chunk, 2,600 blocks per vein.*

## Several ores together

### A mixed vein

A [palette](Config-file#palettes): iron, with some gold and a rare diamond.
```toml
# config/oreveintweaker/veins/polymetal.toml
ore = "minecraft:iron_ore*70, minecraft:gold_ore*28, minecraft:diamond_ore*2"
ore_deepslate = "minecraft:deepslate_iron_ore*70, minecraft:deepslate_gold_ore*28, minecraft:deepslate_diamond_ore*2"
filler = "minecraft:tuff"
min_y = -50
max_y = 30
```
*About 0.31 veins per 10x10 chunks, 8.4 ore per chunk, 14,000 blocks per vein.*

### One ore inside another

The filler may be an ore too. With `"core"`, a heart of gold in a crust of copper (1.6.0).
```toml
# config/oreveintweaker/veins/gold_heart.toml
ore = "minecraft:gold_ore"
filler = "minecraft:copper_ore"
ore_percent = 15
ore_layout = "core"
thickness = 2
fill = 0.15
holes = 0
size = 1.5
min_y = 10
max_y = 80
```
*About 0.23 veins per 10x10 chunks, 7.4 ore per chunk, 22,000 blocks per vein.* (the gold; the other 85% is copper)

![Gold inside, copper outside](images/recipe-heart.png)

### Two ores, one vein

Two files with the **same `seed`**, heights, shape and size are the same vein, block for block. Give each its own
rocks, and the vein **changes ore as it goes from stone to deepslate** (1.6.0):
```toml
# config/oreveintweaker/veins/shift_top.toml
seed = "shift"
rocks = ["#minecraft:stone_ore_replaceables"]
ore = "minecraft:copper_ore"
ore_percent = 40
size = 3
min_y = -50
max_y = 50
```
```toml
# config/oreveintweaker/veins/shift_bottom.toml
seed = "shift"
rocks = ["#minecraft:deepslate_ore_replaceables"]
ore = "minecraft:deepslate_gold_ore"
ore_percent = 40
size = 3
min_y = -50
max_y = 50
```

The report warns that one hides the other: it would, if both could take the same block. It works with biomes as
well, for a vein that is gold in the desert and iron anywhere else:
```toml
# config/oreveintweaker/veins/region_desert.toml
seed = "region"
biomes = ["minecraft:desert"]
ore = "minecraft:gold_ore"
filler = "minecraft:sandstone"
min_y = 0
max_y = 60
```
```toml
# config/oreveintweaker/veins/region_other.toml
seed = "region"
except_biomes = ["minecraft:desert"]
ore = "minecraft:iron_ore"
filler = "minecraft:granite"
min_y = 0
max_y = 60
```

### Richer as you go down

Three files, each with its share of the depth.
```toml
# config/oreveintweaker/veins/iron_poor.toml
ore = "minecraft:iron_ore"
filler = "minecraft:granite"
ore_percent = 10
min_y = 20
max_y = 80
```
```toml
# config/oreveintweaker/veins/iron_medium.toml
ore = "minecraft:iron_ore"
ore_deepslate = "minecraft:deepslate_iron_ore"
filler = "minecraft:andesite"
ore_percent = 25
min_y = -20
max_y = 40
```
```toml
# config/oreveintweaker/veins/iron_rich.toml
ore = "minecraft:deepslate_iron_ore"
raw_block = "minecraft:raw_iron_block"
filler = "minecraft:tuff"
ore_percent = 50
raw_percent = 5
min_y = -60
max_y = 0
```

### An ore that follows another

**Anthracite only inside the coal veins** (1.4.0), with any mod's anthracite ore. `coal` is the vein
[above](#one-vein-per-ore).
```toml
# config/oreveintweaker/veins/anthracite.toml
near = "coal"
size = 2.0
ore = "mymod:anthracite_ore"
filler = "minecraft:basalt"
min_y = -30
max_y = 40
```

**Clues around a treasure** (1.4.0): specks of calcite wherever a [diamond lode](#one-vein-per-ore) is around. A player who
sees them in a cave wall knows to dig.
```toml
# config/oreveintweaker/veins/diamond_clue.toml
near = "diamond_lode"
size = 4
holes = 0.85
ore = "minecraft:calcite"
ore_percent = 100
min_y = -58
max_y = -10
```

### The ore of each rock

**Coal, in the block of each rock** (1.6.0): Mineralogy's rocks with KubeJS ores. The page
[Ore by rock](Ore-by-rock) explains how the blocks are found.
```toml
# config/oreveintweaker/veins/rock_coal.toml
ore = "minecraft:coal_ore"
match_rock = true                    # finds minecraft:deepslate_coal_ore, kubejs:slate_coal_ore...
ore_by_rock = ["mineralogy:marble = kubejs:charbon_blanc"]   # ...and this one has a name of its own
ore_percent = 60                     # no filler: the other 40% stay the rock they are
size = 3
min_y = -30
max_y = 90
```
*About 0.12 veins per 10x10 chunks, 130 ore per chunk, 180,000 blocks per vein.*

## Not ores

`ore` is only a name: any full block works. With `ore_percent = 100` and no filler, a vein is a deposit of that block.

**Calcite cliffs inside**: big pale bodies for builders.
```toml
# config/oreveintweaker/veins/calcite_mass.toml
shape = "mass"
size = 4
ore = "minecraft:calcite"
ore_percent = 100
min_y = 0
max_y = 100
```
*About 0.15 veins per 10x10 chunks, 210 ore per chunk, 130,000 blocks per vein.*

**Coloured bands**: three clays, mixed.
```toml
# config/oreveintweaker/veins/terracotta_bands.toml
shape = "layer"
size = 3
ore = "minecraft:terracotta*2, minecraft:orange_terracotta, minecraft:yellow_terracotta"
ore_percent = 100
min_y = 20
max_y = 70
```
*About 0.021 veins per 10x10 chunks, 94 ore per chunk, 460,000 blocks per vein.*

**Ore that bites**: a coal vein with silverfish in its filler.
```toml
# config/oreveintweaker/veins/infested_coal.toml
ore = "minecraft:coal_ore"
filler = "minecraft:stone*9, minecraft:infested_stone"
ore_percent = 45
size = 0.4
frequency = 4
min_y = 0
max_y = 60
```
*About 0.88 veins per 10x10 chunks, 22 ore per chunk, 5,400 blocks per vein.*

**Fossils**: bones in dripstone, for a palaeontology theme.
```toml
# config/oreveintweaker/veins/fossil.toml
size = 0.15
frequency = 5
ore = "minecraft:bone_block"
filler = "minecraft:dripstone_block*4, minecraft:coarse_dirt"
ore_percent = 40
ore_layout = "core"
min_y = 0
max_y = 60
```
*About 0.79 veins per 10x10 chunks, 8.4 ore per chunk, 2,700 blocks per vein.*
