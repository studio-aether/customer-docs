---
title: Commands and controls
description: Console commands, in-game controls and exports of aether_strongbox.
---

## Console commands

| Command | Who | What |
|---|---|---|
| `strongboxitems` | ace or console | Creates any missing item rows and reports. |
| `strongbox_models` | ace or console | Prints every prop model the config names. |
| `strongboxcode` | ace, in-game | Prints the combination of the nearest box. |
| `strongbox_remove [id]` | ace or console | Removes the nearest box within 5 m, or the box with that id. Its contents are orphaned, see [Frameworks](/customer-docs/resources/aether-strongbox/frameworks/). |
| `strongbox_list [charid]` | ace or console | Lists every box, or the boxes of one character, with id and position. |
| `strongbox_unstuck` | any player, F8 | Aborts a break-in and releases the mouse. A safety net, not part of play. |

`strongboxcode`, `strongbox_remove` and `strongbox_list` are named through
`Config.Admin.Command`, `RemoveCommand` and `ListCommand`. Set one to `false` in
`config_server.lua` to remove it entirely.

## In-game controls

These come from `Config.Controls` in `config.lua`, with their default key names as
shipped.

| Action | Control |
|---|---|
| `Open` | `INPUT_CONTEXT_Y` |
| `PickUp` | `INPUT_INTERACT_ANIMAL` |
| `Break` | `INPUT_CONTEXT_X`, opens the break-in method menu |
| `SetCode` | `INPUT_CONTEXT_A` |

Inside the break-in method menu, each method has its own control:

| Method | Control |
|---|---|
| `BreakLockpick` | `INPUT_CONTEXT_Y` |
| `BreakCrack` | `INPUT_CONTEXT_X` |
| `BreakBlast` | `INPUT_CONTEXT_A` |

While placing a box:

| Action | Control |
|---|---|
| `ScrollUp` / `ScrollDown` | `INPUT_PREV_WEAPON` / `INPUT_NEXT_WEAPON`, rotates the box |
| `HeightModifier` + scroll | `INPUT_SPRINT` held while scrolling raises or lowers the box |
| `Accept` | `INPUT_ENTER`, sets the box down |
| `Cancel` | `INPUT_FRONTEND_CANCEL`, cancels placement |

## Exports

```lua
exports.aether_strongbox:getBoxContents(boxId)          -- items with metadata
exports.aether_strongbox:addToBox(source, boxId, item, amount, metadata)
exports.aether_strongbox:getBoxesOfCharacter(charid)
```

There is no "take out of box" export. See
[Frameworks](/customer-docs/resources/aether-strongbox/frameworks/) for why.
