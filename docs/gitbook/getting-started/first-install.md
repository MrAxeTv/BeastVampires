---
description: 'Install the dependencies, confirm readiness, and check your first player profile.'
---

# First Install

You need a Minecraft Java server and [BeastLib 1.6.32 or newer](https://modrinth.com/plugin/beastlib). The server baseline is Minecraft **1.20**. Gameplay verification covered Paper 1.20 and Spigot 26.2. Armory equipment and charge handling were also verified on Paper 26.3.

## Install on your server

1. Stop the server and place the BeastVampires and BeastLib runtime JARs in its `plugins/` directory.
2. Start the server normally and wait for the **BeastVampires READY** message. The first run creates a SQLite database and the bundled configuration files.
3. Join and use `/vampire` for your status. A new profile starts human.
4. Use `/vampire help` for player actions or `/bv help` as an operator.
5. For a test character, an operator can run `/bv turn <player>`. For ordinary play, use the [transformation routes](../gameplay/transformation.md).

## Optional additions

- **BeastRPGArmory** gives rings, amulets, and bracelets dedicated equipment positions. Without it, default jewelry rules use native positions and offhand. [Equipment guide](../equipment/sunlight-jewelry.md)
- **Resource packs** add custom artwork to the six example jewelry pieces. Choose a ZIP for the player's client version. [Pack downloads](../resource-packs/installation.md)
- **BeastWereWolfs** adds a separate supernatural progression with cross-plugin transition checks. [BeastWereWolfs guide](https://github.com/MrAxeTv/BeastWereWolfs/tree/main/docs/gitbook)

Run a normal restart when replacing the plugin JAR. Use `/bv reload` for supported configuration changes. [Configuration](configuration.md)
