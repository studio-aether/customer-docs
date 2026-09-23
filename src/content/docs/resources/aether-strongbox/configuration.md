---
title: Configuration
description: Every config section for aether_strongbox, in config.lua and config_server.lua.
---

There are two config files, and the split matters.

- `config.lua` is loaded on the server AND on every client. It holds what the game
  needs to draw and place boxes.
- `config_server.lua` is loaded on the server only. Hooks, staff settings, item rows
  and the Discord webhook live here, because every file a client loads can be read by
  that client.

Both files stay readable after escrow. The config holds values, not prose. This page
covers what each section means.

## A box type: `Config.Boxes` (config.lua)

| Field | Meaning |
|---|---|
| `id` | Internal name. Referenced by the database rows, renaming it orphans existing boxes. |
| `model` | Prop while the box is closed. |
| `modelOpen` | Optional. Prop while the box stands broken open. |
| `modelBroken` | Optional. Prop after a charge has destroyed it. |
| `item` | Inventory slug players carry. Falls back to `Config.Item`. |
| `locale` | Prefix into `locales/<lang>.lua`. See **Wording** below. |
| `slots` | Slot count, handed to your inventory's custom-inventory system. |
| `weight` | Weight limit, same. Units are your inventory's, not this resource's: VORP counts one unit per 0.01 kg, RSG counts grams. Copy the numbers your other stashes use. |
| `code.digits` | How many digits the lock takes. |
| `code.required` | Whether the box may be placed without a combination at all. |
| `acceptWeapons` | Whether weapons may go in. Set on every box type. Only VORP enforces it, see [Frameworks](/customer-docs/resources/aether-strongbox/frameworks/). |
| `breaking` | The ways in. A method that is absent does not work on this box. |

## A way in: `Config.Boxes[].breaking` (config.lua)

| Method | What it is |
|---|---|
| `lockpick` | The lockpick minigame. Quiet, the box survives. |
| `crack` | A timing minigame, no tool at all. Quiet and slow, the box survives. |
| `blast` | Dynamite. Loud, destroys the container. |

| Field | Meaning |
|---|---|
| `tool` | Key into `Config.Tools` (`'Lockpick'`, `'Dynamite'`), or an item slug directly. Omit for a method that needs nothing. |
| `amount` | How many of the tool. Default 1. |
| `consumeOnFail` | `true` (the default) returns the tool on success and keeps it on failure. `false` always returns it. Dynamite is never returned. |
| `minSeconds` | `lockpick` and `crack`. Floor under the attempt. A success reported faster than this is rejected server-side as a cheat. |
| `fuseSeconds` | `blast` only. How long the fuse burns once the charge is planted. The server counts planting and fuse together, so the player is free to walk off while it burns. |
| `pins` | `lockpick` only. Picks available before the attempt fails. |
| `rounds` | `crack` only. How many rounds to survive. |

Remove the `blast` entry from a box type in `Config.Boxes` and it stops being an
option there.

## Weapons

Every box type sets `acceptWeapons` explicitly. The default split is by size: the
lockbox and the strongbox refuse weapons, the chest, armoire and both safes take
them. See [Frameworks](/customer-docs/resources/aether-strongbox/frameworks/) for
which adapters actually read this flag.

## Placing: `Config.Placement` (config.lua)

| Field | Meaning |
|---|---|
| `MaxPerCharacter` | How many boxes one character may have standing (`false` = no limit). |
| `Range` | How close a player must be to use a box. |
| `MaxPlaceDistance` | How far from the player a box may be set down. Checked on the server. |
| `RequireEmptyOnPickUp` | Forces a box to be emptied before it can be carried off. Leave it `false` to let contents travel with the box. |
| `RequireCodeOnPickUp` | Whether an owner needs the combination to carry a box away. `false` lets them carry it off without the code; they still cannot open it. |
| `MinDistanceBetween` | Stops players stacking twenty safes in one spot (`false` = off). |
| `BlockedTowns` | `false`, `true` for every town on the map, or a list of town names. See below. |
| `BlockedZones` | Circles where nobody may place a box. Checked on the server. See below. |

The rest are feel: `GhostAlpha` (transparency of the preview prop), `AimDistance`
(how far the aiming ray reaches), `RotationStep` and `HeightStep` (one mouse-wheel
notch), `HeightMin` / `HeightMax` (how far a box may be raised off the surface it was
aimed at), `GroundSnap` (within this distance a box snaps to the ground, further and
the aimed point wins, which is what lets a box sit on a table).

### Towns

Towns use the game's own map zones, so the border is exactly the town border the game
draws. Names are the game's zone names, case does not matter:

```lua
Config.Placement.BlockedTowns = { 'valentine', 'StDenis', 'Blackwater', 'Rhodes', 'Strawberry' }
```

The full list: `Annesburg`, `Armadillo`, `BeechersHope`, `Blackwater`, `Braithwaite`,
`Butcher`, `Caliga`, `cornwall`, `Emerald`, `lagras`, `Manicato`, `Manzanita`,
`Rhodes`, `Siska`, `StDenis`, `Strawberry`, `Tumbleweed`, `valentine`, `VANHORN`,
`Wallace`, `wapiti`, plus the Guarma places `AguasdulcesFarm`, `AguasdulcesRuins`,
`AguasdulcesVilla`.

The town check runs on the placing player's game, because only the game knows the
map zones. A player with a modified client could skip it. Anything that must hold
against cheaters belongs in `BlockedZones` or the `canPlace` hook, which run on the
server.

### Zones

Zones are plain circles. This keeps boxes away from the Valentine and Saint Denis
banks (coordinates as `vorp_banking` ships them):

```lua
Config.Placement.BlockedZones = {
    { coords = vector3(-308.02, 773.82, 116.7), radius = 40.0 },
    { coords = vector3(2644.08, -1292.21, 52.29), radius = 60.0 },
}
```

## Streaming: `Config.Streaming` (config.lua)

`SpawnDistance` is how close a player must be before a box prop appears. `TickMs` is
how often that is checked.

## Locks and break-ins: `Config.Access` (config.lua)

| Field | Meaning |
|---|---|
| `BreakOpenSeconds` | How long a box stands open to everyone after a break-in. Survives a restart. |
| `CodeAttempts` | Wrong guesses before a player is locked out of that box. |
| `CodeLockoutSeconds` | How long that lockout lasts. |
| `BreakCooldownSeconds` | How long after a break-in attempt before anyone may try that box again. |
| `RateLimitMs` | Smallest gap between two requests of the same kind from one player. |
| `AllowCodeChange` | Whether an owner may change a standing box's combination. The old one is required either way. |
| `MinLawmen` | How many players with a law job must be online before any break-in may start. `0` = off. |
| `LawJobs` | The job names that count for `MinLawmen`. Compared without case. |

`MinLawmen` reads the job through `jo.framework`, so it works on every framework the
bridge knows. For anything finer (only for safes, only at night, only in some places)
use the `canBreak` hook.

## Dynamite: `Config.Blast` (config.lua)

| Field | Meaning |
|---|---|
| `Explosion` | Whether the charge makes a real explosion. |
| `ExplosionType` | Game explosion type. `29` is placed dynamite. |
| `DamageScale` | How much the explosion hurts. `0.0` makes it harmless. |
| `CameraShake` | Camera shake for everyone nearby. |
| `ChargeProp` | The prop shown in front of the box while the fuse burns. |
| `PlantSeconds` | How long the player crouches to plant the charge. |

If your anticheat cancels the explosion, either allow explosion type 29
(`EXP_TAG_PLACED_DYNAMITE`) or set `Explosion = false` to skip it on purpose. See
[Troubleshooting](/customer-docs/resources/aether-strongbox/troubleshooting/).

## Staff: `Config.Admin` (config_server.lua)

`Ace` is the primary check and works on every server. `IsAdmin` is an optional
function you write yourself for servers that keep staff in the framework instead.
`jo.framework` has no group API to read one from, so this cannot be a list:

```lua
Config.Admin.IsAdmin = function(source)
    local user = VORPcore.getUser(source)
    return user and user.getGroup == 'admin'
end
```

`OpenAnyBox` and `PickUpAnyBox` decide whether staff bypass the lock and the owner
check. `Command`, `RemoveCommand` and `ListCommand` name the staff commands, set one
to `false` to remove it.

## Hooks: `Config.Hooks` (config_server.lua)

Every signal this resource sends outward, and the two questions it asks. All
optional, leave one nil and nothing happens.

| Hook | Arguments |
|---|---|
| `canPlace` | `(source, boxId, coords, heading)`. Return `false` to refuse, optionally with a message for the player as second value. |
| `canBreak` | `(source, box, method)`. Same: `false` refuses, a second value is shown to the player. Nothing is taken from the player when it refuses. |
| `onPlace` | `(source, box)` |
| `onOpen` | `(source, box, how)`. `how` is `'code'`, `'broken'`, `'admin'` or `'unlocked'`. |
| `onCodeFail` | `(source, box, attemptsLeft)` |
| `onBreak` | `(source, box, method, success)`. `success` is nil at the start of an attempt. For `blast` the result comes when the fuse runs out. |
| `onBlast` | `(source, box)`. When the charge goes off. `source` is the player who planted it and may have left. |
| `onPickUp` | `(source, box)` |
| `onRemove` | `(source, box)`. Staff removed a box. `source` is nil from the server console. |
| `onStashOrphaned` | `(invId, stash)`. See [Frameworks](/customer-docs/resources/aether-strongbox/frameworks/). |

`box` is the stored row: `id`, `stash`, `owner_charid`, `box_id`, `x`, `y`, `z`.
`source` may be nil for anything the server did on its own.

A law alert is one hook:

```lua
Config.Hooks.onBreak = function(source, box, method, success)
    if success ~= nil then return end
    -- send your dispatch or alert here, with box.x, box.y, box.z
end
```

A Discord webhook helper sits at the bottom of `config_server.lua`. Fill in
`Config.DiscordWebhook` and hang it into whichever hooks you want:

```lua
Config.Hooks.onBlast = function(source, box)
    Config.DiscordLog('Safe blown', ('%s blew up box #%d at %.1f / %.1f'):format(
        GetPlayerName(source) or 'unknown', box.id, box.x, box.y))
end
```

## Wording: `locales/`

Player-facing text never lives in the config. Two kinds of key:

- `L('place_done')`: the same for every container.
- `LB(locale, 'prompt_open')`: tries `<locale>_prompt_open` first, falls back to
  `box_prompt_open`. The `<locale>` part is `Config.Boxes[].locale`.

So adding `lockbox_prompt_open = 'Open the box'` to a language file changes the
lockbox alone and leaves every other container on the generic line. English and
German ship. A third language is a copy of `locales/en.lua` with `Locales['en']`
renamed, and `Config.Language` pointed at it.
