# Fleet

What a player drives, wears and carries. The server keeps it under the key of the player: it is
there again at the next visit, from any computer. The other systems and your own resources use
all of it through exports.

- **Vehicles**: one per player at a time, with up to 320 parts, from the paint to the engine.
- **Garage**: the vehicles of a player, each with its parts.
- **Looks**: a character, one of its variants and up to 32 pieces to wear.
- **Weapons**: up to 64 per player, with their rounds.
- **Workshop**: neon, exhaust flames, engine, transmission, boost, suspension, large wheels, rims, tyre
  width and racing builds, by name and by step.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, name it in the two published variables
and type `resource ensure fleet` in the console:

```toml
[[convar]]
name = "game.mode"
value = "freeroam"
scope = "published"

[[convar]]
name = "game.staff"
value = "fleet"
scope = "published"
```

The rules of the game mode leave `vehicles`, `parts`, `characters`,
`outfits` and `weapons` open to the players who receive them.

| Variable | Default | What it sets |
|---|---|---|
| `fleet.garage` | `8` | Vehicles that a player may keep. `0` closes the garage. |
| `fleet.autosave` | `120` | Seconds between two readings of what is out. `0` keeps a vehicle only when it is parked. |
| `fleet.looks` | `on` | The saved look comes back on arrival. `off` leaves it to your resources. |
| `fleet.arms` | `on` | The kept weapons come back on arrival. `off` leaves them to your resources. |
| `fleet.commands` | `on` | Players type the commands below. `off` leaves every menu to your resources. |

A change applies at once, with `set fleet.garage 12` in the console or after a `reload`.

## Commands

Players type these in the chat:

| Command | What it does |
|---|---|
| `/garage` | Lists their vehicles. |
| `/car <name>` | Brings one out, as it was kept. |
| `/park` | Puts it back, as it is now. |
| `/look save`, `/look back` | Keeps what the character wears, puts it on again. |
| `/arms`, `/arms save`, `/arms back` | Counts the weapons carried, keeps them, gives them again. |

These are typed in the console. A player may type one with the permission `command.<name>`.

| Command | What it does |
|---|---|
| `keep <player> <name> <model> [part ...]` | A vehicle in the garage of this player. |
| `fleet <player> <model> [part ...]` | A vehicle near this player. `plate=KIWI_069` among the parts names its plate, with `_` for a space. |
| `fleet <player> strip <part ...>`, `slots <part ...>`, `back` | Takes parts off, names their slots, removes the vehicle. |
| `workshop`, `workshop <kind>` | Lists the kinds of the workshop, or the steps of one. |
| `workshop <player> <kind> <step or off>` | Fits this step to the vehicle of this player, or takes the kind off. |
| `dress <player> <model> [variant or -] [piece ...]` | The character and the clothes of this player. |
| `arm <player> <weapon> [rounds] [equip]` | A weapon for this player, with 1 to 9,999 rounds. |
| `arm <player> read`, `inspect <weapon>`, `fit <weapon> <rounds>` | What the player carries, one weapon, its rounds. |

The models, parts, pieces and weapons are in the tables of the `sdk` folder.

## From your resources

A shop, a job or a house calls the 26 exports, such as `exports.fleet.give`,
`exports.fleet.keep` and `exports.fleet.tune`. Each one takes a tag of your choice and answers with an
event:

```lua
exports.fleet.keep(player, "harbour-car", "01A1AE9AB2380F78", nil, "bought")

on("fleet:done", function(tag, player, ok, status, list, cut, plate, reason)
    if tag == "bought" and ok then chat.send(player, "Your car is in the garage.") end
end)
```

`plate` is what the plate of the vehicle says, once the game has told it. `reason` is the word of
the game when it refuses. The exports are listed at the end of `server.luau`,
`armory.luau` and `workshop.luau`.
[Customising](../CUSTOMISING.md) shows them at work.

A step of the workshop goes on in the place of the one of its kind. Not every vehicle takes every step: the
status is then `not fitted`. Charge the player once the answer is `ok`.

```lua
exports.fleet.tune(player, "engine", "3", "garage-bill")
```

## What it stores

In its own database: `fleet_cars`, the vehicles of each player with their parts; `fleet_looks`,
one look per player; `fleet_arms`, the weapons of each player with their rounds.

## Limits

The game offers no way to choose its own parts of a weapon, its finish or its kind of rounds:
`arm ... parts` and `arm ... strip` answer `unsupported`. A server may show parts of its own on the
weapon in the hand, which change nothing of its shots:
[Parts of the weapons](../CLIENT-API.md#parts-of-the-weapons). This resource takes no weapon away
either. A resource does it from its client script, with `weapon.remove_async`.
