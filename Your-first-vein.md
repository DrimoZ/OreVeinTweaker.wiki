From nothing to a finished vein, in ten minutes. Every step shows the whole file, so you can paste any of them and
go on from there. No other mod is needed.

> **Work in a throwaway world**: creative mode, cheats on. A vein only appears in **new** chunks, so you will
> fly to a fresh place after each change.

## 1. Find the folder

Start the game once with the mod. It writes:

```
config/
  oreveintweaker-common.toml        the two vanilla veins, copper and iron
  oreveintweaker/
    veins/   _example.toml          one file = one new vein
    shapes/  _example.toml          one file = one shape of your own
```

On a dedicated server, that `config` folder is the server's. In singleplayer, it is the one of your game or of
your launcher's instance.

## 2. The smallest vein

Three options are enough. Create `config/oreveintweaker/veins/my_gold.toml`:

```toml
# config/oreveintweaker/veins/my_gold.toml
ore = "minecraft:gold_ore"
min_y = 0
max_y = 60
```

The name of the file is the name of the vein. Any text editor will do; check that the file does not end up as
`my_gold.toml.txt`.

## 3. Load it

```
/oreveintweaker reload
```

The answer has one line per vein:

```
1 new veins on, folder: config/oreveintweaker/veins
  copper: size 1, ore x1, raw x1
  iron: size 1, ore x1, raw x1
  my_gold: Y 0..60, about 0.29 veins per 10x10 chunks, 5.7 ore per chunk, 9900 blocks per vein, size 1, ore x1, raw x1
```

- **`SKIPPED my_gold.toml: ...`** instead? The end of the line says what is wrong. See
  [Troubleshooting](Troubleshooting#the-file-is-skipped).
- **The vein is not in the list?** The file is not in the right folder, or its name starts with `_`.

## 4. See it

1. Fly to a place where you have never been (`/tp @s ~5000 120 ~`).
2. Run `/oreveintweaker strip 4`: the stone goes, the ores stay. **It cannot be undone**: throwaway world only.
3. Nothing? Veins are large and rare: the report above says about how many there are per 10 x 10 chunks. Move on,
   or give yourself more veins while testing (next step).

## 5. More of them

`size` is how big each vein is, `frequency` how many there are.

```toml
# config/oreveintweaker/veins/my_gold.toml
ore = "minecraft:gold_ore"
min_y = 0
max_y = 60
size = 0.5         # each one half as big as vanilla's
frequency = 6      # but six times as many
```

Reload, fly to new chunks, strip again. The blocks are `size` x `frequency`: three times vanilla copper's here.

## 6. Something around the ore

Vanilla's veins are 80% granite or tuff: that is what makes them visible from a cave. It is the `filler`.

```toml
# config/oreveintweaker/veins/my_gold.toml
ore = "minecraft:gold_ore"
raw_block = "minecraft:raw_gold_block"
filler = "minecraft:smooth_basalt"
ore_percent = 25
raw_percent = 1        # the other 74% is smooth basalt
min_y = 0
max_y = 60
size = 0.5
frequency = 6
```

`strip` removes fillers, as they are not ores. To see yours:
`/oreveintweaker strip keep add smooth_basalt`.

## 7. The right block in deepslate

A vein that goes below Y 0 needs the deepslate ore there. Two ways:

```toml
# config/oreveintweaker/veins/my_gold.toml
ore = "minecraft:gold_ore"
ore_deepslate = "minecraft:deepslate_gold_ore"   # below Y 0, as vanilla does
raw_block = "minecraft:raw_gold_block"
filler = "minecraft:smooth_basalt"
ore_percent = 25
raw_percent = 1
min_y = -40
max_y = 60
size = 0.5
frequency = 6
```

The other is `match_rock = true`, which finds the block of **each** rock by itself, andesite or a mod's marble
included: see [Ore by rock](Ore-by-rock).

## 8. A shape, and a place

```toml
# config/oreveintweaker/veins/my_gold.toml
ore = "minecraft:gold_ore"
ore_deepslate = "minecraft:deepslate_gold_ore"
raw_block = "minecraft:raw_gold_block"
filler = "minecraft:smooth_basalt"
ore_percent = 25
raw_percent = 1
ore_layout = "core"                    # the gold in the middle, the basalt around
min_y = -40
max_y = 60
size = 0.5
frequency = 6
shape = "column"                       # upright pillars
thickness = 2                          # twice as thick
biomes = ["#minecraft:is_badlands"]    # badlands only
```

![The finished vein, seen from the side: gold in orange, basalt in blue grey](images/first-vein.png)

To test a vein limited to a biome, `/locate biome minecraft:badlands` takes you there.

## 9. Check the quantity

```
/oreveintweaker census ore 8 gold
```

counts the gold in the loaded chunks around you, vein and normal ore together. Compare it with
[what vanilla gives](Balancing#what-vanilla-gives), then change `size`, `frequency` or `ore_percent`.

## Next

- [One option at a time](Options-in-pictures): what each option does, in pictures.
- [Recipes](Recipes): files to paste.
- [Balancing](Balancing): how much ore is too much.
- [Troubleshooting](Troubleshooting): when nothing shows up.
