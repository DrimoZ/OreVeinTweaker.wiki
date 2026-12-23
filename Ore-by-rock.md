**(1.6.0)** Vein files only. Packs with many rocks (Mineralogy, Immersive Geology, Quark) often have one ore
block per rock: tin in marble, tin in slate. A vein can use the right one wherever it goes.

```toml
# config/oreveintweaker/veins/white_coal.toml
ore = "kubejs:white_coal_ore"
match_rock = true
size = 3
min_y = -20
max_y = 80
```

With this, the vein places `kubejs:marble_white_coal_ore` in marble, `kubejs:slate_white_coal_ore` in slate,
and `kubejs:white_coal_ore` in a rock that has none. Without a `filler`, the rock between the ores stays.

## How `match_rock` finds them

It looks at the blocks of your game, whatever mod or script made them. For `mymod:tin_ore` in marble:

1. **by name**: a block named like the ore, with a rock's name anywhere in it. `marble_tin_ore`,
   `tin_marble_ore`, `tin_ore_marble` and `tin_ore_in_marble` all work, and so does `mineralogy_marble_tin_ore`,
   for one mod's marble only. The ore may itself have a rock in its name: `deepslate_tin_ore` finds
   `marble_tin_ore` too.
2. **by tag**, when the name says nothing: `ores_in_ground/<rock>`, that many mods set.

Two blocks with different ore tags (`ores/tin`, `ores/lead`) are never taken for one another, and a name with
something else than a rock in it (`dense_tin_ore`) is left alone. When several mods have the block, the one
of the ore's own mod is used.

`/oreveintweaker reload` shows what was found, the rocks without a block of their own, and the cases where
several blocks fit. The chat shows the first 8 of a list, the log has them all:

```
  kubejs:tin_ore has its own block in 2 rocks: deepslate = kubejs:deepslate_tin_ore, marble = kubejs:marble_tin_ore; the same block in: minecraft:andesite, minecraft:stone
```

Tuff takes the deepslate ore when it has none of its own, as in vanilla.

## By hand: `ore_by_rock`

For the rocks it does not find, or to choose something else. Each entry is `"rock = ore"`: a rock's id or
`#tag`, then a block or a [palette](Config-file#palettes). It wins over `match_rock`, and works without it.

```toml
# config/oreveintweaker/veins/coal_in_marble.toml
ore = "minecraft:coal_ore"
ore_deepslate = "minecraft:deepslate_coal_ore"
ore_by_rock = [
    "mineralogy:marble = kubejs:charbon_blanc",
    "minecraft:tuff = minecraft:coal_ore*3, minecraft:coal_block",
]
min_y = -40
max_y = 80
```

More examples: [recipes for rock mods](Recipe-mods#mineralogy-and-other-rock-mods).

## Only some rocks

```toml
# config/oreveintweaker/veins/slate_silver.toml
ore = "mymod:silver_ore"
rocks = ["mineralogy:slate", "#minecraft:deepslate_ore_replaceables"]
except_rocks = ["minecraft:tuff"]
size = 5
min_y = -60
max_y = 40
```

`rocks` are the only blocks the vein may replace, and they can be anything, not just rocks. `except_rocks` are
the ones it never does. Left out, a vein goes in every rock: the stone, netherrack and end stone tags of
vanilla and of the mod loader, which rock mods fill in, less what is polished, cobbled or in bricks.

```toml
rocks = ["minecraft:deepslate"]                    # one rock
rocks = ["#minecraft:stone_ore_replaceables"]      # a tag: stone, granite, diorite, andesite
except_rocks = ["#minecraft:deepslate_ore_replaceables"]   # everything but deepslate and tuff
rocks = ["minecraft:dirt"]                         # not a rock, but it works
```

The [tags of vanilla's rocks](Names#rocks-for-rocks-except_rocks-and-ore_by_rock) are on the page Names. Two veins with the
same seed and different rocks make [one vein that changes ore](Recipes#two-ores-one-vein).

A vein in few rocks has fewer blocks than its `size` says: `size` counts the blocks as if all was rock.

## When these veins are placed

Other veins are placed first, while the world is still plain stone. A vein with one of the options of this
page is placed **later in the same chunk's generation**: after the rock layers other mods add, as Mineralogy's
generator (OreSpawn) does, and after vanilla's pockets of granite, andesite, diorite and tuff. It has the same
ribbons in the same places, and leaves the volume of structures alone, so it never eats the walls of a
stronghold or an ancient city.

- It leaves the caves as they are, and never goes in air, water, dirt or a block that is not a rock.
- Where it meets another vein, the other one wins.
- The ores already there stay: the vein only takes rock.
- A pocket of rock that starts in the chunk next door may come a little later, so along a chunk's edge some
  ores keep the version of the rock that was there before: about 1 in 5 of those in granite, diorite and andesite.
- It costs about as much as another vein ([measured](Precision#cost-160)).
