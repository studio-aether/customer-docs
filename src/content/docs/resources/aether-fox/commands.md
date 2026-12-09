---
title: Commands and menu
description: Console commands and the in-game menu of aether_fox.
---

Type these in the F8 console, without a leading slash.

| Command | Needs | Does |
|---|---|---|
| `fox` | `use` | Put it on, or confirm it is on |
| `fox off` | — | Take it off |
| `fox colour <index>` | `tint` | Set the colour, `-1` stops applying one |
| `fox save` | `save` | Store the current look |
| `fox autosave` | `save` | Toggle applying the stored look on join |
| `fox forget` | `save` | Delete the stored look |
| `fox preset <name>` | `use` | Apply a stored preset |
| `fox preset` | `use` | List the stored presets |
| `fox reset` | `use` | Back to the config defaults |
| `foxmenu` | `use` | Open the menu |

`colour` also answers to `color` and `tint`.

## Menu

The menu offers on and off, single parts, colour, presets, adjust and export.

| Key | In the menu |
|---|---|
| Arrows | Move and change values |
| Enter | Select |
| Esc | Close |
| A / D | Turn the camera |
| W / S | Tilt the camera |
| Q / E | Camera up and down |
| Mouse wheel | Zoom |
| Drag | Turn the camera |
| Shift | Finer steps |
| 0 | Reset the camera |

Colours are shown as actual swatches, four rows of eight, and hovering one
previews it on the prop before you commit. That preview is local: other players
keep seeing your committed colour until you pick one. Closing the menu or
cancelling an adjustment puts the committed look back.

**Adjust** moves a part live: 2.5 mm steps, 0.6 mm with Shift held. The finished
numbers are written to the F8 console so you can paste them into `config.lua`.

## Presets

Open the menu and pick **Export**. It needs the `admin` node, and it stores
the current placement and colour under a name you type. There is no console
command for this.

The preset applies immediately for every player, no restart. Names take `a-z`,
`0-9` and underscore, up to 32 characters, and `Config.Export.maxPresets` caps
how many can exist. Presets live in `data/presets.lua`.
