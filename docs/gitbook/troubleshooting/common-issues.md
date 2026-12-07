---
description: 'Diagnose missing artwork, ineffective jewelry, transformation problems, and storage readiness.'
---

# Storage and Troubleshooting

## The plugin is still loading

Check the server log for the BeastVampires **READY** line. Verify BeastLib is installed and the storage engine is reachable. If SQLite is selected, keep `profiles.db` writable in the plugin's data directory. When using MySQL, configure an existing database and a user with the required schema and read/write access. Use one active server per database.

Back up the plugin data folder while the server is stopped. For MySQL, also take a database backup. Changing `Storage.Type` does not transfer profiles. Restore the matching configuration and database together if recovering a server.

## My equipped jewelry still lets me burn

1. Check `/vampire` to confirm you are an established vampire.
2. Verify the piece is genuine, its definition is enabled, and it has charges or unlimited use.
3. With BeastRPGArmory installed, inspect its actual gear screen for an item in the appropriate slot. With native slots, check the configured numbering or offhand.
4. For full protection, use a definition with `Protection: 1.0`. Existing fire can expire under ordinary Minecraft rules.

If the problem started after upgrading an old config, check the active definition. Existing finite examples can keep their previous partial protection setting. [Sunlight jewelry](../equipment/sunlight-jewelry.md)

## Jewelry still looks like a gold nugget

Enable the complete ZIP for your Minecraft Java client version and check pack priority. A model change does not create genuine jewelry. An item with a different configured material or model needs corresponding pack assets. [Resource packs](../resource-packs/installation.md)

## Transition will not complete

By default, the final step requires eligible blood from **another human player**. Ordinary animal feed, a vampire donor, and your own human flask do not satisfy that requirement. The default timer continues offline. Use `/bv state <player>` to inspect the active stage and check `/bv failure inspect <player>` before attempting a recovery. [Becoming a vampire](../gameplay/transformation.md)
