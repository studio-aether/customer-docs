---
title: Changelog
description: Release history of Aether Orcs for RedM.
sidebar:
  order: 90
---

## 1.2.0 (2026-12-22)

- The ogre Grimhide now has its own skeleton that matches its body. Shoulders, elbows, wrists and hips sit where the model bends, so arms and hands no longer twist or sink into the hips.
- Slimmer ogre build: narrower torso, flatter belly, slimmer legs and longer upper arms, so there is room for arms and weapons during combat. Head and face are unchanged.
- New weights for the ogre. Neck, shoulders and loincloth no longer tear or fold when it bends, strikes or crouches.
- New texture layout and freshly baked textures for the ogre at all detail levels. Smooth or jagged patches on hands, wrists, bracers and shoulder are gone, and the skin no longer shows metallic, blotchy highlights.
- The recommended ogre scale is now 1.25 (2.43 m) instead of 1.3627. **Update `scale` for `ogre_grimhide` in `Config.Goblins` or in your own spawn code.**
- The new skeleton is ped metadata. Restart the whole server once after updating.
