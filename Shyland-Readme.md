# Shyland Readme

This page documents Shyland for players — the command reference below, and release history to come.

**Current version: 25.12**

## Commands

### Action commands

| Command | Usage | Description |
|---|---|---|
| attack (kill, k) | `attack <NPC> \| <player>` | Engage a target in combat. |
| attune | `attune` | Bond to the travel node here — your new home. |
| buy | `buy [<quantity>] <item>` | Buy from a vendor in the room. |
| cancel | `cancel [<command>]` | Stop an in-progress command. |
| drop | `drop [<quantity>] <item>` | Drop an item on the ground. |
| equip (eq) | `equip [<item>]` | Equip an item from your inventory. |
| examine (ex) | `examine <item> \| <NPC> \| <player>` | Take a close look at something. |
| flee | `flee` | Escape from combat. |
| heal | `heal` | Drink healing draughts until your vitality is full. |
| home | `home` | Return home after a short delay. |
| loot | `loot [all] \| <NPC>` | Loot every corpse here, or one named corpse. |
| pickup (p) | `pickup [<quantity>] <item>` | Pick up items from the ground. |
| quit | `quit` | Leave the game. |
| repair | `repair all \| <item>` | Have a repairer fix your gear. |
| say | `say <text>` | Speak to everyone in the room. |
| sell | `sell [<quantity>] <item>` | Sell to a vendor in the room. |
| spend | `spend [<quantity>] <stat>` | Spend unspent stat points. |
| travel | `travel [<destination>]` | Travel the obelisk network. |
| unequip (uneq) | `unequip <item>` | Unequip an item you are wearing. |
| use | `use [<quantity>] <item>` | Use a consumable item. |

### Information commands

| Command | Usage | Description |
|---|---|---|
| help (?) | `help` | Show this help. |
| inventory (inv) | `inventory` | Show your inventory. |
| list | `list` | List what a vendor here has for sale. |
| look (l) | `look` | Look at the room again. |
| stats | `stats` | Show your character sheet. |
| wallet | `wallet` | Show your money. |
| who | `who` | Show who is online. |

### Movement commands

| Command | Usage | Description |
|---|---|---|
| north (n) | `north` | Walk that direction. |
| south (s) | `south` | Walk that direction. |
| east (e) | `east` | Walk that direction. |
| west (w) | `west` | Walk that direction. |
| up (u) | `up` | Climb or ascend. |
| down (d) | `down` | Descend. |

### Settings commands

| Command | Usage | Description |
|---|---|---|
| brief | `brief [on\|off]` | Short room descriptions. Default: off. |
| echo | `echo [on\|off]` | Show your own commands in the output. Default: on. |
| plunder | `plunder [on\|off]` | Automatically loot your kills when combat ends. Default: off. |
| timestamps | `timestamps [on\|off]` | Show timestamps on events. Default: on. |

## Arguments

| Argument | Meaning |
|---|---|
| `<item>` | an item name, with or without rarity words |
| `<NPC>` | an NPC name |
| `<player>` | a player name |
| `<quantity>` | a number, or `all` where the command allows it |
| `<destination>` | a travel destination name |
| `<stat>` | one of: str dex end int wis per |
| `<text>` | anything you like |
| `N.noun` | picks the Nth match (`attack 2.lion`) |

Usage notation: `<>` required, `[]` optional, `|` alternatives.

## Quantities

A numeric quantity needs a target (`sell 3 hides`); `all` may stand alone where the command allows it. `buy`, `drop`, and `use` take numbers only.

## Settings

Settings accept: on, off, yes, no, true, false (any case). Bare invocation shows the current setting; each lists its default.

## Tab completion

Tab completes commands, and each argument from exactly what the command can act on — names, `all`, settings words, and stats.
