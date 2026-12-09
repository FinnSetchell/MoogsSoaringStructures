# Changelog

---

## [2.3.1]

### Added
- Now works on Minecraft 26.4

---

## [2.3.0]

### Added
- Chests on the floating islands can now hold maps to 13 other places, from the Arena and the Volcano to the Muddy Water Hole
  - The blank map in the Arena's dungeon chests is now a map to the Volcano
- Added advancements for finding the sky islands, from the Arena and the Volcano to the Cloud nine challenge

### Fixed
- Chests on Minecraft 26.3 now give full stacks and enchanted items, the same as on older versions
- The Muddy Water Hole now generates in swamps on Forge for Minecraft 1.21 and on early Forge builds for 1.21.1
- Chests that couldn't be opened because of a block above them now open

### Changed
- Now requires Moog's Structure Lib 4.1.0 or newer

---

## [2.2.0] - 2026-09-20

If you are up for a challenge, try out the arena with bad omen!

![ominous](https://i.moogsmods.com/images/34bff40c3b3b4bef9d5b05ea451776d9.png)

### Added
- Every structure apart from the trees now has a working Preview button in Moog's Structure Lib's config screen
- Now supports Minecraft 26.2 and 26.3
- Structures can now generate in the new dappled forest biome
- A glow item frame now decorates the desert pyramid
- Decorated pots in the desert pyramid, jungle, mangrove, muddy water hole, small tower, taiga and volcano now hold loot that fits where they're found

### Changed
- Villagers, pillagers and the arena's skeleton archers are now rolled fresh every time a structure generates, instead of every copy being identical
- Monster spawners now pick their mob each time a structure generates, and modpacks can change which mobs each structure's spawners use
- A few spawners that never spawned anything, in the arena, muddy water hole and red sand, are now active
- Trees are now spread more evenly instead of sometimes clustering together, and share a single toggle and spacing slider in Moog's Structure Lib's config screen
- The chest at the top of the castle tower has slightly toned-down loot to better match how easy it is to reach
- Barrels that form part of the white house's walls no longer hold loot
- The large tower and white house use leaves instead of green wool in their natural areas
- Now needs Moog's Structure Lib 3.0.0 or newer
- Trees, calcite houses, small ponds, nether portals, leaf hollows, small oak houses, castle ruins, small towers and castle towers generate less often, so the world feels less crowded

### Fixed
- The arena's trial spawners now run a couple of waves of skeletons before usually handing over a trial key, and its vaults open with those keys for arena-only rewards
- The mod now loads on Minecraft 26.1.2 and newer
- Villagers in the white house and diorite house now offer proper trades
- The trees at the arena, large tower, white house and diorite house have their full leaves again
- Every structure has been rebuilt for each Minecraft version it supports, fixing a range of small visual and loading problems

---

## [2.1.2] - 2026-05-22

### Fixed
- Versioned structures now have a defined path for Minecraft 26.1–26.1.2, so the game stops logging "no version mapping matched" warnings and no longer falls back to an older structure template.

---

## [2.1.0] - 2026-05-04

### Added
- Hundreds of previously empty chests and barrels across all structures now contain loot
- Added tiered loot for those containers from nearly empty junk to a decent hidden stash

### Changed
- Overhauled all loot tables to have better items, better variety, actually worth looting
- Removed unnecessary terrain checks from islands
- Improved biome tags
- prevented all structures from generating within 250 blocks of world origin

### Fixed
- Fixed several structures breaking on older 1.21.x versions
- Fixed a corrupt muddy water hole structure
- Removed unused files

---

## [2.0.2] - 2026-01-28

### Changed
- Overhauled the arena
  ![Imgur](https://imgur.com/JcLRvqm.png)
  ![Imgur](https://imgur.com/KuasRLh.png)
  ![Imgur](https://imgur.com/KTfPNw5.png)
- Removed chains from all loot tables

### Fixed
- Fixed structure lib dependency version

---
