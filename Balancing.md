How much ore is enough, and how to get there without guessing. For pack makers, and for anyone who just turned a
number up and now swims in gold.

## What vanilla gives

Ordinary ore, **without any large vein**, counted over 256 fresh chunks (16 x 16) of one 1.20.1 world, stone and
deepslate ores together:

| Ore | Per chunk | From Y | |
|---|---|---|---|
| Coal | 102 | -2 to 128 | |
| Copper | 99 | -19 to 105 | many more in dripstone caves, of which this area had some |
| Iron | 77 | -63 to 130 | |
| Redstone | 36 | -63 to 15 | |
| Gold | 26 | -63 to 30 | more in badlands |
| Lapis | 25 | -63 to 64 | |
| Diamond | 15 | -63 to 15 | |
| Emerald | 0 | | in mountains only, and this area had none |
| Nether quartz | 93 | 7 to 117 | |
| Nether gold | 31 | 7 to 117 | |
| Ancient debris | 1.4 | 8 to 119 | |

One area of one world: read them as orders of magnitude. The [census](Census) gives the figures of your own pack,
which is what counts once other mods add ores.

## Reading the report

`/oreveintweaker reload` gives three counts for every vein file, before you generate a single chunk:

```
  coal: Y -60..49, frequency 20, about 3.1 veins per 10x10 chunks, 25 ore per chunk, 4100 blocks per vein, size 0.1, ...
```

| Count | The question it answers |
|---|---|
| **veins per 10x10 chunks** | How far do players walk to find one? `1` is one in a 160 x 160 block square, `0.1` one in 500 x 500 |
| **ore per chunk** | How much does the vein add to the world, on average? Compare it with the table above |
| **blocks per vein** | How long does one vein last? Times the share of ore, that is what a team digs out of it |

### What the counts leave out

They count the vein as if all of its heights were rock, before anything else. The world has less when:

- **part of the heights is above the ground**: a coal vein from Y 0 to 130 reported 93 ore per chunk and 62 were there, as
  the land was mostly around Y 65. Iron from Y -60 to 80 reported 86, and 83 were there;
- **the dimension is full of holes**: the Nether is largely open air, the End mostly nothing;
- `biomes`, `near`, `rocks` or `except_rocks` keep it out of some places;
- caves, lakes and other veins cut through it.

## Which option moves which count

| To change | Turn | The rest |
|---|---|---|
| how often you meet one, for the same total | `frequency` up and `size` down by as much | ore per chunk stays |
| the total, with the same rarity | `size` | bigger veins |
| the total, with the same veins | `frequency` | more of them |
| the ore, with the same rock moved | `ore_percent` | the filler takes the difference |
| the heights | `min_y`, `max_y` | a taller range holds more, look at the report again |

## The same vein at different heights

`size = 1`, `frequency = 1`, 20% of ore, from the report:

| `min_y`, `max_y` | Veins per 10 x 10 chunks | Ore per chunk | Blocks per vein |
|---|---|---|---|
| -60, -10 | 0.28 | 4.4 | 7,800 |
| -60, 0 | 0.29 | 5.7 | 9,900 |
| 0, 60 | 0.29 | 5.7 | 9,900 |
| 100, 160 | 0.29 | 5.7 | 9,900 |
| -60, 60 | 0.34 | 14 | 20,000 |
| 0, 120 | 0.34 | 14 | 20,000 |
| -60, 200 | 0.45 | 33 | 36,000 |

The 20 blocks at each end hold less, so a short range loses more than its share: 50 blocks of height are not half of 100.

## A worked example

*"I want coal to come mostly from veins, about as much as vanilla coal, and a vein every few minutes."*

**1. Target**: vanilla coal is about 100 blocks per chunk (table above).

**2. First try**, with a heavy share of ore, as coal is a bulk resource:

```toml
# config/oreveintweaker/veins/bulk_coal.toml
ore = "minecraft:coal_ore"
ore_deepslate = "minecraft:deepslate_coal_ore"
ore_percent = 50
min_y = 0
max_y = 120
```

Report: about 0.34 veins per 10x10 chunks, 35 ore per chunk, 20,000 blocks per vein.

**3. More often, and more**: smaller veins, and six times as many.

```toml
# config/oreveintweaker/veins/bulk_coal.toml
ore = "minecraft:coal_ore"
ore_deepslate = "minecraft:deepslate_coal_ore"
ore_percent = 50
min_y = 0
max_y = 120
size = 0.4
frequency = 6
```

Report: about 1.7 veins per 10x10 chunks, 86 ore per chunk, 10,000 blocks per vein.

**4. Take the scattered coal away** with the datapack below, or leave it if you want both.

**5. Check in a world**: `/oreveintweaker census save before`, change something, go to new chunks,
`/oreveintweaker census diff before`. [How far to trust it](Census#comparing-two-configs).

## Only veins, no scattered ore

The mod adds and changes veins; it never removes ordinary ore. A **datapack** does, with a feature of the mod
loader. Two files, and the vanilla ores of the Overworld are gone, veins excepted.

`veins_only/pack.mcmeta`, on 1.20.1 (on 1.21.1 the number is `48`):

```json
{ "pack": { "pack_format": 15, "description": "No scattered ore: only veins" } }
```

On 26.1.2 it is written another way:

```json
{ "pack": { "min_format": 101, "max_format": 101, "description": "No scattered ore: only veins" } }
```

`veins_only/data/veins_only/forge/biome_modifier/no_overworld_ore.json`:

```json
{
  "type": "forge:remove_features",
  "biomes": "#minecraft:is_overworld",
  "steps": "underground_ores",
  "features": [
    "minecraft:ore_coal_upper", "minecraft:ore_coal_lower",
    "minecraft:ore_iron_upper", "minecraft:ore_iron_middle", "minecraft:ore_iron_small",
    "minecraft:ore_copper", "minecraft:ore_copper_large",
    "minecraft:ore_gold", "minecraft:ore_gold_lower", "minecraft:ore_gold_extra",
    "minecraft:ore_redstone", "minecraft:ore_redstone_lower",
    "minecraft:ore_lapis", "minecraft:ore_lapis_buried",
    "minecraft:ore_diamond", "minecraft:ore_diamond_large", "minecraft:ore_diamond_buried",
    "minecraft:ore_emerald"
  ]
}
```

- **On NeoForge** (1.21.1, 26.1.2) the folder is `data/veins_only/neoforge/biome_modifier/`, the type is
  `"neoforge:remove_features"`, and the list needs one more ore: `"minecraft:ore_diamond_medium"`.
- Put the `veins_only` folder in `datapacks/` of the **world**, before its first start: only new chunks change.
- **Keep the ones you want** by taking their lines out of the list.
- **Other mods' ores** have features of their own, with their own names; many mods also have a config option to
  turn their ores off.
- **Make sure every ore still comes from somewhere.** With this pack and no vein file, there is no coal, gold,
  redstone, lapis, diamond or emerald at all. The recipe
  [Every vanilla ore as veins](Recipe-packs#every-vanilla-ore-as-veins) goes with it.

Tested in fresh chunks of 1.20.1, 1.21.1 and 26.1.2: not one of the sixteen ore blocks of the Overworld is left.

## Ores in tunnels

Some of the game's tunnels only dig the blocks of a tag, and most ores are not in it: they stay hanging
([why](Vein-files#how-a-new-vein-generates)). To have them dug, add them, in the same datapack:

`data/minecraft/tags/blocks/overworld_carver_replaceables.json` (`tags/block/` from 1.21.1 on):

```json
{ "values": ["minecraft:gold_ore", "minecraft:deepslate_gold_ore", "minecraft:smooth_basalt"] }
```

Or with KubeJS, in `kubejs/server_scripts/`:

```js
ServerEvents.tags('block', event => {
  event.add('minecraft:overworld_carver_replaceables', ['minecraft:gold_ore', 'minecraft:deepslate_gold_ore'])
})
```

## Shipping it in a pack

- Ship `config/oreveintweaker-common.toml` and the whole `config/oreveintweaker/` folder (`veins/`, `shapes/`).
  `census/` inside it is only your own exports: leave it out.
- `_example.toml` is written again at every start, no need to ship it.
- Players on a server need nothing; in singleplayer the mod has to be in the pack.
- An update of the pack that changes a vein only changes **new** chunks. Renaming a file moves its vein, unless you
  keep the old name as [`seed`](Vein-files#seed).
- A vein costs a little generation time, by its height range ([measured](Precision#cost-160)): twenty veins of
  40 blocks are cheaper than twenty veins of 300.
- Tell players where to dig. The report gives you the heights, and the filler is the best sign there is: a
  distinct one for each vein can be recognised in any cave wall.
