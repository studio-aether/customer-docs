---
title: Aether Fox
description: "Aether Fox is a RedM resource that adds animated fox ears and a bushy fox tail, tintable from a 32 colour palette. For fantasy roleplay, VORP, RSG or standalone."
head:
  - tag: title
    content: "Aether Fox - RedM Fox Ears & Tail Cosmetic | Studio Aether"
  - tag: script
    attrs:
      type: application/ld+json
    content: "{\"@context\":\"https://schema.org\",\"@type\":\"SoftwareApplication\",\"name\":\"Aether Fox\",\"description\":\"Aether Fox is a RedM resource that adds animated fox ears and a bushy fox tail, tintable from a 32 colour palette. For fantasy roleplay, VORP, RSG or standalone.\",\"applicationCategory\":\"GameApplication\",\"operatingSystem\":\"RedM server (FXServer)\",\"url\":\"https://studio-aether.github.io/customer-docs/resources/aether-fox/\",\"publisher\":{\"@id\":\"https://studio-aether.tebex.io/#organization\"}}"
---

`aether_fox` gives a player a pair of fox ears and a bushy tail. The props attach to
the ped, take a colour from a 32 row palette, and can be nudged into place in game.
Both parts carry their own joints and their own animation, shipped inside the
resource: no prop pack, no animation resource, no shared dependency.

## Features

- **Self-contained models** — the YFT props, their ytyp and both animations ship with the resource.
- **Engine driven motion** — the tail is a fragment with a six joint chain, and each ear sits on its own joint. Both play an animation authored for them, so the script does not touch them per frame and the cost does not grow with the number of wearers around you.
- **32 colours** — the inner ear and tail tip stay light on most colours, the row sets the fur around them.
- **Separate tint groups** — `ears` and `tail`, so a silver fox can wear red ears.
- **Single part switches** — wear only the ears or only the tail, set in the menu and kept with the saved look.
- **Server-checked colours** — `Config.Tint.allowed` decides what is offered, and the server rejects anything else no matter what a client sends.
- **Visible to everyone** — other players see the props, the colour, the motion and any custom placement.
- **Local colour preview** — hovering a swatch previews it on your own screen only; nothing replicates until you pick it.
- **Saved looks** — players can store their setup in the database and have it applied on join and after choosing a character.
- **In-game fitting** — move each part live, then copy the finished values into `config.lua`.
- **Developer API** — server and client exports, so an inventory item can put it on and take it off.

## Quick facts

| | |
|---|---|
| Resource name | `aether_fox` |
| Version | 1.0.0 |
| Game | RedM (`rdr3`) |
| Framework | VORP, RSG, or standalone — detected automatically |
| Database | optional, `oxmysql` when saving is enabled |
| Models | `dusk_fox_ears`, `dusk_fox_tail` |
| Parts | `ears`, `tail` |
| Animations | `aether_fox_ears_v01`, `aether_fox_sway_v63`, bundled |
| Languages | `en`, `de`, `fr`, `pt`, `es`, `th`, `it` |

## Requirements

- A RedM server (`rdr3`).
- VORP, RSG or standalone, detected automatically.
- `oxmysql` only when saving is enabled.

## Store

[Aether Fox on the Studio Aether store](https://studio-aether.tebex.io/package/7868600)

## Pages

- [Installation](/customer-docs/resources/aether-fox/installation/)
- [Configuration](/customer-docs/resources/aether-fox/configuration/)
- [Commands and menu](/customer-docs/resources/aether-fox/commands/)
- [Developer API](/customer-docs/resources/aether-fox/developers/)
- [Troubleshooting](/customer-docs/resources/aether-fox/troubleshooting/)
