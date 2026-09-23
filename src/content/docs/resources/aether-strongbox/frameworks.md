---
title: Frameworks
description: How aether_strongbox behaves across the frameworks jo_libs supports.
---

## Framework support

`aether_strongbox` is framework-neutral through `jo_libs`: vorp, rsg v1 and v2, qbr,
qr, redemrp, rpx, tpz, gm and ox, cores and inventories both. There is no framework
switch in the config and no per-framework code path. A few behaviours still differ by
adapter, and this page covers them.

## Weapons: `acceptWeapons`

Every box type sets `acceptWeapons` explicitly in `Config.Boxes`. The default split
is by size: the lockbox and the strongbox refuse weapons, the chest, armoire and both
safes take them.

Only `vorp_inventory` (v1 and v2) actually reads this flag. In every other adapter
(rsg, qbr, qr, redemrp, rpx, gm, ox, tpz) `acceptWeapons` exists in the bridge's
documentation but is never passed on, so whether a weapon can go into a stash is your
inventory's decision there, not this resource's. Setting it to `false` on those
frameworks changes nothing.

On VORP there is a second thing worth knowing, and it is good news: weapons come back
out of a box with their `label`, `custom_desc` and `serial_number` intact. A
serial-numbered revolver kept in a strongbox keeps its serial, and travels with the
box when you carry it off.

## The box remembers its contents

The contents of a box live in a custom inventory of your inventory system, under the
id `strongbox_<stash>`. That `<stash>` is written into the item's metadata when a
player picks the box back up.

So: fill a strongbox, pick it up, ride across the map, put it down again, and the
contents are still in it. Sell the item to another player and they get the contents
too.

Two consequences worth knowing before a player asks about them:

- **A box item that has been used does not stack with a fresh one.** Different
  metadata, different item. That is correct behaviour, not a bug in your inventory.
- **Item metadata inside a box survives**: durability, serial numbers, custom
  descriptions, whatever your items carry.

When a player sets a box down, the resource takes exactly the item that was used,
matched by its metadata, and checks afterwards that the inventory really removed it.
A fresh box never eats a used one that happens to sit in the same inventory, and an
inventory that reports a removal without doing it gets no box.

## Orphaned inventories

When a box is destroyed or removed by staff, its row goes and its inventory is left
behind unreachable.

This is a limit of the framework bridge, not an oversight: `jo.framework` can create
a custom inventory, open it, add to it and read it. There is no delete. The export
that really deletes one is different in every inventory system (on VORP it is
`deleteCustomInventory`, the bridge's `removeInventory` only drops the server-side
cache entry).

So the resource hands you the id instead through the `onStashOrphaned` hook. One line
in `config_server.lua`:

```lua
Config.Hooks.onStashOrphaned = function(invId)
    exports.vorp_inventory:deleteCustomInventory(invId)
end
```

Leave it nil and nothing breaks. The rows are simply never tidied away.
