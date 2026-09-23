---
title: Troubleshooting
description: What to check when aether_strongbox does not behave.
---

## No bang when a charge goes off

The explosion is a normal game explosion. One client creates it (the player who
planted the charge, or the nearest player within 300 m if they left) and the server
routes it to everyone else, the same way thrown dynamite works.

Some anticheats cancel every `explosionEvent` that a client creates. On those servers
the box still opens and turns into a wreck, there is simply no bang. Either allow
explosion type 29 (`EXP_TAG_PLACED_DYNAMITE`) in your anticheat, or set
`Config.Blast.Explosion = false` in `config.lua` to skip it on purpose.

## A player is stuck in a break-in minigame

Have them run:

```
strongbox_unstuck
```

on F8. It aborts the break-in and releases the mouse. It is a safety net, not part of
play. A watchdog also releases the player on its own after two minutes if the
minigame does not answer for any other reason. Both tell the server the attempt is
over, so the player can try again straight away.

## A model does not load

A missing or misspelled model is reported once in the client console and then
skipped, so a typo in the config costs one line of log, not a stuttering stream loop.
Print every model name the config uses with:

```
strongbox_models
```

Which of `des_safe_*_fail_01` and `des_safe_*_succeed_01` reads as "blown open" is
worth checking once with your own eyes before you go live.

## An item is not known yet

The resource creates its own item rows on start (`Config.CreateItems`), but a freshly
created item is not known to your inventory resource until that resource restarts
too. Run:

```
strongboxitems
```

to see what was created or is still missing, then restart your inventory resource.

## Owner prompts (pick up, change combination) only appear after character selection

Who owns a box is decided by the character id the framework reports, read fresh on
every request. The client learns its own character when the framework says a
character was selected, and asks again on its own if it still has none when it walks
up to a box. Switching characters without reconnecting works.

## "Not in town." / "Not here." / "Closer."

These are the placement messages:

- `Not in town.` The spot is inside a town listed in (or covered by)
  `Config.Placement.BlockedTowns`.
- `Not here.` The spot is inside a circle listed in `Config.Placement.BlockedZones`.
- `Closer.` The spot is further from the player than
  `Config.Placement.MaxPlaceDistance` allows.

Remember that the town check runs on the placing player's own game, because only the
game knows the map zones. `BlockedZones` and the `canPlace` hook run on the server
and hold against a modified client.

## Performance

`Config.Streaming.SpawnDistance` is how close a player must be before a box prop
appears, and `Config.Streaming.TickMs` is how often that is checked. Both live in
`config.lua`.
