---
title: Use with Aether Goblins
description: Set up a RedM ambush with three orcs or give an ogre two guards. Check the Goblins version and add the Orcs models to your staff menu.
---

For a mountain pass, put three Ironhides on the road or have Grimhide appear with two guards.
Both examples use the same two resources, sold separately.

- [Aether Orcs](https://studio-aether.tebex.io/package/7746967) supplies the three orc models and the ogre.
- [Aether Goblins](https://studio-aether.tebex.io/package/7720932) runs the ambushes, combat and staff menu.

Check the version in `aether_goblins/fxmanifest.lua`. The basic integration needs **1.2.0 or later**.
The fixed escort below uses the custom group option in **1.3.1**.
If you already have your own spawner, you can [use Orcs on its own](/customer-docs/resources/aether-orcs/spawning/).

## Config entries

Add these entries to `Config.Goblins` in the `aether_goblins` config, before its closing
brace:

```lua
    { id = 'orc_grimfang', label = 'Orc Grimfang', model = 'aether_orc_grimfang', outfit = 0, weapon = 'machete', scale = 1.0, health = 600 },
    { id = 'orc_ironhide', label = 'Ironhide', model = 'aether_orc_ironhide', outfit = 1, weapon = 'hatchet', scale = 1.04, health = 700 },
    { id = 'orc_ironjaw', label = 'Ironjaw', model = 'aether_orc_ironjaw', outfit = 2, weapon = 'cleaver', scale = 1.02, health = 650 },
    { id = 'ogre_grimhide', label = 'Grimhide', model = 'aether_ogre_grimhide', outfit = 3, weapon = 'fists', scale = 1.25, health = 1500 },
```

Add these entries to `Config.Weapons`, before its closing brace:

```lua
    { id = 'hatchet', weapon = 'WEAPON_MELEE_HATCHET' },
    { id = 'cleaver', weapon = 'WEAPON_MELEE_CLEAVER' },
    { id = 'fists', weapon = 'WEAPON_UNARMED' },
```

Make sure both resources are set to start. Choose an ambush point below if you want one.
After the first install, restart the whole server once. Ped metadata does not load on a resource restart.

Updating from 1.1.0 or older: change `scale` of `ogre_grimhide` from `1.3627` to `1.25`.

## Spawn

In the console, without a slash:

```
goblin orc_grimfang 2
goblin ogre_grimhide 1
goblin mix 6
```

## Three Ironhides on the road

Add one entry to `Config.Ambush.points` in the Goblins config. Replace the sample coordinates
with the centre of your pass. Enable ambushes and keep the spawn limit at three or higher.
When the point is available, a player entering the 40-metre radius has a 35% chance
to trigger the ambush. The cooldown is ten minutes.

```lua
{ coords = vec3(0.0, 0.0, 0.0), radius = 40.0, amount = 3, type = 'orc_ironhide', chance = 35, cooldown = 600 }
```

`type = 'mix'` draws from every type in `Config.Goblins`, goblins, orcs and the ogre
together. To keep them apart, name a type per ambush point.

The size of each type comes from its `scale`. A scale given in the command, the menu or an
export wins over it.

## Grimhide and two guards

On Goblins 1.3.1, use this point **instead of** the previous one to pick the exact group.
Replace the sample coordinates here too. Each row in `peds` adds one enemy, so the two
Ironhide entries are intentional.

```lua
{
    coords = vec3(0.0, 0.0, 0.0), radius = 40.0,
    type = 'custom', chance = 35, cooldown = 600,
    peds = {
        { id = 'ogre_grimhide' },
        { id = 'orc_ironhide' },
        { id = 'orc_ironhide' },
    },
}
```

For a test on a staging server, set the chance to 100 and enter the radius from outside.
Check for one ogre and two hatchet guards, then restore the chance you want.
If fewer appear, check the [spawn limits](/customer-docs/resources/aether-goblins/configuration/)
and the [Orcs troubleshooting guide](/customer-docs/resources/aether-orcs/troubleshooting/).

## Menu pictures

The `goblins` menu shows a picture per type from `aether_goblins/nui/assets/<id>.png`, for
example `orc_grimfang.png`. Without a file the tile stays empty. The pictures are not part
of this pack. A `portrait` field on the entry points the menu at a different file.
