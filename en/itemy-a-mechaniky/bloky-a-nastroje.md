# Blocks and tools

## Autoplacer
💡 *Community idea.*

Once placed, it looks like a normal dispenser (in your inventory you can tell it by the wooden block in its "mouth"). Instead of shooting items it **places blocks**, which is handy for automated builds.

* **Each redstone signal = 1 block** in front of the opening (lever, button, redstone clock, observer...). It places wherever the opening points, including up and down.
* Put blocks in with a **right click**, like in a dispenser, or **connect a hopper**. A comparator shows how full it is.
* It only places **blocks**. If there are none inside (or something is in the way), it only clicks. It can't place blocks that would lose their contents or that take up two blocks (shulker boxes, banners, heads, beds, doors, tall flowers). It can place the server's custom blocks.
* Blocks with a direction (logs, stairs, observers, pistons...) face the same way as the autoplacer.
* It only places what would stay there: it won't put a torch, flower or cactus in mid-air and uses another slot instead. In water, stairs, fences, lanterns and so on are placed waterlogged, just like by hand.
* It can place another **autoplacer**, and that one works normally.
* **Shift + right click with an empty hand** opens a menu where you choose which slot it takes from (the bar above your hotbar also shows the current mode when you open the autoplacer):

| Mode | What it does |
|---|---|
| **Random** (default) | a random slot with a block, like a normal dispenser |
| **In order** | slot 1, 2, 3... and around again, so you can make a pattern from two kinds of blocks |
| **First slot** | always the first block from the left |

* It won't place a block into **someone else's claim** or into protected spawn from outside, and it doesn't work in Rock Bottom.
* If you break it, **the contents drop on the ground** and you get the autoplacer back.
* An explosion (creeper, TNT) destroys it just like a dispenser: all of the contents drop, but the autoplacer itself only drops with the usual chance for blocks (about one in three with a creeper). Careful if you use it to place TNT.

## Upgraded chests
💡 *Community idea.*

Chests that hold a lot more. The contents are split into **pages of 45 slots**, and you flip through them with the arrows at the bottom of the window.

| Chest | Slots | Pages |
|---|---|---|
| Copper | 45 | 1 |
| Iron | 90 | 2 |
| Gold | 135 | 3 |
| Diamond | 180 | 4 |
| Obsidian | 225 | 5, and it **survives explosions** |

**How to get one:** place a normal chest and right click it with an **upgrade module**. Whatever was inside stays inside. You always go up one level at a time (Copper → Iron → Gold → Diamond → Obsidian). A double chest can't be upgraded, split it first.

| | |
|---|---|
| **Copper**<br>![Copper](../obrazky/recepty/chest_upgrade_copper.png) | **Iron**<br>![Iron](../obrazky/recepty/chest_upgrade_iron.png) |
| **Gold**<br>![Gold](../obrazky/recepty/chest_upgrade_gold.png) | **Diamond**<br>![Diamond](../obrazky/recepty/chest_upgrade_diamond.png) |
| **Obsidian**<br>![Obsidian](../obrazky/recepty/chest_upgrade_obsidian.png) |  |

The Obsidian module needs a **Netherite Nugget**. You make it from a Netherite Ingot, and you can turn nuggets back into an ingot:

| | |
|---|---|
| **Netherite Nugget**<br>![Netherite Nugget recipe](../obrazky/recepty/netherite_nugget.png) | **Netherite Ingot**<br>![Netherite Ingot from nuggets](../obrazky/recepty/netherite_ingot.png) |

* Several people can open it at once, and they all see the same contents.
* If you break it, **the contents drop on the ground** and you get the chest back at the same level.
* **Hoppers don't work with it** (they won't move anything in or out) and a comparator reads 0. Use normal chests for automation.
* It doesn't join with a chest next to it into a double chest.
* In someone else's claim you can only open it if you're allowed to use containers.

## Brown Bess musket
💡 *Community idea.*

A historical firearm you load in two steps (first a Powder Pouch, then a Musket Ball) and fire with a right click. It deals decent damage, but the cooldown between shots is long and it wears out. In the game the items have Czech names: *Mušketa* (musket), *Prachový pytlík* (powder pouch) and *Kulička do muškety* (musket ball).

**Recipes (crafting table):**

| | |
|---|---|
| **Musket**<br>![Musket](../obrazky/recepty/musket.png) | **Powder Pouch**<br>![Powder Pouch](../obrazky/recepty/powder_pouch.png) |
| **Musket Ball**<br>![Musket Ball](../obrazky/recepty/musket_ball.png) |  |


## Throwing Brick
💡 *Community idea.*

An item you throw (based on a snowball). It deals damage, may slow the target down, and has a small chance to break a glass pane nearby.

![Throwing Brick recipe](../obrazky/recepty/throwing_brick.png)
