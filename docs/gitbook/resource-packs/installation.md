---
description: 'Choose the complete ZIP for your Minecraft client and install it locally or offer it from your server.'
---

# Resource Packs

These optional packs give the six built-in jewelry pieces their Enchanted Clockwork artwork. Sunlight protection works with the default Minecraft textures too.

| Minecraft Java client | Complete ZIP |
| --- | --- |
| 1.20 | [BeastVampires-Java-1.20.zip](https://github.com/MrAxeTv/BeastVampires/releases/download/packs-0.1.0-r1/BeastVampires-Java-1.20.zip) |
| 1.21.4 | [BeastVampires-Java-1.21.4.zip](https://github.com/MrAxeTv/BeastVampires/releases/download/packs-0.1.0-r1/BeastVampires-Java-1.21.4.zip) |
| 26.2 | [BeastVampires-Java-26.2.zip](https://github.com/MrAxeTv/BeastVampires/releases/download/packs-0.1.0-r1/BeastVampires-Java-26.2.zip) |

The version table names the exact pack targets. Match the **client** version, including when a proxy allows different versions to join.

## Install on a client

1. Open **Options → Resource Packs → Open Pack Folder** in Minecraft.
2. Copy the complete ZIP to that folder with its archive intact.
3. Move BeastVampires into the selected list and click **Done**.
4. Use a genuine default item, such as an Eclipse Amulet from `/bv give amulet <player> eclipse_pendant`.

## Offer the pack from a server

Use a direct HTTPS ZIP URL and its matching SHA-1 in the server's resource-pack setup. For an ordinary single-pack server, set `resource-pack` and `resource-pack-sha1` in `server.properties`, then apply through the server's normal restart. BeastVampires leaves pack delivery to the server or its pack manager. If another pack changes the gold-nugget item definition, merge their selectors so each item's model data points to its own art.

The archives cover item artwork. Empty inventory cells follow the client and installed inventory interface. Keep each default material and custom model data value aligned with the pack after editing definitions.

[SHA-1 and SHA-256 manifest](https://github.com/MrAxeTv/BeastVampires/releases/download/packs-0.1.0-r1/packs.json) · [SHA-256 checksums](https://github.com/MrAxeTv/BeastVampires/releases/download/packs-0.1.0-r1/SHA256SUMS.txt)
