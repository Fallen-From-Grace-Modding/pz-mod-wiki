# Companion Animals Eat Corpses

![](../assets/icons/Item_Dogfood.png){ .icon-lg } ![](../assets/icons/Item_CatFood.png){ .icon-lg } ![](../assets/icons/Item_DeadPerson_MaleZombie.png){ .icon-lg }

An add-on for [Companion Dogs](https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292). Your companion dogs and cats eat the zombie corpses around you, so the area around your base slowly cleans itself up. It runs on its own: no new buttons, nothing to click.

[Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3846505019) · Mod ID `CDCorpseEater` · English and French

## How it works

Every in-game minute, each pet that follows you and is a little hungry (hunger 0.1 or more) walks to the nearest zombie corpse within 12 tiles, on its floor, and eats it. After a meal it waits 10 in-game minutes before the next one.

A corpse counts as a meat meal, like a Companion Dogs bowl:

- Hunger goes down by 0.2 (hand feeding is 0.5).
- It counts as meat (protein), lowers stress and gives the small health bonus of a bowl meal.
- 5% of corpses make the pet sick instead, as with bad food.

### Pets that skip a meal

Pets that aren't following you, are fighting or fleeing, are walking to a bowl, were just given an order, are panicked, badly hurt or sick, or are in a vehicle. Pets that are foraging, hunting or tracking a scent. Cats, if cats are switched off.

### Corpses that are never eaten

Player corpses, animal carcasses and skeletons. Bodies someone is dragging, bodies on fire, and bodies with a player within 1.5 tiles (they may be looting). A pet outside doesn't eat a body inside a building, and a pet in one building doesn't eat a body in another.

## Loot

![](../assets/icons/Item_Duffelbag.png){ .icon } ![](../assets/icons/Item_HelmetArmyGreen.png){ .icon } ![](../assets/icons/Item_DigitalWatch.png){ .icon } ![](../assets/icons/Item_Necklace_Gold.png){ .icon } ![](../assets/icons/Item_GasMask.png){ .icon }

What was on the body drops where it lay:

- Bags and carried items: always.
- Armor: anything with bullet protection, or bite protection of 20 or more (leather jackets, pads, helmets and up).
- Watches, jewelry, medals, gas masks, hazmat suits and ghillie suits.

Ordinary worn clothes are eaten with the body, so the ground doesn't fill up with rags.

## Wild animals (off by default)

The server can let strays, hostile dogs and wolf packs from Companion Dogs eat corpses within 3 tiles of them while they are calm. They don't walk over to a body, only face it, and they don't get sick.

## Questions

**Existing save?** Yes. It adds no items, tiles or textures.

**Multiplayer?** Yes. Install it on the server and on every client. The meals are decided by the server.

**What do I need?** [Companion Dogs](https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292), and Build 42.18 or later.

## Settings

Range, how often pets eat, sickness, cats, what loot is kept and the wild animals are sandbox options (page "CD: Corpse Eaters"). See [Settings](settings.md).
