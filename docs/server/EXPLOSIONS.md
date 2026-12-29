# The explosions the players see of each other

A grenade, a bottle of fire or a bomb goes off in the game of the player who throws it. The other
players feel the hit, and by default they see and hear nothing. With this table the server passes the
explosion on: each player near it sees it at its place, with its sound. It hurts nobody there: a
player within about five metres falls, as by any explosion, and loses no health. The damage travels
as before, in the [hits between players](../SCRIPT-API.md#hits-between-players), so nothing
counts twice.

It is off by default. `enabled = true` in `server.toml` turns it on, and nothing else has to be set, on
the server or in the games.

## Setting

```toml
[explosions]
enabled = true
kinds = [0, 1, 2, 53]
reach_m = 80.0
shown_m = 300.0
per_s = 4
```

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | `false` | `true`: the server passes explosions on. |
| `kinds` | `[0, 1, 2, 53]` | The kinds it passes on, as the game numbers them: a grenade, a sticky bomb, a bottle of fire, a flash. |
| `reach_m` | `80.0` | How far from its player an explosion may go off, from 1 to 1000. |
| `shown_m` | `300.0` | How far from an explosion the others see it, from 1 to 1000. |
| `per_s` | `4` | The explosions of one player the others see in a second, from 1 to 30. Twice as many may go off at once. |

`reload` applies a change to the players who are there, without a restart. The reply says
`explosions applied`.

Two more numbers are known, and the server drops them until you add them: 5, a car that blows up, for
those the player set off, and 38, what a grenade launcher fires. Rockets have numbers of their own,
which the game does not tell in advance. With `KIWI6_ADAPTER_TRACE=1` in its environment, the game of a
player writes the number of each explosion it notices in its log: add the ones you want to `kinds`, and
raise `reach_m` to 300 for rockets. Add no other number that you have not read there: the games are given
it as it is. Until then a rocket is seen as it flies, as before, but not where it goes off.

## What the server checks

An explosion is a claim of the game of one player. The server drops it, without a word, when:

- the kind is not in `kinds`, or a number is not one the game can be given;
- the player has no place in the world yet, or the explosion is farther than `reach_m` from it;
- the player told more than its share, watches another player, or is being removed;
- it comes more than two seconds late, after a cut.

Then it asks the resources, and tells the players of the same bucket within `shown_m`, except the one
who made it: 20 a second at most for each of them, and 40 at once. The name of the player and the time
are what the server knows, never what the client says.

While `kinds` has the four of the default list, the server also compares the explosions that hurt somebody
with the ones that the games told. When too many were told by none, the resources hear `hit_blast`: see
[the hits that no game does](PROTECTION.md#the-hits-that-no-game-does).

## From a resource

Each resource hears an explosion before anybody sees it, and may refuse it:

```lua
on("player_explosion", function(id, blast)
    if blast.kind == 2 then
        return false  -- nobody else sees the bottles of fire
    end
end)
```

See [Explosions](../SCRIPT-API.md#explosions) for the fields. Resources read what the server
takes as a variable: `convar.get("game.blasts")` is the list of the kinds, or `nil` when it takes none.

## On the wire

The clients read one replicated variable, `game.blasts`: the kinds with commas between them. A server
that takes none does not set it, and a client that reads none tells nothing. The client of the player
sends the event `kiwi6:blast`, and the server sends it under the same name to the clients that
announced `blasts-v1`:

```json
{ "kind": 0, "at": [12.5, -3.25, 1.0], "weapon": 3259898047, "net": 7, "ms": 184213 }
```

`weapon`, `shake` (1 when it is left out, 4 at most) and `quiet` are optional. `net` is the network id of
the player and `ms` the time on the clock of the server: only the server's count. An older client or
server is told nothing, and goes on as before.
