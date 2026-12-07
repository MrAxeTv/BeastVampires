---
description: Craft vervain, stakes, and holy water, and build configurable altars for curing infection or vampirism.
---

# Hunters and Rituals

Humans can protect themselves with vervain, fight with wooden stakes and holy water, or build a light altar to lift a curse. Recipes are shapeless. Use plain ingredients and craft one item at a time with an ordinary output click.

| Item | Default ingredients | How to use it |
| --- | --- | --- |
| Vervain | Fern and sugar | Right-click the crafted herb in your main hand. A human gains five minutes of protection from feeding and compulsion by default. |
| Wooden Stake | Two sticks and flint | Land a direct melee hit on a vampire. The default adds six health points of damage before defenses. |
| Holy Water | Glass bottle, glowstone dust, and ghast tear | Throw the splash potion. It harms and burns vampires and can cure an infected human with a strong enough hit. |

Placed ferns and potted ferns harm vampires on contact under the default material rules. A vampire consuming vervain takes harm as well. Holy Water cures eligible infection before the human fully turns. An established vampire uses the light altar or an administrator's cure. Stake finishing strikes are disabled by default, and bonus damage follows combat protection.

## Light altar

1. Place a **lapis block** as the core.
2. Put at least **12 glowstone, 2 dandelions, 2 poppies, and 1 diamond block** within two blocks along each axis from the core. The blocks can be arranged freely in that cube.
3. Sneak and right-click the core with your main hand while standing within reach. Use Survival or Adventure mode in an enabled world, with the structure loaded.

An infected human can use a complete light altar without offerings under the default policy. For a vampire cure, carry **one water bucket, one diamond, 20 sugar, and 20 wheat** in your hotbar or main storage. A successful paid ritual uses the offerings, including the bucket, while leaving the structure in place.

## Dark altar

The dark altar is disabled on a fresh install. If your server enables it with the bundled structure, build a **gold block** core surrounded by at least **12 obsidian, 2 cobwebs, 2 dead bushes, and 1 diamond block** in the same two-block radius. Carry **one mushroom stew, 10 bones, 10 gunpowder, and 10 redstone**, then sneak and right-click the core. The configured outcome controls whether the ritual starts Transition or turns the player directly.

Server owners can tune the recipes, herb protection, stake damage, and altar structures in `config.yml`. The dark altar route policy is in `transformation.yml`.

- [Becoming a vampire](transformation.md)
- [Player commands](../commands/player-commands.md)
- [Sunlight and jewelry](../equipment/sunlight-jewelry.md)
- [Blood Trail Compass and Warding Salt from BeastWereWolfs](beastwerewolfs.md#blood-trail-compass)
