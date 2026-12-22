---
title: Installation
description: Requirements and setup steps for aether_goblins.
---

## Requirements

- A RedM server (`rdr3`).
- No framework, no database and no other resource.

## Setup

1. Copy `aether_goblins` into your `resources` folder.
2. Add `ensure aether_goblins` to `server.cfg`.
3. Give your staff group the two permissions in `server.cfg`. Without them nobody can open
   the menu or use the commands:

   ```
   add_ace group.admin aether_goblins.spawn allow
   add_ace group.admin aether_goblins.ambush allow
   ```

   Replace `group.admin` if your staff group has a different name.
4. **Restart the whole server.** The first install needs a full restart, a resource restart
   is not enough.

There is no SQL to run.

## Checking it works

Type these in the F8 console, without a slash:

```
goblins
```

The spawn menu opens. If the console prints `No permission (aether_goblins.spawn).`, your
account is not in the group from step 3.

```
goblin boarhelm 1 default stand
```

One goblin appears in front of you and stands still. Without `stand` it attacks.
`goblin remove` removes all goblins again.

## Adding ambush points

No ambush point is set when you install the resource, so no goblins appear on their own yet.
Stand where you want an ambush and run `goblinambush pos`. It prints your position as
`vec3(...)`. Use that as `coords` of a new entry in `config.lua`:

```lua
points = {
    {
        coords = vec3(0.0, 0.0, 0.0),
        radius = 40.0,
        amount = 4,
        type = 'mix',
        chance = 35,
        cooldown = 600,
    },
},
```

Then restart the server so the new point is loaded. Every field is explained in
[Configuration](/customer-docs/resources/aether-goblins/configuration/#adding-a-point).

## What escrow leaves readable

Readable on purpose:

- `config.lua`, every setting.
- `locales/*.lua`, all seven language files. Reword any line, or add a language.
- `README.md`.

Readable because Cfx Asset Escrow does not encrypt the format:

- `nui/`, the HTML, JavaScript, CSS, the fonts and the menu pictures.

Everything else Cfx Asset Escrow can encrypt is encrypted, including `client.lua`,
`server.lua` and `shared.lua`.
