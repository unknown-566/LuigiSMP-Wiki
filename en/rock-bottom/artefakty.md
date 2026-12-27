# Rock Bottom, artifacts

```
/artifacts
```
(or the Artifacts button in `/mp`)

Artifacts are **passive abilities that collect charges**. You don't turn anything on: an artifact gathers charges by itself, and **a charge is used by itself the moment it does something useful**. Charges **never expire**, so you don't lose any just because you're busy with something else.

You **put each artifact together from 3 fragments**, so two players rarely wear the same gear. Looking for the best combination is what it's all about.

Artifacts and fragments **aren't items**. You can't lose them, they don't take up inventory space, and **a rebirth doesn't touch them**.

## How an artifact works

Every artifact is made of three fragments, one of each kind:

| Fragment | Says | Example |
|---|---|---|
| **Trigger** | **WHEN** charges come | After an Ultimate: +6 charges |
| **Effect** | **WHAT** one charge does and when it's used | Rich Ore: a mined ore gives +0.32 extra ore |
| **Seal** | **HOW** it's shaped | Reserve: double the capacity |

Together they make the artifact **"Rich Ore · After an Ultimate · Reserve"**: after an Ultimate you get 6 charges, and each ore you mine from then on uses one and gives you extra ore. Even a minute later, once the fight is over and you're back to mining.

* **Capacity**: each artifact holds a limited number of charges. When it's full, it doesn't take any more.
* **Several artifacts with the same effect**: one action uses **only 1 charge**, always from the fullest artifact. So more artifacts mean your charges last for more actions, not that one action gives double.
* You can see the charges in `/artifacts` next to each slot (`▮▮▮▯▯▯`). When you gain some, it shows briefly above your hotbar.

You combine fragments in the **Forge** (`/artifacts` → Forge): choose a Trigger, an Effect and a Seal (hover over one for its description), and the preview shows all the numbers.

> **Combining can't be undone.** You can't take an artifact apart into fragments again, so look at the preview properly.

## Where to get fragments

* **Gacha**: a common pull has a **25 %** chance of giving a 3★ fragment instead of ores, a rare pull can give a 4★ fragment (Ability 50 %, fragment 30 %, chest of ores 20 %). Once you have every Ability, a rare pull gives a fragment in place of one. More about pulls on **[Gacha and banners](gacha.md)**.
* **Advancements**: some give you a **fragment set** (one Trigger, one Effect and one Seal). The first sets only contain parts that make an artifact work right away, even without an Ability or an Ultimate.
* **Smuggler** (`/miningpasak`): swaps **any 3 fragments of the same rarity** for **1 fragment of your choice**. So you can always get the part your build is missing.

## How strong the artifact will be

```
charge value = effect × seal × quality × roll
```

* **Quality** depends on the stars of the fragments you combine:

| Total stars | Example | Multiplier |
|---|---|---|
| 9★ | 3★ + 3★ + 3★ | ×1 |
| 10★ | 4★ + 3★ + 3★ | ×1.08 |
| 11★ | 4★ + 4★ + 3★ | ×1.16 |
| 12★ | 4★ + 4★ + 4★ | ×1.2 |

* The **roll** is a random number from **80–120 %** that an artifact gets when you combine it and keeps forever. So two artifacts made from the same fragments can differ.
* The artifact's details in the game show its exact numbers. They're calculated from the same values as the real effect, so they match.

## Triggers (WHEN charges come)

| Trigger | When | Charges |
|---|---|---|
| **Always** | every 30 s | +1 |
| **In the depths** | every 6 s while you're at least 30 blocks below the surface | +1 |
| **On ore mined** | 12 % chance per ore tier (tier 1 = 12 %, tier 5 = 60 %, tier 9 = 100 %) | +1 |
| **On mob kill** | every time, even if an Ability or Ultimate made the kill | +1 |
| **On sword hit** <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line"> | 60 % chance, at most 1× per second | +1 |
| **When a mob hits you** | 70 % chance, at most 1× per second | +1 |
| **After an Ability** | when there's an enemy within 12 blocks | +2 |
| **After an Ultimate** | when there's an enemy within 12 blocks | +6 |
| **In a crisis** | health below 35 % or oxygen below 15 %, at most 1× per 2 minutes | +5 |

After an Ability and After an Ultimate need an enemy nearby, so you can't fill them by casting into thin air.

## Effects (WHAT one charge does)

The numbers are for **9★ and a 100 % roll** without a seal.

| Effect | Sphere | One charge | Used by itself | Capacity |
|---|---|---|---|---|
| **Rich Ore** <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> | Mining | +0.32 extra ore (decimals = chance of another piece) | when you mine an ore | 6 |
| **Loot** <img src="../obrazky/ikony/gold_nugget.png" alt="" data-size="line"> | Mining | a killed mob gives +0.2 ore of its zone's tier | when you kill a mob | 6 |
| **Ore Rescue** <img src="../obrazky/ikony/totem_of_undying.png" alt="" data-size="line"> | Mining | you keep 10 % of your ore on a recall | on a recall, all charges at once, up to 75 % | 6 |
| **Crushing Blow** <img src="../obrazky/ikony/blaze_rod.png" alt="" data-size="line"> | Combat | +18 <img src="../obrazky/ikony/hud_heart.png" alt="hearts" data-size="line"> damage to a hit | when you hit a mob with your sword <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line">, Ability or Ultimate (1 charge per mob) | 6 |
| **Shockwave** <img src="../obrazky/ikony/fire_charge.png" alt="" data-size="line"> | Combat | a sword <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line"> hit also deals 6 <img src="../obrazky/ikony/hud_heart.png" alt="hearts" data-size="line"> to other mobs within 3 blocks | on a sword hit, when another mob is nearby | 10 |
| **Ability Charge** <img src="../obrazky/ikony/amethyst_shard.png" alt="" data-size="line"> | Combat | −3 s from your Ability's cooldown | every second while it's recharging (at most half of one cooldown) | 6 |
| **Ultimate Charge** <img src="../obrazky/ikony/nether_star.png" alt="" data-size="line"> | Combat | −12 s from your Ultimate's cooldown | every second while it's recharging (at most half of one cooldown) | 6 |
| **Healing** <img src="../obrazky/ikony/glistering_melon_slice.png" alt="" data-size="line"> | Survival | +3 <img src="../obrazky/ikony/hud_heart.png" alt="hearts" data-size="line"> | every second, when you're missing at least that much health | 5 |
| **Shield** <img src="../obrazky/ikony/shield.png" alt="" data-size="line"> | Survival | a mob's hit is 80 % weaker | when a mob hits you | 6 |
| **Oxygen** <img src="../obrazky/ikony/heart_of_the_sea.png" alt="" data-size="line"> | Survival | +1.25 % of your maximum oxygen | every second in the mine, when you're missing at least that much | 5 |
| **Sprint** <img src="../obrazky/ikony/sugar.png" alt="" data-size="line"> | Survival | 8 s of speed one level higher (adds up with the upgrade) | when you sprint and speed from an artifact isn't already running | 4 |

A recall is the forced return to the surface spawn when you die or run out of oxygen.

## Seals (HOW)

| Seal | What it does | Good when... |
|---|---|---|
| **Might** | charge ×1.3, capacity ×0.6 | charges keep coming and are used right away |
| **Gamble** | triggers with only half the chance, but gives ×3 charges at once | you want a bet and big batches |
| **Reserve** | capacity ×2, charge ×1.15 | the trigger gives big batches (Ultimate, crisis) or you want to save up |
| **Preparation** | on entering the mine, +40 % of capacity on top, even above the limit (at most 1× per 3 minutes) | you want charges right at the start of a trip |
| **Echo** | party members within 15 blocks get 50 % of your charges | you play in a party |
| **Balance** | charge ×1.25 | you don't want any catch |

Each seal changes something that **every** artifact has. There's no combination where a seal does nothing.

## Sets

When you have **3 or 5 artifacts** equipped whose **effect** belongs to the same sphere, the charges of those effects are stronger:

| Sphere | 3 artifacts | 5 artifacts |
|---|---|---|
| **Mining** | charges +10 % | +20 % |
| **Combat** | charges +10 % | +20 % |
| **Survival** | charges +10 % | +20 % |

So you choose between a single sphere with a set bonus and a mixed build.

## Slots

You can equip up to **5 artifacts**. Slots unlock with **the best pickaxe you've ever had** <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line">, and you keep them after a rebirth:

| Pickaxe | Slots |
|---|---|
| Wooden <img src="../obrazky/ikony/wooden_pickaxe.png" alt="" data-size="line"> | 1 |
| Stone <img src="../obrazky/ikony/stone_pickaxe.png" alt="" data-size="line">, Copper <img src="../obrazky/ikony/copper_pickaxe.png" alt="" data-size="line"> | 2 |
| Iron <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line">, Gold <img src="../obrazky/ikony/golden_pickaxe.png" alt="" data-size="line"> | 3 |
| Diamond <img src="../obrazky/ikony/diamond_pickaxe.png" alt="" data-size="line"> | 4 |
| Netherite <img src="../obrazky/ikony/netherite_pickaxe.png" alt="" data-size="line"> | 5 |

You can't equip two artifacts with **the same Trigger and the same Effect** at once. When you take an artifact off, its charges are gone.

## Example artifacts

| Artifact | Quality, roll | What it does |
|---|---|---|
| **Rich Ore · After an Ultimate · Reserve** | 11★, 104 % | after an Ultimate +6 charges (capacity 12), each mined ore uses 1 and gives +0.44 extra ore |
| **Healing · In a crisis · Balance** | 9★, 100 % | when your health drops below 35 % or oxygen below 15 %, +5 charges; every second one heals you by 3.75 <img src="../obrazky/ikony/hud_heart.png" alt="hearts" data-size="line"> |
| **Ore Rescue · Always · Preparation** | 10★, 100 % | a charge every 30 s (capacity 6), +3 extra on entering the mine; on a recall each one saves 10.8 % of your ore (up to 75 %) |
| **Crushing Blow · On mob kill · Might** | 9★, 100 % | a charge for each kill (capacity 4); your next hit deals +23.4 <img src="../obrazky/ikony/hud_heart.png" alt="hearts" data-size="line"> |
| **Oxygen · In the depths · Reserve** | 11★, 100 % | a charge every 6 s in the depths (capacity 10); each one restores 1.67 % of your maximum oxygen |

## Example builds

Tested in a gameplay simulator (12★, 100 % roll). The results compare ore income with playing without artifacts:

| Build | Who it's for | Artifacts | Result |
|---|---|---|---|
| **Beginner** | 1 slot | Oxygen · Always · Balance | longer trips, ~+10 % ore |
| **Deep miner** | mining in the core | Rich Ore · Always · Preparation, Oxygen · In the depths · Reserve, Healing · In a crisis · Balance, Rich Ore · On ore mined · Might, Ore Rescue · Always · Reserve | ~×2 ore, almost no deaths |
| **Loot hunter** | you fight a lot | Loot · On mob kill · Might, Shockwave · On sword <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line"> hit · Balance, Ability Charge · After an Ability · Gamble, Shield · When a mob hits you · Reserve, Healing · In a crisis · Balance | a fighter who hardly mines earns as much as a miner |
| **Tank** | dangerous zones | Shield · When a mob hits you · Balance, Healing · When a mob hits you · Reserve, Healing · In a crisis · Gamble, Ore Rescue · Always · Preparation, Oxygen · In the depths · Balance | half the deaths, ~×2 ore |
| **Party support** | you play in a party | everything with Echo: Healing, Oxygen, Shield, Rich Ore, Ore Rescue | helps you and the party members around you |
