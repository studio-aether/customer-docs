---
title: Installation
description: Requirements and setup steps for aether_strongbox.
---

## Requirements

- A RedM server (`rdr3`).
- [`jo_libs`](https://docs.jumpon-studios.com)
- [`oxmysql`](https://github.com/overextended/oxmysql)

## Setup

1. Copy `aether_strongbox` into your `resources` folder.
2. In `server.cfg`, ensure the dependencies first, then the resource:

   ```
   ensure jo_libs
   ensure oxmysql
   ensure aether_strongbox
   ```

3. Start the server. The database schema applies itself on first start, there is no
   SQL file to import by hand.

## Item rows

The resource creates its own item rows on start if it can find an item table
(`Config.CreateItems`). It reads the table's columns first and only writes the ones
that exist, and it never touches an item that is already there, so your label and
weight edits survive restarts.

Frameworks that define items in Lua files (RSG among them) have no such table. There
you register the slugs from `Config.Items` yourself.

Check what was created or is still missing with:

```
strongboxitems
```

A freshly created item is not known to your inventory resource until that resource
restarts too.

## Staff access

The admin command needs an ace:

```
add_ace group.admin aether_strongbox.admin allow
```

## ui_page

`fxmanifest.lua` sets `ui_page 'nui://jo_libs/nui/index.html'`. That is not decoration
and must not be changed: jo_libs refuses to load any of its own NUI pages unless the
consuming resource points its `ui_page` at that file, and the break-in minigames are
one of those pages. Without it, the minigame takes the mouse focus and then waits
forever on a NUI that never loaded.

## The two config files

There are two config files, and the split matters.

- `config.lua` is loaded on the server AND on every client. It holds what the game
  needs to draw and place boxes.
- `config_server.lua` is loaded on the server only. Hooks, staff settings, item rows
  and the Discord webhook live here, because every file a client loads can be read by
  that client. A webhook URL in `config.lua` would be a webhook URL every player has.

Both files stay readable after escrow. The config holds values, not prose.
