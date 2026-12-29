# Economy and money

The SMP map has its own currency (Rock Bottom has [its own money](../rock-bottom/zaklady.md), completely separate).

| Command | What it does |
|---|---|
| `/send <player> <amount>` | Sends money to another player |
| `/balance [player]` | Balance (yours or someone else's) |
| `/balancetop [page]` | Leaderboard of the richest players |
| `/quests` | Your quests for today |
| `/buyer` | Sells items to the Buyer at spawn |
| `/value` | How much you get for the item in your hand |

It's all in the [`/profile`](../hrani/profil.md) menu too. For ways to use your money, see [What to spend it on](za-co-utracet.md).

## How to earn

### Playtime
Every **hour you play** gives you **$50**. Time spent AFK doesn't count.

If you don't move your camera, click, chat or use a command for **5 minutes**, you go AFK automatically and others see it in chat. Move and you're back.

### Daily quests (`/quests`)
Every day you get **3 quests**, each of a different type: mining, killing, fishing, crafting, food, breeding, taming, enchanting and trading with villagers. The same quest won't come back for at least 7 days. Each quest shows its reward.

- Quests only count on the SMP (overworld, Nether, End).
- Blocks you placed yourself don't count when you mine them.
- Crops (wheat <img src="../obrazky/ikony/wheat.png" alt="" data-size="line">, carrots <img src="../obrazky/ikony/carrot.png" alt="" data-size="line">, potatoes <img src="../obrazky/ikony/potato.png" alt="" data-size="line">, beetroot <img src="../obrazky/ikony/beetroot.png" alt="" data-size="line">, nether wart <img src="../obrazky/ikony/nether_wart.png" alt="" data-size="line">, cocoa <img src="../obrazky/ikony/cocoa_beans.png" alt="" data-size="line">) only count when fully grown.

### Advancements
Every vanilla advancement pays you money depending on its frame:

| Frame | Reward |
|---|---|
| normal | $25 |
| goal | $60 |
| challenge | $150 |

Advancements you finished earlier are paid out **all at once** when you first join.

### Starter tasks

If you've played for less than 10 hours, you have five one-time tasks to do. The money arrives by itself when you finish one, and `/checklist` shows how you're doing.

| Task | Reward |
|---|---|
| Set a home (`/sethome`) | $200 |
| Make a claim (`/claim`) | $200 |
| Finish a daily quest (`/quests`) | $200 |
| Sell something to the Buyer at spawn | $200 |
| Play for 1 hour, AFK doesn't count | $300 |
| Bonus for all five | $500 |

That's **$1,600** in total.

## Selling to the Buyer

The **Buyer** at spawn pays you for items. Click them (or type `/buyer` within 5 blocks), put your items in the menu, see how much you'd get, and click **Sell**. Anything the Buyer doesn't take comes back to you.

The Buyer takes almost everything you can get in survival: raw materials, blocks, plants, flowers <img src="../obrazky/ikony/poppy.png" alt="" data-size="line">, food, tools <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line">, armor <img src="../obrazky/ikony/iron_chestplate.png" alt="" data-size="line">, and rare things like elytra <img src="../obrazky/ikony/elytra.png" alt="" data-size="line"> or music discs <img src="../obrazky/ikony/music_disc_cat.png" alt="" data-size="line">.

**Prices:**
- Raw materials (ores, wood, flowers <img src="../obrazky/ikony/poppy.png" alt="" data-size="line">, farmed food...) have a fixed price. Ores mined with Silk Touch cost as much as what they would have dropped.
- Oxidized and waxed copper usually pays more than plain copper. A copper chest is $15.6, a waxed one $16.6 and an oxidized one $19.6, the other prices are in the [price list](cenik-vykupu.md).
- Concrete <img src="../obrazky/ikony/white_concrete.png" alt="" data-size="line"> pays the same as concrete powder.
- Crafted items are priced by the materials in their recipe, always the **cheapest** recipe. So you can't make money just by crafting.
- Tools <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line"> and armor <img src="../obrazky/ikony/iron_chestplate.png" alt="" data-size="line">: the more worn, the cheaper.
- The Buyer **doesn't take** named items, enchanted items, custom items, potions <img src="../obrazky/ikony/potion.png" alt="" data-size="line">, enchanted books <img src="../obrazky/ikony/enchanted_book.png" alt="" data-size="line"> or filled shulker boxes <img src="../obrazky/ikony/shulker_box.png" alt="" data-size="line">.

**To check a price**, use `/value` (item in hand), look in the sell menu, which shows what you'd get, or open the [Price list](cenik-vykupu.md) with everything in it.

**Daily limit:** for each kind of item you can sell **$150** worth per day (always at least 16 pieces, at most 512). Anything above the limit sells for only **10 %** of the price. The limit resets at midnight. `/value` tells you how much you have left.

## Orders (`/order`)

Trading between players. If you need something, you make an **order**: pick an item, how many you want and what you'll pay for each. The money is taken right away and waits in the order.

- **Selling:** `/order` lists everyone else's orders (sort them by price per item, newest, number of deliveries...). Click an order, put the items in, and you get the money immediately.
- **Buying:** `/order` > **Your orders** > **New order**. Delivered items wait for you there. You can also cancel an order, and the unused money comes back to you.
- An order expires after **7 days**.

`/orders` works the same.

## Webshop

The server also has a webshop for real-money purchases (cosmetics, VIP and so on). The link is on the server website (`/web`), and for VIP also in `/vip`. The perks are on the [VIP](../vip/vyhody.md) page.
