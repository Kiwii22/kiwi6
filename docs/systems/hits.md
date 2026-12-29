# Fights between players

This resource lets the players of a server hurt each other, under the rules of the server. It
needs no other resource.

The game of a player never hurts another one by itself. It tells the server what its player did;
this resource refuses the hit, or says what it is worth and tells the game of the player who is
hit, which takes the health and may kill its character. Two players whose games disagree are judged
by the places that the server knows.

## Install

1. Copy this folder to the resources of the server, as `resources/hits`.
2. Add the first entry of `settings.toml` to `server.toml`. It tells the games that the server
   decides:

   ```toml
   [[convar]]
   name = "game.hits"
   value = "server"
   scope = "published"
   ```

3. Start the server, or `reload` and `ensure hits` at its console. `hits` at the console then says
   that the server decides, and counts what landed and what was refused.

To stop the fights at any time, players in the game included: `sets game.hits off`.

## Rules

Each rule is a variable. `settings.toml` lists them all with their values.

| Variable | What it sets |
|---|---|
| `hits.reach.<kind>`, `hits.slack` | How far a hit carries, in metres, and the room left for a late line. |
| `hits.most.<kind>` | The most health one hit takes, once it was multiplied by `hits.scale`. |
| `hits.scale.<kind>` | What the game says is multiplied by this: `0.5` halves the strength of a kind. |
| `hits.rate.<kind>` | How many hits of a kind one player may land in a second. `0` turns the kind off. |
| `hits.protect`, `hits.protect_ends` | The moment of peace of a player who arrives or stands again after its death, in seconds, and whether it ends when that player hits somebody. |
| `hits.zones` | Places without fights: `x y z metres; x y z metres`, without quotes at the console. |
| `hits.group` | The key of the shared state that holds the group of a player: a word, or a table with a `name`. Players of one group do not hurt each other. |
| `hits.falls` | Whether a heavy blow puts a player down for a moment. |
| `hits.vehicle_speed` | The speed under which a vehicle hurts nobody, in metres a second. |
| `hits.log` | A line in the log for each hit. |

The kinds are `bullet`, `melee`, `push`, `vehicle`, `explosion` and `other`, which is what remains:
flames, for one. A push takes no health. It has no `most` and no `scale`.

The games tell a hit on one scale, whoever is hit. Each gun has one strength, what a bullet takes from a
chest up close: from 14 to 120, and up to 300 for a shotgun whose pellets all land. It takes less from
afar, and six sevenths of it in an arm or a leg.
[The list](#the-strength-of-each-gun) is at the end of this page. A bullet in the head is told as 200, the
whole health of a new character.

`hits.most.bullet` bounds them all. `300`, the value of `settings.toml`, cuts none: a shot in the head
kills at once. Write `100` for it to take half of a life; the shotguns and the strongest guns are then
cut to 100 too. To judge the head apart from the rest, read `hit.bone` in `judge`, in `server.luau`: the
head is 21030.

A refused hit has one of these reasons: `shape` (a field that makes no sense), `nobody`, `away` (the
connection of the victim is lost), `dead`, `fallen` (the shooter died more than a second ago),
`protected`, `zone`, `friends`, `far`, `still` (the vehicle does not move), `pace` and `nothing` (the
rules leave no health to take).

The server itself looks at each hit before this resource does. Where `[protection]` of `server.toml` blocks
them, the hits that no game does never come here: they are told as `ruleBroken` (`hit_dead`, `hit_weapon`,
`hit_damage`, `hit_far`, `hit_rate`), and the counts above do not have them. Its limits are wide, and the ones
of this resource may be closer. `hit_blast` only says whom to look at: its hits come here like the others.

## For the other resources of the server

```lua
state.setPlayer(player, "team", "red", "server")  -- its group, under the key of hits.group

on("hits:landed", function(shooter, victim, hit) end)            -- hit is {kind, damage, weapon, bone}
on("hits:refused", function(shooter, victim, reason, kind) end)  -- victim and kind may be nil
on("hits:killed", function(victim, shooter, hit) end)            -- the last hit before a death

exports.hits.protect(player, 10)                  -- ten seconds of peace; 0 ends them
local shooter, hit, ago = exports.hits.last(player)
```

`protect` takes 0 to 3 600 seconds and answers `true`, or `false` for a player who is not there. The peace
also ends when that player hits somebody, unless `hits.protect_ends` is 0. `last` tells the last hit
since the last death of the player, `ago` in milliseconds, and `nil` when there is none.

In these events `hit.damage` is the health that the rules let through, and `hit.bone` the number of the
part of the body, `nil` when the game did not say.

`hits:killed` follows `playerDied` when a hit landed on the player in the ten seconds before. It
names the player of the last hit, which is not a proof that this hit killed.

## Try it

- With one player: `hits test <player> 25` at the console sends a hit to the game of that player. Its
  health goes down by 25. `hits test <player> 30 melee` also puts it down for a moment.
- With two players: `set hits.log 1`, then shoot, strike and drive. The log says what became of
  each hit, by the ids of the players.

## What it cannot judge

- The server does not know the map: it cannot tell that a wall stands between two players.
- It does not know the rounds left, nor which weapons a player holds where the games give them. Where the
  resources do (`players.setWeapons`), `weapons = "block"` in `[protection]` refuses a hit with any other.
- The armour of a resource (`players.setArmour`) takes its part of a hit in the game of the player that
  is hit: leave `hit.damage` whole here. The vest of an outfit alone protects from no player.
- A hit on the car of another player does nothing to the car. A shot may reach the people in it.

## The strength of each gun

What a shot takes from a chest up close. The keys are those of `weapons.csv`, in the `sdk` folder of the server.
The strength of a shotgun is that of all its pellets: those that miss take nothing.

| Guns | Key and strength |
|---|---|
| Pistols | `63701876` 40, `29EB8AE0` 106, `362C337E` 23, `58A6DAA2` 26, `5875B5DC` 24, `7F0243FE` 106, `9FCAD864` 30, `A0F6D6A7` 20 |
| Revolvers | `63900E61` 46, `B0942FB7` 36, `796A1F2A` 50, `A96D4140` 36, `40C2BFB8` 26 |
| Submachine guns | `78F78BAD` 26, `5EA6E528` 19, `3B209582` 16, `42A2194A` 21, `9B877501` 23, `EDDA1BF8` 20, `241C85A2` 16, `817F229B` 16 |
| Shotguns | `62315124` 203, `73C0E6BD` 139, `F238661C` 174, `2E40179C` 210, `A4C51AAE` 181, `218CBD7D` 147, `8A47693C` 261, `6EE185AC` 300, `DD26FA33` 264, `E33BF980` 261, `3A7F4DE1` 300, `F6A49C8C` 167 |
| Assault rifles | `D20C3144` 21, `A13BCF8E` 24, `298D4E30` 22, `1CDD313E` 26, `01B42DD9` 22, `5DD5E66D` 20, `B371B958` 22 |
| Tactical rifles | `E685E32F` 27, `ACBF3E81` 36, `CF339C0D` 36, `77080F3E` 30, `5694B416` 14 |
| Sniper rifles | `F6F083A9` 100, `2F824957` 120, `13A8DC79` 70, `3DB03763` 70, `C4E9D4ED` 70 |
| Machine guns | `D1882243` 56, `F2FB85F4` 66 |
