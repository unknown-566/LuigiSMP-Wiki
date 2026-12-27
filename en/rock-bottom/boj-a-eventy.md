# Rock Bottom, combat and events

## Mobs in the mine

The mine has its own mobs with their own models: spiders, skeletons and goblins in different variants. **PvP is completely off in Rock Bottom**, you only fight mobs, never other players. Killing a mob has a **10% chance** of giving bonus ore (the Hunting Luck upgrade adds +1 % per level).

### How the mine sends mobs

There's no timer that sends mobs to everyone at once. Instead, the mine **notices you**: every player has their own invisible **threat meter**.

1. **The meter fills up.** Each ore you mine adds **5 + 1.5 × the ore's tier** (coal <img src="../obrazky/ikony/coal_ore.png" alt="" data-size="line"> 6.5, tier 5 12.5, tier 9 18.5). It also fills slowly just because you're in the mine: **+1.2 per second**, even when you aren't mining.
2. **When it's full, a group comes.** The limit is around **100 points**, a bit different each time (80–120), so you can't count it down exactly. After a group, the meter starts again almost from zero (0–20).
3. **At least a 15 second break.** Two groups never come at you faster than that.
4. **The meter only runs during a trip**: from the first ore you mine until you're back on the surface, where it resets.

**Roughly how often that is** (if you mine one ore every ~4 seconds):

| What you mine | A group about every |
|---|---|
| nothing, just walking around the mine | ~75 s |
| tier 1 | ~32 s |
| tier 3 | ~25 s |
| tier 5 | ~21 s |
| tier 7 | ~18 s |
| tier 9 | ~15 s (the shortest break) |

### Where they come from

- **Out of the dark, not in your face.** A group appears **9–15 blocks** from you, and the mine prefers to send it **behind your back** (away from where you're looking). Only in a narrow dead end with no other room can it come closer (4–9 blocks).
- **You get a warning.** About **1.5 seconds** before they arrive, pebbles start falling from the ceiling at that spot and you hear a rustle from there. The sound tells you where they're coming from.
- **Never at the shops and spawn.** Mobs don't appear near NPCs, the Blacksmith and the Rock Bottom spawn (5 blocks).

### Group size

The size depends on the tier of the ore you **mined last**:

| Ore tier | Mobs in a group | Max mobs around you (15 blocks) |
|---|---|---|
| 1–2 | 2–4 | 8 |
| 3–4 | 3–5 | 9 |
| 5–6 | 4–6 | 10 |
| 7–8 | 5–7 | 11 |
| 9 | 6–8 | 12 |

- When there are already as many mobs around you as the table says, no other group comes until you defeat them (or run away).
- **Ambush:** with a **6 %** chance the group is **3 mobs bigger**. The cave rumbles and **AMBUSH!** shows above your hotbar.
- The whole server has at most **30** mobs in the mine at once.

### With friends

Each other player within **16 blocks** of you adds **+1 mob** to the group. But a group comes **for the whole party**: the meter of everyone nearby also drops **to half**. So four of you won't meet four times as many groups, only bigger groups a bit more often.

### Who comes

The tier of the ore you mined last puts you in one of four zones. The numbers are the chance that a given member of the group is that mob:

| Zone | Tiers | Mobs and chances |
|---|---|---|
| **Old Mine** (Starý důl) | 1–2 | Spider 40 %, Skeleton 35 %, Trapper Spider 25 % |
| **Giant Cave** (Gigantická jeskyně) | 3–4 | Poison Spider 25 %, Skeleton Archer 25 %, Skeleton Mage 20 %, Goblin Warrior 20 %, Spider 10 % |
| **Deeper Cave** (Hlubší jeskyně) | 5–6 | Goblin Assassin 25 %, Goblin Archer 25 %, Skeleton Mage 20 %, Poison Spider 15 %, Elite Spider 15 % |
| **Crystal Core** (Krystalové jádro) | 7–9 | Goblin Shaman 25 %, Goblin Warrior 20 %, Goblin Assassin 20 %, Elite Skeleton 20 %, Elite Spider 15 % |

So that it isn't always the same ones:

- **Each member of the group is drawn separately.** A mob that's already in the group has only **40 %** of its chance for the next member. That's why you usually get a mix, such as a fighter, a shooter and a mage, though two of the same can happen.
- **The mine remembers who you've met.** The three types you ran into last have only **35 %** of their chance in the next group.
- **At most one elite mob** (Elite Spider, Elite Skeleton) per group.

### How strong they are

Every mob has a role. The numbers below are for the first zone. In deeper zones they have more health and hit harder:

| Zone | Health | Hit strength |
|---|---|---|
| Old Mine | ×1.0 | ×1.0 |
| Giant Cave | ×1.5 | ×1.2 |
| Deeper Cave | ×2.1 | ×1.45 |
| Crystal Core | ×2.8 | ×1.7 |

| Mob | Role | Health (zone 1) | Hit (zone 1) | What it does |
|---|---|---|---|---|
| Spider | grunt | 12 | 2.5 | attacks up close, can lunge quickly |
| Skeleton | grunt | 12 | 2.5 | attacks up close |
| Trapper Spider | trap | 10 | 1.5 | lays traps |
| Poison Spider | poison | 10 | 1.5 | makes a poisonous area |
| Skeleton Archer | shooter | 9 | 2 | shoots a bow <img src="../obrazky/ikony/bow.png" alt="" data-size="line"> |
| Skeleton Mage | shooter | 9 | 2 | casts spells from a distance |
| Goblin Archer | shooter | 10 | 2 | shoots a bow <img src="../obrazky/ikony/bow.png" alt="" data-size="line">, throws bombs |
| Goblin Shaman | healer | 12 | 2 | heals other mobs and throws fireballs, kill it first |
| **Goblin Assassin** | killer | 11 | **4** | fast and hits the hardest, but dies easily |
| **Goblin Warrior** | tank | **24** | 3.5 | slow, takes a lot of hits |
| Elite Spider | elite | 36 | 4.5 | stomp and lunge |
| Elite Skeleton | elite | 40 | 4.5 | strong close attacks |

A mob's attacks aren't all the same: a light one deals about half the hit, a heavy one up to 1.5×. For example, a Goblin Assassin in the Crystal Core has **31 health** and usually takes about **7 HP** from you (3.5 hearts <img src="../obrazky/ikony/hud_heart.png" alt="" data-size="line">), and a Goblin Warrior there has **67 health**.

## Boss Dungeon: Tower Skeleton

```
/mboss
```
A weekly boss like in Genshin. Alone or with up to three others you face the **Tower Skeleton**, an armored skeleton warrior with a shield <img src="../obrazky/ikony/shield.png" alt="" data-size="line"> you have to break first. At low health he throws the shield away and goes into a more aggressive phase with a cursed sword.

`/mboss` (or the **Boss** button in `/mp`) opens a menu with the difficulties, the rewards, your party and a **Start** button.

### How the fight goes

1. The party leader clicks Start and everyone (you all have to be in Rock Bottom) is moved to the arena.
2. You have **10 seconds to prepare**, and `/loadout` opens right away so you can change your Ability and Ultimate.
3. The boss appears, asleep on his throne. He wakes up when you walk up to him. The bar at the top shows the time.
4. When you beat him, you get your rewards and 20 seconds later you're back where you came from. If you lose, you return after a few seconds.

After every fight, won or lost, chat shows a **summary**: how long it lasted, and for each player the damage dealt to the boss (with the share in %), skeleton kills, deaths and respawns.

In the arena you have **the same inventory as in the mine**: your sword <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line">, Abilities, Ultimates, upgrades and artifacts work the same. You can only drop food, just like in the mine.

### Skeleton waves

The boss calls **skeletons from the mine** for help. A wave comes when his health drops below **75 %, 50 % and 25 %**. On difficulties III and IV smaller waves also come regularly. The skeletons appear around the players, and on higher difficulties they're stronger and tougher.

| | Wave at a health threshold | Regular waves |
|---|---|---|
| I | 2× skeleton | no |
| II | 2× skeleton, 1× archer | no |
| III | 2× skeleton, 1× archer, 1× mage | every minute |
| IV | 2× elite skeleton, 1× mage, 1× archer | every 45 s |

Skeletons in the arena don't give ore.

### The boss's dash

While he has his shield <img src="../obrazky/ikony/shield.png" alt="" data-size="line">, the boss sometimes charges at you. Anyone in his way is hit and sent flying. A wall stops him.

### Difficulties

Each difficulty unlocks when you beat the one before it.

| | Difficulty | Boss health | Attack strength | Time | Recommended sword |
|---|---|---|---|---|---|
| I | Awakening | ×1 | ×0.5 | 4 min | T3 |
| II | Tower Warden | ×1.8 | ×0.8 | 4.5 min | T5 |
| III | Lord of Souls | ×2.8 | ×1.1 | 5 min | T6 |
| IV | Eternal Night | ×4 | ×1.4 | 6 min | T7 |

With more people the boss has more health: 2 players ×1.5, 3 players ×2, 4 players ×2.5.

### Rewards

| | Money | Artifact fragments | Refined ore | Extra |
|---|---|---|---|---|
| I | 2,000 | 2× 3★ | 4× Diamond <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> | |
| II | 5,000 | 2× 3★, 1× 4★ | 5× Emerald <img src="../obrazky/ikony/emerald.png" alt="" data-size="line"> | |
| III | 9,000 | 2× 4★ | 6× Amethyst Shard <img src="../obrazky/ikony/amethyst_shard.png" alt="" data-size="line"> | 10 % chance of a new Ability |
| IV | 15,000 | 3× 4★ | 8× Netherite Scrap <img src="../obrazky/ikony/netherite_scrap.png" alt="" data-size="line"> | 20 % chance of a new Ability |

**You get full rewards 3× a week** (resets on Monday). After that you can keep fighting, but you only get 10 % of the money.

**Bonus for your first win** on each difficulty (once ever, even past the weekly limit):

* I: 3,000 money
* II: 6,000 money and 1× 4★ fragment
* III: 12,000 money and a new Ability (if you already have them all, 2× 4★ fragment)
* IV: 25,000 money and 3× 4★ fragment

Every party member in the arena gets the rewards, even if they're dead at that moment.

### Death and respawning

When you fall, you don't lose anything and you watch the fight as a spectator. You have **15 seconds** to use `/mboss respawn` for money (1,000, then 40 % more each time). If the whole party falls or the time runs out, the boss wins. There's a one minute break between two fights.

| Command | What it does |
|---|---|
| `/mboss` | Menu: difficulties, rewards, start |
| `/mboss invite <player>` | Invites a player to the party (up to 4 players) |
| `/mboss accept` | Accepts an invite |
| `/mboss leave` | Leaves the party (if the leader does it, the party breaks up) |
| `/mboss kick <player>` | Kicks a player from the party (leader only) |
| `/mboss start <1-4>` | Starts a fight without the menu (leader only) |
| `/mboss respawn` | Buys a respawn when you fall |

## Global goals

A board near spawn with **three goals the whole server works on together**, for example "mine 7,500 ores" or "make 150 gacha pulls". Nobody can do them alone, it's about what you manage together.

```
/goals
```

### How it runs

**Every Monday** three new goals are drawn. You have **five days**: on Saturday the round closes, gets evaluated and the money is paid out. The weekend is a break, and on Monday there's a new draw.

**If you finish all three goals early**, the round is evaluated right away and three new goals are drawn, with no waiting for Saturday.

### How to get the reward

Each goal has a pot of money. To get a share, you have to meet one condition:

> **You have to contribute to all three goals.** A little to each is enough, but anyone who skips a goal completely gets nothing.

How much you get then depends on **how much of the work you did**. The more you contribute, the more you get. There's also a bonus for everyone who managed all three.

You don't have to finish a goal completely. If you reach, say, 60 % of it, 60 % of the pot is paid out, so an unfinished goal isn't wasted work.

### What counts

It depends on what was drawn: ores mined, mobs killed, refined pieces, ores sold, gacha pulls or upgrades bought. Only what you do **in Rock Bottom** and **in the current round** counts, the counters reset with Monday's draw.

`/goals` shows the current state of all three goals, how much you've added to each, an estimate of your payout, and whether you qualify for the reward yet. The money comes by itself when the round closes, even if you aren't online.
