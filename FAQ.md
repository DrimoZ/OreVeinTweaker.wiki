# FAQ

## My existing world?

Only chunks generated after a change are affected. Explored areas keep their veins, and the border with
new chunks can show.

## Do players need the mod?

Not on a server: the mod is server-side, players join with an unmodded game. In singleplayer, yes. On a
client, it only adds the two optional [strip keys](Strip-and-keys#two-keys).

## Normal iron and copper ore?

Untouched. Only the large veins are affected, and new veins are added next to the normal ores.

## Compatibility

- **Terrain mods** (Terralith, Tectonic and others): the mod changes no worldgen file, so there is
  nothing to conflict with. It applies to whatever veins the world's generator produces. If a mod or
  datapack turns large veins off entirely, there is nothing left to tweak for copper and iron.
- **Modded biomes** work by id or through their tags (`biomes = ["#forge:is_desert"]`), as long as the
  biome mod places them with the game's own biome system, as Terralith and Biomes O' Plenty do.
- **Modded dimensions** get new veins when a vein's `dimensions` names them, as long as they have a
  normal terrain generator.
- **Mods that replace the vein generator**, such as Dynamic Ore Veins, change the same thing in a
  different way: use one or the other.
- **Modded ores** can be used in any block option, and the [census](Census) counts them.

## What the mod does not do, and why

- **Choose which blocks a vein replaces.** Veins are placed while the world is still plain stone, before
  deepslate, andesite, dirt or caves exist. So a vein never goes into water or lava, caves cut through
  it afterwards, and the stone around it becomes deepslate or andesite as usual. Replacing chosen blocks
  would need a second generator at a later step, a different and slower algorithm.
- **Change explored chunks.** Generation happens once per chunk.
- **Move vanilla's copper and iron heights.** They stay at Y 0..50 and -60..-8; a [new vein](Vein-files)
  goes at any height.

## Modpacks?

Yes. No permission needed, no message required, public or private, monetised or not, on any platform or
launcher. Credit is appreciated and never required. Forks and addons under the MIT terms, without the
name *Ore Vein Tweaker*. The artwork is redistributed with the project but not lifted into another one.
