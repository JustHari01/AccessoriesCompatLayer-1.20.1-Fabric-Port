# Accessories Compatibility Layer (UNOFFICIAL) — Fabric 1.20.1

An unofficial Fabric backport of Wisp Forest's Accessories Compatibility Layer for Minecraft 1.20.1. It adapts the Trinkets API to Accessories so compatible mods can use Accessories slots and behavior.

This project is maintained independently by JustHari01 and is not affiliated with or endorsed by Wisp Forest, the Accessories project, or the Trinkets project.

## Requirements

- Minecraft 1.20.1
- Fabric Loader 0.16.10 or newer
- Fabric API for Minecraft 1.20.1
- Accessories 1.0.0-beta.49+1.20.1 or newer
- Trinkets 3.7.2 or newer
- oωo (owo-lib) 0.11.2+1.20 or newer

Install the listed dependencies on both client and server. Mod Menu is optional.

## Port scope

This release targets Fabric 1.20.1. It includes the Trinkets compatibility path. It does not include the upstream Curios or NeoForge integrations, and it does not replace Accessories or Trinkets.

## Verification status

The port JAR was loaded in a Minecraft 1.20.1 development client with Accessories, Trinkets, Fabric API, oωo, Cloth Config, Cardinal Components, and Mod Menu present. The client reached resource loading. Slot synchronization in an integrated or multiplayer world has not been verified.

## License and source

The port follows the upstream MIT license. The upstream license and copyright notice are included in this repository and JAR.

- Port source: https://github.com/JustHari01/AccessoriesCompatLayer-1.20.1-Fabric-Port
- Upstream source: https://github.com/wisp-forest/accessories-compat-layer/tree/1.21.1
- Upstream project: https://modrinth.com/mod/accessories-compat-layer

## Credits

Original project by Wisp Forest / blodhgarm. Thanks to TheIllusiveC4 and emilyploszaj for Accessories contributions, and to the Trinkets contributors for the compatibility API.

AI disclosure: AI assistance was used while porting and debugging the code, preparing this project page, and creating the custom project icon.
