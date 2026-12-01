# Minecraft Worlds Starter

A starting point for your own **worlds repository**: the folder where
[Minecraft Assistant](https://github.com/ModernArcade/minecraft-assistant)
keeps your world records, protected areas, saved structures, and, later,
server setups and modpacks.

> **Status: placeholder.** This repository is a valid, empty worlds
> repository for now. Example modpacks, structures, and recommended worlds
> will be added as Minecraft Assistant supports each of them.

## Start your own

1. Click **Use this template** at the top of this page and create your own
   repository from it. Make it private if it will hold your own worlds.
2. Clone your copy, then check it with Minecraft Assistant:

   ```bash
   uv tool install git+https://github.com/ModernArcade/minecraft-assistant
   minecraft-assistant worlds check --worlds <your copy>
   ```

Your copy is yours to change. It never needs to merge with this one.

## What's planned

| Content | What it will be |
|---|---|
| Packs | packwiz modpacks. They hold links to Modrinth, never the mod files themselves. |
| Structures | Builds you can copy into your own worlds with the assistant's structure workbench. |
| Recommended worlds | Downloads attached to this repository's releases, each recorded with a checksum. World files don't belong in git. |

Everything here is made for this repository or used with its author's
permission. Each item's licence is listed with it.

## Licence

The repository's own files are under the [MIT licence](LICENSE). Content
added later may carry its own licence, stated next to it.
