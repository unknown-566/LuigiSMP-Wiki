# Technical changelog

Small server changes, build by build. Big news is announced on Discord, this is the list of all the smaller things that changed.

**Version** `2.8.XXXX`: `2.8` is the server's main version, `XXXX` is the build number (each entry here = +1). Builds up to 2.8.0004b were beta (`b` at the end), from 2.8.0005 the version is released. Since update 2.9b the main version is `2.9b`, with builds counted from `2.9b.0001`.

---

## 2.9b.0001, 29 December 2026

### New
* **Winter snow:** in winter it stays on the ground and slowly builds up, and it melts by itself afterwards. It doesn't build up in claims until the owner turns it on in `/claim settings` under Winter snow.
* **Backpacks:** the item description shows what's inside and how much of it.
* **Dragons:** you can have up to 5 of each kind. `/mcpets` shows their names and stars.
* **Dragons, defense:** an adult dragon fights back when something attacks it. It also helps you against mobs and guards you while you're AFK.
* **Dragons, behavior:** when they're out they look around, wander near you, beg for food and greet other dragons.
* **Server chat** counts towards your Discord level if your account is linked.
* **`/profile`:** your head shows the current season and when it ends. The pause menu (Esc) has a **Profile** button with shortcuts.
* **`/wiki`:** a link to this wiki in your language.
* **VIP:** each workstation has its own command, for example `/crafting` or `/enderchest`.
* **The server list and tab** have a new look.

### Changes
* **Dragon armor** is as strong as netherite: it has knockback resistance, takes enchantments well and doesn't burn.
* **Dragon compass** shatters when you reach a cave of its kind that has an egg.
* **Dragon spells** aim at their target and the kinds are balanced against each other. Water and Night attack much faster.
* **Dragon XP:** a dragon also gets it for a mob it hit and you finished off.
* **`/rtp`** finds a place several times faster.
* **Mail:** the Claim all button is at the top of the list.
* **Jukebox Collection** <img src="../obrazky/ikony/jukebox.png" alt="" data-size="line"> also counts the Blossoming disc <img src="../obrazky/ikony/nx_blossoming_disc.png" alt="" data-size="line">.
* **Starry Sky nameplate:** you no longer need the Trick or Treat disc <img src="../obrazky/ikony/nx_trick_or_treat_disc.png" alt="" data-size="line">, because you could only get it at Halloween.

### Fixes
* **`/rtp`** sometimes put you in a cave.
* **Dragons** suffocated in blocks and sometimes played the walking animation in the air.
* **Disconnecting on a dragon:** you could fall when you came back, now the dragon puts you back in the saddle.
* **String** <img src="../obrazky/ikony/string.png" alt="" data-size="line"> was invisible and tripwire traps didn't go off.
* **Dragon compasses** didn't show up in the recipe book.

See [Dragons](../custom-mobove/draci.md), [Dragon armor](../custom-mobove/draci-zbroj.md), [Seasons](../itemy-a-mechaniky/rocni-obdobi.md), [Claims](../hrani/claimy.md), [Backpacks](../itemy-a-mechaniky/batohy.md), [Profile](../hrani/profil.md), [Activity rewards](../zaciname/odmeny-za-aktivitu.md) and [VIP](../vip/vyhody.md).

---

## 2.9b, 27 December 2026

### New
* **Dragons:** eight kinds of dragon caves are hidden in the overworld, each with an egg inside. Raise your dragon on golden apples <img src="../obrazky/ikony/golden_apple.png" alt="" data-size="line"> and fly on it. It has its own spell and can reach five stars. Compasses lead to the caves, one for each kind.
* **Dragon armor:** eight sets made from the scales a dragon sheds with every new star. Wearing a full set gives you a power that depends on the kind of dragon.
* **Blossoming disc** <img src="../obrazky/ikony/nx_blossoming_disc.png" alt="" data-size="line">: made from any vanilla music disc <img src="../obrazky/ikony/music_disc_cat.png" alt="" data-size="line"> and one scale from each of the eight dragons. Music by [MongooseOST](https://www.youtube.com/watch?v=zx6aolRAumo).
* **Seasons:** spring, summer, autumn and winter, 21 days each. They change the color of grass and leaves, crop growth, what the Buyer pays and the weather. `/season` shows the current one, `/season crops` shows how fast crops grow.
* **Scythe:** harvests and replants a field, from 3x3 up to 7x7, and right-clicking spins it around you. You can craft it in seven materials.
* **Hammer:** mines 3x3, also in seven materials.
* **Enchantments for the scythe and hammer:** Swath, Swift, Honed, Momentum, Delve and Searing. You get them from the enchanting table <img src="../obrazky/ikony/enchanting_table.png" alt="" data-size="line"> and from librarians.
* **Backpacks:** three sizes with 27, 36 and 54 slots.
* **Item Speedrun (`/isr`):** a wheel picks an item and you race to get it in a fresh world, alone or against another player. Winning a versus match pays $250.
* **Cosmetics:** `/profile` > Cosmetics has 6 auras, 5 arrow <img src="../obrazky/ikony/arrow.png" alt="" data-size="line"> trails and 6 kill effects.
* **Mail, Claim all:** a button in your mail, or `/mail claimall`, claims every reward for the world you're in at once.
* **Skipping the night:** when someone goes to sleep, the night is skipped after 15 seconds. If you're against it, click [Do not skip] in chat or type `/noc`.
* **Starter tasks (`/checklist`):** five tasks for players with less than 10 hours of playtime, worth $1,600 in total.
* **Advancements:** new ones for the scythe, hammer, backpacks, dragon compasses, dragons and dragon armor.

### Changes
* **Resource pack:** the season colors are a second required resource pack, it downloads by itself.
* **VIP:** unlimited rerolls in Item Speedrun, everyone else has 5 per run.

See [Dragons](../custom-mobove/draci.md), [Dragon armor](../custom-mobove/draci-zbroj.md), [Seasons](../itemy-a-mechaniky/rocni-obdobi.md), [Scythe and hammer](../itemy-a-mechaniky/kosa-a-kladivo.md), [Backpacks](../itemy-a-mechaniky/batohy.md), [Item Speedrun](../zabava/item-speedrun.md), [Skipping the night](../hrani/preskoceni-noci.md), [Mail](../hrani/posta.md), [How to earn money](../ekonomika/jak-vydelat.md) and [What to spend it on](../ekonomika/za-co-utracet.md).

---

## 2.8.0017, 27 December 2026

### New
* **Kitchen:** cooking in a pot, a cutting board, tomatoes, cabbage, onions and plenty of new food and drinks. You can also place the drinks on a block.
* **Advent calendar (`/advent`):** one reward for every day in December.
* **Mail, archive:** tidy up messages you've read with the small square to the right of each one.
* **Claims:** a new claim comes with a home of the same name, if you have a free one.
* **Homes:** new icons, Pizza <img src="../obrazky/ikony/nx_pizza.png" alt="" data-size="line"> and Fox.
* **Settings, Double Jump:** VIPs can also turn it on and off in `/settings`.

### Changes
* **Private messages (`/msg`, `/tell`, `/w`):** they have a new look. Click the name to reply. If the player is AFK, you'll be told.
* **Discord:** when someone replies on Discord, chat shows which message they're replying to.
* **Insurance:** when it saves you, it tells you the coordinates and offers `/back`.
* **Small foods** take half as long to eat.
* **Advancements:** they have English names and descriptions.
* **Autoplacer:** it can place another autoplacer.
* **TNT, carpets and rails** <img src="../obrazky/ikony/tnt.png" alt="" data-size="line"> can be duplicated with pistons <img src="../obrazky/ikony/piston.png" alt="" data-size="line">.

### Fixes
* **Autoplacer:** it placed torches <img src="../obrazky/ikony/torch.png" alt="" data-size="line">, flowers and cacti <img src="../obrazky/ikony/cactus.png" alt="" data-size="line"> where they can't stand.
* **Teleports:** you could start several countdowns at once and spam `/tpa`. Every accepted `/tpa` also came with a message that the teleport was cancelled.
* **Claims:** expanding with `/claim` counted the chunk limit from one claim only, now it's all of them together.
* **Double Jump:** it cancelled damage from every fall, now only after a jump. You also jump in the direction you're looking.
* **AFK:** the message sometimes came twice.
* **Settings, My nameplate:** the button did nothing.
* **Spawn:** farmland could be trampled by jumping on it.

See [Kitchen](../itemy-a-mechaniky/kuchyne.md), [Mail](../hrani/posta.md), [Claims](../hrani/claimy.md), [Settings](../zaciname/nastaveni.md), [Advent calendar](../zabava/advent.md) and [Nameplates](../zabava/nameplaty.md).

---

## 2.8.0016, 29 October 2026

### Changes
* **The Buyer takes about 500 more items:** flowers <img src="../obrazky/ikony/poppy.png" alt="" data-size="line">, leaves, grass, moss, vines, corals, amethyst crystals, sculk, Nether plants and blocks, ores mined with Silk Touch (priced by what they drop), buckets <img src="../obrazky/ikony/bucket.png" alt="" data-size="line"> of water, lava, milk and fish, heads <img src="../obrazky/ikony/skeleton_skull.png" alt="" data-size="line">, elytra <img src="../obrazky/ikony/elytra.png" alt="" data-size="line">, music discs <img src="../obrazky/ikony/music_disc_cat.png" alt="" data-size="line">, pottery sherds, trim templates, chainmail <img src="../obrazky/ikony/chainmail_chestplate.png" alt="" data-size="line"> and horse armor.
* **Buyer, colored items:** now that flowers and dyes have a price, the Buyer also takes colored wool <img src="../obrazky/ikony/white_wool.png" alt="" data-size="line">, glass <img src="../obrazky/ikony/glass.png" alt="" data-size="line">, terracotta <img src="../obrazky/ikony/terracotta.png" alt="" data-size="line">, concrete <img src="../obrazky/ikony/white_concrete.png" alt="" data-size="line">, beds <img src="../obrazky/ikony/red_bed.png" alt="" data-size="line">, candles <img src="../obrazky/ikony/candle.png" alt="" data-size="line"> and shulker boxes <img src="../obrazky/ikony/shulker_box.png" alt="" data-size="line"> in every color.
* **Buyer, copper and concrete:** oxidized and waxed copper costs the same as plain copper, and concrete <img src="../obrazky/ikony/white_concrete.png" alt="" data-size="line"> the same as concrete powder.
* **Buyer, cake:** <img src="../obrazky/ikony/cake.png" alt="" data-size="line"> a fixed price of $3.

### Fixes
* **Buyer, stripped wood:** the Buyer didn't take stripped logs and wood at all, even though they were supposed to have a price.

See [How to earn money](../ekonomika/jak-vydelat.md).

---

## 2.8.0015, 29 October 2026

### New
* **Orders (`/order`):** trading between players. You make an order for an item with a price per piece, the money is taken right away, and others deliver the items to you. Orders expire after 7 days.
* **Claims, attacking mobs by group:** separate settings for "Attack hostile mobs", "Attack animals" and the new "Attack pets" (tamed dogs, cats, parrots, horses and tamed wild animals). Wild bears and crocodiles count as hostile. It also applies to arrows <img src="../obrazky/ikony/arrow.png" alt="" data-size="line">, tridents <img src="../obrazky/ikony/trident.png" alt="" data-size="line">, fishing rods <img src="../obrazky/ikony/fishing_rod.png" alt="" data-size="line"> and harmful potions <img src="../obrazky/ikony/potion.png" alt="" data-size="line">.
* **Claims, protection from outside:** nobody can push or pull blocks into someone else's claim with a piston <img src="../obrazky/ikony/piston.png" alt="" data-size="line">, let water or lava flow in, or shoot and pour things in with a dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">. Hostile mobs don't break blocks in claims (endermen, zombies at doors <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, withers).

### Changes
* **Spleef or Treat:** rewards are 4× higher (1st place 120, 2nd 60, 3rd 32, everyone else 12 Candies).
* **Pumpkin Infection:** the bossbar shows player counts only in your language, and doesn't overwrite the instructions during a Swap.
* **Claims:** the "Mobs" flag also blocks slimes, ghasts, phantoms and wild bears and crocodiles.

### Fixes
* **Claims, chests:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> they could be opened from across the claim border. Now it matters where the chest is.
* **Claims, menus:** a visitor in someone else's claim couldn't open `/profile`, VIP workstations or any other menu.
* **Claims, doors:** <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line"> copper and pale oak doors, trapdoors <img src="../obrazky/ikony/oak_trapdoor.png" alt="" data-size="line"> and gates <img src="../obrazky/ikony/oak_fence_gate.png" alt="" data-size="line"> weren't protected.
* **Claims, entities:** boats <img src="../obrazky/ikony/oak_boat.png" alt="" data-size="line"> and minecarts <img src="../obrazky/ikony/minecart.png" alt="" data-size="line"> could be broken; boats, minecarts, armor stands <img src="../obrazky/ikony/armor_stand.png" alt="" data-size="line">, paintings <img src="../obrazky/ikony/painting.png" alt="" data-size="line"> and item frames <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line"> could be placed; paintings could be knocked down with an arrow <img src="../obrazky/ikony/arrow.png" alt="" data-size="line"> or explosion; gear could be taken off armor stands; and farmland could be trampled.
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
* **Claims:** blocking interaction with blocks now also covers buttons <img src="../obrazky/ikony/stone_button.png" alt="" data-size="line">, levers <img src="../obrazky/ikony/lever.png" alt="" data-size="line">, bells <img src="../obrazky/ikony/bell.png" alt="" data-size="line"> and similar blocks, both with an empty hand and with an item. Before, you could click anything with an item in your hand, and an empty hand told you that building wasn't allowed.
* **Cosmetics, the Notes trail:** it shows again.

See [Profile](../hrani/profil.md), [What to spend it on](../ekonomika/za-co-utracet.md), [Settings](../zaciname/nastaveni.md) and [Claims](../hrani/claimy.md).

---

## 2.8.0012, 18 October 2026

### New
* **VIP, Workstations:** in `/profile` (or `/workstations`) a crafting table <img src="../obrazky/ikony/crafting_table.png" alt="" data-size="line">, anvil <img src="../obrazky/ikony/anvil.png" alt="" data-size="line">, grindstone <img src="../obrazky/ikony/grindstone.png" alt="" data-size="line">, smithing table <img src="../obrazky/ikony/smithing_table.png" alt="" data-size="line">, stonecutter <img src="../obrazky/ikony/stonecutter.png" alt="" data-size="line">, loom <img src="../obrazky/ikony/loom.png" alt="" data-size="line">, cartography table <img src="../obrazky/ikony/cartography_table.png" alt="" data-size="line">, enchanting table <img src="../obrazky/ikony/enchanting_table.png" alt="" data-size="line">, ender chest <img src="../obrazky/ikony/ender_chest.png" alt="" data-size="line">, furnace <img src="../obrazky/ikony/furnace.png" alt="" data-size="line">, blast furnace <img src="../obrazky/ikony/blast_furnace.png" alt="" data-size="line">, smoker <img src="../obrazky/ikony/smoker.png" alt="" data-size="line"> and brewing stand <img src="../obrazky/ikony/brewing_stand.png" alt="" data-size="line"> anywhere in the SMP worlds. When you close the window, everything goes back to your inventory.

### Changes
* **Pumpkin Infection, Decoy:** lasts until the end of the game, only a hunter's hit destroys it. Up to 3 alive at once.
* **Pumpkin Infection, Swap:** the camera moves high above you, you pick a decoy with the scroll wheel and right click to move to it. Meanwhile your body stays where it is and a hunter can catch you. Left click or 15 s cancels it.
* **Pumpkin Infection:** hiders can't take their leggings off. Damage indicators are turned off during the game.
* **Spleef or Treat and Pumpkin Infection:** soul sand <img src="../obrazky/ikony/soul_sand.png" alt="" data-size="line"> doesn't slow you down.

See [Halloween minigames](../halloween/minihry.md) and [Profile](../hrani/profil.md).

---

## 2.8.0011, 14 October 2026

### New
* **Color Fury, new twists:** Flash (the color shows for only half a second), Delay (the color comes halfway through the countdown), False alarm (the color changes halfway), Confusing color (the name is written in another color, the word counts) and Foreign language (the name is in a foreign language, the text color counts).
* **Pumpkin Infection:** the hunter has a red beam above them from the start of the hunt.

### Changes
* **Color Fury:** twists come more often in higher rounds, and from round 10 several at once.
* **Pumpkin Infection:** rewards are about 4× higher (surviving 1 per 6 s up to 120, winning +120, a catch +20, an active hunter +20, first hunter +40). The player radar in Xaero's Minimap is turned off during the game.
* **Pumpkin Hunt:** <img src="../obrazky/ikony/carved_pumpkin.png" alt="" data-size="line"> the glowing golden pumpkin gives 4 points (was 3).

See [Halloween minigames](../halloween/minihry.md).

---

## 2.8.0010, 12 October 2026

### New
* **Pumpkin Infection, Swap** (2×, replaces the Smoke Bomb): after standing still for 7 s it moves you to your decoy. Moving cancels it and you keep the use.
* **Pumpkin Infection:** hiders wear leggings with Swift Sneak III and see each other glow (hunters don't see it).
* **`/plates`:** the Halloween nameplate (you buy it in the Halloween shop).

### Changes
* **Pumpkin Infection:** the border starts closing in after 4 minutes of the hunt (was 7). A decoy is a figure with your skin, and when it glows it has the same outline as a player. Scream lights up decoys too.
* **Color Fury:** the tiles that won't hold during the "Vanishing tiles" twist are matte (terracotta <img src="../obrazky/ikony/terracotta.png" alt="" data-size="line">). The bonus for every 10 rounds is +2 Candies (was +5).
* **Jukebox Collection:** <img src="../obrazky/ikony/jukebox.png" alt="" data-size="line"> the Trick or Treat <img src="../obrazky/ikony/nx_trick_or_treat_disc.png" alt="" data-size="line"> disc counts towards it too.

See [Halloween minigames](../halloween/minihry.md).

---

## 2.8.0009, 11 October 2026

### New
* **Halloween 2026** (11 October to 2 November): a Halloween lobby with an NPC at spawn, a pumpkin <img src="../obrazky/ikony/carved_pumpkin.png" alt="" data-size="line"> hunt, Candies, 3 stalls and 5 minigames. When you first join, you get a book <img src="../obrazky/ikony/written_book.png" alt="" data-size="line"> about the event and 25 Candies in `/mail` (claim them in the Halloween lobby). Finding all the pumpkins sends the **Trick or Treat** <img src="../obrazky/ikony/nx_trick_or_treat_disc.png" alt="" data-size="line"> music disc to `/mail`. See [Event overview](../halloween/prehled.md).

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
* **Cheese:** <img src="../obrazky/ikony/nx_cheese.png" alt="" data-size="line"> smelt a milk bucket <img src="../obrazky/ikony/milk_bucket.png" alt="" data-size="line"> in a furnace <img src="../obrazky/ikony/furnace.png" alt="" data-size="line"> or smoker <img src="../obrazky/ikony/smoker.png" alt="" data-size="line">. The empty bucket <img src="../obrazky/ikony/bucket.png" alt="" data-size="line"> stays in the furnace. Cheese gives 5 hunger <img src="../obrazky/ikony/hud_food.png" alt="" data-size="line"> points, and you can feed and tame rats with it. The **Say Cheese** advancement. See [Animals](../custom-mobove/zvirata.md).

### Changes
* **Animals:** they appear less often. Bears and squirrels no longer live on plains and meadows. See [Animals](../custom-mobove/zvirata.md).

### Fixes
* **Tamed animals** turned into a dog with the animal's name when you came back to them. Now they have the right model, and ones that were already broken get repaired too.
* **Pets** couldn't be told to sit with a stick <img src="../obrazky/ikony/stick.png" alt="" data-size="line"> or saddled <img src="../obrazky/ikony/saddle.png" alt="" data-size="line"> after you came back.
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
* **Rock Bottom, swords:** <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line"> damage 4, 4.5, 5, 6, 6.5, 7, 8 (tiers 1–7). The gold sword used to deal only 4 and was weaker than the iron one. Swords are swapped by themselves and keep their tier.
* **Rock Bottom:** item frames <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line"> and paintings <img src="../obrazky/ikony/painting.png" alt="" data-size="line"> can't be broken, and you can't take an item out of a frame, put one in or rotate it.
* **Upgraded chests:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> the line "Polož a klikni pro otevření" (Place and click to open) is gone from the description.

### Fixes
* **Upgraded chests:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> the contents were lost after closing. Now they save properly. Upgrading with a module <img src="../obrazky/ikony/nx_chest_upgrade_copper.png" alt="" data-size="line"> uses the module up.
* **Rock Bottom, the "Money earned" leaderboard:** interest counts too (it used to be only sales to the Banker).

---

## 2.8.0001b, 26 September 2026

### New
* **Upgraded chests 2.0.** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> Capacity in pages of 45 slots: Copper <img src="../obrazky/ikony/copper_ingot.png" alt="" data-size="line"> 45, Iron <img src="../obrazky/ikony/iron_ingot.png" alt="" data-size="line"> 90, Gold <img src="../obrazky/ikony/gold_ingot.png" alt="" data-size="line"> 135, Diamond <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> 180, Obsidian <img src="../obrazky/ikony/obsidian.png" alt="" data-size="line"> 225. The upgrade module <img src="../obrazky/ikony/nx_chest_upgrade_copper.png" alt="" data-size="line"> recipes are on. Several players can open a chest at once. Hoppers <img src="../obrazky/ikony/hopper.png" alt="" data-size="line"> don't work with them, and they don't join with a chest next to them into a double chest.
* **`/pttop`**: top 10 players by playtime + your rank.
* **Settings → Items on signs.** Shift + right click a sign <img src="../obrazky/ikony/oak_sign.png" alt="" data-size="line"> to place the item from your hand. Off by default.
* **Rock Bottom, `/mp`:** a new line "Time in Rock Bottom" and a leaderboard by time in the Top 10.

### Changes
* **Rock Bottom, mining:** ore crumbs when you mine, sparks for tier 6–9 ores, 4 sound variants (3 for rare ores), and a mining streak in the action bar from 3 (yellow from 10, gold from 25) with milestones at 10, 25 and 50. A regenerated ore sparkles.
* **Rock Bottom, menus:** sounds for opening, buying and selling. A sale has 1–6 clinks depending on the amount, and the amount shows in the action bar afterwards.
* **Rock Bottom, mobs:** they spawn in groups 9–15 blocks from the player, more often behind your back, depending on how much you mine. Types are mixed within a group. Mobs at rarer ores have more health.
* **Description of upgraded chests:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> capacity by the new numbers.

### Fixes
* **Rock Bottom, full inventory:** gacha wins, Abilities, boss rewards and things from the Smuggler that don't fit go to `/mail`. Ore and mob drops fall at your feet. Such items used to be lost.
* **Claims:** a trusted player who can build but not break can no longer break blocks or fill buckets <img src="../obrazky/ikony/bucket.png" alt="" data-size="line">.
* **Musket:** <img src="../obrazky/ikony/nx_musket.png" alt="" data-size="line"> you can put it in an item frame <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line"> (it used to fire).
* **Easter eggs:** clicking another egg no longer says you already have it.
