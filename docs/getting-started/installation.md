# Install the mod

Sol's Item Rarity must match your **exact Minecraft version and mod loader**. It is not a server-only plugin: multiplayer servers and connecting players both need the mod.

## Choose the correct build

| Minecraft | Loader | Minimum loader | Java | Latest version |
|---|---|---:|---:|---:|
| 1.16.5 | Forge | 36.2.0 | 8 | 1.7.2 |
| 1.20.1 | Forge | 47.0.0 | 17 | 1.7.2 |
| 1.21.1 | NeoForge | 21.1.1 | 21 | 1.7.2 |
| 1.21.11 | NeoForge | 21.11.42 | 21 | 1.7.3 |
| 26.1 (26.1–26.1.2) | NeoForge | 26.1.0 | 25 | 1.7.3 |
| 26.2 | NeoForge | 26.2.0.95 | 25 | 1.7.3 |
| 26.3 | NeoForge | 26.3.0.119 | 25 | 1.7.3 |

Download the matching file from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/sols-item-rarity/files/all) or [Modrinth](https://modrinth.com/mod/sols-item-rarity/versions).

!!! warning "Do not mix close-looking versions"
    Each modern Minecraft release (1.21.1, 1.21.11, 26.1, 26.2, and 26.3) uses different game APIs and pack formats. Always install the JAR built for your exact Minecraft version line (the 26.1 JAR supports 26.1, 26.1.1, and 26.1.2).

## Single-player

1. Install the matching Forge or NeoForge loader.
2. Start the game once, then close it.
3. Place the matching Sol's Item Rarity JAR in the instance's `mods` folder.
4. Start Minecraft and open **Mods** from the title screen.
5. Confirm that **solsItemRarity** appears and reports the installed version (`1.7.3` on 1.21.11 / 26.1+, or `1.7.2` on 1.16.5 / 1.20.1 / 1.21.1).
6. Enter a world and hold a weapon or tool. Its tooltip should gain a rarity line.

## Multiplayer server

1. Install the matching loader on the server.
2. Place the Item Rarity JAR in the server's `mods` folder.
3. Install the same Minecraft-version build on every connecting client.
4. Start the server once so its configuration files are created.
5. Stop the server before making the first config edits.
6. Start it again, connect, and hold a fresh piece of equipment to test a reveal.

The network protocol expects Item Rarity on both sides. A missing or incompatible client build can prevent connection.

## Updating to v1.7.3 / v1.7.2

Replace the old Item Rarity JAR with the matching build on the server and every client. Back up your world and config first. On 1.21.11 and 26.1+, v1.7.3 restores the classic 1.20.1 tooltip border and rarity tinted background style automatically with no config migration needed. If upgrading from before v1.7.2, update command scripts to use `/sol itemrarity ...` since `/solsrarity` and `/sr` were removed.

The new `treatAllToolsAsWeapons`, `equipmentOnlyRarities`, and `disableHotbarRarityBorders` settings default to `false`. Existing rarity rolls and utility perks do not need to be rerolled for the update.

## Existing worlds

You can add the mod to an existing world. On login, it scans carried inventory, armor, and offhand slots and assigns rarity to equipment that needs a roll. Items still sitting in chests remain unidentified until a player takes and reveals them.

No new world generation is added, so a new world is not required.

## Files created on first run

The main settings file is:

```text
config/solsitemrarity-common.toml
```

Detailed item rules are created in:

```text
config/solsitemrarity/
```

Players can leave the defaults untouched. Server owners should continue to the [configuration map](../server-owners/configuration.md) before editing them.

## Confirm it is working

- An eligible unrolled item may show `Rarity: ???`.
- Selecting it in the main hand reveals a tier.
- Uncommon-or-better items receive colored presentation.
- Eligible combat gear may show a rarity-bonus section.
- Eligible tools may show a **Utility Perks** section.

If none of those appear, see [FAQ and troubleshooting](../reference/troubleshooting.md).
