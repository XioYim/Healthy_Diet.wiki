# Healthy Diet · Server and Configuration Guide

[Wiki home](/XioYim/Healthy_Diet/wiki/Wiki) · [Player guide](/XioYim/Healthy_Diet/wiki/Guide-EN) · [简体中文](/XioYim/Healthy_Diet/wiki/Admin-ZH)

> This guide covers Healthy Diet's server configuration and administration. Feature availability and file layout depend on the published file you install; check the [Modrinth project page](https://modrinth.com/mod/healthy_diet) file list for the version, loader and compatibility. Back up the world and configs before upgrading, and check Minecraft version, loader and client compatibility.

## Where to begin

1. Select compatible Healthy Diet files for **one Minecraft version and loader line** across clients and server. Files for different versions or loaders are not interchangeable. See the [Modrinth project page](https://modrinth.com/mod/healthy_diet) for published files and compatibility.
2. Inspect the current groups with `/headiet` and an example food with `/hdinfo`. A fresh setup offers six groups and bundled item entries, but packs and server settings can override actual behavior.
3. As an OP4 administrator, hold an item and use `/hdui` for its config hub. `/hdui create` manages groups, quality levels and rarities; `/hdui stage` manages stages and linked bonuses. Datapacks can also define gameplay content.
4. Review per-item shelf-life settings and the `gameplay` part of `server.json` before enabling temperature integrations. Optional mods participate only when installed and enabled.
5. Save/reload behavior depends on the setting. `/hdreload` reloads Healthy Diet configuration after manual file edits, but startup-time registration and certain compatibility changes still require a restart.

## Commands and permissions

| Command | Access | Purpose |
| --- | --- | --- |
| `/hdhelp` | Everyone | In-game command index; hovering explains options, clicking fills chat without running it. |
| `/headiet` | Everyone | Open your own nutrition screen; OP2 to view someone else, OP4 to edit values. |
| `/hdinfo [item]` | Everyone | Query the held matching variant or a named item's default stack; open the local food viewer. |
| `/hdtemperature` | Everyone | Inspect ambient temperature sources and contributions. |
| `/hdtrust` | Everyone | Manage your own item/container trust list. |
| `/hdui` | OP4 | Open the held item's config hub. |
| `/hdui create` | OP4 | Manage nutrition groups, quality levels and rarity definitions. |
| `/hdui stage` | OP4 | Manage stages, commands on entry and conditional bonuses. |
| `/hdui groups [player]` | OP4 | Manage a player's nutrition and group states. |
| `/hdui tooltip` | OP4 | Open the tooltip editor; select a variant first when variants exist. |
| `/hdui registry` | OP4 | Manage startup-registered quality items, even with an empty hand. |
| `/hdset rarity` | OP2 | Assign or clear item rarity; check `/hdhelp` for arguments. |
| `/hdcloneitem` | OP4 | Partially overlay the main-hand item with fields actually configured on the offhand item. |
| `/hdreload` | OP4 | Reload this mod and push updated data to online players, without a full vanilla `/reload`. |
| `/hdconfig` | Local client OP4 | Open the client configuration screen; not a dedicated-server console command. |
| `/titlepro` family | OP2 | Send or clear titles, templates, tables and screen overlays. |

`/headiet add`, `subtract` and `set` require OP4; clearing an item's aversion record with `/headiet clearaversion` requires OP2. `/cleartoast` can clear your own advancement toasts without OP, but targeting another player requires OP2. Use the game's `/hdhelp` for actual syntax instead of older permission charts.

## Groups, stages and item rules

The six bundled groups are Dairy, Fruits, Grains, Protein, Sugar and Vegetables. Server packs can replace or customize them. The default Protein group ID is `healthy_diets_default_meat`, not simply `meat`. Group display name, icon, color, starting value and decay are configurable. A single item can provide more than one group's nutrition.

`/hdui stage` edits stages and bonuses conditional on several groups. A stage may have a label, description and commands on entry. Bonus entries can define attributes or potion effects. Per-item configuration covers nutrition, hunger, effects, conditional rules, eating commands, TitlePro, short-term repetition limits, long-term aversion, shelf life, quality, rarity and tooltips. These features apply **when configured** for the relevant food and player; they are not all automatically active on every item.

The item hub distinguishes general entries from variants matched against the held item's data. Check the selected variant before editing. `/hdcloneitem` copies configured fields from the offhand source as a partial overlay, leaving other target fields intact.

## Shelf life and temperature

Item configurations may set lifetime, expiry result, food temperature and temperature change, storage behavior, dimension multipliers, cold retention and custom temperature-zone effects. The `gameplay` section of `server.json` controls shelf-life temperature and external integrations. `/hdtemperature` helps inspect HD, seasonal and other available sources. Whether a fridge is ready depends on its integration and working state.

<details>
<summary>One difference between the Forge and NeoForge lines</summary>

The Forge line checks for the relevant Refurbished Furniture mod when reporting fridge/freezer readiness; the NeoForge line also checks for its `framework`. These are integration readiness conditions, not requirements for basic nutrition play or reasons to mix loader-specific jars.

</details>

## Current configuration layout

```text
config/healthy_diet/
├── server.json              Server gameplay / privacy / shelfMerge
├── display.json             Local presentation settings
├── colors/                  Solid colors and gradients
├── shelf_life/              Shelf-life schemes and seasonal data
├── fatigue/                 Fatigue appearance and exemptions
├── temperature/             Block, day/night and weather data
├── datapack/                Overlay for groups, stages, bonuses and items
├── item_rarities.json       Item rarity assignments
├── tooltip_templates.json   Tooltip templates
└── query_viewer.json        Player's local viewer entry (created when used)
```

This is a **layout guide**, not a promise that every file appears in every fresh world. Gameplay values are server-owned; some cosmetic files are read locally by each client. Copying server files does not replace local presentation settings. Old paths such as `shelf_env/`, `rarity_and_colors/` and three independent server settings files are not the current shared layout. The NeoForge line does not promise to read retired configuration formats; Forge has its own migration behavior. Back up and check your specific version before upgrading.

The overlay separates content by source namespace, for example:

```text
config/healthy_diet/datapack/data/healthy_diet/healthy_diet/nutrition_groups/<group>.json
config/healthy_diet/datapack/data/healthy_diet/healthy_diet/nutrition_stages/<group>.json
config/healthy_diet/datapack/data/healthy_diet/healthy_diet/nutrition_bonuses/<name>.json
config/healthy_diet/datapack/data/<namespace>/healthy_diet/items/<item>.json
config/healthy_diet/datapack/data/<namespace>/healthy_diet/tooltips/<item>.json
config/healthy_diet/datapack/data/<namespace>/healthy_diet/blocks/<block>.json
```

Block right-click rules can still be provided by datapack JSON, but the old `/hdblock` command **has been removed**. A datapack block rule is not evidence of a complete current block GUI. If a change also depends on a third-party mod's own datapack reload, follow that mod's reload requirements separately.

## Optional integrations and food viewer

| Optional mod | Integration |
| --- | --- |
| Jade | Shelf-life information on supported dropped food. |
| Legendary Survival Overhaul | Available ambient/player-temperature data sources. |
| Ecliptic Seasons | Season/climate input for relevant temperature and preservation behavior. |
| Refurbished Furniture | Fridge/freezer integration; the NeoForge line also needs its `framework`. |

Availability of the third-party mod itself depends on your target game version. `/hdinfo` gets a server-owned food snapshot and displays it through a page on **the player's own computer**. This local page is not a public service and cannot edit server configuration. Opening the HTML as an offline file allows manual import of compatible query JSON but does not fetch live server data by itself.

<details>
<summary>When is a restart needed instead of `/hdreload`?</summary>

Startup-registered quality items, for example, need matching definitions on both ends before activation. A post-login sync or `/hdreload` cannot replace startup registration. Some locally read client display files also refresh differently from server gameplay settings. Follow the requirements of the file you actually install.

</details>
