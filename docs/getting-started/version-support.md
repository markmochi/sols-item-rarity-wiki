# Supported versions

The latest Item Rarity release is **v1.7.3** (for **NeoForge 1.21.11, 26.1, 26.2, and 26.3**), while **Forge 1.16.5**, **Forge 1.20.1**, and **NeoForge 1.21.1** remain current on **v1.7.2** with the same classic tooltip style and gameplay features.

| Minecraft | Loader | Latest | Main version notes |
|---|---|---:|---|
| 1.16.5 | Forge | 1.7.2 | Core rarity, stat, border, and utility-perk systems; uses the 1.16.5 item catalog |
| 1.20.1 | Forge | 1.7.2 | Expanded modern fixed catalog with the same player loop |
| 1.21.1 | NeoForge | 1.7.2 | Adds modern equipment such as the mace to its explicit pools |
| 1.21.11 | NeoForge | 1.7.3 | Adds copper equipment and spears, a larger fixed catalog, and classic 1.20.1-matched rarity tooltip backgrounds and frames |
| 26.1 (26.1–26.1.2) | NeoForge | 1.7.3 | Full port to Minecraft 26.1 (Java 25, `GuiGraphicsExtractor`, `BreakBlockEvent`) with 26.1 item coverage such as the golden dandelion |
| 26.2 | NeoForge | 1.7.3 | Adds 26.2 vanilla items including sulfur and cinnabar block sets, sulfur cube bucket, and Music Disc Bounce |
| 26.3 | NeoForge | 1.7.3 | Adds 26.3 vanilla items including explorer maps, poplar wood and autumn flora, straw bed, and colored cushions |

## Features shared by every build

- Seven tiers from Common to Supreme
- One-time rarity reveal stored on the item
- Equipment stat multipliers
- Utility tool perks with tiers I–V
- Colored names, tooltips, inventory slots, and hotbar slots
- Random item pools, fixed rarities, custom attributes, and SetID variants
- `/sol itemrarity reload`, `/sol itemrarity info`, and `/sol itemrarity help` server commands
- Optional weapon bonuses for tools, equipment-only rarities, and hotbar-only border hiding
- Sol's Relic System compatibility

## Gameplay differences to notice

### 1.16.5

The older game has a much smaller fixed-item catalog because later vanilla blocks and items do not exist. Its normal explicit gear pools still include wood, stone, iron, gold, diamond, netherite, bows, crossbows, tridents, shields, turtle helmets, and armor.

### 1.20.1

The fixed catalog expands substantially to cover the content available in 1.20.1. The roll and perk rules remain the same as the other versions.

### 1.21.1

The mace has its own default pool:

`0 Common / 30 Uncommon / 28 Rare / 22 Epic / 12 Legendary / 6 Mythical / 2 Supreme`

### 1.21.11 and 26.1–26.3

Copper swords, spears, tools, and armor receive an explicit copper pool:

`35 Common / 35 Uncommon / 22 Rare / 7 Epic / 1 Legendary`

Spears follow the pool for their material. As of v1.7.3, 1.21.11 and 26.1–26.3 use vanilla-proportioned rarity tooltip backgrounds and 1px gradient frames that match the classic 1.20.1 look without a thick outer border.

Each 26.x build also expands the built-in fixed-rarity catalog to cover its new vanilla items based on how rare or hard they are to obtain (golden dandelion in 26.1; sulfur, cinnabar, sulfur cube bucket, and Music Disc Bounce in 26.2; explorer maps, poplar wood, straw bed, and cushions in 26.3).

## Moving configs between versions

Custom item IDs that exist in both versions can usually be carried over, but do not blindly replace an entire generated config folder:

1. Back up the old folder.
2. Let the new build generate its current defaults.
3. Copy your custom entries into the new files.
4. Remove IDs that do not exist on the target Minecraft version.
5. Validate the JSON and restart the server.

This keeps newer vanilla defaults and config schema changes intact.
