# The police of the game on your server

The game runs a police of its own: officers in the streets, and a wanted level that sends them
after a player. A server whose players do the police work turns both off, so that only players
arrest players. A server that wants the chases of the game keeps them, and may cap the wanted
level.

## Settings

```toml
[police]
officers = false
max_wanted = 0
```

| Setting | Meaning |
|---|---|
| `officers` | `false`: the games of the players put no officers of their own in the world. `true`: they do. |
| `max_wanted` | The highest wanted level the game may give a player, from `0` to `6`. `0`: no wanted level at all. |

Both lines are optional. A line left out says nothing, and that part of the game stays as it
is. A level above `6` is refused when the file is read, so that a typing mistake never passes
for a setting.

| A server where | `officers` | `max_wanted` |
|---|---|---|
| the players are the police | `false` | `0` |
| the game chases, but not for long | `true` | `2` |
| the game stays as it is | left out | left out |

`reload` applies a change to the players who are there, without a restart. The reply says
`police applied`.

## Players who come through the compatibility gateway

The gateway gives the two settings to the games that understand them, and gives them again as
soon as `reload` changes them. A game too old to understand them keeps its own police, as it
does on any server. A game that understands them and is told nothing, both lines left out, runs
without a wanted level: set `max_wanted` above `0` to ask for one.

## From a resource

Server scripts read the two settings as variables: `convar.get("police_officers")` is `"1"`,
`"0"` or empty, and `convar.get("police_max_wanted")` a level or empty. Empty means that the
server does not say.

## Player by player

The settings above are for everybody, and they stay the bound. Within them, a resource gives one
player a wanted level, takes it away, or has the police of the game leave this player alone:

```lua
registerCommand("escape", function(player)
    local given, level = wanted.set(player, 3)
    chat.send(player, given and "Run! " .. level .. " stars." or "No chase here: " .. level)
end)

on("player_busted", function(player, arrest)
    world.set_cops(player, false)
    chat.broadcast("The police caught player " .. player .. " with " .. arrest.wanted .. " stars.")
end)
```

| With `[police]` | `wanted.set(id, 5)` | `world.set_cops(id, true)` |
|---|---|---|
| `max_wanted = 0` | `false`, `off` | `true`, and no star |
| `max_wanted = 2` | `true`, `2` | `true` |
| `officers = false` | `true`, `5`: stars that no officer of the streets follows | `false`, `off` |
| both left out | `true`, `5` | `true` |

The events `wanted_changed`, `player_busted` and `ped_killed` tell what the game of a player
declares. The server bounds it and does not see it: the functions, the events and what they are
worth are in [the guide of the scripts](../SCRIPT-API.md#the-police-of-the-game).

A player who comes through the compatibility gateway, or with an older game, has the settings of
the server and nothing else: the functions answer `unsupported`.

## On the wire

The clients read two replicated variables, `police_officers` and `police_max_wanted`, in the
Welcome and in the updates of variables. They are set by the server: a `[[convar]]` of the same
name is replaced. An empty value, or a value that is not one of theirs, counts as unsaid. A
client that does not know the variables leaves the game as it is; so does a server that does
not send them.

What a resource asks of one player goes to the games that say `player-wanted-v1` when they
connect, with each answer of the game stream: the level to give, with a number that is another one
each time, also once the server started again, whether the police leaves the player alone, and
whether the server wants to hear of the people that the player kills. The game says its level, the
number of the last one it is done with, the arrests and the people, and says them again until an answer
names them. An older game sends nothing of it, and is sent nothing.
