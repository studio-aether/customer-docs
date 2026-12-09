---
title: Configuration
description: Every option in config.lua for aether_fox.
---

Everything lives in `config.lua`, which stays readable after escrow.

## Permissions

```lua
Config.Permissions = {
    use   = { ace = 'aether_fox.use',   groups = { 'user', 'admin' }, everyone = true },
    tint  = { ace = 'aether_fox.tint',  groups = { 'user', 'admin' }, everyone = true },
    save  = { ace = 'aether_fox.save',  groups = { 'user', 'admin' }, everyone = true },
    gizmo = { ace = 'aether_fox.gizmo', groups = { 'admin' },         everyone = true },
    admin = { ace = 'aether_fox.admin', groups = { 'admin' },         everyone = false },
}
```

| Node | Allows |
|---|---|
| `use` | wear it at all |
| `tint` | change the colour |
| `save` | store a look in the database |
| `gizmo` | move parts in game |
| `admin` | preset export, access list, admin menu |

`everyone = true` switches that node on for all players and skips the group and
ACE check entirely. Set it to `false` to fall back to `groups` and `ace`:

```
add_ace group.admin aether_fox.admin allow
```

`admin` is enforced on the server, because that is where presets are created and
deleted. `use`, `tint` and `gizmo` are answered by the server but enforced on the
client, so a modified client can wear and tint regardless. For a pure attachment
prop there is no way around that, and nothing on your server depends on it.

## Admins without a framework group

```lua
Config.Admins = {
    discord = { '281509113563971584' },
    identifiers = { 'license:abc123...' },
}
```

Discord IDs are digits only, without the `discord:` prefix. The server reads them
from the player's identifiers; a client never sees this list.

## Saving

```lua
Config.Save = {
    enabled      = true,
    autoCreate   = true,
    table        = nil,
    saveOnAttach = false,
    applyOnJoin  = true,
    playerChoice = true,
}
```

| Option | Meaning |
|---|---|
| `enabled` | players may store a look at all |
| `autoCreate` | create the tables on start if they are missing |
| `table` | `nil` uses the resource name plus `_loadout` |
| `saveOnAttach` | store on every put-on instead of on request |
| `applyOnJoin` | restore the stored look when the player joins |
| `playerChoice` | let each player switch `applyOnJoin` off for themselves |

## Language

```lua
Config.Locale = 'en'
```

Seven languages ship: `en`, `de`, `fr`, `pt`, `es`, `th`, `it`. A key missing from
the chosen language falls back to English, so a partly translated file never puts
a raw key in front of a player.

To add your own, copy `locales/en.lua` to `locales/<code>.lua`, rename its
`Locales[...]` key, list the file in `fxmanifest.lua` (both script lists and
`escrow_ignore`) and point `Config.Locale` at it. The locale files stay readable
after escrow, so rewording the shipped text works the same way. Keep the `%s` and
`%d` placeholders and their order: a line that loses one falls back to the
unformatted sentence rather than breaking the resource.

Thai needs a font that covers it. The menu font does not, so the stylesheet
falls back to Leelawadee UI and Tahoma, both present on every Windows install.

## Commands

```lua
Config.Command     = 'fox'
Config.MenuCommand = 'foxmenu'
```

Rename them if another resource already uses the same word.

## Colours

```lua
Config.Tint = {
    enabled = true,
    perRow  = 8,
    default = 0,
    allowed = 'all',
    rows    = { ... },
}
```

`allowed` is either `'all'` or a list of indices, for example `{ 0, 1, 2, 16 }`.
The menu only offers what is listed, and the server checks every colour a client
sends against the same list.

`rows` holds the 32 palette entries with their labels. **The labels have to match
the palette baked into the model.** Changing a hex value here only renames the
swatch in the menu; the prop keeps the colour that is in its texture.

The tail tip and the inside of the ears stay cream white in every colour. The
palette texture carries the fur colour in the first columns of each row and the
cream in the last, and the model picks the column per vertex. Replacing the
colours means replacing the texture, which is not part of the delivered files you
can edit.

`Config.TintGroups` splits the colouring into `ears` and `tail`.

## Placement

`Config.Sets` holds each part with its bone, offset and rotation. The shipped
values are measured against the RDR2 ped skeleton: ears on `SKEL_Head`, the tail
on `SKEL_ROOT`. The ear position is baked into the geometry, so its offset is
zero. Ped models differ in head shape, which is what the in-game **Adjust** mode
is for.

Any part also takes `enabled = false`, which removes it for everyone: no model,
no colour row, no sync. `default = false` keeps it off until a script switches it
on through the `SetPart` export. `Config.PartSwitches` lets every player switch
single parts on and off in the menu.

## Motion

### Tail and ears

Neither part is moved by the script. The tail is a fragment carrying a six joint
chain, and each ear sits on its own joint. The resource plays a custom idle
animation on each with a single call and the engine does the rest. Nothing is
re-attached per frame and the cost does not grow with the number of wearers
nearby. A watchdog restarts a clip if it ever stops.

```lua
animDict  = 'aether_fox_sway_v63',
animName  = 'idle',
animSpeed = 1.0,
```

The ear clip flicks them left and right now and then, one ear at a time.
`animSpeed` changes only the pace. How far a part moves comes from the authored
animation, not from a setting. Both dictionaries ship in `stream/`, so there is no
second resource to install.

### Script driven motion

`Config.EarMotion` only applies to a part with `motion = 'ear'` and is off by
default. `Config.SwayMotion` only applies to a part with `motion = 'sway'`. No
shipped part uses either, so both do nothing as delivered. The values stay in the
config for anyone who switches a part to that mode. Script driven parts cost a
re-attach every step.

## Sync

```lua
Config.Sync = {
    enabled      = true,
    range        = 45.0,
    scanInterval = 900,
    moveInterval = 60,
    maxWearers   = 12,
}
```

| Key | Meaning |
|---|---|
| `enabled` | turn remote rendering off entirely |
| `range` | metres within which other wearers are drawn |
| `scanInterval` | milliseconds between player scans |
| `moveInterval` | milliseconds between remote motion updates |
| `maxWearers` | cap on simultaneously drawn wearers |

The wearer writes their state into their own player state bag and every client
rebuilds the props on the peds around them. No networked entities, no attachment
replication. `maxWearers` is the safety valve for crowded towns: raise it only if
you have measured that your players can afford it.

## Export

```lua
Config.Export = {
    enabled    = true,
    file       = 'data/presets.lua',
    maxPresets = 64,
}
```

If you change `file`, the new data file has to stay out of escrow too, because
the resource writes to it at runtime.
