# Homes

A house that belongs to a player. The front door locks, unlocks and opens for everyone at once.
Behind it there is a private interior, with furniture that only its visitors see, and a garage
keeps a car with its parts. Nothing about a house is written in a file: the staff stands at each
place in the game and surveys it from the console.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure homes` in
the console. The door, the interior and the furniture need nothing more. The garage gives orders
about vehicles to the games of the players, so the server names this resource:

```toml
[[convar]]
name = "game.mode"
value = "freeroam"
scope = "published"

[[convar]]
name = "game.staff"
value = "homes"
scope = "published"
```

One resource holds that place at a time. A server that also runs [fleet](fleet.md) names one of
the two. The rules of the game mode leave `homes` open to the players, and
`vehicles` and `parts` for the garage.

| Variable | Default | What it sets |
|---|---|---|
| `homes.instance_base` | `4000` | The interiors use the instances of the world after this one, up to 65535. |
| `homes.visits` | `0` | `1` lets a holder invite a player for one visit. |
| `homes.interior` | `0` | `1` lets a holder furnish the house from inside. It needs the two variables above. |

The three are read when the resource starts: type `resource restart homes` after a change.

## Commands

Players type these in the chat:

| Command | What it does |
|---|---|
| `/enter <house>` | Goes in from the front door, within 4 m, and out again from inside. A locked door opens for the holder and for the players with a key. |
| `/house lock <house>`, `unlock`, `open` | Sets the front door, from the door or from inside, with a key. |
| `/house key <house> <player>`, `unkey` | The holder gives a key, or takes it back. |
| `/house car <house>` | Brings the car out, within 8 m of the garage. |
| `/house park <house>` | Reads the parts of the car and puts it away, when it stands within 6 m of the garage. |

With `homes.visits = "1"`:

| Command | What it does |
|---|---|
| `/house invite <house> <player>` | The holder, inside, invites a player who stands at the front door. That one types `/enter <house>` within two minutes and stays ten at most. Four invitations and visits at a time. |
| `/house revoke <house> <player>` | Takes the invitation back, or ends the visit. A visit also ends when the holder goes out. |

With `homes.interior = "1"`, for the holder inside, one piece in each slot from 1 to 16:

| Command | What it does |
|---|---|
| `/house list <house>` | The pieces that are saved, with their slot, their model and their place. |
| `/house place <house> <slot> <model> <x> <y> <z> <heading>` | Stands a piece in an empty slot. |
| `/house move <house> <slot> <x> <y> <z> <heading>` | Moves it. |
| `/house remove <house> <slot>` | Takes it away. |

`x`, `y` and `z` are metres from the place where visitors arrive: 3 to 8 m away, 1.5 m up or down at most, and 2 m
from people and from the other pieces. The model is one of
[the 64 pieces](../SCRIPTING-WORLD.md#the-64-pieces) that a room takes. A piece is saved once the game of
the holder says that it stands there. It stops nobody and costs nothing. A house that `housefurnish` furnished
keeps those pieces, and takes no others before `houseempty`.

These are typed in the console. A player may type one with the permission `command.<name>`, such
as `command.housesurvey`. `<player>` is the number that `players` prints.

| Command | What it does |
|---|---|
| `housesurvey <house> door <player>` | The front door is where this player stands. |
| `housesurvey <house> inside <player>` | Visitors arrive here, and leave from here. |
| `housesurvey <house> garage <player>` | The car comes out here. |
| `housedoor <house> <model> [heading]` | The model of the door that moves, and its heading when closed. |
| `housefurnish <house> <player> <model> [solid]` | A piece of furniture where this player stands, 16 at most. |
| `houseempty <house>` | Removes the furniture. |
| `housegrant <house> <player>` | Gives the house to this player. It never takes a house from its holder. |
| `housecar <house> <player> <model>` | Puts a car in the garage of this player. |
| `houses` | Lists the houses and what each one still needs. |

A house name has up to 32 characters: `a-z`, `0-9`, `-` and `_`. A model has 16 hexadecimal
digits, from the tables of the `sdk` folder.

## What it stores

In its own database: the houses with their holder and the state of their door, the surveyed
places, the keys, the furniture and the cars with their parts. A player is stored by the key of
their client, never by name.

## Limits

The games move the front doors of 4 houses. Every other house works without a door that moves.
