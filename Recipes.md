The parts for `[copper]` and `[iron]` go in the matching section of `config/oreveintweaker-common.toml`,
in place of the same key; anything you do not paste stays as it is. A new vein is a
[file of its own](Vein-files), named in its first line.

## One-liners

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

**Copper veins become zinc veins** (Create).
```toml
[copper]
    ore = "create:zinc_ore"
    raw_block = "create:raw_zinc_block"
```

## New veins

**Gold veins at iron's heights**
```toml
# config/oreveintweaker/veins/gold.toml
ore = "minecraft:deepslate_gold_ore"
raw_block = "minecraft:raw_gold_block"
filler = "minecraft:smooth_basalt"
min_y = -60
max_y = -10
```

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

**Anthracite only inside the coal veins** (1.4.0), with any mod's anthracite ore.
```toml
# config/oreveintweaker/veins/anthracite.toml
near = "coal"
size = 2.0
ore = "mymod:anthracite_ore"
filler = "minecraft:basalt"
min_y = -30
max_y = 40
```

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

**Coal, in the block of each rock** (1.6.0): Mineralogy's rocks with KubeJS ores. The page
[Ore by rock](Ore-by-rock) explains how the blocks are found.
```toml
# config/oreveintweaker/veins/rock_coal.toml
ore = "minecraft:coal_ore"
match_rock = true                    # finds minecraft:deepslate_coal_ore, kubejs:slate_coal_ore...
ore_by_rock = ["mineralogy:marble = kubejs:charbon_blanc"]   # ...and this one has a name of its own
ore_percent = 60                     # no filler: the other 40% stay the rock they are
size = 6
min_y = -30
max_y = 90
```

**Giant iron pillars, ore inside and crust outside** (1.6.0)
```toml
# config/oreveintweaker/veins/iron_pillars.toml
shape = "column"
thickness = 3
holes = 0
size = 20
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

**Many small pockets** (1.6.0): solid, scattered, all ore.
```toml
# config/oreveintweaker/veins/lapis_pockets.toml
shape = "mass"
size = 0.1
frequency = 20
ore_percent = 100
ore = "minecraft:lapis_ore"
ore_deepslate = "minecraft:deepslate_lapis_ore"
min_y = -40
max_y = 40
```

## Complete setups

**Expert pack: rare veins, each one a jackpot**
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

**Create pack: zinc gets its own veins**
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

**Gold rush: the deep is gold and redstone**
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

**Builder pack: huge stone bands, no free ore**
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
