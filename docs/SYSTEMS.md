# The systems of kiwi6

kiwi6 is a complete multiplayer engine: a client that runs inside the game, a server, the
gameplay systems that come with it, a control panel, a directory of servers and a bridge for
compatible clients. These pages describe its 241 systems in 25 themes: what each one gives,
how to set it and where it stops.

Numbers are the defaults of the code unless the text says otherwise. A setting written as
`[table] key` belongs to `server.toml`, the file that the server writes at its first start
with a comment for every key. [Hosting](HOSTING.md) shows how to change it, and
[Scripting](SCRIPTING.md) covers the functions.

| Page | Systems | Themes |
|---|:-:|---|
| **[Gameplay and scripts](SYSTEMS-GAMEPLAY.md)** | 46 | [Gameplay systems](SYSTEMS-GAMEPLAY.md#gameplay-systems), [Scripts](SYSTEMS-GAMEPLAY.md#scripts), [Storage and files](SYSTEMS-GAMEPLAY.md#storage-and-files), [Libraries and developer tools](SYSTEMS-GAMEPLAY.md#libraries-and-developer-tools) |
| **[For players](SYSTEMS-PLAYERS.md)** | 69 | [Connection and network](SYSTEMS-PLAYERS.md#connection-and-network), [Identity and access](SYSTEMS-PLAYERS.md#identity-and-access), [Server list and discovery](SYSTEMS-PLAYERS.md#server-list-and-discovery), [The menu in the game](SYSTEMS-PLAYERS.md#the-menu-in-the-game), [Voice and chat](SYSTEMS-PLAYERS.md#voice-and-chat), [HUD, pages and input](SYSTEMS-PLAYERS.md#hud-pages-and-input) |
| **[The world](SYSTEMS-WORLD.md)** | 66 | [World synchronisation](SYSTEMS-WORLD.md#world-synchronisation), [Players, characters and outfits](SYSTEMS-WORLD.md#players-characters-and-outfits), [Vehicles](SYSTEMS-WORLD.md#vehicles), [Weapons](SYSTEMS-WORLD.md#weapons), [Places, instances and doors](SYSTEMS-WORLD.md#places-instances-and-doors), [Hour, weather, streets and police](SYSTEMS-WORLD.md#hour-weather-streets-and-police), [Money and licences](SYSTEMS-WORLD.md#money-and-licences) |
| **[The server](SYSTEMS-SERVER.md)** | 58 | [Staff, moderation and server checks](SYSTEMS-SERVER.md#staff-moderation-and-server-checks), [Running a server](SYSTEMS-SERVER.md#running-a-server), [Server manager](SYSTEMS-SERVER.md#server-manager), [Versions and updates](SYSTEMS-SERVER.md#versions-and-updates), [Directory service](SYSTEMS-SERVER.md#directory-service), [Compatibility bridge](SYSTEMS-SERVER.md#compatibility-bridge), [Security by design](SYSTEMS-SERVER.md#security-by-design) |
| **This page** | 2 | [Platforms and packages](#platforms-and-packages), [Measurements](#measurements) |

## Platforms and packages

kiwi6 targets four platforms for players and for hosts: Windows, Linux, macOS and PS5. [One page for
each](platforms/README.md) says what works there.

| Platform | Play | Host |
|---|---|---|
| **Windows** 10 and 11, 64 bit | **Works today.** One archive, with the bridge inside. | **Runs today.** |
| **Linux** | **To try.** An archive for Proton or Wine. | **Runs today** on x64, with glibc 2.28 or later. For arm64, an archive to try. |
| **macOS** | **To try.** An archive for a Mac where a layer such as CrossOver already runs the game. | **To try.** An archive for each processor. |
| **PS5** | **Not yet.** There is no kiwi6 client for the PS5 yet; we are working on one. | No server runs on it. |

### Packages that can be checked

One archive per system for the player, with the client and the bridge inside. The files are the same
in the three, and those for Linux and macOS add a first page. One archive per system for hosts, with the
server, the panel, the systems and the catalogues: Windows x64, Linux x64 and arm64, macOS on Apple silicon
and on Intel. `SHA256SUMS` covers them all, and the same files always give the same archive. There is no
archive for a PS5: there is no kiwi6 client for the PS5 yet; we are working on one.

* Check a file: [on Windows](INSTALL.md#windows), [on Linux](HOSTING.md#linux).
* [Updates](UPDATES.md) says what kiwi6 checks by itself, for every new version.

### Catalogues of the game

The server package holds nine tables in `sdk/`: 1,013 characters, 112 animals, 296 road and water
vehicles, 29 cycles, 23 aircraft, 2 trailers, 117 weapons, 4,340 objects, 7,476 pieces of furniture,
1,532 objects to hold, 198 part slots, 36,566 parts matched to 325 vehicle models, 6,311 wearables, 3,848
pictures and 26 icons of the map. A shop or a menu takes from them, with no identifier to look for by hand.

## Measurements

A load test of the engine alone, on one machine, 8 threads for the server, 30
updates a second. The figures show the work of the engine, not the number of players that your own
machine will hold. The first five rows are the median of three runs of a minute, and all the
players of a crowd see each other.

| Players | Half of the positions reach the others within | 95 percent | Ticks, 99 percent | Late ticks in a minute | Processor cores | Memory | Received by each player |
|---|--:|--:|--:|--:|--:|--:|--:|
| 40 in one crowd | 2.8 ms | 14.1 ms | 0.5 ms | 0 | 0.05 | 29 MiB | 11.4 kB/s |
| 128 in one crowd | 4.4 ms | 12.2 ms | 2.8 ms | 0 | 0.21 | 54 MiB | 33.9 kB/s |
| 256 in one crowd | 4.9 ms | 30.0 ms | 7.1 ms | 0 | 0.63 | 94 MiB | 37.2 kB/s |
| 512 in one crowd | 10.3 ms | 30.0 ms | 29.1 ms | 12 | 1.78 | 206 MiB | 37.0 kB/s |
| 40, 80 ms of round trip, 5 percent of the packets lost | 84.5 ms | 86.6 ms | 0.7 ms | 0 | 0.04 | 31 MiB | 10.3 kB/s |

The last row counts the trip itself, 80 ms. The time to a position is taken between two
clients, before each game draws it.

| Test | Result |
|---|---|
| 30 minutes of load, 2,423 arrivals | Nobody lost. The memory stays flat from the tenth minute. |
| Aim of the other players, delay on average | 38 ms on a local network, 61 ms with 20 ms of round trip, 89 ms with 40, 179 ms with 80. |
| A click in a page, answered by its script | 2.1 ms on average, 2.7 ms at most. |
| A click in a page, answered by the server | 17.8 ms on average, on a local server. |
| 60 players cut for 2 s, twice | 60 of 60 back within 3 s, both times. |
| 100 players and 256 characters of the server, in a street | A tick takes 4.0 ms, and 5.6 ms at most in 99 of 100. With all of them on one square, 5.4 and 7.5 ms. |
| Restart of a server with 256 players | All 256 back. The slowest entry took 90 ms. |
| 185 pieces of resource files | Delivered in 0.71 s. |

