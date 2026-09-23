---
title: Aether Strongbox
description: Placeable containers with number locks for RedM, with lockpicking, dial cracking and real dynamite as ways in.
---

`aether_strongbox` adds placeable containers with number locks to your RedM server:
a lockbox, a strongbox, a chest, an armoire and two sizes of safe. A player sets one
down, gives it a combination and fills it. Anyone who knows the combination can open
it, and anyone with a pick, a steady hand or a stick of dynamite can try it the hard
way instead. It is framework-neutral through `jo_libs`, with no framework switch in
the config and no per-framework code path, and its database schema applies itself on
first start.

## Features

- **Number locks that lock out the owner too.** There is no "but it is mine" bypass. Forget the combination and your own box is shut to you, exactly as it is to everyone else.
- **Contents travel with the box.** Pick a filled box back up and its contents, including every item's metadata (durability, serial numbers, custom descriptions), come with it across the map and across characters.
- **Three ways in.** Lockpicking and dial cracking are quiet and leave the box intact, it re-locks itself when the window closes; dynamite is loud and destroys it instead.
- **Real dynamite with a server-timed fuse.** Plant a charge, walk away, mount up or take cover. The server keeps the time and sets off a real explosion when the fuse runs out, and the blast destroys the container.
- **Placement bans you control.** Keep boxes out of whole towns, out of circular zones around places like the bank, and too far from the player setting one down.
- **MinLawmen.** Hold every break-in back until enough players with a law job are online.
- **Hooks for everything that happens.** Ask before a placement or a break-in and refuse it with your own message, or just listen in on every step from `onPlace` to `onStashOrphaned`.
- **Framework-neutral through jo_libs.** Runs on any framework the bridge supports, with the same config and the same code path everywhere.
- **Secrets stay in config_server.lua.** Hooks, staff settings, item rows and the Discord webhook load on the server only; nothing a client reads can leak them.

## Quick facts

| | |
|---|---|
| Resource name | `aether_strongbox` |
| Version | 1.0.0 |
| Game | RedM (`rdr3`) |
| Dependencies | [`jo_libs`](https://docs.jumpon-studios.com), [`oxmysql`](https://github.com/overextended/oxmysql) |
| Framework | any framework jo_libs supports: vorp, rsg v1 and v2, qbr, qr, redemrp, rpx, tpz, gm, ox (cores and inventories both) |

## Pages

- [Installation](/customer-docs/resources/aether-strongbox/installation/)
- [Configuration](/customer-docs/resources/aether-strongbox/configuration/)
- [Commands and controls](/customer-docs/resources/aether-strongbox/commands/)
- [Frameworks](/customer-docs/resources/aether-strongbox/frameworks/)
- [Troubleshooting](/customer-docs/resources/aether-strongbox/troubleshooting/)
