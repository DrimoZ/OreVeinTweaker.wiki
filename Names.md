Names to copy into the config. All of them are vanilla's, unless a mod is named.

**Finding any other name**: press **F3** and look at a block, its id is on the right, and the biome you stand in is on
the left. With **F3 + H**, tooltips show the id of items. In the chat, `/setblock ~ ~ ~ ` and `/locate biome ` complete names.
Blocks are always given by id; `minecraft:` can be left out, though it is clearer to keep it.

## Ores

| Ore | `ore` | `ore_deepslate` | `raw_block` |
|---|---|---|---|
| Coal | `minecraft:coal_ore` | `minecraft:deepslate_coal_ore` | `minecraft:coal_block` |
| Iron | `minecraft:iron_ore` | `minecraft:deepslate_iron_ore` | `minecraft:raw_iron_block` |
| Copper | `minecraft:copper_ore` | `minecraft:deepslate_copper_ore` | `minecraft:raw_copper_block` |
| Gold | `minecraft:gold_ore` | `minecraft:deepslate_gold_ore` | `minecraft:raw_gold_block` |
| Redstone | `minecraft:redstone_ore` | `minecraft:deepslate_redstone_ore` | `minecraft:redstone_block` |
| Lapis | `minecraft:lapis_ore` | `minecraft:deepslate_lapis_ore` | `minecraft:lapis_block` |
| Diamond | `minecraft:diamond_ore` | `minecraft:deepslate_diamond_ore` | |
| Emerald | `minecraft:emerald_ore` | `minecraft:deepslate_emerald_ore` | |
| Quartz (Nether) | `minecraft:nether_quartz_ore` | | `minecraft:quartz_block` |
| Gold (Nether) | `minecraft:nether_gold_ore` | | `minecraft:raw_gold_block` |
| Ancient debris (Nether) | `minecraft:ancient_debris` | | |

Coal, redstone, lapis and quartz have no raw block in vanilla: the table gives their storage block, worth nine.
Leave `raw_block` out, or `raw_percent = 0`, for none.

## Fillers

What a vein sits in decides how it is spotted. Vanilla already has granite around copper and tuff around iron.

| Look | Blocks |
|---|---|
| Pale | `calcite`, `diorite`, `bone_block`, `quartz_block` |
| Dark | `basalt`, `smooth_basalt`, `blackstone`, `deepslate`, `coal_block` |
| Grey | `andesite`, `tuff`, `gravel`, `cobblestone` |
| Warm | `granite`, `dripstone_block`, `terracotta`, `red_sandstone`, `packed_mud` |
| Yellow | `sandstone`, `end_stone` |
| Green, blue | `mossy_cobblestone`, `prismarine`, `packed_ice` |
| Glowing or odd | `magma_block`, `amethyst_block`, `crying_obsidian`, `glowstone` |

(each with `minecraft:` in front). Two warnings:

- **`sand`, `red_sand` and `gravel` fall** as soon as something next to them changes.
- **`infested_stone`, `magma_block`** and the like do what they do anywhere else. That can be the point.

## Rocks, for `rocks`, `except_rocks` and `ore_by_rock`

| Tag | What is in it |
|---|---|
| `#minecraft:base_stone_overworld` | stone, granite, diorite, andesite, tuff, deepslate |
| `#minecraft:stone_ore_replaceables` | stone, granite, diorite, andesite |
| `#minecraft:deepslate_ore_replaceables` | deepslate, tuff |
| `#minecraft:base_stone_nether` | netherrack, basalt, blackstone |
| `#forge:stone` (Forge), `#c:stones` (NeoForge) | the stones of vanilla and of most mods |

## Dimensions

| Dimension | Id | Terrain |
|---|---|---|
| Overworld | `minecraft:overworld` | Y -64 to 319 |
| Nether | `minecraft:the_nether` | Y 0 to 127, lava below 32 |
| End | `minecraft:the_end` | Y 0 to 127, islands mostly around Y 50 |

Mods' ones have ids of the same kind: `twilightforest:twilight_forest`, `aether:the_aether`,
`deeperdarker:otherside`. `/execute in ` completes them all.

## Biomes

### Tags of vanilla, on every version

| Tag | Biomes |
|---|---|
| `#minecraft:is_mountain` | meadow, cherry grove, snowy slopes, frozen, jagged and stony peaks |
| `#minecraft:is_hill` | windswept hills, windswept forest, windswept gravelly hills |
| `#minecraft:is_badlands` | badlands, eroded badlands, wooded badlands |
| `#minecraft:is_forest` | forest, flower forest, birch forests, dark forest, grove |
| `#minecraft:is_taiga` | the taigas |
| `#minecraft:is_jungle` | jungle, sparse jungle, bamboo jungle |
| `#minecraft:is_savanna` | savanna, savanna plateau, windswept savanna |
| `#minecraft:is_ocean`, `#minecraft:is_deep_ocean` | every ocean, the deep ones only |
| `#minecraft:is_river`, `#minecraft:is_beach` | rivers, beaches |
| `#minecraft:is_overworld`, `#minecraft:is_nether`, `#minecraft:is_end` | the whole dimension |

### Tags of the mod loader

They hold the biomes of the mods that fill them in. **`#forge:` on 1.20.1, `#c:` on 1.21.1 and 26.1.2.**

| Kind | Tags |
|---|---|
| Climate | `is_hot`, `is_cold`, `is_dry`, `is_wet`, `is_snowy` |
| Land | `is_desert`, `is_plains`, `is_swamp`, `is_mushroom`, `is_sandy`, `is_wasteland`, `is_plateau`, `is_mountain` |
| Mood | `is_lush`, `is_spooky`, `is_rare` |
| Underground | `is_cave`, `is_underground` |

### Cave biomes

`minecraft:lush_caves`, `minecraft:dripstone_caves`, `minecraft:deep_dark`. Deep down, they **replace** the biome of
the surface: a vein limited to `minecraft:desert` stops where a dripstone cave biome begins.

### Every vanilla biome

| Kind | Ids, each with `minecraft:` in front |
|---|---|
| Plains and forests | `birch_forest`, `dark_forest`, `flower_forest`, `forest`, `old_growth_birch_forest`, `plains`, `sunflower_plains` |
| Mountains and hills | `cherry_grove`, `meadow`, `stony_peaks`, `windswept_forest`, `windswept_gravelly_hills`, `windswept_hills` |
| Cold | `frozen_peaks`, `grove`, `ice_spikes`, `jagged_peaks`, `old_growth_pine_taiga`, `old_growth_spruce_taiga`, `snowy_beach`, `snowy_plains`, `snowy_slopes`, `snowy_taiga`, `taiga` |
| Hot and dry | `badlands`, `desert`, `eroded_badlands`, `savanna`, `savanna_plateau`, `windswept_savanna`, `wooded_badlands` |
| Jungles and swamps | `bamboo_jungle`, `jungle`, `mangrove_swamp`, `mushroom_fields`, `sparse_jungle`, `swamp` |
| Water and shores | `beach`, `cold_ocean`, `deep_cold_ocean`, `deep_frozen_ocean`, `deep_lukewarm_ocean`, `deep_ocean`, `frozen_ocean`, `frozen_river`, `lukewarm_ocean`, `ocean`, `river`, `stony_shore`, `warm_ocean` |
| Caves | `deep_dark`, `dripstone_caves`, `lush_caves` |
| Nether | `basalt_deltas`, `crimson_forest`, `nether_wastes`, `soul_sand_valley`, `warped_forest` |
| End | `end_barrens`, `end_highlands`, `end_midlands`, `small_end_islands`, `the_end` |

26.1.2 has one more: `pale_garden`.
