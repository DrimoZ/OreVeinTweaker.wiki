**(1.4.0)** Three options say where a vein may be, for every vein: vein files, `[copper]`, `[iron]` and
the slots. A fourth, `near`, ties a new vein to another one.

```toml
dimensions = ["minecraft:overworld", "minecraft:the_nether"]   # or ["*"] for every dimension
biomes = ["#minecraft:is_mountain", "minecraft:meadow"]         # ids or #tags
except_biomes = ["minecraft:deep_dark"]                         # wins over biomes
near = "coal"                                                   # vein files only
```

Left out (or `[]` in the main config file), there is no limit: a new vein goes in the whole Overworld.

## Dimensions

- A new vein goes in every dimension its `dimensions` names, or in all of them with `["*"]`. Left out,
  it goes where vanilla makes its large veins: the Overworld.
- **In the Nether** a vein is in the netherrack, **in the End** in the end stone, in a modded dimension
  in its own base block: never in lava, water or air.
- A dimension needs a normal terrain generator. Superflat, void and some mods' own generators get
  nothing.
```toml
dimensions = ["minecraft:the_nether"]                         # the Nether only
dimensions = ["minecraft:overworld", "aether:the_aether"]     # two of them, one from a mod
dimensions = ["*"]                                            # all, those of mods included
```

Mind the heights: the Nether is solid from Y 0 to 127 with lava up to 31, the End's islands are mostly around Y 50.
The [ids](Names#dimensions), and [recipes](Recipes#in-one-place-only).

- **Copper and iron** only exist where vanilla makes them (the Overworld, or a dimension a datapack
  gives them), so for them `dimensions` can only narrow that down.

## Biomes

- **By id** (`"minecraft:desert"`) or **by tag** (`"#minecraft:is_badlands"`). A tag covers every biome
  of a kind, modded ones included when the mod tags them: `#forge:is_desert` on Forge, `#c:is_desert` on
  NeoForge.
```toml
biomes = ["minecraft:desert"]                                    # one biome
biomes = ["#minecraft:is_mountain", "minecraft:meadow"]          # a kind of biome, and one more
except_biomes = ["#minecraft:is_ocean", "#minecraft:is_river"]   # everywhere but under water
biomes = ["minecraft:lush_caves"]                                # a cave biome: only down there
```

Every [id and tag](Names#biomes) of vanilla is on the page Names.

- `except_biomes` wins over `biomes`.
- **The biome is the one at the block**, the one F3 shows when you stand there. Underground that is
  often a cave biome (`dripstone_caves`, `lush_caves`, `deep_dark`), not the biome on the surface above.
- Biomes are stored on a grid of 4 blocks, so the edge of a vein that stops at a biome steps by 4 blocks.

Measured on a fresh world: a vein limited to `minecraft:plains` was found only in plains, one with
`except_biomes = ["minecraft:plains"]` everywhere but plains, and copper with the same exception never in
plains.

![A vein limited to deserts and badlands: it stops where the savanna begins](images/biome-desert.jpg)

## Names this world does not have

A dimension or biome that does not exist (a typo, a mod not installed) never matches. They are only
known once a world is loaded, so the check runs at server start (in the log) and on
`/oreveintweaker reload` (in the chat):

```
  gems: not in this world, never matches: biome minecraft:desrt
```

## Near another vein

Vein files only. The vein generates **only inside the zones of another one**: the parts of the world
where that vein can be, its ribbons and the stone between them. The two mix, as anthracite mixes into
coal.

```toml
# config/oreveintweaker/veins/anthracite.toml: anthracite only where there is coal
near = "coal"        # another vein file's name (without .toml), or "copper" / "iron" for vanilla's
ore = "mymod:anthracite_ore"
filler = "minecraft:basalt"
min_y = -20
max_y = 30
```

- **It keeps everything else of its own**: ribbons, shape, blocks, `size`, heights and biomes. `near`
  only removes it from outside the other vein's zones, so it places fewer blocks than its `size` alone
  says: a size 1 vein near a size 1 vein keeps about a tenth of its blocks, near a size 4.5 vein about
  two fifths. For more of it, raise its `size`; to spread it further, raise the other vein's.
- **Where the two overlap, the `near` vein wins** the block, so it is never hidden by the vein it
  follows.
- **The other vein's limits count**: its heights, dimensions and biomes. Near `copper`, a vein only
  appears from Y 0 to 50, near `iron` from Y -60 to -8: the heights of their large veins.
- **One level only**: the other vein must not have a `near` of its own. A vein near itself, near a vein
  that is off or missing, or with no height in common with it, never generates, and the reload says
  why:
  ```
    anthracite: Y -20..30, near coal, size 1, ore x1, raw x1
      near coal: no vein of that name is on, so it never generates
  ```
- It reads the vein noises, never the blocks already placed: a chunk does not depend on its neighbours,
  and the result is the same whatever order chunks generate in.

**Some uses**, all on the page [Recipes](Recipes#an-ore-that-follows-another): an ore that only comes with coal, or specks of
calcite that tell a miner diamonds are close.

Measured on a fresh world, with a twin vein sharing its seed but without `near`: of the blocks the
twin's ribbons hold, 41% were inside the zones of a size 4.5 master and went to the `near` vein, the rest
stayed with the twin, as the algorithm predicts (42%).
