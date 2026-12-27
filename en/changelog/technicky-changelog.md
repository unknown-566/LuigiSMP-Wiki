# Technical changelog

Small server changes, build by build. Big news is announced on Discord, this is the list of all the smaller things that changed.

**Version** `2.8.XXXX`: `2.8` is the server's main version, `XXXX` is the build number (each entry here = +1). Builds up to 2.8.0004b were beta (`b` at the end), from 2.8.0005 the version is released.

---

## 2.8.0016, 29 October 2026

### Changes
* **The Buyer takes about 500 more items:** flowers, leaves, grass, moss, vines, corals, amethyst crystals, sculk, Nether plants and blocks, ores mined with Silk Touch (priced by what they drop), buckets of water, lava, milk and fish, heads, elytra, music discs, pottery sherds, trim templates, chainmail and horse armor.
* **Buyer, colored items:** now that flowers and dyes have a price, the Buyer also takes colored wool, glass, terracotta, concrete, beds, candles and shulker boxes in every color.
* **Buyer, copper and concrete:** oxidized and waxed copper costs the same as plain copper, and concrete the same as concrete powder.
* **Buyer, cake:** a fixed price of $3.

### Fixes
* **Buyer, stripped wood:** the Buyer didn't take stripped logs and wood at all, even though they were supposed to have a price.

See [How to earn money](../ekonomika/jak-vydelat.md).

---

## 2.8.0015, 29 October 2026

### New
* **Orders (`/order`):** trading between players. You make an order for an item with a price per piece, the money is taken right away, and others deliver the items to you. Orders expire after 7 days.
* **Claims, attacking mobs by group:** separate settings for "Attack hostile mobs", "Attack animals" and the new "Attack pets" (tamed dogs, cats, parrots, horses and tamed wild animals). Wild bears and crocodiles count as hostile. It also applies to arrows, tridents, fishing rods and harmful potions.
* **Claims, protection from outside:** nobody can push or pull blocks into someone else's claim with a piston, let water or lava flow in, or shoot and pour things in with a dispenser. Hostile mobs don't break blocks in claims (endermen, zombies at doors, withers).

### Changes
* **Spleef or Treat:** rewards are 4× higher (1st place 120, 2nd 60, 3rd 32, everyone else 12 Candies).
* **Pumpkin Infection:** the bossbar shows player counts only in your language, and doesn't overwrite the instructions during a Swap.
* **Claims:** the "Mobs" flag also blocks slimes, ghasts, phantoms and wild bears and crocodiles.

### Fixes
* **Claims, chests:** they could be opened from across the claim border. Now it matters where the chest is.
* **Claims, menus:** a visitor in someone else's claim couldn't open `/profile`, VIP workstations or any other menu.
* **Claims, doors:** copper and pale oak doors, trapdoors and gates weren't protected.
* **Claims, entities:** boats and minecarts could be broken; boats, minecarts, armor stands, paintings and item frames could be placed; paintings could be knocked down with an arrow or explosion; gear could be taken off armor stands; and farmland could be trampled.
* **Claims, PvP:** in a claim with PvP on, you couldn't hit players unless attacking entities was allowed too.

See [Claims](../hrani/claimy.md), [How to earn money](../ekonomika/jak-vydelat.md) and [Halloween minigames](../halloween/minihry.md).

---

## 2.8.0014, 26 October 2026

### New
* **VIP, custom name color:** in `/profile` > Cosmetics > Name color you can enter your own hex (for example `#FF8800`) on top of the 11 colors.
* **VIP, name color on the nameplate:** the color you pick also shows above your head, on the name in the nameplate.
* **VIP, `/rtp`:** a 30 s cooldown instead of 60.
* **VIP, sneak peeks:** VIPs see upcoming updates before everyone else.
* **NPC at spawn:** clicking the "Podpoř nás zde!" (Support us here!) link opens `/vip`.
* **Wiki:** a new [VIP](../vip/vyhody.md) page with all the perks.

### Fixes
* **VIP, name color:** the color you picked didn't show and the animated pink name stayed instead. The same went for the ∞ badge of lifetime VIP.

See [VIP](../vip/vyhody.md) and [Nameplates](../zabava/nameplaty.md).

---

## 2.8.0013, 25 October 2026

### New
* **Cosmetics, Size:** in `/profile` > Cosmetics you can be smaller (0.85×) or bigger (1.1×), $60,000 each. Normal size is free.
* **Settings, HD screen colours:** in `/settings` you turn on or off a resource pack that gives screens more colors.
* **Settings, No phantoms:** in `/settings` you can turn phantoms off. They then don't spawn because of you, even if you haven't slept for a long time.

### Fixes
* **Claims:** blocking interaction with blocks now also covers buttons, levers, bells and similar blocks, both with an empty hand and with an item. Before, you could click anything with an item in your hand, and an empty hand told you that building wasn't allowed.
* **Cosmetics, the Notes trail:** it shows again.

See [Profile](../hrani/profil.md), [What to spend it on](../ekonomika/za-co-utracet.md), [Settings](../zaciname/nastaveni.md) and [Claims](../hrani/claimy.md).

---

## 2.8.0012, 18 October 2026

### New
* **VIP, Workstations:** in `/profile` (or `/workstations`) a crafting table, anvil, grindstone, smithing table, stonecutter, loom, cartography table, enchanting table, ender chest, furnace, blast furnace, smoker and brewing stand anywhere in the SMP worlds. When you close the window, everything goes back to your inventory.

### Changes
* **Pumpkin Infection, Decoy:** lasts until the end of the game, only a hunter's hit destroys it. Up to 3 alive at once.
* **Pumpkin Infection, Swap:** the camera moves high above you, you pick a decoy with the scroll wheel and right click to move to it. Meanwhile your body stays where it is and a hunter can catch you. Left click or 15 s cancels it.
* **Pumpkin Infection:** hiders can't take their leggings off. Damage indicators are turned off during the game.
* **Spleef or Treat and Pumpkin Infection:** soul sand doesn't slow you down.

See [Halloween minigames](../halloween/minihry.md) and [Profile](../hrani/profil.md).

---

## 2.8.0011, 14 October 2026

### New
* **Color Fury, new twists:** Flash (the color shows for only half a second), Delay (the color comes halfway through the countdown), False alarm (the color changes halfway), Confusing color (the name is written in another color, the word counts) and Foreign language (the name is in a foreign language, the text color counts).
* **Pumpkin Infection:** the hunter has a red beam above them from the start of the hunt.

### Changes
* **Color Fury:** twists come more often in higher rounds, and from round 10 several at once.
* **Pumpkin Infection:** rewards are about 4× higher (surviving 1 per 6 s up to 120, winning +120, a catch +20, an active hunter +20, first hunter +40). The player radar in Xaero's Minimap is turned off during the game.
* **Pumpkin Hunt:** the glowing golden pumpkin gives 4 points (was 3).

See [Halloween minigames](../halloween/minihry.md).

---

## 2.8.0010, 12 October 2026

### New
* **Pumpkin Infection, Swap** (2×, replaces the Smoke Bomb): after standing still for 7 s it moves you to your decoy. Moving cancels it and you keep the use.
* **Pumpkin Infection:** hiders wear leggings with Swift Sneak III and see each other glow (hunters don't see it).
* **`/plates`:** the Halloween nameplate (you buy it in the Halloween shop).

### Changes
* **Pumpkin Infection:** the border starts closing in after 4 minutes of the hunt (was 7). A decoy is a figure with your skin, and when it glows it has the same outline as a player. Scream lights up decoys too.
* **Color Fury:** the tiles that won't hold during the "Vanishing tiles" twist are matte (terracotta). The bonus for every 10 rounds is +2 Candies (was +5).
* **Jukebox Collection:** the Trick or Treat disc counts towards it too.

See [Halloween minigames](../halloween/minihry.md).

---

## 2.8.0009, 11 October 2026

### New
* **Halloween 2026** (11 October to 2 November): a Halloween lobby with an NPC at spawn, a pumpkin hunt, Candies, 3 stalls and 5 minigames. When you first join, you get a book about the event and 25 Candies in `/mail` (claim them in the Halloween lobby). Finding all the pumpkins sends the **Trick or Treat** music disc to `/mail`. See [Event overview](../halloween/prehled.md).

### Changes
* **Halloween worlds:** no graves are made. You can only sit (on players too) in the Halloween lobby.

---

## 2.8.0008, 3 October 2026

### Changes
* **Chat output has one look:** `/baltop`, `/pttop`, `/pt`, `/balance`, `/vip`, `/quests`, `/value` and the changelog. A colored stripe by topic, the top 3 in medal colors, and your own rank at the bottom.
* **`/baltop` and `/pttop`:** 10 players per page and clickable arrows to the next page. `/pt` also shows your rank.
* **Sending money from `/profile`:** you enter the amount in a window instead of in chat.
* **Sending money:** the smallest amount is $1.
* **Animals** take knockback like vanilla animals. Crocodiles take less, they're heavy.

### Fixes
* **Sending money from `/profile`** said "Hráč <none> není online" (Player <none> is not online) and the money wasn't sent.
* **WIT** (info about the block you're looking at) turned on after changing dimensions or joining, even if it was off in `/settings`.

---
## 2.8.0007, 2 October 2026

### New
* **Cheese:** smelt a milk bucket in a furnace or smoker. The empty bucket stays in the furnace. Cheese gives 5 hunger points, and you can feed and tame rats with it. The **Say Cheese** advancement. See [Animals](../custom-mobove/zvirata.md).

### Changes
* **Animals:** they appear less often. Bears and squirrels no longer live on plains and meadows. See [Animals](../custom-mobove/zvirata.md).

### Fixes
* **Tamed animals** turned into a dog with the animal's name when you came back to them. Now they have the right model, and ones that were already broken get repaired too.
* **Pets** couldn't be told to sit with a stick or saddled after you came back.
* **Mud crab:** after burying itself in sand it had the red crab's model on top of itself.
* **Cuban crocodile:** catching a player in its jaws.

---
## 2.8.0006, 1 October 2026

### Changes
* **Buyer:** the price no longer shows in item descriptions (it caused ghost items in the inventory). `/value` and the sell menu show the price.

### Fixes
* **Animals didn't spawn at all.** Now they appear around players day and night (fireflies only at night), and they're rare. Bears and squirrels only live in forests, taiga and hills, not on plains. An animal only appears in a chunk with at most one other mob.

---

## 2.8.0005, 1 October 2026

### New
* **Economy:** $50 for every hour you play (AFK doesn't count), automatic AFK after 5 minutes of inactivity, **daily quests** (`/quests`, 3 a day, the same quest at the earliest after 7 days) and money for vanilla advancements ($25 / $60 / $150 depending on the frame, earlier ones are paid out at once). See [Economy and money](../ekonomika/jak-vydelat.md).
* **The Buyer at spawn** (`/buyer`): sell items for money. Crafted items are priced by their cheapest recipe, the daily limit is $150 per kind (at least 16, at most 512 pieces), and above the limit you get 10 % of the price. The price shows right in the item description, and `/value` shows the price and what's left of the limit.
* **`/profile`** (`/profil`): a menu with everything you can do on the SMP. See [Profile](../hrani/profil.md).
* **Upgrades:** an extra home ($750 +$250), claim ($2,500 +$1,500) and chunk ($250 +$50), each one costs more. `/home` shows how many homes come from your role and how many you bought.
* **Insurance** ($500): on your next death on the SMP it returns you to spawn with your items and XP.
* **Public warps** (`/warp`, $100 a day, up to 60 days, 3 per player): a ball of particles and a countdown at the spot, and anyone can extend it.
* **Cosmetics:** 10 walking trails ($4,000 to $10,000). See [What to spend it on](../ekonomika/za-co-utracet.md).
* **Custom mobs, animals:** bears, pandas, crocodiles, rats, squirrels, ducks, crabs and fireflies. You can tame them, and ride bears and crocodiles. Plus 4 new advancements. See [Animals](../custom-mobove/zvirata.md).

### Changes
* **`/vip`:** supporters see their subscription status (how many months, since when, next payment).
* **Performance:** server settings and scripts adjusted because of lag with more players online.

### Fixes
* **`/back`:** the $300 wasn't being taken. Now you pay after the countdown, when the teleport really happens.
* **Creators:** a live YouTube stream was falsely "ended" at the next check even though it was still running.

---

## 2.8.0004b, 27 September 2026

### New
* **Creators, Kick:** a live stream on Kick is announced in the game and on Discord, with a green **● LIVE** after the name.
* **Creators on the website:** a creator's profile on the website updates itself (channels, followers, live now, LuigiSMP videos with views and length, stream recordings from YouTube, Twitch and Kick). Live status and videos within ~3 minutes, followers and views once an hour.
* **`/creator desc <text>`:** a creator's description on the website (up to 120 characters).

### Changes
* **Creators:** only a video or stream with **LuigiSMP** in its title, description or tags is announced ("Luigi SMP" and "#luigismp" work too). A video without the word is checked for another 24 h, and a stream is announced as soon as the word appears in its title.

### Fixes
* **Spawn:** a block placed in the protected zone disappeared from your hand. Now it stays there.

---

## 2.8.0003b, 26 September 2026

### New
* **Creators.** Selected players with YouTube or Twitch get announcements about new videos and live streams in the game and on Discord (title, description, thumbnail, button). If you weren't online, you see a running stream and the newest video (up to 7 days old) when you join, at most 3 announcements. The Discord message about a stream updates every ~3 minutes (viewers, title, game) and shows the length and peak viewers when it ends.
* **● LIVE after the name** in chat and TAB while streaming: red for YouTube, purple for Twitch.

### Changes
* **Claims:** `/claim tp` and `/claim setspawn` are VIP only. `/vip` lists it among the perks.
* **Claims, teleporting from `/claim list`:** goes to the `/claim setspawn` spot if one is set.

### Fixes
* **Claims:** the Teleport button in `/claim list` teleported you even without permission.
* **Rock Bottom, mobs:** the health by role and zone from 2.8.0002b wasn't applied (the elite spider still had 8 HP). Now it is.
* **Chat:** the suffix color no longer spills into the message.

---

## 2.8.0002b, 26 September 2026

### Changes
* **Rock Bottom, mobs:** health and hit strength depend on the mob's role and zone instead of the ore tier. Roles in zone 1: grunt 12 HP / 2.5, shooter 9–10 / 2, trap and poison 10 / 1.5, healer 12 / 2, **Goblin Assassin 11 / 4** (fast, fragile), **Goblin Warrior 24 / 3.5** (tank), elites 36–40 / 4.5. Zones: health ×1.0 / 1.5 / 2.1 / 2.8, hit ×1.0 / 1.2 / 1.45 / 1.7. The Assassin has less health than the Warrior in every zone, and elites are the strongest.
* **Rock Bottom, swords:** damage 4, 4.5, 5, 6, 6.5, 7, 8 (tiers 1–7). The gold sword used to deal only 4 and was weaker than the iron one. Swords are swapped by themselves and keep their tier.
* **Rock Bottom:** item frames and paintings can't be broken, and you can't take an item out of a frame, put one in or rotate it.
* **Upgraded chests:** the line "Polož a klikni pro otevření" (Place and click to open) is gone from the description.

### Fixes
* **Upgraded chests:** the contents were lost after closing. Now they save properly. Upgrading with a module uses the module up.
* **Rock Bottom, the "Money earned" leaderboard:** interest counts too (it used to be only sales to the Banker).

---

## 2.8.0001b, 26 September 2026

### New
* **Upgraded chests 2.0.** Capacity in pages of 45 slots: Copper 45, Iron 90, Gold 135, Diamond 180, Obsidian 225. The upgrade module recipes are on. Several players can open a chest at once. Hoppers don't work with them, and they don't join with a chest next to them into a double chest.
* **`/pttop`**: top 10 players by playtime + your rank.
* **Settings → Items on signs.** Shift + right click a sign to place the item from your hand. Off by default.
* **Rock Bottom, `/mp`:** a new line "Time in Rock Bottom" and a leaderboard by time in the Top 10.

### Changes
* **Rock Bottom, mining:** ore crumbs when you mine, sparks for tier 6–9 ores, 4 sound variants (3 for rare ores), and a mining streak in the action bar from 3 (yellow from 10, gold from 25) with milestones at 10, 25 and 50. A regenerated ore sparkles.
* **Rock Bottom, menus:** sounds for opening, buying and selling. A sale has 1–6 clinks depending on the amount, and the amount shows in the action bar afterwards.
* **Rock Bottom, mobs:** they spawn in groups 9–15 blocks from the player, more often behind your back, depending on how much you mine. Types are mixed within a group. Mobs at rarer ores have more health.
* **Description of upgraded chests:** capacity by the new numbers.

### Fixes
* **Rock Bottom, full inventory:** gacha wins, Abilities, boss rewards and things from the Smuggler that don't fit go to `/mail`. Ore and mob drops fall at your feet. Such items used to be lost.
* **Claims:** a trusted player who can build but not break can no longer break blocks or fill buckets.
* **Musket:** you can put it in an item frame (it used to fire).
* **Easter eggs:** clicking another egg no longer says you already have it.
