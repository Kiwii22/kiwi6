# Radio

An example rather than a system: a radio station of your server, on the radio of every vehicle, beside those
of the game. Everybody in a vehicle hears the same moment of the same piece.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure radio` in the console.
Its station is called Neon FM. It has no script for the server.

## Use it

The driver finds the station on the radio of the vehicle, and the passengers follow. The music stops with the
radio and with the engine, as on any other station.

| Command | What it does |
|---|---|
| `/neon` | Puts the vehicle on the station. |
| `/neon <0 to 100>` | Sets its volume, for this player alone. |

Nobody hears it on foot, nor from the vehicle of somebody else. As any page of a server, it is heard once
the player has clicked in the menu. The volume of the music in the settings of the game does not change it.

## Set it

1. Put your files in `music/`: MP3, 1 MiB each at most, and 8 MiB for the whole resource. At 48 kbit/s, a file
   holds about three minutes.
2. Name each one with its length in seconds in `TRACKS`, at the top of `client.luau`. They play
   one after another, again and again.
3. List the same files, in the same order, in `resource.toml` and `kiwi6.play.json`.

`ID` and `NAME`, at the top of the same file, name the station. Only put music there that you may share with
your players. The two pieces of this folder, 24 seconds each, were composed for this example and come under
[the licence](../../LICENSE) of the repository.

## How it is made

`client.luau` adds the station, looks four times a second at what the radio plays, and tells the
page. `ui/radio.js` plays from the clock of the server, so that everybody hears the same moment,
comes back when it strays, and gives the music the sound of a cabin.
[A station of the server](../CLIENT-API.md#a-station-of-the-server) lists the functions and their
limits.

## What it stores

Nothing.
