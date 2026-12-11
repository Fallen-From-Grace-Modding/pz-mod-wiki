# Upkeep

All numbers are the defaults. See [Settings](settings.md) for the options behind them.

## Blood

![](../assets/icons/Item_RagDirty.png){ .icon }

Every hit on a zombie puts about 2% blood on the blade.

| State | From | Damage | Crit chance | Edge wear |
| --- | --- | --- | --- | --- |
| Bloody | 50% blood | −10% | −5 | 1.5× faster |
| Soaked | 90% blood | −20% | −10 | 1.5× faster |
| <span class="g-dull">Dull</span> edge | below 30% edge | −15% | hardly any crits | |

Dull and blood add up. A sword's average hit, crits included:

| Sword | Average hit |
| --- | --- |
| <span class="g-razor">Razor</span>, clean | 5.5 |
| Vanilla, new | 4.5 |
| <span class="g-worn">Worn</span> (50%), clean | 3.2 |
| Edge 0%, clean | 2.0 |
| Edge 0%, soaked | 1.6 |

**Wipe** it with a rag, towel, dish cloth, denim strips or leather strips: tap ++r++ or right-click the blade. It takes 1.5 seconds, and there is a wipe motion for every kind of blade.

## Field hone

![](../assets/icons/Item_Whetstone2.png){ .icon } ![](../assets/icons/Item_LargeFile_Forged.png){ .icon }

Hold ++r++ with a whetstone or a file in your inventory. Quick and safe: it puts the edge back into fighting shape, a little less each time.

| | Maintenance 0 | Maintenance 10 |
| --- | --- | --- |
| Edge after the first hone | 70% | 84% |
| Each later hone | −5% | −5% |
| Time | 4 s | 2 s |

- Knives take half the time.
- It costs no condition. It slowly wears the whetstone or file.
- You can hone while walking. It stops if a zombie comes within 4 tiles. Friendly people from NPC mods don't stop it.
- Each hone gives 2 Maintenance XP.
- The hone count starts over after a full sharpen or a regrind.
- The katana can't be honed, as it can't be sharpened in vanilla. It can be reground.

## Full sharpen

The game's own sharpening, from the crafting menu with a whetstone or a file. It brings the edge up to the best the blade can hold and starts the hone count over.

| Slip chance per step | Maintenance 0 | Maintenance 10 |
| --- | --- | --- |
| Whetstone | 11% | 1% |
| File | 21% | 11% |

Each slip costs 1 condition. The slip chances are the game's own.

## Fresh edge

After any sharpen, hone or regrind, the edge doesn't drop for a few hits: 5 at Maintenance 0, up to 10 at Maintenance 10. Condition still wears.

## Regrind

![](../assets/icons/Tile_Grindstone.png){ .icon-lg }

At a grinding wheel, from the crafting menu. The blade gets full condition and a full edge, paid for with lifespan, for good.

- Works on swords, machetes and cleavers, and on the head of axes and spears. Not on knives.
- The blade must be missing at least 25% of its max condition.
- Cost: 1 max condition lost for every 6 condition restored at Maintenance 0, every 10 at Maintenance 10. A fraction is a chance of one more point.
- Example at Maintenance 0: a sword at 8/20 comes back as 18/18.
- When max condition is down to half of a new blade's, it can't be reground any more. Reforge it with the game's blade recipes.

### Bench grinder

The bench grinder found on the map works like a grinding wheel when its square has power (grid or generator) and you stand within 1 tile. It is twice as fast, and when you sharpen on it the slip chance is halved.
