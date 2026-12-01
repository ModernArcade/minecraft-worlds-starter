# Minecraft Worlds Starter

![Minecraft Worlds: your Minecraft worlds, builds, and modpacks in one place. Works with Minecraft Assistant, so every step is easy. Your world data managed in one place. Save your builds, then share or paste them anywhere. Modpacks that set themselves up. Servers you can rebuild, upgrade and roll back.](assets/brand/minecraft-worlds-intro.png)

A starting point for your own **worlds repository**: the folder where
[Minecraft Assistant](https://github.com/ModernArcade/minecraft-assistant)
keeps your world records, protected areas, saved structures, and, later,
server setups and modpacks.

> **Status: early.** This repository is a valid worlds repository with its
> first example structures. Example modpacks and recommended worlds will be
> added as Minecraft Assistant supports each of them.

## Start your own

1. Click **Use this template** at the top of this page and create your own
   repository from it. Make it private if it will hold your own worlds.
2. Clone your copy, then check it with Minecraft Assistant:

   ```bash
   uv tool install git+https://github.com/ModernArcade/minecraft-assistant
   minecraft-assistant worlds check --worlds <your copy>
   ```

Your copy is yours to change. It never needs to merge with this one.

## Structures

Builds you can paste into your own worlds. Copy a file into your worlds
repository's `structures/` folder and open your world on Minecraft
Assistant's structure workbench. Face north and stand on the grass block
that will be the build's north-east corner, then type, for example:

```
//schem load gazebo-azalea
//paste
```

The build sits level with the ground, ahead of you and to your left, with
its own ground replacing the block you stand on and a layer of air above it.
`//rotate 90` before pasting turns it clockwise around you. Each one pastes
into the Minecraft version it was saved from, or newer.

| Structure | What it is | Size (x × y × z) | Saved from | Licence |
|---|---|---|---|---|
| [gazebo-azalea](structures/gazebo-azalea.schem) | A gazebo of azalea and flowering azalea leaves on dark oak posts, with hanging lanterns, a stone brick floor, and flowers around it | 11 × 10 × 11 | Java 1.21.1 | MIT |
| [statue-frog-andesite](structures/statue-frog-andesite.schem) | A small frog statue of andesite and chiseled stone bricks, with a lantern and a pearlescent froglight, on a mossy, grassy base with water | 5 × 6 × 5 | Java 1.21.1 | MIT |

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
added later may carry its own licence, stated next to it. The logo and images
in [assets/brand/](assets/brand/README.md) are not covered by the MIT licence.

Not an official Minecraft product. Not approved by or associated with Mojang
or Microsoft. Minecraft is a trademark of Mojang Synergies AB.
