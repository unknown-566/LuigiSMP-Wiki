# Claims, protecting your land

Claims protect your build from strangers. Without your permission nobody can break your blocks, open your chests <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> or touch anything else. Claims work in **chunks** (16×16 blocks).

## Making and expanding a claim

```
/claim
```
Makes a new claim on the chunk you're standing in. If you're standing right next to **your own** claim, that claim is **expanded** by a chunk instead.

```
/claim create <name>
```
Same thing, but you name the claim right away (it also expands your claim if you're next to it, instead of making a new one).

A **new** claim also gives you a **home with the same name** where you're standing (`/claim` without a name gives the home the same automatic name as the claim). It counts towards your home limit, so if you're full, no home is added. A home that already has that name isn't overwritten. Expanding a claim doesn't add a home.

```
/claim addchunk
```
Adds the chunk you're standing in to your claim next to it (you have to be right beside it).

```
/claim delchunk
```
Removes the chunk you're standing in from the claim (the claim needs at least 2 chunks).

```
/claim unclaim
```
Deletes the whole claim you're standing in. This can't be undone, so to confirm you have to type the claim's name exactly, including upper and lower case.

## How many claims and chunks can I have?

It depends on how active you are on Discord, see [Activity rewards](../zaciname/odmeny-za-aktivitu.md). The number of chunks is the **total across all your claims**, so you can split that budget between several small areas or put it all into one big one.

You can **buy** extra claims and chunks in `/profile` > Upgrades (see [What to spend it on](../ekonomika/za-co-utracet.md)).

## Managing a claim

| Command | What it does |
|---|---|
| `/claim rename <new_name>` | Renames the claim (no spaces, up to 32 characters) |
| `/claim list` | List of your claims |
| `/claim tp <name>` | Teleports you to a claim (yours or one you were invited to), VIP only |
| `/claim setspawn` | Sets the exact spot where `/claim tp` takes you, VIP only |
| `/claim transfer <player>` | Gives the claim to another player (they must be online, and you lose access afterwards). To confirm, type the claim's name exactly. |
| `/claim see` | Shows you the claim's borders (only you can see them) |

## Friends and access

```
/claim trust <player>
/claim untrust <player>
```
Adds a player to the trusted group or removes them. Trusted players can do more in your claim than strangers, depending on how you set the flags. One claim can have as many trusted players as you like.

To see who is trusted, open `/claim list` and click the claim (the **Trusted players** line).

```
/claim settings
```
Opens a menu where you set in detail what **trusted** players can do and what **everyone else** can do: build, break, open chests <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> and doors <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, pick up and drop items, attack entities. It also has settings for the whole claim, such as PvP, explosions, mobs, fire spread and winter snow.

Building also covers **emptying buckets** <img src="../obrazky/ikony/bucket.png" alt="" data-size="line"> (water <img src="../obrazky/ikony/water_bucket.png" alt="" data-size="line">, lava <img src="../obrazky/ikony/lava_bucket.png" alt="" data-size="line">, powder snow <img src="../obrazky/ikony/powder_snow_bucket.png" alt="" data-size="line">) and **placing boats, minecarts, armor stands, paintings and item frames** <img src="../obrazky/ikony/oak_boat.png" alt="" data-size="line"> <img src="../obrazky/ikony/minecart.png" alt="" data-size="line"> <img src="../obrazky/ikony/armor_stand.png" alt="" data-size="line"> <img src="../obrazky/ikony/painting.png" alt="" data-size="line"> <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line">. Breaking also covers **filling buckets** and **trampling farmland or turtle eggs** <img src="../obrazky/ikony/turtle_egg.png" alt="" data-size="line">. So no stranger can flood your claim or drain your pond.

Attacking mobs has three settings:
- **"Attack hostile mobs":** zombies, creepers, slimes, phantoms, and from the wild animals bears and crocodiles
- **"Attack animals":** cows, pigs, villagers and other non-hostile mobs
- **"Attack pets":** tamed dogs, cats, parrots, horses and tamed wild animals

That way you can let others clear hostile mobs and hunt cows in your claim, but keep them off your dog. It also applies to arrows <img src="../obrazky/ikony/arrow.png" alt="" data-size="line">, tridents <img src="../obrazky/ikony/trident.png" alt="" data-size="line">, fishing rods <img src="../obrazky/ikony/fishing_rod.png" alt="" data-size="line"> and harmful potions <img src="../obrazky/ikony/potion.png" alt="" data-size="line"> (poison, weakness, harming). Healing potions are allowed.

Interacting with entities covers breaking and using item frames <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line">, paintings <img src="../obrazky/ikony/painting.png" alt="" data-size="line">, armor stands <img src="../obrazky/ikony/armor_stand.png" alt="" data-size="line">, boats <img src="../obrazky/ikony/oak_boat.png" alt="" data-size="line"> and minecarts <img src="../obrazky/ikony/minecart.png" alt="" data-size="line">, trading with villagers, leads <img src="../obrazky/ikony/lead.png" alt="" data-size="line">, riding someone else's animal, feeding and so on.

Interacting with blocks covers everything you can click: chests <img src="../obrazky/ikony/chest.png" alt="" data-size="line">, buttons <img src="../obrazky/ikony/stone_button.png" alt="" data-size="line">, levers <img src="../obrazky/ikony/lever.png" alt="" data-size="line">, bells <img src="../obrazky/ikony/bell.png" alt="" data-size="line">, crafting tables <img src="../obrazky/ikony/crafting_table.png" alt="" data-size="line">, anvils <img src="../obrazky/ikony/anvil.png" alt="" data-size="line">, beds <img src="../obrazky/ikony/red_bed.png" alt="" data-size="line"> and so on. What counts is where the chest is, not where you're standing. Doors <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, trapdoors <img src="../obrazky/ikony/oak_trapdoor.png" alt="" data-size="line"> and gates <img src="../obrazky/ikony/oak_fence_gate.png" alt="" data-size="line"> have their own setting.

**Protection from outside is always on:** nobody can push or pull blocks into a claim with a piston <img src="../obrazky/ikony/piston.png" alt="" data-size="line">, let water or lava flow in, or shoot or pour anything in with a dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">. Hostile mobs (endermen, zombies at doors <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, withers) don't break blocks in a claim.

## Flying in a claim

```
/claim fly
```
Turns flying on or off, **VIP only**. It works only inside a claim you have access to (your own, or one where you're trusted). When you leave the claim, it turns off by itself.
