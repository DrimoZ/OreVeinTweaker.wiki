Start with **`/oreveintweaker reload`** and read its answer: it names nearly every mistake. The same lines are in
`logs/latest.log`, which is also the thing to attach to a [bug report](https://github.com/DrimoZ/OreVeinTweaker/issues).

## I see no difference

In this order:

1. **Are you in new chunks?** By far the most common cause. A chunk keeps what it was generated with. Fly to land
   nobody has seen: `/tp @s ~5000 120 ~`.
2. **Is the vein in the report**, without a line under it that says `it never generates`? If it is not there at all, see
   [below](#the-vein-is-not-in-the-report).
3. **Is it just rare?** At `0.3 veins per 10x10 chunks`, there is one for every 300 chunks or so. While testing, put
   `frequency = 10`.
4. **Are you looking in the right place?** Its heights, its dimension, its biomes. The biome that counts is the one
   **at the block**: 40 blocks down it can be a cave biome.
5. **Is the mod on the server?** On a client alone it does nothing to the world.

## The vein is not in the report

- The file must be **in** `config/oreveintweaker/veins/`, not in `config/` nor in a folder inside `veins/`.
- Its name must end with `.toml`. Windows hides endings: `gold.toml` may be `gold.toml.txt`. In the Explorer, **View >
  Show > File name extensions**.
- Names that start with `_` are ignored: `_example.toml` never does anything, copy it under another name.
- `enabled = false` leaves it out.
- With several instances or a server, check that it is **that** one's `config` folder. The first line of the report
  gives the path.

## The file is skipped

`SKIPPED name.toml:` and the reason. Nothing of the file is used until it is right.

| Reason | What to do |
|---|---|
| `ore is required` | add `ore = "..."` |
| `min_y is required (a whole number)` | add it, without quotes: `min_y = -20` |
| `max_y is below min_y` | swap them: `-60` is below `-10` |
| `size must be between 0.0 and 100.0` (or another option) | the limits are in [Vein files](Vein-files#every-option) |
| `size must be a number` | no quotes around numbers: `size = 2`, not `size = "2"` |
| `enabled must be true or false` | no quotes, no capital |
| `ore is not a valid block (or "block*weight, block" list): ...` | see [palettes](Config-file#palettes); a weight is a number above 0 |
| `no shape named "colum", only ribbon, column, ...` | a typo, or a file of `shapes/` that is itself skipped: its own line says why |
| `stretch must be three numbers from 0.05 to 20, [x, y, z]` | brackets and three numbers |
| `ore_layout must be "vanilla", "even" or "core"` | |
| `ore_by_rock: '...' is not "rock = ore", ...` | the `=` is **inside** the quotes: `ore_by_rock = ["minecraft:tuff = minecraft:coal_ore"]` |
| `biomes: '...' is not a biome id or #tag ...` | ids are lower case, without spaces |
| anything else, with a line number | the file is not proper TOML, see just below |

### TOML in one minute

```toml
# config/oreveintweaker/veins/toml_lesson.toml
size = 2.5                              # a number: no quotes, a point and not a comma
enabled = true                          # yes or no: no quotes
ore = "minecraft:coal_ore"              # text: always in quotes
biomes = ["minecraft:desert", "minecraft:savanna"]    # a list: brackets, commas between
min_y = -20                             # each option once, on its own line
max_y = 60
```

The usual slips: a missing closing quote, curly quotes “ ” pasted from a chat or a word processor, the same option
twice, `:` in place of `=`.

## The report has a line under my vein

The vein works, but not all of the file does what you meant.

| Line | What it means |
|---|---|
| `unknown option 'colour', ignored` | a typo in the name of the option: compare with `_example.toml` |
| `not in this game, left out: create:zinc_ore` | that block does not exist: the mod is missing, or the id is wrong |
| `(a list with nothing left uses minecraft:stone)` | none of the blocks exists, so **the vein is made of stone**: fix the id |
| `it is 100% ore, so its filler never shows` | lower `ore_percent`, or `ore_amount` (`5` = only ore) |
| `ore_percent and ore_amount: ore_percent is used` | two ways to say the same: keep one |
| `ore_percent + raw_percent is over 100: brought down to it` | |
| `same seed as x: the same ribbons, so x hides it` | give it another `seed`, unless it is [on purpose](Recipes#two-ores-one-vein) |
| `near x: no vein of that name is on, so it never generates` | the name of the file, without `.toml`; and that vein must be on |
| `near x, which is itself near another vein (one level only)` | point to the first one of the chain |
| `near x: no height in common` | make the two height ranges meet |
| `frequency x size is more than all the rock there is` | lower one of them |
| `not in this world, never matches: biome ...` | the biome or dimension does not exist here: a typo, or `#forge:` where it should be [`#c:`](Names#tags-of-the-mod-loader) |
| `rocks not in this game, left out: ...` | same thing for `rocks` and `ore_by_rock` |
| `none of its rocks is in this game, so it never generates` | |
| `several blocks fit, say which with ore_by_rock` | [Ore by rock](Ore-by-rock#by-hand-ore_by_rock) |

## It generates, but...

**...it is all stone.** The ids do not exist: the report says so. A list with nothing left uses stone.

**...my filler never shows.** `ore_amount = 5` or `ore_percent = 100` is only ore. And `strip` removes fillers:
`/oreveintweaker strip keep add <block>`.

**...the ore is stone ore in deepslate.** Use `ore_deepslate`, or `match_rock = true`.

**...some ores are the wrong version for andesite or a mod's rock.** Without `match_rock`, a vein does not look at the
rock. With it, a few at the edge of a chunk [can still differ](Ore-by-rock#when-these-veins-are-placed).

**...it is much rarer than I thought.** `near`, `biomes`, `rocks` and `dimensions` only take away: raise `size` or
`frequency` to make up for it. The counts of the report are **before** them.

**...a `mass` is nowhere to be found.** At the same `size` it is [far rarer and more compact](Shapes#size-means-the-same-for-every-shape)
than a ribbon. Lower `size` and raise `frequency`: `0.1` and `20`.

**...a `column` looks like a stub.** Its heights are too short: give it 100 blocks or more, or lower `fade`.

**...ores hang in the air in tunnels.** [Ores in tunnels](Balancing#ores-in-tunnels).

**...there is a straight edge.** Either the border between old and new chunks, which stays, or the limit of a biome,
which follows a [grid of 4 blocks](Where-veins-generate#biomes).

**...nothing in my modded dimension.** Its id must be in `dimensions`, its terrain must be a
[normal generator](Where-veins-generate#dimensions), and the heights must be those of its ground.

**...copper and iron veins are still there.** They are vanilla's: `enabled = false` in the
[main config file](Config-file#copper-and-iron).

**...there is still ordinary ore everywhere.** The mod does not touch it. [A datapack does](Balancing#only-veins-no-scattered-ore).

## The config file

**My changes were undone.** A value out of its limits is put back to the default by the mod loader, which says
so in the log. Check the [limits](Config-file#copper-and-iron).

**It reloads by itself** when saved, but the vein files do not: they need `/oreveintweaker reload`.

## Still stuck

Open an [issue](https://github.com/DrimoZ/OreVeinTweaker/issues) with the vein file, the answer of
`/oreveintweaker reload` and the versions of Minecraft and of the mod.
