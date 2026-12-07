---
description: 'Look up vampire, blood, feeding, and ability commands and their permissions.'
---

# Player Commands and Permissions

Use `/vampire` to open your status card. The default alias is `/vampires`. Use `/vampire help [page]` for short descriptions and clickable command suggestions.

| Command | Action |
| --- | --- |
| `/vampire info` | Inspect your current state and progression. |
| `/vampire feed` | Feed on the eligible target you are looking at. |
| `/vampire feed start` or `stop` | Start or stop a limited continuous feeding session. |
| `/vampire offer <player>` and `/vampire accept` | Offer and accept one ordinary consensual bite. |
| `/vampire blood offer <player>` | Offer vampire blood to an eligible human. |
| `/vampire blood accept` or `decline` | Respond to a vampire blood offer. |
| `/vampire blood bottle` | Bottle vampire blood while holding a plain glass bottle. |
| `/vampire flask <amount>` | Store some of your own vampire reserve in a flask. |
| `/vampire flask human` | Collect your own human blood, spending health. |
| `/vampire abilities` | List abilities and eligibility. |
| `/vampire bloodlust`, `nightvision`, `shriek`, or `compulsion [player]` | Use a built-in vampire ability. |
| `/vampire lineage` | Inspect your sire line. |

Most gameplay permissions are enabled by default. Server owners can grant or deny `beastvampires.command`, `beastvampires.feed`, `beastvampires.feed.continuous`, `beastvampires.flask`, `beastvampires.jewelry`, and individual `beastvampires.ability.<id>` nodes. Night Vision uses `beastvampires.ability.night_vision`. Ability tier, blood, and cooldown rules still apply. [Blood and powers](../gameplay/blood-and-powers.md)
