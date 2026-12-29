![kiwi6: multiplayer for the servers you run](docs/assets/banner-dark.png)

# KIWI6 Beta

**Current version: [0.1.2 Beta](docs/releases/v0.1.2.md)** · [What changed](CHANGELOG.md)

**KIWI6 is in beta.** It works, some things are still rough, and updates come often. When something goes
wrong, [tell us](docs/PLAYING.md#report-a-problem): the menu prepares the report.

| **[Downloads](https://github.com/Kiwii22/kiwi6/releases/latest)** | **[Guides](docs/README.md)** | **[Community on Fluxer](https://fluxer.gg/uW83V4H6)** | **[Community on Discord](https://discord.gg/hXETTSKKeq)** | **[Report a problem](docs/PLAYING.md#report-a-problem)** |
|:-:|:-:|:-:|:-:|:-:|
| the newest version | play, host, write scripts | players, hosts, help | the same community | in three steps |

**The source code will be published later**, in this same place. Today you find here the programs, ready to
run, and all their guides.

**The complete multiplayer system for community servers: the client mod, the server and the bridge.**

Players press **F8** and choose a server. Hosts start one program and keep their world, their
players and their data on their own machine. There is no account to create, no central
service to depend on and no database to install.

![The home page of the kiwi6 menu over the game: the last server played, the featured servers, the favourites and the profile of the player](docs/images/menu-home.png)

| You want to | Download | Then |
|---|---|---|
| **Play**, on Windows 10 or 11 | `kiwi6-<version>-beta-player-windows.zip` | [Three steps](#play-in-three-steps) |
| **Play**, on Linux: to try | `kiwi6-<version>-beta-player-linux.zip` | [Proton or Wine](docs/INSTALL.md#linux) |
| **Play**, on macOS: to try | `kiwi6-<version>-beta-player-macos.zip` | [A layer for Windows](docs/INSTALL.md#macos) |
| **Play**, on a PS5: to try | A relay for the computer beside it | [What it takes](docs/INSTALL.md#ps5) |
| **Host a server**, on Windows | `kiwi6-<version>-beta-server-windows.zip` | [Five minutes](#host-in-five-minutes) |
| **Host a server**, on Linux x64 | `kiwi6-<version>-beta-server-linux-x64.tar.gz` | [Five minutes](#host-in-five-minutes) |
| **Host a server**, on Linux arm64 or on a Mac: to try | One archive for each processor | [Linux](docs/HOSTING.md#linux), [macOS](docs/HOSTING.md#macos) |

They are all in [the newest version](https://github.com/Kiwii22/kiwi6/releases/latest). The [table of platforms](#platforms) says what
works today on Windows, Linux, macOS and PS5.

**[Install](docs/INSTALL.md)** · **[Play](docs/PLAYING.md)** · **[Host a server](docs/HOSTING.md)** ·
**[All the systems](docs/SYSTEMS.md)** · **[Write scripts](docs/SCRIPTING.md)** ·
**[Customise](docs/CUSTOMISING.md)** · **[Documents](docs/README.md)**

| 241 systems | 12 gameplay systems | 1 UDP port | 30 updates a second | 17 languages |
|:-:|:-:|:-:|:-:|:-:|
| [described one by one](docs/SYSTEMS.md) | [with every server](#gameplay-systems) | game, voice, files and list | 10 to 240 by setting | in the menu, the game and the answers of a server |

Every screenshot on this page shows a real kiwi6 interface, with sample servers and sample
players. What is unfinished is said where it matters, and listed in one place:
[In progress](docs/SYSTEMS.md#in-progress).

## Contents

* [The tour](#the-tour): [menu](#the-menu-in-the-game), [server list](#server-list-and-discovery),
  [join](#join-with-a-review-arrive-under-one-page), [voice](#voice),
  [identity](#identity-and-protected-profile), [languages](#languages-and-comfort),
  [server](#the-server), [gameplay systems](#gameplay-systems),
  [scripting](#scripting-and-resources), [protection](#protection-against-cheating),
  [server manager](#admin-console-and-server-manager), [updates](#updates),
  [bridge](#the-bridge), [performance](#performance-and-reliability)
* [Play in three steps](#play-in-three-steps)
* [Host in five minutes](#host-in-five-minutes)
* [Platforms](#platforms)
* [Community](#community)
* [The source code](#the-source-code)
* [Documents](#documents)
* [Licence](#licence)

## The tour

### The menu in the game

![The list of servers in the kiwi6 menu: search, filters by style, language and tags, and the card of the selected server with its Join button](docs/images/menu-server-list.png)

**F8**, or the key that the player prefers, opens the whole client over the running game: home,
servers, favourites, history and settings. It works with the mouse, with the keyboard alone and
with a controller.

* Search and filter up to 10,000 servers by world, style, language, tag and open slots.
* Paste the link of any server, listed or not: it stays in the favourites.
* Each server has a card with all a player needs before joining: description, players,
  queue, files, voice and game mode.
* 500 favourites and the 30 last servers stay one click away, and Home starts with the last
  server played.
* On a screen that Windows enlarges, the menu and the pages of the servers are drawn at the real
  points of the screen, so small letters stay sharp.
* Help answers the usual questions, and [a problem report](docs/PLAYING.md#report-a-problem) is ready to
  copy. kiwi6 sends none of it by itself.

[The menu, system by system](docs/SYSTEMS-PLAYERS.md#the-menu-in-the-game) · [Playing](docs/PLAYING.md)

### Server list and discovery

![A search in the list of servers: the word racing keeps the matching servers, with their players, queue, language and tags](docs/images/menu-search.png)

A list that nobody owns: the servers hold it between them. Each one signs its own card and gives the
list of those it knows. The menu asks several of them, then asks every server of the list itself.

* A server is private until its owner lists it.
* One server that runs is enough to give the list. There is no site to trust, to pay or to lose.
* A server behind a tunnel is in the list too, and holds it for the others. The address of its machine
  stays unknown.
* Nobody can publish your server under another name or at another address. One that has not answered your
  computer yet is marked **Not verified**.
* The link of a server, pasted in the menu, adds it with no list at all.
* A directory sorts its servers by the players online, then by the time online: no payment changes a
  place. A community will be able to run its own: the program comes later, with the source code.

A new client asks a few first servers and the public BitTorrent DHT, then learns the others from them. This
network was tested between real servers on one computer, tunnels included. It has been on the Internet since
0.1.1, so it is still young.

[Server list and discovery](docs/SYSTEMS-PLAYERS.md#server-list-and-discovery) · [Directory service](docs/SYSTEMS-SERVER.md#directory-service)

### Join with a review, arrive under one page

![The kiwi6 menu during a session: a bar names the server and offers to disconnect](docs/images/menu-session-bar.png)

The player confirms what they join: the server, the nickname and the microphone. One click is
enough: a game that is not ready is waited for, and the menu says what it waits for. One page
then covers the wait, from the click on Join to the world of the server, with the step under
way and the share of the files already there.

* Files are checked one by one, and the next visit downloads only what changed.
* A lost line keeps the place, the character and the vehicles for 60 seconds, and the screen
  says that kiwi6 is trying to get back.
* When a server restarts or the line is cut for longer, kiwi6 brings the player back by itself, for
  ten minutes. A resource can announce the restart, and the menu counts down to it.
* When something stops a connection, the menu says what: a newer client is needed, a mod is not
  accepted and which one, or access is denied. Under it stand the words of the team of the server.
* A session that ends says why, with a button to join again.

[Join with a review](docs/SYSTEMS-PLAYERS.md#join-with-a-review) · [Session resume](docs/SYSTEMS-PLAYERS.md#session-resume)

### Voice

![The voice settings of the kiwi6 menu: the microphone switch, the way to talk, the talk key and the microphone test](docs/images/menu-voice.png)

Proximity voice that fades with distance, radio channels, groups and calls, in Opus at
48 kHz. The server passes the voices on and never decodes one.

* The microphone is on at the first start, with push to talk on the **N** key, and a line on
  the screen says so.
* In the settings, the player turns it off, changes the talk key, switches to always on or
  runs a test that stays on the computer.
* A radio channel has its own key, **Caps Lock** until the player chooses another one or a button of
  the controller. A microphone that gives nothing is told once.
* The staff mutes a player, a script blocks one listener, and a player silences another on
  their own computer.

Voice is built and tested between simulated clients. A session with people who listen is
still to be recorded: see [In progress](docs/SYSTEMS.md#in-progress).

[Voice and chat](docs/SYSTEMS-PLAYERS.md#voice-and-chat) · [Voice for hosts](docs/server/VOICE.md)

### Identity and protected profile

![The first start of the kiwi6 menu: the player chooses a nickname, with no account and no password](docs/images/menu-first-start.png)

No account and no password. Each player is a key made on their own computer, and the user
account of the system protects it.

* Servers know a player by that key from visit to visit, and players know a server by its
  fingerprint, whatever its address.
* A profile moves to another computer with an encrypted backup and a separate key file.
* `/link` joins the clients of a player into one character.
* A server may ask to know the PC of a player again, so that a ban holds. The menu asks the player
  first, and only prints leave the computer.
* A server may add an optional sign in with a community account. It is new, and tested only
  against a simulated provider.

[Identity and access](docs/SYSTEMS-PLAYERS.md#identity-and-access) · [Accounts for hosts](docs/server/ACCOUNTS.md)

### Languages and comfort

![The list of servers of the kiwi6 menu in Arabic, laid out from right to left](docs/images/menu-arabic.png)

17 languages, each one complete, with Arabic from right to left: English, French, Indonesian,
German, Spanish, Italian, Dutch, Polish, Brazilian Portuguese, Turkish, Russian, Arabic, Thai,
Japanese, Korean, Simplified Chinese and Traditional Chinese. The words that kiwi6 writes over the
game and the answers of a server follow the language of the menu. All but English and French still wait
for a reading by people who speak them.

* Night, day and system themes, opaque panels and reduced motion.
* High contrast that a test holds at 7 to 1 for every text of the menu, and palettes for colour
  vision.
* An interface from 80 to 150 percent and text from 90 to 200 percent, with a preview of each
  choice.
* The whole menu works with a controller and with the keyboard alone.

| Settings | Day theme |
|---|---|
| ![The settings of the kiwi6 menu: the language, the theme, the sizes of the interface and of the text, the colour palette and the high contrast, with a preview](docs/images/menu-settings.png) | ![The list of servers of the kiwi6 menu with the day theme](docs/images/menu-day-theme.png) |

[Languages](docs/SYSTEMS-PLAYERS.md#languages) · [Accessibility](docs/SYSTEMS-PLAYERS.md#accessibility)

### The server

![Hosting kiwi6: one program with its settings, its systems and its data in one folder, and the server manager in the browser](docs/assets/hosting.png)

One program and one folder. The first start writes the settings, with a comment for each
one, and the key of the server.

* **One UDP port** for the game, the voice, the files, the server list and the bridge, over
  QUIC with TLS 1.3.
* **A fixed tick**: 30 updates a second by default, 10 to 240 by setting, on several threads.
* **Each player receives what is near and nothing else.** On a full line, the nearest and
  fastest go first, and nothing waits more than a second.
* **Admission by setting**, from 1 to 4,096 places, with a queue of up to 256 players, an
  allow list and limits that change live.
* **Other players in full**: the name of their launcher or the one that your server gives them,
  character, clothes, vest, weapon in the hand, on the back and at the belt, phone, vehicle and
  gestures, up to 128 players around you.
* **One radio in a car**: all who sit in a vehicle hear the station of its driver, with nothing to
  set, and a server can add stations of its own.
* **One world for everyone**: the hour, nine weathers, the traffic, the people in the streets
  and the police are yours to set.

What players share in the world: the players and what they show, the doors that they push, then the
doors, the objects, the vehicles, the characters, the animals, the lights and the fireworks of your
resources. The traffic, the people in the streets and what a script stands there for one player stay
local to each game.

[Connection and network](docs/SYSTEMS-PLAYERS.md#connection-and-network) · [World synchronisation](docs/SYSTEMS-WORLD.md#world-synchronisation) · [Hosting](docs/HOSTING.md)

### Gameplay systems

Twelve systems come with every server, written on the same script API as your own
resources. You choose which ones run and you set each one.

| System | What it gives | Players or staff use |
|---|---|---|
| **[Homes](docs/SYSTEMS-GAMEPLAY.md#homes)** | A house per player: a front door that locks, shared keys, a private interior, furniture and a garage. | `/enter`, `/house` |
| **[Fleet](docs/SYSTEMS-GAMEPLAY.md#fleet)** | Vehicles, garage, workshop, looks and weapons of each player, kept by the server from visit to visit. | `/garage`, `/car`, `/park`, `/look`, `/arms` |
| **[Arena](docs/SYSTEMS-GAMEPLAY.md#arena)** | Matches with 52 weapons in eight classes, where the server resolves every shot. | `/arena`, `/equip` |
| **[Hits](docs/SYSTEMS-GAMEPLAY.md#hits)** | Fights between players under the rules of the server, which judges each hit. | `hits` in the console |
| **[Coop](docs/SYSTEMS-GAMEPLAY.md#coop)** | A story route for two players, with shared checkpoints and a reward for each one. | `/coop` |
| **[Estate](docs/SYSTEMS-GAMEPLAY.md#estate)** | Deeds and keys on the buildings of the world, with a passage behind each door. | `/estate` |
| **[Atelier](docs/SYSTEMS-GAMEPLAY.md#atelier)** | The fitting room: try a character, an outfit or a part before keeping it, with eight saved looks. | `/atelier` |
| **[Moderation](docs/SYSTEMS-GAMEPLAY.md#moderation)** | Staff actions with a level for each one, written in the log and taken back when the role ends. | the roles of the staff |
| **[Anticheat](docs/SYSTEMS-GAMEPLAY.md#anticheat)** | Three ready presets, compatible, strict and off, on top of the checks of the engine. | one settings file |
| **[Bank](docs/SYSTEMS-GAMEPLAY.md#bank)** | Accounts, a shop with stock limits and job rewards, where an order sent twice is charged once. | `/balance`, `/bag` |
| **[Money](docs/SYSTEMS-GAMEPLAY.md#money)** | Wallet, gifts between players and laundering of dirty money on the accounts of the server. | `/wallet`, `/give`, `/launder` |
| **[Welcome](docs/SYSTEMS-GAMEPLAY.md#welcome)** | Greets each player and tells who is online. | `/players`, `/whoami` |

Four smaller resources are examples to copy: [counters](docs/systems/counters.md) for shops of
your own at the counters of the game, a [page on the phone](docs/systems/phone.md), a whole
[home screen](docs/systems/phone-home.md) for it, and a [radio station](docs/systems/radio.md)
with your music.

The systems are complete in the code and start with the server in its tests. Most of them
still wait for a first check by a person in a running game: the list is in
[In progress](docs/SYSTEMS.md#in-progress).

### Scripting and resources

![A kiwi6 resource: a folder, a manifest and two Luau scripts, one in the game of each player and one on the server, that talk by events](docs/assets/resources.png)

A resource is a folder, a small file and Luau scripts: one side on the server, one side in
the game of each player, linked by events.

* Limits for each resource: a script that loops or fills its memory only stops itself.
* Start, stop or update one resource while everyone plays.
* A database for each resource, transactions, shared state, permissions, and HTTP requests
  to the hosts that the owner lists and to no others.
* Pages in HTML, CSS and JavaScript over the game, for the mouse, the keyboard and the controller, and
  packs that run in it with the client API: player, character, weapons, vehicle, map, pages and markers.
* Orders on characters, vehicles and weapons, each with a receipt of what the game really did.

| With | A resource can |
|---|---|
| **The players** | Write the name of their character over their head, and have one player choose another, a vehicle or a thing by looking at it, with a key. Keep somebody down until help comes, carry them, lead them, seat them in a vehicle, give them back a life. Give a vest whose points take the hurts first. Decide who comes in, with a word for whoever waits or is turned away. |
| **The characters** | Give any of 1,013, dress them from 6,311 wearables, change the shape of the body, keep whole looks and put them back on. Play movements and gestures, change the walk, sit them on a chair, a bench or a sofa, have them sleep, shower or cook in a house, and join two players in one gesture that begins at the same moment in both games. |
| **People and animals** | Put guards, fugitives, clients and animals in the world, the same for everybody, who walk, follow, keep a place, fight, drive and can be hurt. |
| **The hands and the phone** | Hang one of 1,532 objects made for a hand, for everybody to see. Put a page of its own on the phone that the character holds, or an icon beside those of the game, and keep the photos that players take and share. |
| **The vehicles** | Bring out and fit 325 models with 36,566 parts, paint and tune them, lock them, fill their tank, hold a siren, sound the horn, turn a searchlight. Leave one in the street for whoever comes, on its stand and with its damage. Repair one or put it back on its wheels from outside, unless your server keeps the repairs for its garages. |
| **The weapons** | Give, fill and take away 117 of them, count their rounds, hang parts of your own on them, judge each hit, and show the grenades of the others. |
| **The world** | Lock doors and share their keys, stand objects for everybody or for a few, empty a house or furnish it in another style, light a stage, fire a firework, put back what the players broke. |
| **The shops and the police** | Sell at the counters of the game from your own accounts, hear of a robbery, and give a player a wanted level or take it away. |
| **One player alone** | Stand a customer, a shopkeeper, a guard who rides with them or a dog that follows them, hold their view, mark their map, offer choices on the buttons of the game, play sounds of its own at a place, put a station on their radio and a look over their picture, or take it to black for a while. |

Many of these were seen in the running game, by one person at a time. The newest ones ran outside the
game only, with a stand-in for it: the people and the animals that everybody sees, the counters, the
lights, the fireworks, the black screen and the seconds before a death.
[In progress](docs/SYSTEMS.md#in-progress) names what is left to see.
[Functions on trial](docs/SCRIPTING.md#functions-on-trial) stay off until the game starts with their name.

[Scripting](docs/SCRIPTING.md) · [Scripting the world](docs/SCRIPTING-WORLD.md) · [Script API](docs/SCRIPT-API.md) · [Client API](docs/CLIENT-API.md) · [Customising](docs/CUSTOMISING.md)

### Protection against cheating

![The players of a server in the kiwi6 server manager, each with Money, Record, Kick and Ban, and the active bans below with their reason, their author and the time left](docs/images/manager-players.png)

The server judges, on its own clock. One table of its settings says what it accepts from the games:
vehicles, weapons, hits, health, moves, speed, money. Each subject is allowed, watched or blocked, and
three presets set them all.

* Rules on every state that a client sends: teleport, speed, a pace that nobody holds, health, highest
  health, change of model, edges of the map, clock, flags and kind.
* The hits that no game does stop at the server: too far, too strong, too many, or from a dead player.
* A trial first: the server says what it would have blocked, and blocks nothing.
* A suspicion score with points that time forgives. Nobody is kicked or banned until the
  owner writes a threshold.
* Evidence for each break: what broke which rule, with the values.
* Scripts announce the moves they make, and staff can be exempt.
* Each server accepts every mod, a list of mods or none, and names the file to whoever it turns away.
* A ban can hold the PC of a player who agreed to be known again.
* A server may ask its players to keep the last fifteen seconds before each of their deaths, on their own
  computer, for a death that is disputed. Each player agrees first, sees the pictures, then sends them or not.
* A shield in the list marks the servers whose protection holds for every player.

It is tested with simulated players. A session of the game with honest ones is still to come.

[Staff, moderation and server checks](docs/SYSTEMS-SERVER.md#staff-moderation-and-server-checks)

### Admin console and server manager

![The overview of a server in the kiwi6 server manager: players, queue, tick time, entities, time online, network figures, and how to join, with the address and the invitation to copy](docs/images/manager-overview.png)

The server manager is a local page in the browser. It creates servers, checks their
configuration, starts and stops them, and gives the link that invites players. It speaks English and
French.

| Create a server | Resources | Backups |
|---|---|---|
| ![The form that creates a server in the kiwi6 server manager: name, region, language, player slots, who can join, public address and port](docs/images/manager-new-server.png) | ![The resources of a server in the kiwi6 server manager, each with its state, its figures and its Restart and Stop buttons](docs/images/manager-resources.png) | ![The backups of a stopped server in the kiwi6 server manager, each with Verify and Restore a copy](docs/images/manager-backups.png) |

* Several servers from one page, each with its folder, its ports, its region and its key.
* A form for every common setting, checked before the start. What you write by hand in the files of the
  server stays.
* Pause admissions, change the capacity live, and plan a stop, a restart, a backup or an
  update up to 24 hours ahead. What comes after a stop is checked before it.
* A server behind a tunnel shows the address of the tunnel alone, never the one of your computer.
* Verified backups of identity, data, resources and settings, with a sum for each file. A
  restore writes a separate copy.
* Players, money and resources from the browser, and up to 32 servers on other machines.
* Bans with their reason, their author and their length, from 30 minutes to 4 weeks or until you
  lift them.

Around it: a console with commands, a remote console proved by key, JSON events for a panel
of your own, Prometheus metrics, two health pages and 30 days of logs.

[Server manager](docs/SERVER-MANAGER.md) · [Running a server](docs/SYSTEMS-SERVER.md#running-a-server)

### Updates

![Maintenance and updates in the kiwi6 server manager: a planned action, the update mode, the install hour and the result of the last check](docs/images/manager-maintenance-and-updates.png)

* **The client updates itself.** It looks for a new version while you play, downloads it in the background
  and runs it after one or two more starts of the game. When the new version does not start, the previous one
  comes back. A switch in the settings turns it off.
* **A server updates when it starts.** It takes the new version before anybody can join, after a copy of its
  databases. The server manager does it at the hour you choose, once the last player has left. When the new
  version does not start, the previous one comes back. One line in the settings turns it off.
* **Or with the players inside.** Since 0.1.2, type `update in 5` in the console of the server: a countdown
  tells everybody, and [the kiwi6 players keep their place](docs/UPDATES.md#with-the-players-inside) while the new
  version takes over.
* **Signed releases.** A release manifest, signed with Ed25519, names each package with its
  size and its SHA-256. The release key stays offline.
* **Three addresses.** When the site of the releases does not answer, its mirror or GitHub is enough.
* **Versions that live together.** Old and new clients and servers keep working together.

![The updates in the settings of the kiwi6 menu: the new version installs by itself, and a switch turns that off](docs/images/menu-update-notice.png)

The two pictures show sample data. All of it was tried with a stand-in for the site of the releases, and the
client did a whole update in the game from a test site. The first one that players and hosts receive for real
is the one from 0.1.1 to the version after it.

[Updates](docs/UPDATES.md)

### The bridge

![One UDP port for every client: kiwi6 clients reach the server, compatible clients come in through the bridge](docs/assets/one-port.png)

The compatibility bridge puts the players of a compatible client and the kiwi6 players in
one world, with one chat and one limit of players.

* Both clients use the same UDP address, sorted by their first packet.
* The hour, the weather, the streets and the police reach every game.
* The voices of a call, a group and a radio channel cross, and so do the clothes, the lights and the
  siren of a vehicle.
* One ban list for everyone, with its reason shown.
* It runs inside the server program, off until the owner turns it on, and nothing else needs it.

Both directions were seen in the game, by one person at a time with simulated players, and with builds 198 and
214 of the compatible client: joining, the players of the other client in their place, and the hits. On a kiwi6
server, so were the clothes both ways, a driven vehicle, a kick with its reason and the return after a
restart. Outside the game, a kiwi6 client joined compatible servers of five builds. The voice between the
two clients ran there only.

For the players of the bridge, orders cover vehicles, moves and protection today. Parts of a vehicle, looks
and weapons are in progress.

[Compatibility bridge](docs/SYSTEMS-SERVER.md#compatibility-bridge) · [The bridge](docs/BRIDGE.md)

### Performance and reliability

Measured outside the game, with simulated players on one machine. These figures show the work
of the engine, not the number of players that your own machine will hold.

| Test | Result |
|---|---|
| 128 players in one crowd, on a local network | Half of the positions reach the other players within 4.4 ms, 95 percent within 12.2 ms. The server takes a fifth of one processor core and 54 MiB. |
| 40 players, 80 ms of round trip, 5 percent of the packets lost | Half of the positions reach the others within 84.5 ms, and 80 of them are the trip itself. 99 percent arrive within 88.3 ms. |
| 256 players in one crowd | No late tick. 99 percent of the ticks under 7.1 ms, out of the 33 ms that a tick has. |
| 512 players in one crowd | Half of the positions reach the others within 10.3 ms. 99 percent of the ticks under 29.1 ms, and 12 late ones in a minute. |
| 100 players and 256 characters of the server, in one street | Half of the ticks under 4.0 ms, 99 percent under 5.6 ms. |
| 30 minutes of load, 2,423 arrivals | Nobody lost, and a memory that stays flat after ten minutes. |
| A click in a page of a resource | Answered by its script in 2.1 ms, and by the server in 17.8 ms, on average. |
| 32 players who arrive and dress at the same time | No frame of the game waits more than 9.2 ms for their clothes. |
| 60 players cut for 2 s, twice | 60 of 60 back within 3 s, both times. |

* Fifteen parts of the engine forbid unsafe code, and 14 fuzzing targets cover what reads the network or a
  setting.
* Over 6,900 tests in Rust, 250 for the menu and 220 more in a browser, 250 for the server manager, and
  more than 250 programs that test the part of the client that talks to the game.
* Size, rate, count and depth are checked before any work starts.
* A stop is announced: each client is told, the data is saved, then the server closes.

[Security by design](docs/SYSTEMS-SERVER.md#security-by-design) · [Measurements](docs/SYSTEMS.md#measurements)

## Play in three steps

1. [Download](https://github.com/Kiwii22/kiwi6/releases/latest) the archive for players, `kiwi6-<version>-beta-player-windows.zip`.
   Linux and macOS have theirs, [to try](#platforms).
2. Extract it into the folder where your launcher loads native mods.
3. Start the game, press **F8** and choose a server.

Your server is not in the list? [Paste its link](docs/PLAYING.md#add-a-server-yourself) in the
menu. [Installing](docs/INSTALL.md) has the details, and the [table of platforms](#platforms)
says what works today.

## Host in five minutes

1. [Download](https://github.com/Kiwii22/kiwi6/releases/latest) the server archive for your system and extract it into a folder of
   its own.
2. Start the server:

   ```sh
   ./kiwi6-server
   ```

3. Open UDP port **30200**, then [send your players one link](docs/HOSTING.md#invite-your-players):
   your address and the fingerprint that the server prints.

Everything else is in [Hosting](docs/HOSTING.md): settings, systems, staff, server list,
backups and running as a service.

A server is private until its owner lists it. A listed server also announces itself on the
public BitTorrent DHT, where anyone can read its address, unless a tunnel hides it or
`[discovery] dht = false`. An unlisted server announces nothing and players join it with its
link. It still reads the public lists, unless `[discovery] enabled = false`.
[Listing](docs/server/LISTING.md) says how to choose.

## Platforms

| Platform | Play | Host |
|---|---|---|
| **Windows** 10 and 11, 64 bit | **Works today.** One archive, with the bridge inside. | **Runs today**, tested with simulated players, and with the game by one person at a time. |
| **[Linux](docs/platforms/linux.md)** | **To try.** An archive for Proton or Wine. The network, the menu, the voice and the profile work under Wine with a stand-in for the game. Nobody has played in the game itself yet. | **Runs today** on x64, tested with simulated players. It needs glibc 2.28 or later: Ubuntu 20.04, Debian 10, Red Hat Enterprise Linux 8 and newer. For arm64, an archive to try: it ran under emulation, and nobody has started it on an ARM computer yet. |
| **[macOS](docs/platforms/macos.md)** | **Never tried.** An archive for a Mac where a layer such as CrossOver already runs the game. | **To try.** An archive for each processor, for macOS 13 or later. Nobody has started it on a Mac yet. |
| **[PS5](docs/platforms/ps5.md)** | **To try, by people who already have what it takes.** A relay on a computer beside the console, with Windows, Linux or macOS, carries one player: walking, driving, names, clothes, hits, chat and voice. It was tried with simulated consoles only. No application for the console is supplied. | No server runs on it. |

The measurements on this page come from tests with simulated players, and no server with
real players is recorded yet. [In progress](docs/SYSTEMS.md#in-progress) says what each
platform still misses.

## Community

**[Join the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) or [on Discord](https://discord.gg/hXETTSKKeq).** Players and hosts
meet there, and so does the team:

* ask for help to install kiwi6, to join a server or to run your own;
* talk with other players and other hosts;
* say what you think of the beta, and what you would like to see next;
* hear of the new versions.

The two buttons of the community, at the top of the menu in the game, open the same places in your browser. A
problem of kiwi6 can go there, or on [the page of the problems](https://github.com/Kiwii22/kiwi6/issues), where it stays until it is
solved: [how to report one](docs/PLAYING.md#report-a-problem).

## The source code

**It will be published later, in this same place**: the client, the server, the bridge and the engine that
they share. Nothing waits for it: the programs of this page run as they are.

What you can read and change today:

* **The twelve gameplay systems and the four examples.** They are Luau scripts, in the folder `systems/` of the
  server archive: copy one, change it, and make it your own.
* **The server manager**, in the folder `server-manager/` of the same archive.
* **The guides**, with every function that a script may call: the [script API](docs/SCRIPT-API.md) of the
  server and the [client API](docs/CLIENT-API.md) of the game.

## Documents

| I want to | Read |
|---|---|
| Install kiwi6 and join a server | [Installing](docs/INSTALL.md), [Playing](docs/PLAYING.md) |
| Run a server | [Hosting](docs/HOSTING.md), [Server manager](docs/SERVER-MANAGER.md) |
| List a server, or stay unlisted | [Listing](docs/server/LISTING.md), [Hosting](docs/HOSTING.md#appear-in-the-server-list) |
| Keep cheats and banned players out | [Protection](docs/server/PROTECTION.md), [Mods](docs/server/MODS.md), [Knowing a PC again](docs/server/MACHINES.md) |
| Set up voice, accounts and money | [Voice](docs/server/VOICE.md), [Accounts](docs/server/ACCOUNTS.md), [Money](docs/server/MONEY.md) |
| See all that kiwi6 does | [The systems](docs/SYSTEMS.md) |
| Write gameplay | [Scripting](docs/SCRIPTING.md), [Script API](docs/SCRIPT-API.md), [Client API](docs/CLIENT-API.md) |
| Dress characters, give and tune vehicles, give weapons | [Customising](docs/CUSTOMISING.md) |
| Know how updates work and what changed | [Updates](docs/UPDATES.md), [Changelog](CHANGELOG.md) |
| Ask for help, or say what I think of the beta | [The kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) or [on Discord](https://discord.gg/hXETTSKKeq) |
| Report a problem | [In three steps](docs/PLAYING.md#report-a-problem) |
| Report a security problem | [Security](SECURITY.md) |
| Use the name or the logo | [Name and logo](TRADEMARKS.md) |

## Licence

kiwi6 is under the PolyForm Noncommercial License 1.0.0. It is free for
every use that is not commercial: play, run a server, change it, share it. A commercial use,
such as a server that sells access or items for real money, needs the written agreement of
the owner first. The terms are in [LICENSE](LICENSE), and [COMMERCIAL.md](COMMERCIAL.md)
says what counts as commercial and how to ask. The libraries, fonts and icons that kiwi6
includes are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), each under its own
terms.

*kiwi6 is compatible with SixM servers and clients through the bridge.*
