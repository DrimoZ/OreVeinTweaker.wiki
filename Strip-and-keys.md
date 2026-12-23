`/oreveintweaker strip [radius] [min_y max_y]` (operators) clears everything around you except ores, raw
and storage blocks, and bedrock: the veins are left floating, easy to see and to screenshot.

![Columns, layers and coal ribbons after a strip](images/strip-result.jpg)

> **It cannot be undone**, and it takes anything built in the range with it. Use a throwaway world.

- The radius is in chunks, 0 to 16 (default 2, `[strip] default_radius`).
- The height range is the whole height of the world by default (`[strip] min_y` and `max_y`), and can be
  given for one run. The end message and `strip list` give the range actually cleared in your dimension.
  Configs made before 1.4.0 keep their old `max_y = 64`: set it to `2031` (the top of any world) for the
  new default.
- It works a few chunks per tick, so the server keeps running: a progress bar (percentage, blocks
  removed, time left) is on the action bar, and `/oreveintweaker strip cancel` stops it.

## What goes and what stays

Two lists in the `[strip]` section of the config, which the commands edit for you:

1. a block in **`remove`** always goes, even an ore;
2. a block in **`keep`** always stays;
3. then the built-in rules: `keep_ores`, `keep_storage_blocks`, `keep_bedrock` (all `true` by default);
4. everything else goes.

```toml
[strip]
    keep = ["minecraft:calcite", "minecraft:smooth_basalt"]     # my fillers
    remove = ["#minecraft:coal_ores"]                            # too common to look at
    keep_ores = true
    keep_storage_blocks = true
    keep_bedrock = true
    min_y = -64
    max_y = 80
    default_radius = 4
```

Entries are block ids from any mod, or `#tags` (`#forge:ores/gold`).

| Command | What it does |
|---|---|
| `strip only [radius [min_y max_y]] <blocks>` | removes **only** those blocks, once, ores included; the rest is left alone |
| `strip keep add [<blocks>]`, `strip keep del [<blocks>]` | edits the `keep` list |
| `strip remove add [<blocks>]`, `strip remove del [<blocks>]` | edits the `remove` list |
| `strip keep list`, `strip remove list`, `strip list` | shows the lists (click an `[x]` to take an entry off) and the other settings |
| `strip keep clear`, `strip remove clear` | empties a list |
| `strip cancel` | stops the run |

`<blocks>` is one of:

- `target`: the block you look at, within 20 blocks (the default when left out);
- `hand` (both hands), `hotbar`, `inventory`: the blocks you carry, items that are not blocks ignored;
- a block id: the mod name may be left out when only one block has that name (`limestone`);
- a `#tag`.

Adding a block to `keep` that is also in `remove` says so: `remove` wins.

**Seeing a vein file's filler.** Fillers like granite or concrete are not ores, so strip removes them.
Keep them for a test: `/oreveintweaker strip keep add calcite`, strip, then `strip keep del calcite`.

**More examples**: a single chunk, only below Y 0, a single ore, one block at a time: [Commands](Commands#examples).

## Two keys

**(1.4.0)** For players who also install the mod on their client. In **Options > Controls > Key Binds**,
under **Ore Vein Tweaker**, **unbound** until you pick a key:

| Key | Does |
|---|---|
| Strip: remove the block in sight | `/oreveintweaker strip remove add` |
| Strip: keep the block in sight | `/oreveintweaker strip keep add` |

They type the command for you, so they need what the command needs: the mod on the server and operator
rights. Without either, the key says so on the action bar instead of "Unknown command". The server still
decides everything: the keys send nothing the chat could not.
