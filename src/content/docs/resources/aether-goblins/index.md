---
title: Aether Goblins
description: "Aether Goblins is a standalone RedM resource that adds hostile goblin peds, ambush points and an admin spawn menu. For fantasy roleplay servers."
head:
  - tag: title
    content: "Aether Goblins - RedM Goblin Peds & Ambush Points | Studio Aether"
  - tag: script
    attrs:
      type: application/ld+json
    content: "{\"@context\":\"https://schema.org\",\"@type\":\"SoftwareApplication\",\"name\":\"Aether Goblins\",\"description\":\"Aether Goblins is a standalone RedM resource that adds hostile goblin peds, ambush points and an admin spawn menu. For fantasy roleplay servers.\",\"applicationCategory\":\"GameApplication\",\"operatingSystem\":\"RedM server (FXServer)\",\"url\":\"https://studio-aether.github.io/customer-docs/resources/aether-goblins/\",\"publisher\":{\"@id\":\"https://studio-aether.tebex.io/#organization\"},\"sameAs\":[\"https://studio-aether.tebex.io/package/7720932\"]}"
---

![Aether Goblins: Boarhelm, Grimfang and Shaman](../../../../assets/aether-goblins/cover.webp)

`aether_goblins` adds hostile goblins to your server. You place ambush points in the config,
and when a player walks into one the server rolls the dice. On a hit, goblins appear in a
ring around that player and attack. Staff can also open a spawn menu and put goblins in
front of them whenever they want one.

The goblins do not flee, and everyone nearby sees the same goblins.

## Features

- **Three goblin types** with their own look: the Boarhelm swings a machete, Grimfang and the Shaman use bows.
- **Ambush points** with radius, amount, type, hit chance in percent and cooldown.
- **Automatic despawn** for ambushes, plus limits per spawn, per player and in total.
- **Admin spawn menu**, guarded by ACE.
- **Position helper** that prints your coordinates as a ready `vec3` line for the config.
- **Exports** for your own scripts: 9 server, 4 client.
- **Seven languages**, all editable.
- **Standalone**, no framework needed.

## Quick facts

| | |
|---|---|
| Resource name | `aether_goblins` |
| Optional Orcs integration | Goblins 1.2.0 or later |
| Game | RedM (`rdr3`) |
| Framework | none required |
| Database | none |
| Languages | `en`, `de`, `fr`, `pt`, `es`, `th`, `it` |
| Open after escrow | `config.lua`, `locales/*.lua`, `README.md` |

## Good to know

The first install needs a full server restart, a resource restart is not enough.
Grimfang and the Shaman have no face animation.

## Orcs and the ogre

Goblins includes all three goblin types and the ambush system. To add three orcs and an ogre,
use the separate [Aether Orcs pack](https://studio-aether.tebex.io/package/7746967).
Check your Goblins version in `fxmanifest.lua` first. The [setup guide](/customer-docs/resources/aether-orcs/goblins/)
includes a three-orc ambush for 1.2.0 and a fixed ogre escort for 1.3.1.

## Store

[Aether Goblins on the Studio Aether store](https://studio-aether.tebex.io/package/7720932)

## Requirements

- A RedM server (`rdr3`).
- No framework, no database, no other resource.
- A full server restart after the first install.

## Pages

- [Installation](/customer-docs/resources/aether-goblins/installation/)
- [Configuration](/customer-docs/resources/aether-goblins/configuration/)
- [Commands and menu](/customer-docs/resources/aether-goblins/commands/)
- [Developer API](/customer-docs/resources/aether-goblins/developers/)
- [Troubleshooting](/customer-docs/resources/aether-goblins/troubleshooting/)
