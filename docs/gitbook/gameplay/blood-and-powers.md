---
description: Refill your vampire blood reserve, keep blood in flasks, unlock tiers, and use your powers.
---

# Blood and Powers

Your vampire blood reserve is separate from the Minecraft hunger bar. Use `/vampire` or `/vampire blood` to see your status. A newly turned vampire starts with **100 blood** under the default settings and loses **one blood per eligible online minute** before abilities and other modifiers.

## Feeding and stored blood

Look at a nearby player or configured animal and use `/vampire feed`. A regular bite has a three-block reach, a five-second cooldown, and a one-heart base damage cost to the target by default. The amount you gain depends on the source, the accepted bite damage, and how much room is left in your reserve. Default ordinary bites leave the target alive. Range, line of sight, PvP rules, immunity, and vervain protection also apply.

- **Repeat feeding** with `/vampire feed start` while keeping the original target in view. Use `/vampire feed stop` to end the session. Defaults allow at most four bites over 20 seconds, with a five-second interval.
- **Feed with consent** when the donor uses `/vampire offer <recipient>` and you use `/vampire accept`. This authorizes one normal bite.
- **Save reserve blood** by holding an empty glass bottle and using `/vampire flask <amount>`. Drink the resulting flask with a main-hand right-click. Each genuine flask has one redemption.
- **Bottle vampire blood** with `/vampire blood bottle`. This creates an exposure item for humans and normally costs 20 reserve blood plus a glass bottle.

## Tiers and passive effects

The default progression counts eligible online time in the current vampire life. Capacity is based on the 100-point default reserve. Tier protection reduces the remaining sunlight exposure.

| Tier | Eligible vampire age | Default blood capacity | Tier sunlight protection |
| --- | ---: | ---: | ---: |
| Newly Turned | At transformation | 100 | 0% |
| Vampire | 1 hour | 125 | 0% |
| Elder | 10 hours | 150 | 15% |
| Ancient | 100 hours | 200 | 25% |

With the default passive rules, vampires with at least 25 blood gain Strength I and Speed I at night in eligible Overworld-type worlds. Regeneration consumes reserve blood and waits eight seconds after damage by default. An empty reserve causes separate blood-starvation damage with a half-heart floor. At or below 10% reserve, frenzy can temporarily improve strength, speed, and feeding while speeding up drain. Reaching 25% reserve ends the default frenzy early.

## Active powers

Use `/vampire abilities` to review available powers. The following values apply to a server using the bundled settings.

| Command | Cost | Cooldown | Default effect |
| --- | ---: | ---: | --- |
| `/vampire bloodlust` | 15 blood | 60 seconds | Strength and speed plus stronger feeding and faster drain for 15 seconds |
| `/vampire nightvision` | 5 blood | 35 seconds | Night Vision for 30 seconds |
| `/vampire shriek` | 10 blood | 30 seconds | Slows eligible visible mobs and players nearby for five seconds |
| `/vampire compulsion [player]` | 20 blood | 60 seconds | Briefly blinds and slows one eligible player and blocks their attacks against the caster. Requires Vampire tier or higher |

Admins can adjust the costs, duration, access permissions, and minimum tiers. Cooldowns persist across restarts. Targeted powers are subject to range, line of sight, PvP, and immunity checks.

- [Player commands](../commands/player-commands.md)
- [Becoming a vampire](transformation.md)
- [Sunlight and jewelry](../equipment/sunlight-jewelry.md)
