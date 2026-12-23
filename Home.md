# Ore Vein Tweaker

Deep underground, Minecraft hides **large ore veins**: long ribbons of copper ore in granite and of iron
ore in tuff, studded with raw ore blocks. Ore Vein Tweaker lets you decide what they look like, from
plain config files:

- **turn them off**, **resize** them, make them **richer or poorer**;
- **rebuild them** from any block of any mod, or a weighted mix of blocks;
- **add new kinds of veins**, as many as you want, one small file each: at the heights you choose, in
  the dimensions, biomes and rocks you choose, as ribbons, columns, layers, solid masses or a shape of your
  own, even only where another vein is;
- **count** what the world holds around you, and **strip** the stone away to see the veins.

## Install

| Where | What to do |
|---|---|
| **Server** | Put the mod on the server only. Players join with an unmodded game. |
| **Singleplayer** | Put it in your mods folder: the game runs its own server. |
| **Client of a server** | Optional. It only adds two [strip keys](Strip-and-keys#two-keys), unbound until you set them. |

**New here? [Your first vein](Your-first-vein)** goes from an empty folder to a finished vein, step by step.

1. Start the game or the server once: the mod writes `config/oreveintweaker-common.toml` and the
   folders `veins/` and `shapes/` in `config/oreveintweaker/`.
2. Edit, save, and **explore new chunks**. The config reloads while the game runs, and
   `/oreveintweaker reload` applies the vein files: no restart.

> **Only chunks generated after a change are affected.** Explored areas keep their veins, and the border
> with new chunks can show. Best on a new world, or as a modpack's default config.

A whole new kind of vein is a file as short as this one:

```toml
# config/oreveintweaker/veins/tiny.toml
ore = "minecraft:gold_ore"
filler = "minecraft:smooth_basalt"
min_y = 0
max_y = 60
```

![Four built-in shapes](images/shapes-row.png)

All defaults are vanilla: installing the mod changes nothing until you edit a file.

## Pages

**Learn**

| Page | What is in it |
|---|---|
| [Your first vein](Your-first-vein) | step by step, from an empty folder to a finished vein |
| [Options in pictures](Options-in-pictures) | what each option does, one at a time |
| [Troubleshooting](Troubleshooting) | nothing shows up, a file is skipped, and what the messages mean |
| [FAQ](FAQ) | compatibility, and what the mod does not do |

**Copy**

| Page | What is in it |
|---|---|
| [Recipes](Recipes) | about forty veins to paste, by what you want |
| [Recipes for mods](Recipe-mods) | Create, Mekanism, Immersive Engineering, Powah, Thermal, Mineralogy... |
| [Whole packs](Recipe-packs) | every vanilla ore as veins, an ore for each region, a new Nether... |
| [Names](Names) | ores, fillers, rocks, biomes, tags and dimensions to copy |

**Look up**

| Page | What is in it |
|---|---|
| [Config file](Config-file) | `[copper]` and `[iron]`: off, size, richness, blocks, where |
| [Vein files](Vein-files) | **every option of a new vein**, with its default and limits |
| [Shapes](Shapes) | ribbons, columns, layers, masses, nine more to paste, and your own |
| [Ore by rock](Ore-by-rock) | the ore block of each rock, and veins in chosen rocks only |
| [Where veins generate](Where-veins-generate) | dimensions, biomes, and `near`: a vein only where another one is |
| [Commands](Commands) | every command, with examples |

**Go further**

| Page | What is in it |
|---|---|
| [Balancing](Balancing) | how much ore vanilla gives, reading the counts, a world with veins only |
| [Census](Census) | count the ores around you, export a web page, compare two configs |
| [Strip and keys](Strip-and-keys) | clear the stone to see the veins, and the two keys |
| [Precision](Precision) | how the numbers were measured |

## Versions

| Minecraft | Loader | Java |
|---|---|---|
| 1.20.1 | Forge 47.2+ | 17 |
| 1.21.1 | NeoForge 21.1.252+ | 21 |
| 26.1.2 | NeoForge 26.1.2.112+ | 25 |

Every version has the same features, and the examples of this wiki work on all of them, but for the tags that start with
`#forge:` on 1.20.1 and `#c:` on the others. Options marked **(1.4.0)**, **(1.5.0)** or **(1.6.0)** in this wiki are new in that version.

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/oreveintweaker) ·
[Source](https://github.com/DrimoZ/OreVeinTweaker) ·
[Report a bug](https://github.com/DrimoZ/OreVeinTweaker/issues)
