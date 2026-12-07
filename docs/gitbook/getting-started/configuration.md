---
description: 'Find the right settings file and know when a configuration change needs a restart.'
---

# Configuration

BeastVampires writes these files under `plugins/BeastVampires/`. Keep the PascalCase keys and use one-based slot numbers for jewelry.

| File | Settings |
| --- | --- |
| `config.yml` | Gameplay worlds, storage, feeding, sunlight, jewelry, crafting, powers, tiers, weaknesses, and altars. |
| `transformation.yml` | Bite infection and the routes, duration, stages, completion, and failure of Transition. |
| `vampire-blood.yml` | Exposure duration, healing, blood offers, and the cost of bottling vampire blood. |
| `blood-items.yml` | Vampire blood bottles, human blood flasks, reserve flasks, and item distribution. |
| `Lang/<Language>.yml` | Messages, help, item presentation, and status text. |

## Common changes

| To change… | Start with… |
| --- | --- |
| Worlds that run vampire gameplay | `Gameplay.DisabledWorlds` |
| The blood reserve and passive drain | `Blood.Maximum`, `Blood.Starting`, and `Blood.DrainPerMinute` |
| Bite range, target types, or damage | `Feeding` in the main configuration |
| Direct sunlight windows, rain, or damage | `Sunlight` |
| Jewelry slots, protection, or starting charges | `Jewelry.Equipment` and `Jewelry.Definitions` |
| How long exposure and Transition last | `vampire-blood.yml` and `transformation.yml` |

For timed transformation files, compact values such as `30m`, `24h`, and `1h30m` are supported. Existing episodes retain their saved deadlines and policies.

## Apply changes

Use `/bv reload` for supported balance, equipment mode, and message changes. A rejected reload leaves the last working settings active. Restart after changing storage, command aliases, blood capacities, tier IDs, or recipes.

When updating a development installation with a pre-v2 main config, back up `config.yml` and review the generated v2 settings before deployment. Startup replaces the old main config, including its storage and balance choices. Other split files and player data are retained. Update to the intended storage configuration before playing. [Storage and troubleshooting](../troubleshooting/common-issues.md)
