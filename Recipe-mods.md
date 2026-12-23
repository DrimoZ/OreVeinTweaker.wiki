Veins made of other mods' blocks. **How to use one** is at the top of [Recipes](Recipes).

The block names were read in the files of the mods themselves, in the versions for 1.18.2 to 1.21.1. A mod can rename a block:
if `/oreveintweaker reload` says `not in this game, left out`, look at the block with F3 and correct the name.

**Most mods have a config option to turn their own scattered ore off**: use it if the vein is meant to replace it.

**On this page:** [Create](#create) · [Mekanism](#mekanism) · [Immersive Engineering](#immersive-engineering) ·
[Powah](#powah) · [Applied Energistics 2](#applied-energistics-2) · [Mystical Agriculture](#mystical-agriculture) ·
[Draconic Evolution](#draconic-evolution) · [Thermal](#thermal) · [Mineralogy and other rock mods](#mineralogy-and-other-rock-mods) ·
[mods' dimensions](#mods-dimensions) · [one metal, several mods](#one-metal-several-mods)

## Create

**Zinc veins**, in the heights between copper and iron.
```toml
# config/oreveintweaker/veins/create_zinc.toml
ore = "create:zinc_ore"
ore_deepslate = "create:deepslate_zinc_ore"
raw_block = "create:raw_zinc_block"
filler = "minecraft:calcite"
ore_percent = 25
raw_percent = 0.5
min_y = -30
max_y = 70
```
*About 0.32 veins per 10x10 chunks, 14 ore per chunk, 17,000 blocks per vein.*

**Create's own stones as deposits**: what its decorative palettes are cut from, without a trip to the right hill.
```toml
# config/oreveintweaker/veins/create_stones.toml
shape = "mass"
size = 2
ore = "create:asurine, create:crimsite, create:ochrum, create:veridium"
ore_percent = 100
min_y = -20
max_y = 80
```
*About 0.099 veins per 10x10 chunks, 100 ore per chunk, 100,000 blocks per vein.*

That mixes the four. For one colour per deposit, make four files with a single block each.

## Mekanism

**Osmium**, the one it needs most.
```toml
# config/oreveintweaker/veins/mek_osmium.toml
ore = "mekanism:osmium_ore"
ore_deepslate = "mekanism:deepslate_osmium_ore"
raw_block = "mekanism:block_raw_osmium"
filler = "minecraft:diorite"
ore_percent = 25
raw_percent = 0.5
size = 1.5
min_y = -40
max_y = 80
```
*About 0.3 veins per 10x10 chunks, 27 ore per chunk, 35,000 blocks per vein.*

**Uranium, deep and in a crust you learn to recognise**
```toml
# config/oreveintweaker/veins/mek_uranium.toml
shape = "column"
thickness = 2
holes = 0.1
ore = "mekanism:deepslate_uranium_ore"
raw_block = "mekanism:block_raw_uranium"
filler = "minecraft:smooth_basalt"
ore_percent = 12
raw_percent = 0.3
ore_layout = "core"
size = 0.8
min_y = -60
max_y = 0
```
*About 1.1 veins per 10x10 chunks, 2.7 ore per chunk, 2,100 blocks per vein.*

**Lead and tin in one vein**, two for one.
```toml
# config/oreveintweaker/veins/mek_lead_tin.toml
ore = "mekanism:tin_ore*2, mekanism:lead_ore"
ore_deepslate = "mekanism:deepslate_tin_ore*2, mekanism:deepslate_lead_ore"
raw_block = "mekanism:block_raw_tin*2, mekanism:block_raw_lead"
filler = "minecraft:andesite"
ore_percent = 25
raw_percent = 0.5
min_y = -30
max_y = 90
```
*About 0.34 veins per 10x10 chunks, 18 ore per chunk, 20,000 blocks per vein.*

## Immersive Engineering

**Bauxite in flat beds**, as in the real world. Its shape file is on the [Shapes](Shapes#lens-a-flattened-deposit) page.
```toml
# config/oreveintweaker/shapes/lens.toml
stretch = [2, 0.5, 2]
fill = 1
holes = 0
```
```toml
# config/oreveintweaker/veins/ie_bauxite.toml
shape = "lens"
size = 0.4
frequency = 5
ore = "immersiveengineering:ore_aluminum"
ore_deepslate = "immersiveengineering:deepslate_ore_aluminum"
raw_block = "immersiveengineering:raw_block_aluminum"
filler = "minecraft:granite"
ore_percent = 45
raw_percent = 1
min_y = 20
max_y = 90
```
*About 0.033 veins per 10x10 chunks, 28 ore per chunk, 190,000 blocks per vein.*

**Silver and lead**, which are found together, with silver in the heart.
```toml
# config/oreveintweaker/veins/ie_silver_lead.toml
ore = "immersiveengineering:ore_silver"
ore_deepslate = "immersiveengineering:deepslate_ore_silver"
filler = "immersiveengineering:ore_lead*2, minecraft:tuff*3"
ore_percent = 15
ore_layout = "core"
size = 0.8
min_y = -40
max_y = 40
```
*About 0.29 veins per 10x10 chunks, 5 ore per chunk, 11,000 blocks per vein.* (silver only)

`filler` has no deepslate version of its own: below Y 0, the lead of this vein is still the stone one. To avoid
it, start at Y 8, or use two files with [the same seed](Recipes#two-ores-one-vein).

## Powah

Poor, normal and dense uraninite in one vein, the dense one being the rare find.
```toml
# config/oreveintweaker/veins/powah_uraninite.toml
ore = "powah:uraninite_ore_poor*6, powah:uraninite_ore*3, powah:uraninite_ore_dense"
ore_deepslate = "powah:deepslate_uraninite_ore_poor*6, powah:deepslate_uraninite_ore*3, powah:deepslate_uraninite_ore_dense"
filler = "minecraft:tuff"
ore_percent = 25
size = 0.8
min_y = -60
max_y = 30
```
*About 0.3 veins per 10x10 chunks, 9.6 ore per chunk, 13,000 blocks per vein.*

## Applied Energistics 2

Bodies of sky stone underground, for those who will not wait for a meteorite.
```toml
# config/oreveintweaker/veins/ae2_sky_stone.toml
shape = "mass"
size = 0.5
ore = "ae2:sky_stone_block"
ore_percent = 100
min_y = -40
max_y = 40
```
*About 0.033 veins per 10x10 chunks, 18 ore per chunk, 56,000 blocks per vein.*

## Mystical Agriculture

Inferium and prosperity together: the vein that starts a farm.
```toml
# config/oreveintweaker/veins/ma_essence.toml
ore = "mysticalagriculture:inferium_ore*3, mysticalagriculture:prosperity_ore*2"
ore_deepslate = "mysticalagriculture:deepslate_inferium_ore*3, mysticalagriculture:deepslate_prosperity_ore*2"
filler = "minecraft:calcite"
ore_percent = 30
min_y = -50
max_y = 50
```
*About 0.32 veins per 10x10 chunks, 17 ore per chunk, 17,000 blocks per vein.*

## Draconic Evolution

Draconium in the End islands, in a purple crust.
```toml
# config/oreveintweaker/veins/de_draconium.toml
dimensions = ["minecraft:the_end"]
ore = "draconicevolution:end_draconium_ore"
filler = "minecraft:crying_obsidian"
ore_percent = 15
size = 1.5
min_y = 5
max_y = 75
```
*About 0.27 veins per 10x10 chunks, 8.2 ore per chunk, 20,000 blocks per vein.*

## Thermal

Six metals in three veins, so that each trip brings two things back.
```toml
# config/oreveintweaker/veins/thermal_tin_lead.toml
ore = "thermal:tin_ore, thermal:lead_ore"
ore_deepslate = "thermal:deepslate_tin_ore, thermal:deepslate_lead_ore"
raw_block = "thermal:raw_tin_block, thermal:raw_lead_block"
filler = "minecraft:andesite"
min_y = -20
max_y = 80
```
*About 0.32 veins per 10x10 chunks, 11 ore per chunk, 17,000 blocks per vein.*
```toml
# config/oreveintweaker/veins/thermal_silver_nickel.toml
ore = "thermal:silver_ore, thermal:nickel_ore"
ore_deepslate = "thermal:deepslate_silver_ore, thermal:deepslate_nickel_ore"
raw_block = "thermal:raw_silver_block, thermal:raw_nickel_block"
filler = "minecraft:diorite"
size = 0.8
min_y = -60
max_y = 20
```
*About 0.29 veins per 10x10 chunks, 6.6 ore per chunk, 11,000 blocks per vein.*
```toml
# config/oreveintweaker/veins/thermal_minerals.toml
ore = "thermal:sulfur_ore, thermal:niter_ore, thermal:apatite_ore"
ore_deepslate = "thermal:deepslate_sulfur_ore, thermal:deepslate_niter_ore, thermal:deepslate_apatite_ore"
filler = "minecraft:sandstone"
ore_percent = 40
size = 0.6
frequency = 2
min_y = -20
max_y = 60
```
*About 0.54 veins per 10x10 chunks, 20 ore per chunk, 9,400 blocks per vein.*

## Mineralogy and other rock mods

These mods replace stone by layers of many rocks. A vein that is to go in them needs an option of the page
[Ore by rock](Ore-by-rock): it is then placed after their layers.

**Marble holds the gold**: one ore in one rock, a clue in itself.
```toml
# config/oreveintweaker/veins/marble_gold.toml
rocks = ["mineralogy:marble"]
ore = "minecraft:gold_ore"
ore_percent = 30
size = 4
min_y = -40
max_y = 80
```

**Copper in the volcanic rocks, never in the others**
```toml
# config/oreveintweaker/veins/volcanic_copper.toml
rocks = ["mineralogy:basalt", "mineralogy:andesite", "mineralogy:rhyolite", "mineralogy:diabase", "minecraft:andesite"]
ore = "minecraft:copper_ore"
ore_percent = 30
size = 4
min_y = -20
max_y = 100
```

**Everywhere but in the soft rocks**, with the ore block of each rock if there is one.
```toml
# config/oreveintweaker/veins/hard_rock_iron.toml
except_rocks = ["mineralogy:chalk", "mineralogy:gypsum", "mineralogy:rock_salt", "mineralogy:shale"]
match_rock = true
ore = "minecraft:iron_ore"
ore_percent = 30
size = 2
min_y = -40
max_y = 80
```

**Quark's stones**: ore in limestone and jasper only.
```toml
# config/oreveintweaker/veins/quark_stones.toml
rocks = ["quark:limestone", "quark:jasper", "quark:shale"]
ore = "minecraft:emerald_ore"
ore_percent = 5
size = 4
min_y = 0
max_y = 100
```

## Mods' dimensions

The id goes in `dimensions`; the heights must be those of that world's ground. A template to fill in:
```toml
# config/oreveintweaker/veins/other_world.toml
dimensions = ["mymod:my_dimension"]     # /execute in + Tab gives the list
ore = "mymod:my_ore"
ore_percent = 25                        # no filler: the rock of that world stays
min_y = 0
max_y = 80
```

If nothing comes, that world may have a generator of its own: [what is needed](Where-veins-generate#dimensions).

## One metal, several mods

Two mods add tin, and you want a single one. Name only the one you keep, and turn both mods' own ores off:
```toml
# config/oreveintweaker/veins/one_tin.toml
ore = "mekanism:tin_ore"
ore_deepslate = "mekanism:deepslate_tin_ore"
raw_block = "mekanism:block_raw_tin"
filler = "minecraft:andesite"
min_y = -20
max_y = 80
```

For a pack where it is not sure which mod is there, name both: a block that does not exist is left out, and the rest works.
```toml
# config/oreveintweaker/veins/any_tin.toml
ore = "mekanism:tin_ore, thermal:tin_ore, alltheores:tin_ore"
ore_deepslate = "mekanism:deepslate_tin_ore, thermal:deepslate_tin_ore, alltheores:deepslate_tin_ore"
filler = "minecraft:andesite"
min_y = -20
max_y = 80
```
