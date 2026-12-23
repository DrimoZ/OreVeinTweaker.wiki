Sets of files that go together. **How to use one** is at the top of [Recipes](Recipes); each set also works on its own, or as a
starting point.

**On this page:** [every vanilla ore as veins](#every-vanilla-ore-as-veins) · [expert](#expert-rare-veins-each-one-a-jackpot) ·
[an ore for each region](#an-ore-for-each-region) · [a geologist's world](#a-geologists-world) ·
[a new Nether](#a-new-nether) · [an End worth mining](#an-end-worth-mining) · [Create](#create-zinc-gets-its-own-veins) ·
[gold rush](#gold-rush-the-deep-is-gold-and-redstone) · [builders](#builders-huge-stone-bands-no-free-ore)

## Every vanilla ore as veins

Eight veins that give about what [vanilla's scattered ore](Balancing#what-vanilla-gives) does, for a world where one
**looks for a vein** instead of picking an ore here and there. It is made to go with the datapack
[Only veins, no scattered ore](Balancing#only-veins-no-scattered-ore), and with `[copper]` and `[iron]` off or on as you like.

| Vein | Heights | Veins per 10 x 10 chunks | Ore per chunk, report | Ore per chunk, **counted** | Scattered ore in vanilla |
|---|---|---|---|---|---|
| `v_coal` | 0 to 130 | 1.5 | 93 | 62 | 102 |
| `v_iron` | -60 to 80 | 1.6 | 86 | 83 | 77 |
| `v_copper` | -10 to 90 | 1.2 | 77 | 62 | 99 |
| `v_gold` | -60 to 30 | 1 | 26 | 28 | 26 |
| `v_redstone` | -60 to 10 | 1.2 | 38 | 43 | 36 |
| `v_lapis` | -40 to 50 | 1.4 | 26 | 23 | 25 |
| `v_diamond` | -60 to 0 | 1.2 | 14 | 12 | 15 |
| `v_emerald` | -20 to 200 | 1.7 | 20 (in its biomes) | no mountain there | mountains only |

Counted over 576 fresh chunks of 1.20.1, with the datapack. Coal and copper come out below the report because part of
their heights is [above the ground](Balancing#what-the-counts-leave-out): put `frequency = 8` in `v_coal` for about as much coal as vanilla.

```toml
# config/oreveintweaker/veins/v_coal.toml
ore = "minecraft:coal_ore"
ore_deepslate = "minecraft:deepslate_coal_ore"
filler = "minecraft:andesite"
ore_percent = 60
size = 0.4
frequency = 5
min_y = 0
max_y = 130
```
```toml
# config/oreveintweaker/veins/v_iron.toml
ore = "minecraft:iron_ore"
ore_deepslate = "minecraft:deepslate_iron_ore"
raw_block = "minecraft:raw_iron_block"
filler = "minecraft:tuff"
ore_percent = 40
raw_percent = 0.5
size = 0.5
frequency = 5
min_y = -60
max_y = 80
```
```toml
# config/oreveintweaker/veins/v_copper.toml
ore = "minecraft:copper_ore"
ore_deepslate = "minecraft:deepslate_copper_ore"
raw_block = "minecraft:raw_copper_block"
filler = "minecraft:granite"
ore_percent = 40
raw_percent = 0.5
size = 0.8
frequency = 4
min_y = -10
max_y = 90
```
```toml
# config/oreveintweaker/veins/v_gold.toml
ore = "minecraft:gold_ore"
ore_deepslate = "minecraft:deepslate_gold_ore"
raw_block = "minecraft:raw_gold_block"
filler = "minecraft:smooth_basalt"
ore_percent = 25
raw_percent = 0.3
size = 0.5
frequency = 4
min_y = -60
max_y = 30
```
```toml
# config/oreveintweaker/veins/v_redstone.toml
ore = "minecraft:redstone_ore"
ore_deepslate = "minecraft:deepslate_redstone_ore"
filler = "minecraft:basalt"
ore_percent = 40
size = 0.5
frequency = 5
min_y = -60
max_y = 10
```
```toml
# config/oreveintweaker/veins/v_lapis.toml
ore = "minecraft:lapis_ore"
ore_deepslate = "minecraft:deepslate_lapis_ore"
filler = "minecraft:calcite"
ore_percent = 35
size = 0.25
frequency = 6
min_y = -40
max_y = 50
```
```toml
# config/oreveintweaker/veins/v_diamond.toml
ore = "minecraft:diamond_ore"
ore_deepslate = "minecraft:deepslate_diamond_ore"
filler = "minecraft:blackstone"
ore_percent = 25
ore_layout = "core"
size = 0.3
frequency = 6
min_y = -60
max_y = 0
```
```toml
# config/oreveintweaker/veins/v_emerald.toml
ore = "minecraft:emerald_ore"
ore_deepslate = "minecraft:deepslate_emerald_ore"
filler = "minecraft:diorite"
ore_percent = 15
shape = "column"
biomes = ["#minecraft:is_mountain", "#minecraft:is_hill"]
min_y = -20
max_y = 200
```

**To make it harder**, divide every `frequency` by two. **To make it kinder at the start**, add the
[shallow iron](Recipes#one-vein-per-ore) of the other page.

## Expert: rare veins, each one a jackpot

```toml
[copper]
    size = 0.5              # half as many copper veins...
    ore_amount = 2.0        # ...with twice the ore inside
    raw_block_amount = 3.0  # and three times the raw blocks
[iron]
    size = 0.4
    ore_amount = 2.5
    raw_block_amount = 3.0
```

## An ore for each region

Where you settle decides what you have, and trade does the rest. Each vein is common at home and does not exist
elsewhere.
```toml
# config/oreveintweaker/veins/region_gold.toml
biomes = ["minecraft:desert", "#minecraft:is_badlands", "#minecraft:is_savanna"]
ore = "minecraft:gold_ore"
filler = "minecraft:red_sandstone"
ore_percent = 25
size = 0.6
frequency = 5
min_y = 0
max_y = 70
```
```toml
# config/oreveintweaker/veins/region_iron.toml
biomes = ["#minecraft:is_mountain", "#minecraft:is_hill", "#minecraft:is_taiga"]
ore = "minecraft:iron_ore"
filler = "minecraft:tuff"
ore_percent = 35
size = 0.6
frequency = 5
min_y = 0
max_y = 140
```
```toml
# config/oreveintweaker/veins/region_coal.toml
biomes = ["#minecraft:is_forest", "minecraft:plains", "minecraft:sunflower_plains", "minecraft:swamp"]
ore = "minecraft:coal_ore"
filler = "minecraft:andesite"
ore_percent = 50
size = 0.6
frequency = 5
min_y = 0
max_y = 80
```
```toml
# config/oreveintweaker/veins/region_lapis.toml
biomes = ["#minecraft:is_ocean", "#minecraft:is_river", "#minecraft:is_beach"]
ore = "minecraft:lapis_ore"
filler = "minecraft:prismarine"
ore_percent = 30
size = 0.6
frequency = 5
min_y = 0
max_y = 45
```
```toml
# config/oreveintweaker/veins/region_emerald.toml
biomes = ["#minecraft:is_jungle"]
ore = "minecraft:emerald_ore"
filler = "minecraft:mossy_cobblestone"
ore_percent = 12
size = 0.6
frequency = 5
min_y = 0
max_y = 70
```

They start at Y 0 on purpose: far below, cave biomes take the place of the surface's. For a pack with biome
mods, add the loader's [tags](Names#tags-of-the-mod-loader), such as `#forge:is_desert` or `#c:is_desert`.

## A geologist's world

(1.6.0) Every ore has a deposit of its own shape, close to how it lies in the real world: beds of coal, veinlets of gold in
quartz, copper spread through the rock, diamonds in pipes.
```toml
# config/oreveintweaker/shapes/geo_bed.toml
stretch = [3, 0.2, 3]
fill = 1
holes = 0.05
fade = 4
```
```toml
# config/oreveintweaker/shapes/geo_pipe.toml
stretch = [0.5, 6, 0.5]
fill = 1
holes = 0
fade = 10
```
```toml
# config/oreveintweaker/veins/geo_coal.toml
shape = "geo_bed"
size = 0.4
frequency = 6
ore = "minecraft:coal_ore"
filler = "minecraft:tuff"
ore_percent = 65
min_y = 20
max_y = 80
```
```toml
# config/oreveintweaker/veins/geo_copper.toml
shape = "mass"
holes = 0.9                         # grains of ore in the rock: a porphyry
size = 1.2
ore = "minecraft:copper_ore"
ore_deepslate = "minecraft:deepslate_copper_ore"
ore_percent = 100
min_y = -20
max_y = 70
```
```toml
# config/oreveintweaker/veins/geo_gold.toml
thickness = 0.5                     # thin threads of quartz, with gold inside
fill = 0.05
holes = 0
size = 1.5
ore = "minecraft:gold_ore"
ore_deepslate = "minecraft:deepslate_gold_ore"
filler = "minecraft:quartz_block"
ore_percent = 15
min_y = -60
max_y = 40
```
```toml
# config/oreveintweaker/veins/geo_iron.toml
shape = "layer"                     # banded iron
holes = 0
size = 2.5
ore = "minecraft:iron_ore"
ore_deepslate = "minecraft:deepslate_iron_ore"
filler = "minecraft:red_terracotta*2, minecraft:brown_terracotta"
ore_percent = 40
min_y = -40
max_y = 50
```
```toml
# config/oreveintweaker/veins/geo_diamond.toml
shape = "geo_pipe"                  # a kimberlite pipe
size = 0.8
frequency = 0.5
ore = "minecraft:diamond_ore"
ore_deepslate = "minecraft:deepslate_diamond_ore"
filler = "minecraft:blackstone*3, minecraft:magma_block"
ore_percent = 5
min_y = -60
max_y = 100
```

| `geo_coal` | `geo_gold` | `geo_diamond` |
|---|---|---|
| ![](images/geo-coal.png) | ![](images/geo-gold.png) | ![](images/geo-diamond.png) |

| Vein | Heights | Veins per 10 x 10 chunks | Ore per chunk | Blocks per vein |
|---|---|---|---|---|
| `geo_coal` | 20 to 80 | 0.018 | 58 | 500,000 |
| `geo_copper` | -20 to 70 | 0.25 | 56 | 23,000 |
| `geo_gold` | -60 to 40 | 0.31 | 12 | 27,000 |
| `geo_iron` | -40 to 50 | 0.029 | 58 | 510,000 |
| `geo_diamond` | -60 to 100 | 0.12 | 2 | 34,000 |

## A new Nether

Bigger reasons to go further than the first fortress.
```toml
# config/oreveintweaker/veins/n_quartz.toml
dimensions = ["minecraft:the_nether"]
ore = "minecraft:nether_quartz_ore"
raw_block = "minecraft:quartz_block"
filler = "minecraft:smooth_basalt"
ore_percent = 40
raw_percent = 2
size = 1.5
frequency = 2
min_y = 32
max_y = 120
```
```toml
# config/oreveintweaker/veins/n_gold.toml
dimensions = ["minecraft:the_nether"]
biomes = ["minecraft:crimson_forest", "minecraft:nether_wastes"]
ore = "minecraft:nether_gold_ore"
filler = "minecraft:blackstone*4, minecraft:gilded_blackstone"
ore_percent = 25
size = 1.5
min_y = 20
max_y = 110
```
```toml
# config/oreveintweaker/veins/n_debris.toml
dimensions = ["minecraft:the_nether"]
shape = "mass"
size = 1
frequency = 4
ore = "minecraft:ancient_debris"
filler = "minecraft:basalt"
ore_percent = 6
ore_layout = "core"
min_y = 8
max_y = 30
```
```toml
# config/oreveintweaker/veins/n_glow.toml
dimensions = ["minecraft:the_nether"]
biomes = ["minecraft:warped_forest"]
shape = "column"
size = 1.5
ore = "minecraft:shroomlight"
filler = "minecraft:warped_wart_block"
ore_percent = 20
min_y = 32
max_y = 120
```

| Vein | Heights | Veins per 10 x 10 chunks | Ore per chunk | Blocks per vein |
|---|---|---|---|---|
| `n_quartz` | 32 to 120 | 0.54 | 64 | 28,000 |
| `n_gold` (in its biomes) | 20 to 110 | 0.28 | 19 | 27,000 |
| `n_debris` | 8 to 30 | 0.19 | 0.77 | 6,800 |
| `n_glow` (in its biome) | 32 to 120 | 1.1 | 15 | 6,500 |

Counted as if all was netherrack: much of the Nether is open air, so there is less.

## An End worth mining

```toml
# config/oreveintweaker/veins/e_diamond.toml
dimensions = ["minecraft:the_end"]
ore = "minecraft:diamond_ore"
filler = "minecraft:obsidian"
ore_percent = 6
size = 1.5
min_y = 5
max_y = 75
```
```toml
# config/oreveintweaker/veins/e_amethyst.toml
dimensions = ["minecraft:the_end"]
shape = "mass"
size = 2
ore = "minecraft:amethyst_block"
filler = "minecraft:calcite"
ore_percent = 40
ore_layout = "core"
min_y = 5
max_y = 75
```

| Vein | Heights | Veins per 10 x 10 chunks | Ore per chunk | Blocks per vein |
|---|---|---|---|---|
| `e_diamond` | 5 to 75 | 0.27 | 3.3 | 20,000 |
| `e_amethyst` | 5 to 75 | 0.092 | 25 | 67,000 |

Counted as if all was end stone: the islands are only a part of it, so there is much less.

The main island, where the dragon is, gets them too. To leave it alone, add
`except_biomes = ["minecraft:the_end"]`: that biome is the main island's.

## Create: zinc gets its own veins

```toml
# config/oreveintweaker/veins/zinc.toml
# Copper and iron stay vanilla. Zinc veins run in calcite, through the copper heights.
size = 0.8                          # a bit rarer than copper
ore = "create:zinc_ore"
raw_block = "create:raw_zinc_block"
filler = "minecraft:calcite"
min_y = 0
max_y = 70
```

## Gold rush: the deep is gold and redstone

```toml
# config/oreveintweaker-common.toml
# The iron veins become gold veins, a little poorer since gold is precious...
[iron]
    ore = "minecraft:deepslate_gold_ore"
    raw_block = "minecraft:raw_gold_block"
    ore_amount = 0.6
```
```toml
# config/oreveintweaker/veins/deep_redstone.toml
# ...and redstone veins in calcite join them, deep down.
ore = "minecraft:deepslate_redstone_ore"
raw_block = "minecraft:redstone_block"
filler = "minecraft:calcite"
min_y = -60
max_y = -20
```

## Builders: huge stone bands, no free ore

```toml
# config/oreveintweaker-common.toml
# The veins stay as wide decorative ribbons of granite and tuff...
[copper]
    size = 2.5
    ore_amount = 0.0
[iron]
    size = 2.5
    ore_amount = 0.0
```
```toml
# config/oreveintweaker/veins/dripstone.toml
# ...and a third kind of ribbon, in dripstone. The ore is required but never appears: ore_amount is 0.
size = 2.0
ore_amount = 0.0
ore = "minecraft:coal_ore"
filler = "minecraft:dripstone_block"
min_y = 0
max_y = 60
```
