---
title: Installation
description: Requirements and setup steps for aether_orcs.
---

## Requirements

- A RedM server (`rdr3`).
- No framework, no database and no other resource.

## Setup

1. Copy `aether_orcs` into your `resources` folder.
2. Add `ensure aether_orcs` to `server.cfg`.
3. If another resource streams files with the same names as the ones in
   `aether_orcs/stream`, stop it. Streamed file names are global, so the two would
   conflict.
4. **Restart the whole server.** The first install needs a full restart, because ped
   metadata does not load on a resource restart.

There is no SQL to run and no config file to edit.

## Checking it works

The pack has no scripts, so it adds no command of its own. To see an orc, put the function
and the test command from
[Spawn with your own script](/customer-docs/resources/aether-orcs/spawning/) into a client
script of yours. Then type this in the F8 console, without a slash:

```
orc
```

Ironhide appears next to you.

## Optional: use them with Aether Goblins

You only need this if you also run `aether_goblins`, version 1.2.0 or newer. The orcs work
without it.

With `aether_goblins` the orcs and the ogre join its ambush points, spawn menu and combat,
and you do not need a spawn script. For that you add a few entries to the `aether_goblins`
config, see [Use with Aether Goblins](/customer-docs/resources/aether-orcs/goblins/).

## What escrow leaves readable

`README.md` stays open, with the spawn function and the `aether_goblins` entries in it. The
models are encrypted.
