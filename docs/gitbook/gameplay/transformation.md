---
description: Become a vampire through blood exposure, survive Transition, and understand infection and cure routes.
---

# Becoming a Vampire

The default path is **vampire blood → death while exposed → Transition → human blood**. Start in your server's enabled gameplay world and use `/vampire` to check your condition.

## 1. Take vampire blood

Receive a vampire blood bottle and right-click with it in your main hand. An established vampire can also use `/vampire blood offer <player>`, then the human recipient uses `/vampire blood accept`. By default, the offer expires after 30 seconds, both players must be within three blocks, and acceptance spends 20 blood from the donor's reserve.

Vampire blood heals the human and remains in their system for **24 real-world hours** by default. The human still plays as a human during that window. If they survive past the deadline, exposure ends.

## 2. Enter Transition

A qualifying death while exposed starts **30 minutes of Transition** by default. Symptoms can intensify as time runs out. The default stages affect food gains, natural regeneration, movement, and eventually sunlight damage.

Offline time counts toward the deadline by default, and dying during Transition preserves the original deadline. If time expires, the default failure ends in death and a return to human play on respawn. Server owners can configure other failure outcomes.

## 3. Complete the change

Use one of these routes before the deadline:

- Aim at an eligible human player within reach and use `/vampire feed`.
- Right-click a genuine human blood flask in your main hand. A human with an empty glass bottle can create one using `/vampire flask human`, which costs the donor health.

The default setting requires human-player blood, and at least one blood point must qualify. Your own blood cannot finish your Transition. Animal completion requires an explicit configuration change. Qualified vampire blood provenance identifies the original vampire as your sire. The human who provided the final drink is the completion donor.

{% hint style="info" %}
Use `/vampire blood offer` and `/vampire blood accept` to transfer **vampire blood for exposure**. Use `/vampire offer <recipient>` and `/vampire accept` to authorize **one feeding bite** that costs the donor health.
{% endhint %}

## Infection and ritual routes

A successful vampire bite has a **10%** default infection chance. Infection starts at 5% progress and reaches Transition about **57 minutes** later under the default 60-minute progression setting. An optional dark altar can start Transition or turn a player directly if an administrator enables and configures it.

Holy water can clear an eligible infection before transformation. The light altar can treat infected humans and offers a separate cure ritual for established vampires.

- [Player commands](../commands/player-commands.md)
- [Blood and powers](blood-and-powers.md)
- [Hunters and rituals](hunters-and-rituals.md)
- [Sunlight and jewelry](../equipment/sunlight-jewelry.md)
- [Species rules with BeastWereWolfs installed](beastwerewolfs.md#vampire-and-werewolf-progression)
