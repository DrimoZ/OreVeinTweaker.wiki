Every command starts with `/oreveintweaker` and needs operator rights (permission level 2: cheats on in singleplayer,
`/op` on a server). None is needed to play. From a server console, leave the `/` out.

`[x]` may be left out, `<x>` may not. A radius is in **chunks**: `8` is 128 blocks on every side.

## All of them

| Command | What it does |
|---|---|
| `reload` | reads the config, the veins and the shapes again, and [reports on them](Config-file#oreveintweaker-reload) |
| `census [radius]` | counts the ores around you: [Census](Census) |
| `census list [page] [radius]` | every ore, 8 a page |
| `census mod [radius]` | the share of each mod |
| `census y [radius]` | by height |
| `census ore [radius] <name>` | one ore, with its profile by height |
| `census [radius] export` | a web page and two CSV files |
| `census save <name> [radius]`, `census diff <name> [radius]` | keeps a count, compares with it |
| `strip [radius [min_y max_y]]` | **removes** everything but the ores: [Strip and keys](Strip-and-keys) |
| `strip only [radius [min_y max_y]] <blocks>` | removes only those blocks |
| `strip keep`, `strip remove` + `add`, `del`, `list`, `clear` | the two lists of strip |
| `strip list`, `strip cancel` | shows its settings, stops it |

## Examples

### Testing a vein

```
/oreveintweaker reload
/tp @s ~5000 120 ~
/oreveintweaker strip 4
```

Applies your files, goes to land that does not exist yet, takes the stone away.

```
/oreveintweaker strip 4 -64 0
```

Only below Y 0: the surface stays, and it is faster.

```
/oreveintweaker strip 0
```

Only the chunk you stand in: a clean cut, to look at a vein's layers from the side.

### Looking at a vein's filler

```
/oreveintweaker strip keep add smooth_basalt
/oreveintweaker strip 4
/oreveintweaker strip keep del smooth_basalt
```

Or put every filler of your pack in your hotbar, once: `/oreveintweaker strip keep add hotbar`.

### Looking at a single vein

Two ways to see only the gold:

```
/oreveintweaker strip only 4 #minecraft:coal_ores
/oreveintweaker strip only 4 #minecraft:iron_ores
```

takes the others away after a first strip, one tag at a time. Or with the settings, before it:

```toml
[strip]
    keep = ["#minecraft:gold_ores"]
    keep_ores = false
    keep_storage_blocks = false
```

### Clearing one block

```
/oreveintweaker strip only 2 -64 60 granite
/oreveintweaker strip only target
/oreveintweaker strip only 1 hand
```

The granite of 5 x 5 chunks between Y -64 and 60; the block you look at, in the default radius; the block in your
hand, around you.

### Counting

```
/oreveintweaker census 10
/oreveintweaker census ore 10 zinc
/oreveintweaker census mod 10
/oreveintweaker census 16 export
```

The summary, everything whose name has `zinc` in it, who adds what, and the full page to open in a browser.

### Comparing two settings

```
/oreveintweaker census save vanilla 10
```

Then change the config, reload, travel to new land of the same kind, and:

```
/oreveintweaker census diff vanilla 10
```

### From a server console or a script

`reload` works anywhere, and its report comes back to whoever asked. `census` and `strip` work around the one who runs
them, so give them a place:

```
execute in minecraft:overworld positioned 5000 80 5000 run oreveintweaker census 8
execute as Steve at Steve run oreveintweaker census 8 export
```

Only loaded chunks are counted: nobody there, nothing to count.

## Answers you may get

| Answer | Why |
|---|---|
| `Unknown or incomplete command` | not an operator, or the mod is not on the server |
| `A strip is already running` | one at a time: wait, or `strip cancel` |
| `Nothing to clear between Y ...` | the height range is outside this dimension |
| `No block in sight (within 20 blocks)` | `target` needs a block in front of you |
| `No block in your hotbar` | it only holds items that are not blocks |
| `<name> is in several mods: ...` | say which: `create:limestone` |
| `Unknown block ...`, `Unknown block tag ...` | not in this game: use the Tab key to complete it |
| `Census ...: no chunk loaded within ...` | walk around, or use a bigger radius |
| `"<name>" was saved in ..., you are in ...` | a saved count is only compared in its own dimension |
