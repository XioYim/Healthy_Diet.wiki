# Healthy Diet · Player Guide

[Wiki home](/XioYim/Healthy_Diet/wiki/Wiki) · [简体中文](/XioYim/Healthy_Diet/wiki/Guide-ZH) · [Server and commands](/XioYim/Healthy_Diet/wiki/Admin-EN)

> **Scope:** This guide covers features common to the Forge 1.20.1 source build (1.12.91) and the NeoForge 1.21.1 source build (2.6.91). These are not claims that both builds are already downloadable. Check the published files for your Minecraft version and loader. Recent UI changes have been built but not yet verified in-game.

## What does Healthy Diet change?

Vanilla food mostly restores hunger and saturation. Healthy Diet adds three connected layers: **nutrition groups, configurable limits on repeated eating, and shelf life**. Different foods can contribute to different groups. Group stages and combined conditions can grant server-configured attributes or effects. Relying on one food may trigger that item's cooldown or aversion rules; foods with shelf-life settings require attention to storage and temperature.

The server defines the gameplay rules. Owners can configure vanilla and other mods' food, while players inspect the resulting nutrition, item data and temperature in-game. Values and integrations depend on the world or server; no example threshold is universal.

## First steps

1. Install a file that matches your Minecraft version and loader. When joining a server, use a compatible build for that server's line and protocol. Do not mix the Forge 1.20.1 and NeoForge 1.21.1 files.
2. Run `/headiet` to open your own nutrition screen and see your groups and current values.
3. Hold a food item and run `/hdinfo` to query its matching item variant from the server and open the local food viewer. `/hdinfo minecraft:apple` queries the default stack of a named item. The viewer displays information; it does not change game configuration.
4. Inspect food tooltips for configured nutrition, repetition and shelf-life data. The server owner can decide which lines appear immediately or when Shift is held.
5. If the server enables temperature or seasonal integrations, use `/hdtemperature` to inspect the available sources and contributions. An integration that is not installed cannot provide data.

Use `/hdhelp` for the current command list and argument hints. Clicking an entry fills the chat input; it does not execute the command.

## Nutrition: variety and balance

A fresh setup can supply six default groups: **Dairy, Fruits, Grains, Protein, Sugar and Vegetables**. The default Protein group uses the ID `healthy_diets_default_meat`; a displayed name and an internal ID are not the same thing. Server owners can create, edit, disable or remove groups, so your actual set is defined by the current world.

A food can contribute to multiple groups: the bundled apple entry, for example, supplies Fruits and Sugar. Items can also define effects and conditional rules. Each group's value may decay according to its configuration rather than increasing forever.

Groups may have multiple numeric **stages**, each with its own label, description and commands on entry. Conditions spanning several groups can grant attribute modifiers or potion effects. Stages and bonuses are configurable, not a fixed set of thresholds every server must use.

## Repeating the same food

Owners may configure two separate item-level mechanics:

| Mechanic | What it changes |
| --- | --- |
| Short-term repetition / `foodCooldown` | Repeated uses within a configured interval can limit uses, restoration or recovery time. |
| Long-term aversion / `foodFatigue` | A player's accumulated uses of that food can reduce its benefit over time; an administrator can clear a recorded aversion. |

These rules apply **where configured for that food**. Do not assume every edible item automatically has both. Together with nutrition groups, they encourage choosing a varied diet instead of repeating one optimal item.

## Shelf life, temperature and storage

Foods with shelf-life settings track remaining time. Ambient conditions, seasons and refrigeration can affect preservation; the outcome on expiry, temperature curves, dimension multipliers and temperature-zone effects are configurable per item. An expired item does not always become rotten flesh: the item configuration decides the result, which may also be air or another item.

Ambient temperature can integrate with **Legendary Survival Overhaul** and **Ecliptic Seasons** when available. With Jade installed, dropped foods can display shelf-life information. Refrigeration requires the relevant furniture integration, a functioning container and appropriate server settings; appearance alone does not establish that a food is being chilled. Some supported placed foods, such as cakes, continue to follow their placed-block eating and timing rules.

<details>
<summary>Why can the food viewer show a different temperature from another mod?</summary>

`/hdtemperature` separates the available sources and their contributions. Preservation also depends on the item's settings, server switches and actual storage location. A diagnostic report helps explain the current state; it does not mean Healthy Diet automatically adopts every rule from a third-party mod. See [Server configuration](/XioYim/Healthy_Diet/wiki/Admin-EN) for the relevant controls.

</details>

## Presentation, quality and titles

Healthy Diet provides configurable nutrition displays, item tooltips, quality and rarity presentation. This can include colors, gradients, segmented text and lines revealed with Shift. It helps servers communicate gameplay rules and customize how items look. **TitlePro** is an additional on-screen text system shipped with the mod: it can display titles, tables and color overlays through item events or admin commands. It is not required to eat food.

## Source-build matrix and optional integrations

| Area | Forge 1.20.1 | NeoForge 1.21.1 |
| --- | --- | --- |
| Source version covered here | 1.12.91 | 2.6.91 |
| `/headiet`, `/hdinfo`, `/hdtemperature` | Present | Present |
| Nutrition, repetition, shelf life and item configuration | Present | Present |
| Fridge/freezer ready-state diagnostic | Requires the relevant furniture mod | Also requires its `framework` |

Jade, Legendary Survival Overhaul, Ecliptic Seasons and furniture integrations are **optional, feature-specific integrations**, not universal requirements for basic play. Publicly downloadable builds may lag behind these source versions. There is no currently maintained Fabric line.

## Frequently asked questions

<details>
<summary>Which commands can I use without OP?</summary>

`/headiet` opens your own nutrition screen; `/hdinfo` queries food; `/hdtemperature` shows a diagnostic report; `/hdhelp` lists commands. Editing server food or nutrition rules requires administrator permission.

</details>

<details>
<summary>Can the food viewer edit a food's configuration?</summary>

No. It displays a server-supplied snapshot in a browser page on your own computer. Refreshing it or pasting a query JSON does not save anything back to the game. Owners should use the configuration tools instead.

</details>

<details>
<summary>Can I copy config directories from an older guide?</summary>

Do not assume so. The current structure includes `config/healthy_diet/server.json`, `shelf_life/`, `colors/` and `temperature/`. Older paths such as `shelf_env/`, `rarity_and_colors/` and separate server settings files do not describe the shared current layout. Back up your files before upgrading and read the [server guide](/XioYim/Healthy_Diet/wiki/Admin-EN) for your line.

</details>
