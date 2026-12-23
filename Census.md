`/oreveintweaker census [radius]` (operators) tells you how much ore the world actually holds around
you, to check a config or compare two of them. A modded pack has dozens of ores, so the chat only gives
a **summary**, and everything else is one click or one command away:

```
> /oreveintweaker census 4
Census overworld: 81/81 chunks, 41 ores, 56,373 (696/chunk)
  ████████ 28.1% copper_ore  15,822
  █████░░░ 19.1% coal_ore  10,788
  █████░░░ 18.9% iron_ore  10,667
  █░░░░░░░  5.0% lapis_ore  2,801
  █░░░░░░░  4.7% redstone_ore  2,659
  [all 41 ores] [mods] [heights] [export]
```

In game each bar has its own colour and the bracketed words are buttons. The bar is drawn against the
most common ore; the figure beside it is the real share of all ores. With several mods, a line
`mods: minecraft 64%, create 13%, ...` sits above the buttons.

| Command | What it shows |
|---|---|
| `census [radius]` | the summary above: the five most common ores, the mods, buttons |
| `census list [page] [radius]` | every ore, 8 per page, then the other counted blocks (raw, storage) |
| `census mod [radius]` | the share of each mod's ores |
| `census y [radius]` | by slabs of 64 blocks of height, each with its three main ores |
| `census ore [radius] <name>` | one ore: its count, a profile by height, where half of it lies |
| `census [radius] export` | a web page and CSV files, [below](#export) |
| `census save <name>` / `census diff <name>` | compare two configs, [below](#comparing-two-configs) |

```
> /oreveintweaker census y 4
  Y 64 to 127: 5,867  coal 77%, copper 20%, iron 3.1%
  Y 0 to 63: 29,383  copper 47%, coal 21%, iron 16%
  Y -64 to -1: 21,123  iron 27%, redstone 11%, gold 7.8%

> /oreveintweaker census ore 4 copper_ore
  copper_ore: 15,822 blocks, 195/chunk, 28% of ores
  Y -64 ···▂▃█▇█▃▂··· 319  (a mark = 16 blocks)
  Half of it between Y 16 and 47
```

Clicking an ore's name in the chat runs `census ore` for it. `<name>` is the id with or without the mod
(`zinc_ore`, `create:zinc_ore`) or part of it (`zinc`); if several match, they are listed to click, with
their combined total and share.

**In practice**: [balance a pack](Balancing), or [all the commands with examples](Commands#counting).

## What it counts

- The **radius** is in chunks (default 8 = 128 blocks, up to 32), around you, in **your current
  dimension**: in the Nether it counts quartz, gold and ancient debris; in the End it tells you there is
  no ore.
- It counts the **blocks in the world**, not what a generator placed: ores of every mod are included
  (found by the `forge:ores` / `c:ores` tag), deepslate variants are merged with the stone ones, and it
  cannot tell a vein's ore from a normal one.
- It only reads **loaded** chunks and never generates any: the first line says how many it covered.
  Fly around, or stand in the middle of a pregenerated area, for a bigger sample.
- Percentages are shares of the ores only; extra blocks and raw blocks show counts.

### Counting other blocks

`[census] blocks` in the config adds any block to the count, for example
`["minecraft:andesite", "minecraft:tuff"]` to see how much of your stone is that.

## Export

`/oreveintweaker census [radius] export` prints the summary and writes to
`config/oreveintweaker/census/` (on the server, for a dedicated one):

- **`census-...html`: the whole picture in one page**, which opens in any browser and needs nothing
  else. A table of every ore (sortable, searchable, filtered by mod) with its count, per-chunk figure,
  share, peak height and a height profile in each row; click a row for the exact count at each Y and a
  map of the chunks. A link ending with `#zinc_ore` opens on one ore.
- `...-by-height.csv`: one row per Y, one column per block, exact to the block. Ready for a chart.
- `...-by-chunk.csv`: `chunk_x,chunk_z,block,count`, one row per block per chunk, for spreading,
  averages and outliers in a spreadsheet.
- `...-info.txt`: dimension, seed, centre chunk, radius, chunks counted, date.

The chat gives buttons to open the page and to copy its path and the by-height table to the clipboard
of whoever clicks them, which works on a dedicated server too.

![The exported page, one ore opened](images/census-page.png)

**Groups.** One ore often comes in several blocks (a dense variant, one per stone), so its real share is
the sum. The **All ores / Grouped** switch swaps the table between the full list and one row per group:

- **By tag, automatic**: ores that share the tag `#c:ores/<name>` (`#forge:ores/<name>` on Forge) are one
  group, so `coal_ore` and a mod's dense coal ore become **Coal**.
- **Yours**: type part of a name in the search box (the line under it gives the total of every match),
  click **Group these ores** and name the group. They are kept in your browser; the **x** on a group
  removes it. Yours take priority over the tags.

The page and the chat are in English, French, Spanish, German, Portuguese, Russian and Chinese: the page
follows your browser (`?lang=fr` forces one), the chat follows the language of the game.

## Comparing two configs

**An example**: is a pack still fair after its gold vein was doubled?

```
/oreveintweaker census save before 10
(change the vein, /oreveintweaker reload, go to land nobody has seen)
/oreveintweaker census diff before 10
```

`census save <name> [radius]` keeps the current per-chunk counts under a name; after changing the config
and exploring **new** chunks, `census diff <name> [radius]` compares what is around you now with it. Only
what changed is listed, the biggest change first:

```
> /oreveintweaker census diff vanilla 7
Compared with "vanilla" (225 chunks then), per chunk:
  coal_ore  158.0 -> 108.4  -31%
  copper_ore  115.9 -> 90.9  -22%
  iron_ore  71.1 -> 78.1  +10%
  amethyst_block  9.0 -> 14.7  +64%
```

It compares per chunk, so the two areas need not be the same size, but two spots of the same world easily
differ by 10 to 30% on their own. Use a radius of 10 or more, and read changes under about 15% as noise.
A saved count remembers its dimension, and `diff` refuses to compare it with another one.
