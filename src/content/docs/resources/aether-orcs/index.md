---
title: Aether Orcs
description: "Aether Orcs is a RedM resource with three orcs and an ogre as ready-made peds, plus a guide to spawn them. Standalone, for fantasy roleplay servers."
head:
  - tag: title
    content: "Aether Orcs - RedM Orc & Ogre Peds | Studio Aether"
  - tag: script
    attrs:
      type: application/ld+json
    content: "{\"@context\":\"https://schema.org\",\"@type\":\"SoftwareApplication\",\"name\":\"Aether Orcs\",\"description\":\"Aether Orcs is a RedM resource with three orcs and an ogre as ready-made peds, plus a guide to spawn them. Standalone, for fantasy roleplay servers.\",\"applicationCategory\":\"GameApplication\",\"operatingSystem\":\"RedM server (FXServer)\",\"url\":\"https://studio-aether.github.io/customer-docs/resources/aether-orcs/\",\"publisher\":{\"@id\":\"https://studio-aether.tebex.io/#organization\"}}"
---

`aether_orcs` adds three orcs and one ogre to your server as ready-made peds. The models
are custom, delivered as YDD and YTD. The orcs use the vanilla skeleton, the ogre has its
own skeleton with the same bones. The pack has no scripts: you
spawn the peds from your own code, or connect them to `aether_goblins` and get ambush
points, a spawn menu and combat without writing anything.

## Which pack do I need?

- **I have a spawner.** [Aether Orcs on Tebex](https://studio-aether.tebex.io/package/7746967) supplies the four models. Use the [spawn guide](/customer-docs/resources/aether-orcs/spawning/) to pick the right outfit for each one.
- **I already have Goblins 1.2.0 or later.** Add Orcs and follow the [ambush setup](/customer-docs/resources/aether-orcs/goblins/). Your existing staff menu can then spawn all four.
- **I want ambushes without writing a spawner.** [Aether Goblins on Tebex](https://studio-aether.tebex.io/package/7720932) includes the ambush system and three goblin types. Add Orcs only if you want the orcs and ogre too.

## The peds

| Model | Outfit | Scale | Height | Suggested weapon |
|---|---|---|---|---|
| `aether_orc_grimfang` | 0 | 1.00 | 1.94 m | machete |
| `aether_orc_ironhide` | 1 | 1.04 | 2.02 m | hatchet |
| `aether_orc_ironjaw` | 2 | 1.02 | 1.98 m | cleaver |
| `aether_ogre_grimhide` | 3 | 1.25 | 2.43 m | fists |

## Features

- **Three orcs and an ogre**, each with its own model and textures.
- **Ped models only**: no scripts, no framework, no database.
- **Vanilla bone set**, so every game animation plays. The ogre's own skeleton matches its body.
- **Spawn guide** with a copy-ready client function for your own scripts.
- **Ready entries for `aether_goblins`**: paste them into its config and the orcs and the ogre join its ambush points and spawn menu.

## Quick facts

| | |
|---|---|
| Resource name | `aether_orcs` |
| Version | 1.2.0 |
| Game | RedM (`rdr3`) |
| Framework | none required |
| Database | none |
| Scripts | none |
| Open after escrow | `README.md` |

## Good to know

The first install and the update to 1.2.0 need a full server restart, a resource restart is
not enough.
The pack replaces clothing of the vanilla ped `cs_mp_camp_cook`. If the game spawns that
ped, he wears orc gear. The ogre is large, and doorways and low interiors do not fit him.

## Requirements

- A RedM server (`rdr3`).
- No framework, no database, no scripts.

## Pages

- [Installation](/customer-docs/resources/aether-orcs/installation/)
- [Spawn with your own script](/customer-docs/resources/aether-orcs/spawning/)
- [Use with Aether Goblins](/customer-docs/resources/aether-orcs/goblins/)
- [Troubleshooting](/customer-docs/resources/aether-orcs/troubleshooting/)
- [Changelog](/customer-docs/resources/aether-orcs/changelog/)
