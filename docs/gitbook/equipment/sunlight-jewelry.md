---
description: 'Equip genuine rings, amulets, and bracelets and understand how sunlight charges are spent.'
---

# Sunlight Jewelry

A genuine, equipped piece can reduce or prevent sunlight harm. The six default designs provide full protection while active. Finite pieces spend **one charge per accepted protected sunlight check**, normally about once a second in sun. Night, shelter, and other qualifying protection can leave charges untouched.

## Equip and remove jewelry

- **In the world:** hold the piece in your main hand and right-click.
- **In your personal inventory:** Shift-left-click a piece in main storage or the hotbar.
- The shortcut tries the first empty matching destination. When they are full, it swaps the first piece back to the source slot. Already equipped jewelry can be removed normally.

| Equipment mode | Active positions |
| --- | --- |
| `RPG_INVENTORY` | Default. Uses BeastRPGArmory when present. Older BeastRPGInventory can be used when Armory is absent. Otherwise uses typed native positions or offhand. |
| `CONFIGURED_SLOTS` | Uses the same automatic RPG selection and native fallback. |
| `ANY_INVENTORY` | Any player-inventory position, including the hotbar, armor, and offhand. |

The default native top-left row is **ring / bracelet / amulet / bracelet / ring** at one-based slots **10–14**. The amulet list is configured under `Jewelry.Equipment.Slots.Necklace` for compatibility. Armory uses two ring positions, an amulet position, and its own bracelet position. On older layouts the glove address may provide the bracelet slot.

## Default designs

| Item | Type | Initial charges | Give ID |
| --- | --- | ---: | --- |
| Daylight Signet | Ring | Unlimited | `daylight` |
| Twilight Seal | Ring | 3,600 | `twilight` |
| Aetherheart Amulet | Amulet | Unlimited | `aether_pendant` |
| Eclipse Amulet | Amulet | 7,200 | `eclipse_pendant` |
| Sunforged Cuff | Bracelet | Unlimited | `sunforged_cuff` |
| Chronomancer Cuff | Bracelet | 2,400 | `chronomancer_cuff` |

For a test, use `/bv give amulet <player> eclipse_pendant`. Each example has a shapeless recipe in the bundled `Crafting` configuration. Craft one at a time with plain ingredients.

## Which protection applies?

The strongest eligible piece applies. Jewelry pieces do not stack and an unlimited piece wins a tie. Supported armor and tier protection can combine separately. A configured protection value below `1.0` still allows some sunlight damage. A finite piece stops protecting at zero charges.

Removing the last full protection can resume harm on the next sunlight check. Set `Sunlight.ReapplyGraceAfterProtectionLoss: true` to grant a new grace period. When Armory is installed, check its actual equipment slots. A piece merely carried in a native slot does not replace unavailable Armory equipment. [Troubleshooting](../troubleshooting/common-issues.md)

Install a matching client ZIP to see the artwork. [Resource packs](../resource-packs/installation.md)
