---
title: Installation
description: Requirements and setup steps for aether_medusa.
---

## Requirements

- A RedM server (`rdr3`).
- `oxmysql`, only if you want players to save their look. Without it the resource still
  runs, players just cannot store a look.
- No framework is required. VORP and RSG are detected and used when present.

## Setup

1. Copy `aether_medusa` into your `resources` folder.
2. Add `ensure aether_medusa` to `server.cfg`, after your framework and after `oxmysql`.
   Both are looked up once when the resource starts, so they have to be running by then.
3. Restart the server.
4. **Every player has to reconnect once.** Streamed assets only load on join, so a
   `restart` alone is not enough for players who are already connected.

No SQL to run: the two tables are created on start when `Config.Save.autoCreate` is on.

## Checking it works

Type this in the F8 console, without a slash:

```
medusa
```

The snakes appear on your head. `medusamenu` opens the menu.

The server console shows which framework was found when the resource starts:

```
[aether_medusa] Framework: vorp
```

It says `rsg` for RSG and `ace` when neither is running. If you want saved looks and see
`oxmysql is not running, saving is disabled.`, move `ensure aether_medusa` below `oxmysql`.

## Permissions

Out of the box every player can wear, colour and save the hairstyle. Saving presets and
managing the access list need the `admin` node. On VORP, characters in the group `admin` have
it. Everyone else gets it through ACE or `Config.Admins`, see
[Configuration](/customer-docs/resources/aether-medusa/configuration/#permissions).

## What escrow leaves readable

Readable on purpose:

- `config.lua`, every setting.
- `data/presets.lua`, your own exported presets.
- `locales/*.lua`, all seven language files. Reword any line, or add a language.

Readable because Cfx Asset Escrow does not encrypt the format:

- `ui/`, the HTML, JavaScript, CSS, the font and the button image.
- `stream/*.ytyp` and `stream/*.ycd`, the archetype definitions and the two animations.
- `README.md`, `LICENSE` and `docs/DEVELOPERS.md`.

Everything else Cfx Asset Escrow can encrypt is encrypted, including every Lua file under
`client/` and `server/` and the YFT models.
