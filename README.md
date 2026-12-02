# World Forge (version 0.10.0)

A creative-mode toolbox for designing modpacks in game. NeoForge 1.21.1.
Press LEFT ALT in a creative world to open the hub (change the key in Controls > World Forge).

## Forges
- Recipe Forge: crafting table, furnace, blast furnace, smoker, campfire, stonecutter, smithing table,
  anvil and grindstone (picture editors), plus a text editor for other mods' machines.
  Ingredients can be item TAGS (type @tag in the search box). Crafting recipes can KEEP an item.
  Other mods' machines (Create, Applied Energistics 2, Ars Nouveau and any other mod) open a picture editor that
  reads the recipe's own structure: item slots, fluid slots, numbers, switches and lists.
- Loot Forge: block drops, mob drops, chest loot (every mod's loot tables work).
- Structure Forge: choose which biomes a structure spawns in (re-enter the world to apply).
- Biome Forge: change grass, leaf, water, underwater, sky and fog colours with a colour wheel, and choose which mobs
  spawn in the biome (Mobs button).
- Tag Forge: add or remove items, blocks and mobs from tags like planks or ores.
- Enchantment Forge: levels, weight, costs and which items an enchantment applies to (re-enter the world).
- World Gen Forge: ore count per chunk, rarity, height range and vein size (re-enter the world, new chunks only).
- History: every change, with before / after pictures; filter by forge; right-click to jump to the change.
- Pack Export (button in the hub, top right): zips all your changes so you can share them with a modpack.
- Reset all (button next to Pack Export): puts everything back to normal. A backup zip is saved first.

## Where settings are stored
config/worldforge/ inside the Minecraft instance. Pack Export puts a zip in <game folder>/worldforge-exports/.

## Build variants
The GitHub build tries to include everything (extra forges + JEI plugin + EMI plugin) and falls back to less if a part
cannot be built. The line "BUILD RESULT: ..." in the build log says which one you got.

See CHECKLIST.md for the full list of features and known limits.

## Download
Download the .jar from the Releases page of this repository (not from the Actions tab).
Each release has a SHA256SUMS.txt so you can check that your file matches. World Forge has no network code,
does not run other programs, and only reads and writes files inside config/worldforge.
The source code is in this repository and is MIT licensed.
