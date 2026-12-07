---
description: 'Inspect or manage player states, issue custom gear, and reload validated settings.'
---

# Administrator Commands

Use `/beastvampires` or its default alias `/bv`. Begin with `/bv help [page]`. Admin permissions default to operators. Grant specific nodes when a staff role only needs part of the command set.

| Command | Action |
| --- | --- |
| `/bv state <player\|UUID>` | Inspect exposure, infection, or Transition status. |
| `/bv turn <player\|UUID> [source]` | Turn a target into a vampire for setup or a staff action. |
| `/bv cure <player\|UUID>` | Clear the target's supernatural state. |
| `/bv infection set <player\|UUID> <0..100>` | Set infection as a percentage. |
| `/bv transition start <player\|UUID>` or `stop` | Start or stop Transition for a target. |
| `/bv giveblood <player\|UUID> [count] [source]` | Issue vampire blood bottles. |
| `/bv setblood <player\|UUID> <amount>` | Assign blood within the player's effective capacity. |
| `/bv settier <player\|UUID> <tier>` | Assign a configured tier. |
| `/bv give <ring\|amulet\|bracelet> <player> <id>` | Give one genuine configured jewelry item to an online player. |
| `/bv give <herb\|stake\|holywater> <player>` | Give a custom countermeasure. |
| `/bv failure inspect <player\|UUID>` | Inspect a failed Transition before choosing a recovery action. |
| `/bv deliveries` | List interrupted inventory deliveries for review. |
| `/bv reload` and `/bv debug` | Validate settings or show diagnostics. |

Use an online name or full UUID where shown. `beastvampires.admin.*` grants built-in administration, while nodes such as `beastvampires.admin.give`, `beastvampires.admin.turn`, and `beastvampires.admin.reload` grant individual actions. Immunity permissions default to false. [Configuration](../getting-started/configuration.md)
