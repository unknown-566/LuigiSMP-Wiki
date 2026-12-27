# Rock Bottom, leaderboard and party

## Leaderboard

```
/miningtop
```
A permanent leaderboard (it never resets) by rebirths, total money earned, ore mined and mobs killed.

## Party

```
/miningparty
```
A group of up to **5 players**. You don't share money or oxygen, everyone mines for themselves, but a party gives you two advantages:

* **Oxygen buddy**: when a party member is within 15 blocks of you, you use the best oxygen saving (the *Oxygen Efficiency* upgrade) in the whole party. Capacity isn't shared.
* **Echo**: an artifact with Echo sends part of your charges to party members within 15 blocks, see [Artifacts](artefakty.md).

The `/miningparty` menu shows the members, whether the boss arena is free, and the state of Ore Rush.

| Command | What it does |
|---|---|
| `/miningparty invite <player>` | Invites an online player (leader only, the first invite creates the party). The invite lasts **60 seconds** |
| `/miningparty accept` | Accepts an invite |
| `/miningparty leave` | Leaves the party (if the leader leaves, another member takes over) |
| `/miningparty kick <name>` | Kicks a member (leader only), even one who is offline |
| `/miningparty list` | Lists the members, including offline ones |

Tab completes these commands. The party breaks up when the leader has been offline for more than 20 minutes.

**The boss has its own party.** You enter the boss arena through `/mboss` (`/mboss invite <player>`, up to 4 players). The `/miningparty` party doesn't start the boss, see [Combat and events](boj-a-eventy.md).
