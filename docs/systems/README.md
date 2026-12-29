# Gameplay systems

The twelve systems that come with every kiwi6 server. They are written in Luau on the
[script API](../SCRIPT-API.md) of the engine, the same one that your own resources
use. You decide which ones run, with which values, and who may do what.

| System | What it gives | What it needs |
|---|---|---|
| [homes](homes.md) | A house for a player: a door that locks, a private interior, furniture, a garage. | `game.staff`, for the garage only. |
| [fleet](fleet.md) | The vehicles, the looks and the weapons that each player keeps, and a workshop. | `game.mode` and `game.staff`. |
| [arena](arena.md) | Matches in the open: the server keeps health, rounds and score. | Nothing. |
| [hits](hits.md) | Fights between players: the server judges each hit, with a reach, a limit and a rate for each kind. | `game.hits = "server"`. |
| [coop](coop.md) | A route for two players, with checkpoints and a reward. | `game.mode = "story"`, and bank. |
| [estate](estate.md) | Property and keys for the buildings of the world. | Nothing. |
| [atelier](atelier.md) | A fitting room, and eight saved outfits per player. | Nothing. |
| [moderation](moderation.md) | Staff actions: move, protect, create and remove a vehicle. | A resource of your own. |
| [anticheat](anticheat.md) | Three profiles for the checks of the server. | A place beside `server.toml`. |
| [bank](bank.md) | Accounts, a shop and rewards for jobs. | Nothing. |
| [money](money.md) | A wallet on the accounts of the server. | `[money] enabled = true`. |
| [welcome](welcome.md) | A greeting, who is online, announcements. | Nothing. |

Four examples come beside them, each made to be copied and changed:

| Example | What it shows | What it needs |
|---|---|---|
| [counters](counters.md) | Shops of your own at the counters of the game, paid from the accounts of the server. | `[money] enabled = true` |
| [phone](phone.md) | Messages and photos between players, on a page of your own on [the phone](../SCRIPTING-WORLD.md#a-page-on-the-phone) in the hand of the character. | A client on Windows |
| [phone-home](phone-home.md) | The home screen of your server on that phone: a wallpaper for each player, icons, calls to your services. | A client on Windows |
| [radio](radio.md) | A radio station with your own music, in every vehicle. | Nothing |

## Switch one on

Ten of the systems and the four examples are folders to copy into `resources/`, beside `server.toml`.
They start with the server, or at once with `resource ensure <name>` in the console:

```sh
mkdir -p resources
cp -r systems/welcome systems/homes systems/fleet systems/bank resources/
```

[moderation](moderation.md) goes into a resource of your own, and a profile of [anticheat](anticheat.md)
goes beside `server.toml`.

## Set it

The values of a system are variables of `server.toml`, read again after a `reload`:

```toml
[[convar]]
name = "fleet.garage"
value = "12"
```

Orders about vehicles, looks, weapons and staff moves reach the games of the players through one
resource. The server names it with two published variables, `game.mode = "freeroam"` and
`game.staff`, the name of the resource. Name `fleet`: it offers its functions to all the others.

## Commands

A command that only the staff may type works in the console, and in the chat for a role with the
permission `command.<name>`. The commands name a player by the number that `players` prints.

## Rules of the game mode

The table `[game_rules]` of `server.toml` says what the players may use from the menu of the game:
characters, outfits, weapons, vehicles, parts, home marker and garage. Each family is open, closed
or sold once. `game-rules.toml` is a complete set in a file of its own, and
[Hosting](../HOSTING.md#game-rules) explains both.

## Change one, or write your own

Each system is a folder with a `resource.toml`, scripts for the server and scripts for the clients.
Change your copy in `resources/`, then type `resource restart <name>`: nobody leaves. Read
[Hosting](../HOSTING.md#your-own-resources) for a first resource,
[Customising](../CUSTOMISING.md) for characters, vehicles and weapons, and
[all the systems](../SYSTEMS.md) of the engine.
