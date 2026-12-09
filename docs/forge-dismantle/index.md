# Forge Dismantle

![](../assets/icons/Build_PrimativeForge2.png){ .icon-lg } ![](../assets/icons/Build_ForgeAdvanced.png){ .icon-lg } ![](../assets/icons/Item_Anvil_Forged.png){ .icon-lg }

Adds a **Dismantle** option to the three Build 42 forges. In vanilla a forge can only be smashed with a sledgehammer, and nothing comes back, not even the anvil.

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3846717499) · Mod ID `ForgeDismantle` · MIT licence

## How to use it

Right-click a Primitive Forge, Forge or Advanced Forge and pick **Dismantle**. You need a hammer in your inventory ![](../assets/icons/Item_Hammer.png){ .icon }; it is equipped for you. The whole forge comes down at once, and the tooltip shows what you get before you start.

## What you get back

| | Forge | Built from | Dismantle gives |
| --- | --- | --- | --- |
| ![](../assets/icons/Build_PrimativeForge2.png){ .icon } | Primitive Forge | Stone Anvil, 10 Stones, concrete | ![](../assets/icons/Item_Anvil_Stone.png){ .icon } Stone Anvil + 5 Stones |
| ![](../assets/icons/Build_SmeltingFurnace.png){ .icon } | Forge | Blacksmith Anvil, 30 Stone Blocks, Wooden Bucket, Log, concrete | ![](../assets/icons/Item_Anvil_Forged.png){ .icon } Blacksmith Anvil + 15 Stone Blocks + bucket |
| ![](../assets/icons/Build_ForgeAdvanced.png){ .icon } | Advanced Forge | the same + Large Bellows | ![](../assets/icons/Item_Anvil_Forged.png){ .icon } Blacksmith Anvil + 15 Stone Blocks + bucket + ![](../assets/icons/Item_Bellows_Large.png){ .icon } bellows |

The anvil always comes back, with half of the stone. Concrete and the log never come back, so nothing can be duplicated. Everything drops on the forge's main square.

## Rules

- Takes 600 action ticks. Strength shortens it, up to 25%.
- Small chance of hammer wear, as in vanilla.
- Gives 5 Masonry XP.
- Zombies hear it: 15 tiles while you work, 20 when it comes down.
- It is refused, with the reason in red in the menu, when part of the forge isn't loaded, it is in someone else's safehouse, a tile is on fire, or the forge still holds items.
- In multiplayer the server checks everything again before it changes the world, so two players dismantling the same forge can't both get the materials.

## Questions

**Existing save?** Yes. It can be added to or removed from an existing save.

**Multiplayer?** Yes. Install it on the server and on every client.

**Other mods?** Works next to Nick's Moveable Workstations. Needs Build 42.18 or later.

**Can I use the code?** Yes, it is open source under the MIT licence. Keep the licence notice with it.

## Settings

Time, how much stone comes back, bucket and bellows, the hammer and XP are sandbox options (page "Forge Dismantle"). See [Settings](settings.md).
