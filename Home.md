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

1. Start the game or the server once: the mod writes `config/oreveintweaker-common.toml` and the
   folders `veins/` and `shapes/` in `config/oreveintweaker/`.
2. Edit, save, and **explore new chunks**. The config reloads while the game runs, and
   `/oreveintweaker reload` applies the vein files: no restart.

> **Only chunks generated after a change are affected.** Explored areas keep their veins, and the border
> with new chunks can show. Best on a new world, or as a modpack's default config.

All defaults are vanilla: installing the mod changes nothing until you edit a file.

## Pages

| Page | What is in it |
|---|---|
| [Config file](Config-file) | `[copper]` and `[iron]`: off, size, richness, blocks, where |
| [Vein files](Vein-files) | **every option of a new vein**, with its default and limits |
| [Shapes](Shapes) | ribbons, columns, layers, masses, and your own |
| [Ore by rock](Ore-by-rock) | the ore block of each rock, and veins in chosen rocks only |
| [Where veins generate](Where-veins-generate) | dimensions, biomes, and `near`: a vein only where another one is |
| [Recipes](Recipes) | ready-made configs, from one line to a whole pack |
| [Census](Census) | count the ores around you, export a web page, compare two configs |
| [Strip and keys](Strip-and-keys) | clear the stone to see the veins, and the two keys |
| [Precision](Precision) | how the numbers were measured |
| [FAQ](FAQ) | compatibility, and what the mod does not do |

## Versions

| Minecraft | Loader | Java |
|---|---|---|
| 1.20.1 | Forge 47.2+ | 17 |
| 1.21.1 | NeoForge 21.1.252+ | 21 |
| 26.1.2 | NeoForge 26.1.2.112+ | 25 |

Every version has the same features. Options marked **(1.4.0)**, **(1.5.0)** or **(1.6.0)** in this wiki are new in that version.

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/oreveintweaker) ·
[Source](https://github.com/DrimoZ/OreVeinTweaker) ·
[Report a bug](https://github.com/DrimoZ/OreVeinTweaker/issues)
