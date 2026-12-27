# Homes and travel

All the ways to get around quickly: homes, teleporting to a player, random teleport, spawn, and going back to where you died. Public warps are in [What to spend it on](../ekonomika/za-co-utracet.md).

## Homes

Our own home system (it replaces the classic Essentials `/sethome`).

| Command | What it does |
|---|---|
| `/sethome [name]` | Saves your position as a home |
| `/homes` | Opens a list of your homes (menu) |
| `/home [name]` | Teleports you home (without a name it opens the menu) |
| `/delhome [name]` | Deletes a home |

### How many homes can I have?

It depends on how active you are on Discord. The higher your level, the more homes. The full table is in [Activity rewards](../zaciname/odmeny-za-aktivitu.md).

You can **buy** more homes in `/profile` > Upgrades (see [What to spend it on](../ekonomika/za-co-utracet.md)). `/home` shows how many you have from your role and how many you bought, for example 3/9 with 6 from your role and 3 bought.

## TPA (teleport to a player)

| Command | What it does |
|---|---|
| `/tpa <player>` | Asks to teleport to a player |
| `/tpahere <player>` | Invites a player to you |
| `/tpaccept [player]` | Accepts a request |
| `/tpdeny [player]` | Declines a request |

A request shows up as a dialog with accept and decline buttons. If you don't want any TPA requests, turn them off in [Settings](../zaciname/nastaveni.md).

## RTP (random teleport)

```
/rtp
```
Teleports you to a random safe spot in the overworld (or in the Nether if that's where you are, the server works it out). There's a short countdown first, and moving cancels it. The cooldown is 60 s, or 30 s with [VIP](../vip/vyhody.md).

## Spawn and back

| Command | What it does |
|---|---|
| `/spawn` | Teleport to spawn |
| `/back` | Takes you to where you last died ($300) |

## AFK

```
/afk
```
Marks you as away from keyboard. Other players can see it.
