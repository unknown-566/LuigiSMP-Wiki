# Blocks and tools

## Autoplacer
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="idea" data-size="line"> *Community idea.*

Once placed, it looks like a normal dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line"> (in your inventory you can tell it by the wooden block in its "mouth"). Instead of shooting items it **places blocks**, which is handy for automated builds.

* **Each redstone signal = 1 block** <img src="../obrazky/ikony/redstone.png" alt="" data-size="line"> in front of the opening (lever <img src="../obrazky/ikony/lever.png" alt="" data-size="line">, button <img src="../obrazky/ikony/stone_button.png" alt="" data-size="line">, redstone clock, observer <img src="../obrazky/ikony/observer.png" alt="" data-size="line">...). It places wherever the opening points, including up and down.
* Put blocks in with a **right click**, like in a dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">, or **connect a hopper** <img src="../obrazky/ikony/hopper.png" alt="" data-size="line">. A comparator <img src="../obrazky/ikony/comparator.png" alt="" data-size="line"> shows how full it is.
* It only places **blocks**. If there are none inside (or something is in the way), it only clicks. It can't place blocks that would lose their contents or that take up two blocks (shulker boxes <img src="../obrazky/ikony/shulker_box.png" alt="" data-size="line">, banners <img src="../obrazky/ikony/white_banner.png" alt="" data-size="line">, heads <img src="../obrazky/ikony/skeleton_skull.png" alt="" data-size="line">, beds <img src="../obrazky/ikony/red_bed.png" alt="" data-size="line">, doors <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, tall flowers). It can place the server's custom blocks.
* Blocks with a direction (logs <img src="../obrazky/ikony/oak_log.png" alt="" data-size="line">, stairs <img src="../obrazky/ikony/oak_stairs.png" alt="" data-size="line">, observers <img src="../obrazky/ikony/observer.png" alt="" data-size="line">, pistons <img src="../obrazky/ikony/piston.png" alt="" data-size="line">...) face the same way as the autoplacer.
* It only places what would stay there: it won't put a torch <img src="../obrazky/ikony/torch.png" alt="" data-size="line">, flower <img src="../obrazky/ikony/poppy.png" alt="" data-size="line"> or cactus <img src="../obrazky/ikony/cactus.png" alt="" data-size="line"> in mid-air and uses another slot instead. In water, stairs <img src="../obrazky/ikony/oak_stairs.png" alt="" data-size="line">, fences <img src="../obrazky/ikony/oak_fence.png" alt="" data-size="line">, lanterns <img src="../obrazky/ikony/lantern.png" alt="" data-size="line"> and so on are placed waterlogged, just like by hand.
* It can place another **autoplacer** <img src="../obrazky/ikony/nx_autoplacer.png" alt="" data-size="line">, and that one works normally.
* **Shift + right click with an empty hand** opens a menu where you choose which slot it takes from (the bar above your hotbar also shows the current mode when you open the autoplacer):

| Mode | What it does |
|---|---|
| **Random** (default) | a random slot with a block, like a normal dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line"> |
| **In order** | slot 1, 2, 3... and around again, so you can make a pattern from two kinds of blocks |
| **First slot** | always the first block from the left |

* It won't place a block into **someone else's claim** or into protected spawn from outside, and it doesn't work in Rock Bottom.
* If you break it, **the contents drop on the ground** and you get the autoplacer <img src="../obrazky/ikony/nx_autoplacer.png" alt="" data-size="line"> back.
* An explosion (creeper, TNT <img src="../obrazky/ikony/tnt.png" alt="" data-size="line">) destroys it just like a dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">: all of the contents drop, but the autoplacer itself only drops with the usual chance for blocks (about one in three with a creeper). Careful if you use it to place TNT.

## Upgraded chests
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="idea" data-size="line"> *Community idea.*

Chests <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> that hold a lot more. The contents are split into **pages of 45 slots**, and you flip through them with the arrows at the bottom of the window.

| Chest | Slots | Pages |
|---|---|---|
| Copper <img src="../obrazky/ikony/copper_ingot.png" alt="" data-size="line"> | 45 | 1 |
| Iron <img src="../obrazky/ikony/iron_ingot.png" alt="" data-size="line"> | 90 | 2 |
| Gold <img src="../obrazky/ikony/gold_ingot.png" alt="" data-size="line"> | 135 | 3 |
| Diamond <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> | 180 | 4 |
| Obsidian <img src="../obrazky/ikony/obsidian.png" alt="" data-size="line"> | 225 | 5, and it **survives explosions** |

**How to get one:** place a normal chest <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> and right click it with an **upgrade module** <img src="../obrazky/ikony/nx_chest_upgrade_copper.png" alt="" data-size="line">. Whatever was inside stays inside. You always go up one level at a time (Copper <img src="../obrazky/ikony/copper_ingot.png" alt="" data-size="line"> → Iron <img src="../obrazky/ikony/iron_ingot.png" alt="" data-size="line"> → Gold <img src="../obrazky/ikony/gold_ingot.png" alt="" data-size="line"> → Diamond <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> → Obsidian <img src="../obrazky/ikony/obsidian.png" alt="" data-size="line">). A double chest can't be upgraded, split it first.

| | |
|---|---|
| **Copper**<br>![Copper](../obrazky/recepty/chest_upgrade_copper.png) | **Iron**<br>![Iron](../obrazky/recepty/chest_upgrade_iron.png) |
| **Gold**<br>![Gold](../obrazky/recepty/chest_upgrade_gold.png) | **Diamond**<br>![Diamond](../obrazky/recepty/chest_upgrade_diamond.png) |
| **Obsidian**<br>![Obsidian](../obrazky/recepty/chest_upgrade_obsidian.png) |  |

Every module needs a **[Magic Core](emeraldova-vybava.md#magic-core)** <img src="../obrazky/ikony/nx_magic_core.png" alt="" data-size="line">. The Obsidian one also needs a **Netherite Nugget** <img src="../obrazky/ikony/nx_netherite_nugget.png" alt="" data-size="line">. You make it from a Netherite Ingot <img src="../obrazky/ikony/netherite_ingot.png" alt="" data-size="line">, and you can turn nuggets back into an ingot:

| | |
|---|---|
| **Netherite Nugget**<br>![Netherite Nugget recipe](../obrazky/recepty/netherite_nugget.png) | **Netherite Ingot**<br>![Netherite Ingot from nuggets](../obrazky/recepty/netherite_ingot.png) |

* Several people can open it at once, and they all see the same contents.
* If you break it, **the contents drop on the ground** and you get the chest <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> back at the same level.
* **Hoppers don't work with it** <img src="../obrazky/ikony/hopper.png" alt="" data-size="line"> (they won't move anything in or out) and a comparator <img src="../obrazky/ikony/comparator.png" alt="" data-size="line"> reads 0. Use normal chests <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> for automation.
* It doesn't join with a chest <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> next to it into a double chest.
* In someone else's claim you can only open it if you're allowed to use containers.

## Brown Bess musket
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="idea" data-size="line"> *Community idea.*

A historical firearm you load in two steps (first a Powder Pouch <img src="../obrazky/ikony/nx_powder_pouch.png" alt="" data-size="line">, then a Musket Ball <img src="../obrazky/ikony/nx_musket_ball.png" alt="" data-size="line">) and fire with a right click. It deals decent damage, but the cooldown between shots is long and it wears out. In the game the items have Czech names: *Mušketa* (musket), *Prachový pytlík* (powder pouch) and *Kulička do muškety* (musket ball).

The musket also needs a **[Magic Core](emeraldova-vybava.md#magic-core)** <img src="../obrazky/ikony/nx_magic_core.png" alt="" data-size="line">.

**Recipes (crafting table):** <img src="../obrazky/ikony/crafting_table.png" alt="" data-size="line">

| | |
|---|---|
| **Musket**<br>![Musket](../obrazky/recepty/musket.png) | **Powder Pouch**<br>![Powder Pouch](../obrazky/recepty/powder_pouch.png) |
| **Musket Ball**<br>![Musket Ball](../obrazky/recepty/musket_ball.png) |  |


## Throwing Brick
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="idea" data-size="line"> *Community idea.*

An item you throw (based on a snowball <img src="../obrazky/ikony/snowball.png" alt="" data-size="line">). It deals damage, may slow the target down, and has a small chance to break a glass pane <img src="../obrazky/ikony/glass_pane.png" alt="" data-size="line"> nearby.

![Throwing Brick recipe](../obrazky/recepty/throwing_brick.png)
