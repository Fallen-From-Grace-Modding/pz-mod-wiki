# Edge and wear

All numbers are the defaults. Servers can change every one of them: see [Settings](settings.md).

## Swords and machetes

In vanilla a sword rolls its edge and its condition at the same odds. Keen Edge splits them and gives the blade more condition points, so an edge lasts about 10% longer than in vanilla and the blade itself much longer.

| | Weapon | Max condition | Edge loses a point, 1 in | Condition loses a point, 1 in |
| --- | --- | --- | --- | --- |
| ![](../assets/icons/Item_Sword_Forged_02.png){ .icon } | Sword | 13 → **20** | 20 → **14** | 20 → **50** |
| ![](../assets/icons/Item_Sword_Forged_Short.png){ .icon } | Short sword | 13 → **20** | 20 → **14** | 20 → **50** |
| ![](../assets/icons/Item_Machete_Forged.png){ .icon } | Machete, forged machete | 13 → **20** | 25 → **18** | 25 → **63** |
| ![](../assets/icons/Item_Katana.png){ .icon } | Katana | 10 → **15** | 15 → **11** | 15 → **39** |
| ![](../assets/icons/Item_Sword_Crude.png){ .icon } | Crude and scrap blades | 10 → **15** | 5 to 15 → **11** | 5 to 15 → **39** |

Values are vanilla → Keen Edge, per hit. An edge point is a smaller share of the edge than in vanilla, because the blade has more of them. Each Long Blade level cuts wear by 2%, and Maintenance still adds to it as in vanilla.

## Other blades

Other blades get their numbers from how well they are made, so a blade from another mod gets its own numbers too. Hits from a full edge to 0%, at Maintenance 0:

| | Weapon | Vanilla | Keen Edge | Condition wears |
| --- | --- | --- | --- | --- |
| ![](../assets/icons/Item_KnifeChopping.png){ .icon } | Kitchen knife | 20 | **82** | 2.5× slower |
| ![](../assets/icons/Item_HuntingKnife.png){ .icon } | Hunting knife | 150 | **165** | 2.5× slower |
| ![](../assets/icons/Item_Cleaver.png){ .icon } | Meat cleaver | 150 | **165** | 2× slower |
| ![](../assets/icons/Item_AxeHand.png){ .icon } | Hand axe | 150 | **165** | 1.5× slower |
| ![](../assets/icons/Item_Axe.png){ .icon } | Axe | 455 | **500** | 1.5× slower |
| ![](../assets/icons/Item_WoodAxe.png){ .icon } | Wood axe | 600 | **660** | 1.5× slower |
| ![](../assets/icons/Item_Scythe_Forged.png){ .icon } | Hand scythe | 25 | **82** | 1.25× slower |
| ![](../assets/icons/Item_Bat_Sawblade.png){ .icon } | Sawblade bat | 100 | **110** | 1.25× slower |
| ![](../assets/icons/Item_Spear_Forged_02.png){ .icon } | Long spear (head) | 100 | **110** | unchanged |

The weapon's skill and Maintenance add hits. Cooking, butchering and chopping trees keep the game's own wear.

## Crowd cleave

The first zombie of a swing always rolls for wear. Extra zombies hit by the same swing roll too, less often as Long Blade grows: every one at level 0, half at level 5, none at level 10.

## Max edge

Vanilla caps a blade's sharpness at its condition, so a blade at 40% condition can't go above 40% edge. Keen Edge softens that cap:

| Condition | Vanilla | Maintenance 0 | Maintenance 10 |
| --- | --- | --- | --- |
| 0% | 0% | 20% | 50% |
| 25% | 25% | 40% | 63% |
| 50% | 50% | 60% | 75% |
| 75% | 75% | 80% | 88% |
| 100% | 100% | 100% | 100% |

Max edge = floor + (1 − floor) × condition, with the floor going from 20% at Maintenance 0 to 50% at Maintenance 10. On axes and spears it is the head's condition that counts. The hatched part of the blade panel shows this cap.

## Damage

The edge sets where your hits land in the weapon's damage range. Share of the damage range kept:

| Edge | Vanilla | Swords, machetes, knives | Cleavers, spears, improvised | Axes |
| --- | --- | --- | --- | --- |
| 0% | 50% | 65% | 70% | 75% |
| 50% | 75% | 83% | 85% | 88% |
| 100% | 100% | 100% | 100% | 100% |

A dull, bloody or soaked blade loses more on top of that (see [Upkeep](upkeep.md#blood)).

## Grades

| Grade | Edge |
| --- | --- |
| <span class="g-razor">Razor</span> | 85% and up |
| <span class="g-keen">Keen</span> | 60% to 84% |
| <span class="g-worn">Worn</span> | 30% to 59% |
| <span class="g-dull">Dull</span> | below 30% |

When the grade drops you get a short line over your head and a quiet sound. From Maintenance 3 the exact percentage is shown; from Maintenance 5 you get a warning just before a drop.

### Razor edge

At 85% edge and up:

- +5% damage.
- +10% crit chance.
- Swords and machetes can kill the zombie in front of them in one hit: 0% at Long Blade 0, up to 25% at Long Blade 10.
- The blade's [signature ability](signatures.md) works, if the blade is also clean.

### Dull edge

Below 30%: −15% damage and hardly any crits.
