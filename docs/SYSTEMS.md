# The systems of kiwi6

kiwi6 is a complete multiplayer engine: a client that runs inside the game, a server, the
gameplay systems that come with it, a control panel, a directory of servers and a bridge for
compatible clients. These pages describe its 241 systems in 25 themes: what each one gives,
how to set it and where it stops.

Numbers are the defaults of the code unless the text says otherwise. A setting written as
`[table] key` belongs to `server.toml`, the file that the server writes at its first start
with a comment for every key. [Hosting](HOSTING.md) shows how to change it, and
[Scripting](SCRIPTING.md) covers the functions. What is not finished is in one place, at the
end of this page: [In progress](#in-progress).

| Page | Systems | Themes |
|---|:-:|---|
| **[Gameplay and scripts](SYSTEMS-GAMEPLAY.md)** | 46 | [Gameplay systems](SYSTEMS-GAMEPLAY.md#gameplay-systems), [Scripts](SYSTEMS-GAMEPLAY.md#scripts), [Storage and files](SYSTEMS-GAMEPLAY.md#storage-and-files), [Libraries and developer tools](SYSTEMS-GAMEPLAY.md#libraries-and-developer-tools) |
| **[For players](SYSTEMS-PLAYERS.md)** | 69 | [Connection and network](SYSTEMS-PLAYERS.md#connection-and-network), [Identity and access](SYSTEMS-PLAYERS.md#identity-and-access), [Server list and discovery](SYSTEMS-PLAYERS.md#server-list-and-discovery), [The menu in the game](SYSTEMS-PLAYERS.md#the-menu-in-the-game), [Voice and chat](SYSTEMS-PLAYERS.md#voice-and-chat), [HUD, pages and input](SYSTEMS-PLAYERS.md#hud-pages-and-input) |
| **[The world](SYSTEMS-WORLD.md)** | 66 | [World synchronisation](SYSTEMS-WORLD.md#world-synchronisation), [Players, characters and outfits](SYSTEMS-WORLD.md#players-characters-and-outfits), [Vehicles](SYSTEMS-WORLD.md#vehicles), [Weapons](SYSTEMS-WORLD.md#weapons), [Places, instances and doors](SYSTEMS-WORLD.md#places-instances-and-doors), [Hour, weather, streets and police](SYSTEMS-WORLD.md#hour-weather-streets-and-police), [Money and licences](SYSTEMS-WORLD.md#money-and-licences) |
| **[The server](SYSTEMS-SERVER.md)** | 58 | [Staff, moderation and server checks](SYSTEMS-SERVER.md#staff-moderation-and-server-checks), [Running a server](SYSTEMS-SERVER.md#running-a-server), [Server manager](SYSTEMS-SERVER.md#server-manager), [Versions and updates](SYSTEMS-SERVER.md#versions-and-updates), [Directory service](SYSTEMS-SERVER.md#directory-service), [Compatibility bridge](SYSTEMS-SERVER.md#compatibility-bridge), [Security by design](SYSTEMS-SERVER.md#security-by-design) |
| **This page** | 2 | [Platforms and packages](#platforms-and-packages), [Measurements](#measurements), [In progress](#in-progress) |

## Platforms and packages

kiwi6 targets four platforms for players and for hosts: Windows, Linux, macOS and PS5. [One page for
each](platforms/README.md) says what works there.

| Platform | Play | Host |
|---|---|---|
| **Windows** 10 and 11, 64 bit | **Works today.** One archive, with the bridge inside. | **Runs today**, tested with simulated players, and with the game by one person at a time. |
| **Linux** | **To try.** An archive for Proton or Wine. The network, the menu, the voice and the profile work under Wine with a stand-in for the game. Nobody has played in the game itself yet. | **Runs today** on x64, tested with simulated players, with glibc 2.28 or later. For arm64, an archive to try. |
| **macOS** | **Never tried.** An archive for a Mac where a layer such as CrossOver already runs the game. | **To try.** An archive for each processor. Nobody has started it on a Mac yet. |
| **PS5** | **To try, by people who already have what it takes.** A relay on a computer beside the console, tried with simulated consoles only. | No server runs on it. |

[In progress](#in-progress) says what is missing.

### Packages that can be checked

One archive per system for the player, with the client and the bridge inside. The files are the same
in the three, and those for Linux and macOS add a first page. For a PS5, one archive holds the relay for
each computer that may stand beside the console: Windows, Linux x64 and the two processors of a Mac. One
archive per system for hosts, with the server, the panel, the systems and the catalogues: Windows x64,
Linux x64 and arm64, macOS on Apple silicon and on Intel. `SHA256SUMS` covers them all, and the same files
always give the same archive.

* Check a file: [on Windows](INSTALL.md#windows), [on Linux](HOSTING.md#linux).
* [Updates](UPDATES.md) says what kiwi6 checks by itself, for every new version.

### Catalogues of the game

The server package holds nine tables in `sdk/`: 1,013 characters, 112 animals, 296 road and water
vehicles, 29 cycles, 23 aircraft, 2 trailers, 117 weapons, 4,340 objects, 7,476 pieces of furniture,
1,532 objects to hold, 198 part slots, 36,566 parts matched to 325 vehicle models, 6,311 wearables, 3,848
pictures and 26 icons of the map. A shop or a menu takes from them, with no identifier to look for by hand.

## Measurements

Measured outside the game, with simulated players on one machine, 8 threads for the server, 30
updates a second. They show the work of the engine, not the number of players that your own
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
| 32 players who arrive and dress at the same time, in a simulated game | 0.18 s of work in all. The longest frame takes 9.2 ms. |
| 60 players cut for 2 s, twice | 60 of 60 back within 3 s, both times. |
| 100 players and 256 characters of the server, in a street | A tick takes 4.0 ms, and 5.6 ms at most in 99 of 100. With all of them on one square, 5.4 and 7.5 ms. |
| Restart of a server with 256 players | All 256 back. The slowest entry took 90 ms. |
| 185 pieces of resource files | Delivered in 0.71 s. |
| Automatic tests | Over 6,900 in Rust, 250 for the menu and 220 more in a browser, 250 for the server manager, and more than 250 programs that test the part of the client that talks to the game. |

## In progress

Where each part stands, and what is missing before it can be called finished. "Tested
here" means tests that ran offline on a developer machine, with simulated players.

| What | Today | Missing |
|---|---|---|
| Players on Windows | Works today: the client, its menu and the bridge, in one archive. Each kind of session was seen in the game by one person at a time, with simulated players: kiwi6 to kiwi6, kiwi6 to a compatible server and a compatible client to a kiwi6 server. | A session of each kind with several people. |
| Servers on Windows and on Linux x64 | Run today. The server program is tested here, with simulated players, including long runs. The one for Windows was tried with the game too, by one person at a time. | A server with real players on each. |
| Players on Linux | To try. The network, the menu in the browser of the system, the voice and the profile work under Wine 10 with a stand-in for the game. | A first try by a player in the game itself, and a menu over the game: the part that draws it is a component of Windows. [kiwi6 on Linux](platforms/linux.md) says more. |
| Players on macOS | Never tried. The network library is written for macOS too. | A first try in a layer that runs the game there. [kiwi6 on macOS](platforms/macos.md) says more. |
| Players on a PS5 | To try. A relay that runs on a PC carries one player: walking, driving, names, clothes, hits, chat and voice. Tested with simulated consoles only. | A first try with a real console. No application for the console is supplied. [kiwi6 and the PS5](platforms/ps5.md) says more. |
| Servers on macOS | To try. Built for Apple silicon and for Intel, and checked without a Mac. | A first start on each. |
| Servers on Linux arm64 | To try. Built, with the same needs as on x64. It ran under emulation with 24 simulated players: voice, scripts, database, stop and restart. The C library there was not the one of a real system. | A first start on an ARM computer. |
| Servers on a PS5 | Nothing runs on the console. | There is no server application. |
| Automatic update | On since 0.1.1, for the client, for a server that starts and in the server manager. Tested with a stand-in for the site of the releases: signature, two addresses, return to the previous version. The client also did a whole one in the game, from a test site. | The first real one, from 0.1.1 to 0.1.2. |
| A new version of a server with its players inside | Since 0.1.2. Tested with real programs and simulated players: from 0.1.1 to 0.1.2, the 24 players of a server were back in less than two seconds. Seen from the game by one person on foot, with a simulated second player. | A change with several real players, and one at the wheel. |
| A new version of the client in the open game | Since 0.1.2. Tested with a stand-in for the game. | A first change in the game itself. |
| [What Discord shows](PLAYING.md#what-discord-shows) | Since 0.1.2. The server, the number of players and two links to the community. The settings hide the server, or everything. Tested with a stand-in for Discord. | A first session beside the real one. |
| The vehicles that a compatible server makes | Since 0.1.2, a kiwi6 player sees them and drives them. Tested with a real server, outside the game. | A first drive in the game itself. |
| Voice | Built and tested between simulated clients, and through the bridge. | A session with people who listen, and the microphone and the sound outside Windows. |
| Orders for the players of the bridge | Vehicles, moves and protection. | Parts of a vehicle, looks and weapons, and the vehicles that a compatible client asks for by itself. |
| Servers that hold the list between them | Tested between real servers on one computer: servers that speak, servers behind a tunnel that only answer, and the menu that asks each one. The search for servers with no known address was tried once on the Internet: a listed server was found on the public BitTorrent DHT in under 3 s. | Several servers on the Internet, for some weeks. |
| A public list for a new player | The client asks a few first servers, then those that they name, and the public BitTorrent DHT. A link that a player pastes and the `servers.txt` of a community add to them. | More servers that are listed: until then, the list of a new player can be short. |
| Vehicles, characters and animals of the server | The server keeps them, shares them and hands them from player to player. Scripts create them and give them orders, and the games draw and drive them. The vehicles were seen in the game by one person: set down by the server or left by their driver, they are still there, once, when the player comes back. The characters and the animals ran outside the game only. | A first session that shows the characters and the animals, a player who gets in a vehicle that nobody has driven yet, several players around one, a motorcycle on its stand, and a damaged vehicle. |
| Grip of a vehicle and sounds of a resource | Written and tested outside the game. | A recorded session in the running game. |
| Explosions of the other players | The server passes them on to the players nearby, with a limit, and a resource may refuse them. Grenades and bottles of fire were seen in the game. [On trial](server/EXPLOSIONS.md), off by default. | Rockets, vehicles that blow up, and a session between two games. |
| A vest, a page on the phone, one radio in a car | Open to everybody. A vest whose points a hit takes first, the page of a resource on the phone that the character holds, and one radio for all who sit in a car: the station of its driver, who switches it off and on again, and a passenger who switches theirs off alone. Each was seen in the game in a few sessions. | More sessions, with several players, and somebody who listens to that radio. |
| Characters, names, choices by looking, walks, a gesture of two | Seen in the game by one person, with a simulated second player: characters who follow, ride and give up their seat, names in several alphabets, a choice made on another player, with the key of what the player holds, keyboard or controller, the four walks, and something handed over. So were the repair of a vehicle, the cars of the police that start without their key, their lights without the siren, and a player on the ground who is put in a back seat. | A session with two real players, a choice on a vehicle and on a thing, the list of the people around, and the guards and the police that leave the player alone. |
| Weapons on the back and at the belt | Open to everybody: each game says what its player carries, and shows the ones of the others. | A first session that shows them. |
| Counters of the shops, robberies, lights, fireworks, what breaks in the town, gestures of a house, stations of a server, a searchlight, the last seconds before a death | Written, and tested outside the game with a stand-in for it. | A first session for each. |
| Protection by subject, and the PC of a banned player | Tested with simulated players: the presets, the trial, what is put back, the question of the menu. | A session of the game with honest players, to see that nobody is taken for a cheat. |
| Players behind a VPN | Lists with a label, marks behind a tunnel, refusals at the door: tested with simulated players. | A server behind a real tunnel. |
| A menu drawn at the points of the screen | Seen in the game on a screen enlarged to 125 percent: the picture, the pointer, the clicks and the wheel. Beside a game that takes the whole graphics card, a page of it draws 5 to 13 percent fewer frames than before. | The other scales, and the letters with accents, the lists and a second screen in the running game. |
| Doors, objects of the server, houses, previews, camera | Seen in the game, with one player. Since 0.1.2, a door that a player pushes opens for the others near it too: that was seen with the door of a shop and a gate, and a simulated second player. | A session with several players around the same door and the same house. |
| Gestures of the arms | `ped.pose` moves them, sleeves included, over whatever the legs do, as seen in the game on a man. Since 0.1.2, the hands go up at the wheel too. | The same look on a woman, and in a vehicle when a script asks. |
| Posture of the other players | They aim, walk, run, jump, climb, fall, swim, dive and reload on the screens of the others. One who aims keeps the weapon up, standing, walking, and once stopped, as measured in the game with a pistol and a rifle. Since 0.1.2, one who reloads does it with their hands, and the head of one who stands turns towards where they look, as seen with a simulated second player. A mouth moves while its player speaks, and a hand holds the can or the tool that its player really holds: neither was seen in the game yet. One who crouches has a knee on the ground there, and walks crouched since 0.1.2, one who sits down is seen on the same seat, one who strikes is seen doing it, and one who gets into a vehicle opens its door: all of that was seen in the game, with a simulated second player. | A session with two real players. One who runs while aiming holds the weapon low. |
| Money in the wallet of the game | Accounts work in scripts, in the console and in the panel. A pack puts the money of the game away on the screen, and the pages of a server show its own. | The game keeps its own money, and what it earns does not move the accounts. The client itself draws none of the accounts. |
| Reports from the games | The server collects frame times, refusals and what each game shows of the others. | The client says which players it shows, and not yet its frame times or its refusals. |
| HUD | Health, network, hint, voice, weapon in a match and notifications. | Armour, stamina, vehicle and compass. |
| Map | 256 marks for each client pack, with the icons of the game and a colour, and the point of the player on their own map, which a pack sets and takes away. | The way along the roads to that point has not been seen in a running game yet. Texts of your own on the marks. |
| Weapons | Give, equip, fill, read, count the rounds and take away. A server has [parts of its own](SYSTEMS-WORLD.md#parts-for-the-weapons), which are looks: an object that hangs on a weapon was seen in the game. | A session where a resource colours a weapon. There is no way yet to choose the parts that the game has itself, or a kind of rounds. |
| The event `playerDied` | Tells who died. The resource that decides the hits knows who did it. | The name of the killer and the weapon in the event itself. |
| Queue in the game | The server keeps up to 256 players in order, and the menu and a notice over the game tell each of them their place until one is free. Tested outside the game. | A full server with real players. |
| Languages | The menu, the words that kiwi6 draws over the game and the answers of the server speak 17 languages, and the server manager two. | A reading of fifteen of them, all but English and French, by people who speak them. The answers to the commands of the staff are in English. |
| Password of a server | The listing can say that a server has one. | Nothing asks for it yet: use the allow list. |
| Invitations | A join link works in the menu and in `servers.txt`, for any server. | Short codes, and links that open the game from a web page. |
| Community sign in | Optional and set by each server: the key of the client always works. The server can ask a community service whose account a player holds, and bans can name that account. [Its page](server/ACCOUNTS.md). | A first sign in with the real service: it has only been tested against a simulated provider. Only one service is supported, and the bridge players cannot sign in. |
| Inventory, missions, tickets, payments and appearance editor | Complete as [libraries](SYSTEMS-GAMEPLAY.md#libraries-and-developer-tools). | They are not in the server program yet. |
| Staff menu in the game | Commands in the chat, console and panel. | A menu. |

Complete in the code, and still waiting for a first check by a person in a running game: Homes, the
garage, the workshop and the saved looks and weapons of Fleet, Arena, Hits, Coop, Estate, Atelier, Bank
and Money, the examples Counters, Phone home and Radio, people and parked vehicles that `kiwi.npc` and
`kiwi.parked` place, what the animals of a pack do beside following, objects shown to some players only, a
player who is carried or led, most of the 284 newest objects to hold, a weapon put in the hand or taken
away on order, control of the vehicle, its paint and its engine by the server, a player put under
protection, a life given back by the server, what a game says of its player (weapon in hand, hidden
character, origin of a vehicle), a character kept quiet, the picture that a pack takes to black, the small
map that a pack reads or puts away, the volume of a sound that plays, a fall that hurts a character of the
server, the horn from a pack, the controller in the pages of a server, the five garage places, the density
of the streets and their quieter circles, the switches of the HUD, packs that recover, the return by itself
after a restart, the words of the server in the menu, an icon on the phone, the flight of the camera of a
moderator and that camera on a plane, a helicopter or a boat, a vehicle that the others see before its first
ride, the tyres, the doors and the windows that a script breaks, the brake lights and the engine of another
player's car, a player who climbs a ladder, changes seat or jumps out of a moving car, two buttons of a
controller as the radio key, the marks and the vehicles that a resource gives to the players of the bridge,
the furniture of a private interior, a visit to a house by invitation, a travel that leaves the vehicle
behind, the volume that a player gives to another one, the hands that stay still behind an open page with a
keyboard and a mouse, and voice. [Functions on trial](SCRIPTING.md#functions-on-trial) stay off until they
have had enough of them.
