# Keen Edge

![](../assets/icons/Item_Sword_Forged_02.png){ .icon-lg } ![](../assets/icons/Item_Axe.png){ .icon-lg } ![](../assets/icons/Item_HuntingKnife.png){ .icon-lg } ![](../assets/icons/Item_Whetstone2.png){ .icon-lg }

A sharpness overhaul for every bladed weapon in Build 42: swords, machetes, knives, axes, cleavers, scythes, sawblade weapons and spear heads, including those from other mods. A blade's **edge** wears fast and you look after it in the field. Its **condition** wears slowly.

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3847695235) · Mod ID `SwordRework` · English and French

## In short

- Every blade has an edge from 0% to 100%, shown as a grade: <span class="g-razor">Razor</span>, <span class="g-keen">Keen</span>, <span class="g-worn">Worn</span> or <span class="g-dull">Dull</span>. A sharp edge hits harder than vanilla, a dull one softer.
- Hits wear the edge. Blood on the blade makes it wear faster and costs damage. Wipe it with a rag.
- Hone in the field with a whetstone or a file. Each hone reaches a little less, until a full sharpen.
- A grinding wheel regrinds a damaged blade back to full condition, for a bit of its lifespan.
- A Razor, clean blade unlocks its **signature ability**, one per kind of blade.

## Controls

With a blade in your hands:

| Input | What it does |
| --- | --- |
| ++r++ tap (reload key) | Wipe the blade with a rag, towel, dish cloth, denim or leather strips. On a clean blade it shows the edge instead. |
| ++r++ hold 0.5 s | Field hone, with a whetstone or a file in your inventory. |
| Right-click a blade in the inventory | **Inspect blade**, **Hone blade**, **Wipe blade**. |
| Blade panel | Drag to move, click to inspect, right-click to switch between the two looks. |

Vanilla reload and quick-sharpen are turned off for blades so the key doesn't clash. The server can turn the reload key off in the sandbox options.

### Blade panel

It stays on screen while a blade is in hand, and folds away when you raise or swing the weapon.

| Plate (default) | Arc |
| --- | --- |
| ![Plate look](../assets/keen-edge/hud_plate.png){ .ui } | ![Arc look](../assets/keen-edge/hud_arc.png){ .ui } |

- The coloured zones are the grades, from the server's thresholds.
- The ivory pointer is the edge now. The white T is where the next hone will get you.
- The hatched part is edge the blade can't hold at its current condition.
- The grey line (Plate) or inner ring (Arc) is condition. Its red end is lifespan lost to regrinds.

### Inspect window

![Inspect window of a worn, bloody sword](../assets/keen-edge/inspect.png){ .ui width="440" }

Edge, best edge, signature, fresh hits, blood, what the next hone gives, condition, lifespan, regrind cost and what your skills do for this blade. A line with a dot after it has an explanation on hover. A short version shows under the item tooltip.

## Pages

- [Edge and wear](edge.md): how fast each blade dulls, max edge, damage, grades
- [Upkeep](upkeep.md): blood, wiping, honing, sharpening, regrinding
- [Signature abilities](signatures.md): the eleven abilities and their numbers
- [Which blades](blades.md): what is covered, other mods
- [Questions](faq.md)
- [Settings](settings.md): the setup panel's four values and all 82 sandbox options with their defaults
