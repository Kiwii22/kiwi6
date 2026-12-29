# Hosting a kiwi6 server

![A kiwi6 server in four steps: run the program, change the settings you need, choose the systems, then open the port and send one line to your players](assets/host-quickstart.png)

A kiwi6 server is one program and one folder. There is no account to create, no database to
install and no other service to run. This page goes from the first start to a public server
with its systems and its staff.

| Platform | Hosting today |
|---|---|
| **[Windows](#windows)**, 64 bit | Runs today, tested with simulated players, and with the game by one person at a time. A server with real players is not recorded yet. |
| **[Linux](#linux)**, x64 | Runs today, tested with simulated players. It needs glibc 2.28 or later. A server with real players is not recorded yet. |
| **[Linux](#linux)**, arm64 | To try. It needs glibc 2.28 or later too. It ran under emulation with simulated players, and nobody has started it on an ARM computer yet. |
| **[macOS](#macos)**, Apple silicon and Intel | To try, on macOS 13 or later. Nobody has started it on a Mac yet. |
| **[PS5](#ps5)** | No server runs on the console. |

The archives are on [the page of the releases](https://github.com/Kiwii22/kiwi6/releases/latest). When it does not answer, its mirror
and GitHub have the same files: <https://git.gtahub.pk/kiwi/kiwi6/releases> and
<https://github.com/Kiwii22/kiwi6/releases>.

On this page: [first start](#first-start) · [invite your players](#invite-your-players) ·
[commands](#commands) · [settings](#settings) · [the systems](#the-systems) ·
[game rules](#game-rules) · [your own resources](#your-own-resources) ·
[staff and moderation](#staff-and-moderation) · [backups](#backups) ·
[server list](#appear-in-the-server-list) ·
[compatible clients](#players-of-a-compatible-client) · [server manager](#server-manager) ·
[health and metrics](#health-and-metrics) ·
[if something goes wrong](#if-something-goes-wrong) · [get help](#get-help)

## Windows

1. [Download](https://github.com/Kiwii22/kiwi6/releases/latest) `kiwi6-<version>-beta-server-windows.zip` and `SHA256SUMS`.
   Check the archive in PowerShell: the value must equal its line in `SHA256SUMS`.

   ```powershell
   Get-FileHash .\kiwi6-<version>-beta-server-windows.zip -Algorithm SHA256
   ```

2. Extract it into a folder of its own, open a terminal there and start the server:

   ```powershell
   .\kiwi6-server.exe
   ```

3. Let the firewall of Windows accept the program, then forward UDP port **30200** on your
   router.

To keep the server running without a window, start it from a scheduled task or a service
wrapper, with the folder of the server as working directory.

## Linux

1. [Download](https://github.com/Kiwii22/kiwi6/releases/latest) `kiwi6-<version>-beta-server-linux-x64.tar.gz` and `SHA256SUMS`,
   check the archive and extract it:

   ```sh
   sha256sum --check --ignore-missing SHA256SUMS
   tar -xzf kiwi6-<version>-beta-server-linux-x64.tar.gz
   cd kiwi6-<version>-beta-server-linux-x64
   ```

   For a machine with an ARM processor, the name ends in `linux-arm64` instead.

2. Start the server:

   ```sh
   ./kiwi6-server
   ```

3. Open UDP port **30200** in the firewall, for example with `sudo ufw allow 30200/udp`.

The server needs glibc 2.28 or later: Ubuntu 20.04, Debian 10, Red Hat Enterprise Linux 8 and newer.
`ldd --version` shows the glibc of your machine. The server was started on Ubuntu 22.04 and 26.04; for the
others, this follows from what the program asks for.

To run it as a service, give it an account of its own and a systemd unit:

```ini
[Unit]
Description=kiwi6 server
Wants=network-online.target
After=network-online.target

[Service]
User=kiwi6
WorkingDirectory=/srv/kiwi6
ExecStart=/srv/kiwi6/kiwi6-server
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`systemctl stop` ends it cleanly. A service has no console to type in: use the
[remote console](#staff-and-moderation). With this unit, `quit` leaves the server stopped, and the server starts
again by itself after a crash or after `handover`. `update` needs nothing from the service.

**A server that is not newer than 0.1.1** ends `handover` like `quit`, and this unit then leaves it stopped. Write
`Restart=always` in its unit, run `systemctl daemon-reload`, and stop it with `systemctl stop` rather than with
`quit`. You can put `Restart=on-failure` back once it runs a later version.

The server asks for network buffers of 16 MiB. Linux gives less when `net.core.rmem_max` and
`net.core.wmem_max` are lower, and the server says so in its log. Raise both for a busy
server.

## macOS

**To try.** The server is built for macOS 13 or later and was checked without a Mac: nobody has started it on
one yet. For players who count on your server, host on Windows, on Linux or on a rented machine.

1. [Download](https://github.com/Kiwii22/kiwi6/releases/latest) `kiwi6-<version>-beta-server-macos-apple-silicon.tar.gz`, or
   `kiwi6-<version>-beta-server-macos-intel.tar.gz` for an Intel processor, and `SHA256SUMS`.
2. In the Terminal, in that folder, check the archive, extract it with `tar` rather than with a double click, and
   enter its folder. The first command must answer the line of that file in `SHA256SUMS`:

   ```sh
   shasum -a 256 kiwi6-<version>-beta-server-macos-apple-silicon.tar.gz
   tar -xzf kiwi6-<version>-beta-server-macos-apple-silicon.tar.gz
   cd kiwi6-<version>-beta-server-macos-apple-silicon
   ```

3. macOS marks what a browser downloads, and stops a program that Apple did not check, such as this one. Take the
   mark away once you have checked the archive, then start the server:

   ```sh
   xattr -d com.apple.quarantine kiwi6-server
   ./kiwi6-server
   ```

   `No such xattr` is a good answer: there was no mark.
4. macOS asks once whether the program may accept connections: allow it. Forward UDP port **30200** on your
   router.

[kiwi6 on macOS](platforms/macos.md#host) says what to tell us after a try.

## PS5

No server runs on the console. Use another platform of this page: a player on a PS5 joins it like
the others. [Installing](INSTALL.md#ps5) says where these players stand.

## First start

The first start writes what is missing and runs. The next ones use what is there. Each start first looks for
[a new version](UPDATES.md#a-server-that-you-start-yourself) of the server, and takes it before anybody can join.

```text
kiwi6-server/
  server.toml            your settings, with a comment for every key
  data/                  the key of the server, its databases, their daily copies, pictures
  logs/                  one file a day, kept 30 days
  resources/             yours to make: the systems and your own resources
  server.override.toml   if you want one: read over server.toml
  gateway.toml           if you want it: players of a compatible client
```

The settings suit the machine: 32 players on a computer that may also run the game, 128
players on a Linux machine with no desktop. Keep the `data` folder safe and private. It
holds the key that the clients of your players check: without it, your server gets another
fingerprint.

`quit`, Ctrl+C, and SIGTERM on Linux and macOS, all stop the server cleanly: it tells the
players, saves and closes. Closing the input of the console leaves it running.

## Invite your players

Once it is ready, the server prints its fingerprint:

```text
Native server listening on [::]:30200  fingerprint <64 characters>
Use help for commands and quit to stop.
```

The join link of your server is your public address and that fingerprint:

```text
kiwi6://join/play.example.org:30200?fp=<fingerprint>
```

The [server manager](#server-manager) shows this link under **How to join**, with a button that
copies it. It works in two ways:

* **Pasted in the menu.** The player opens the menu with F8, chooses **Find by address**, or
  **Add a server by address** while the list is empty, and pastes the link. The server goes to
  their favourites and stays there, even if no list shows it. An address without its fingerprint
  is enough only for a server that [appears in the server list](#appear-in-the-server-list).
* **Written in a file.** The link, a space and the name of your server make one line of a text
  file named `servers.txt`, [beside the files of the client](PLAYING.md#find-a-server). Better
  still, give your players the client archive with that file already in it: your server is in
  their list from the first start.

  ```text
  kiwi6://join/play.example.org:30200?fp=<fingerprint> My server
  ```

The fingerprint proves to each client that it reached your server and nobody else's. To try
the server from the same computer, write the link with `127.0.0.1:30200`.

To be found by players who do not know you,
[appear in the server list](#appear-in-the-server-list).

## Commands

```text
kiwi6-server                       run the server of this folder
kiwi6-server check                 check the settings, start nothing
kiwi6-server fingerprint           print the fingerprint of the server
kiwi6-server console --show-key    print your key for the remote console
kiwi6-server run --config server.toml --gateway gateway.toml --console json
```

`--console json` writes one JSON object per line, for a panel or a supervisor of your own.

These are typed in the console. `help` prints them all.

| Command | What it does |
|---|---|
| `status`, `players`, `traffic` | The state of the server and its release, who is there, what the network carries. |
| `network`, `network 12` | The lists of addresses that the server reads, and the kinds of network of a player. |
| `admissions pause`, `admissions resume` | Closes the door without sending anyone away, and opens it again. |
| `admissions limits 48 8` | Changes the number of players and the queue while people play. |
| `kick 12 spam` | Sends a player away, with a reason. |
| `ban 12 7d spam`, `banip`, `unban`, `bans`, `find` | Bans a player, a key, an address or a network for `30m`, `12h`, `7d`, `4w` or `perm`. |
| `banpc 12 7d spam`, `machines` | Bans a player with the PC they came from, on a server that [asks its players](server/MACHINES.md), and counts who agreed. |
| `mute 12 10`, `unmute`, `say`, `tell` | Silences a player for 10 minutes, speaks to everyone or to one player. |
| `blocks` | Who no longer hears whom: the players that others silenced for themselves. |
| `evidence 12` | What the checks recorded about a player. |
| `devices 12`, `community 12` | The clients linked to the account of a player, and their community account. `remove` at the end takes one off. |
| `bucket 12 3` | Moves a player to another instance of the world. |
| `entities count`, `entities list` | The vehicles, people and objects of the server, by kind, owner or place. `entities remove` takes them away, once the line ends with `confirm`. |
| `resources`, `resource restart fleet` | Lists the systems and resources, starts, stops or restarts one while people play. |
| `money 12` | Reads the accounts of a player, and changes them. |
| `bugs`, `bug 3` | The reports that players left with `/bug`, once `[chat] bug_reports` is on. |
| `photos` | Which players keep the most [photos](server/PHOTOS.md), and reads or erases one. |
| `moments`, `moments 12`, `moments ask 12` | The [last seconds before a death](server/MOMENTS.md) that players sent, the deaths that a player can be asked for, and the question itself, once `[moments]` is on. `moments read` writes the pictures of one for your team, and `moments erase` erases it. |
| `set`, `setr`, `sets`, `get` | Writes and reads a variable: for the server, for its clients, or published in the list. |
| `backup`, `reload`, `quit` | Copies the databases now, reads the settings again, stops the server. |
| `update`, `update in 5`, `update now`, `update cancel` | Gets [the new version](UPDATES.md#with-the-players-inside) ready while people play, then lets it in with the players inside, when you say so. Your staff can type it in the chat too. |
| `handover` | Ends the program for the next one. Start the new program at once, in the same folder: the kiwi6 clients come back by themselves and keep their place. When it cannot keep that place, on a full disk for instance, it says why and stays open. `handover notice 300` tells the players five minutes before. |

## Settings

Every key of `server.toml` has its default value and its comment in the file itself. An
unknown key stops the start and is named with its line. `server.override.toml`, beside it,
is read over it key by key: a panel can own one file and you the other.

A folder made with a test version starts as it is. Where a key has another name since, the older one still
works, and one line at the start gives the name to write.

| Table | What it sets | A change applies |
|---|---|---|
| `[network]` | Address and UDP port (`"[::]:30200"`), connections per address (8), buffers, proxies, public addresses. | at a restart |
| `[admission]` | Players (up to 4,096), queue (256), allow list, bans, place kept after a cut. | on `reload`, up to the numbers of the last start; how long a place is kept waits for a restart |
| `[admission.mods]` | The [mods that players may bring](#staff-and-moderation). | on `reload`, for the players who join next |
| `[admission.networks]` | The [kinds of network](server/CONNECTIONS.md#keeping-a-network-out) that you keep out, such as the VPNs of a list of yours, who comes in all the same, and what the others read. | on `reload` |
| `[world]` | How many vehicles, people and objects, how far, what becomes of those of a player who leaves. | on `reload` |
| `[world.validation]` | The checks of what games report: the level, one action per rule, points, sanctions. | on `reload` |
| `[protection]` | What the server accepts from the games, subject by subject. Left out by default. | on `reload`; at a restart for the weapons, the forbidden models and the money |
| `[machine]` | Whether players are asked to let the server know their PC again, so that a ban can hold it. Off by default. | at a restart |
| `[connections]` | A file of the address ranges of hosting providers, that you find and keep: your resources then know [who comes through one](server/CONNECTIONS.md#connections-of-hosting-providers). And up to 16 [lists with a label](server/CONNECTIONS.md#lists-with-a-label), for VPNs, Tor or anything else. | on `reload`, for the players who join next; a list with a label also by itself, 30 seconds after it changed |
| `[accounts]` | One account on several clients, with `/link`, and the sign-in with a community account. | on `reload` |
| `[chat]` | Who reads a line, how far, how many lines in ten seconds, private lines, refused words, reports with `/bug`. | on `reload` |
| `[voice]` | How far a voice carries (25 m), listeners, radio. | at a restart |
| `[hud]`, `[police]`, `[phone]`, `[map]`, `[environment]` | The kiwi6 HUD; officers and wanted level; the phone of the game, and whether the others see it in the hand; what the map shows; hour, weather, traffic and people in the streets, also for one circle of the map. | on `reload` |
| `[explosions]` | Off by default: which explosions the players see of each other, from how far and how many. | on `reload` |
| `[cars]` | How many vehicles of the other players a game shows (80), and how long it keeps an empty one (180 s). `player_repairs = false` keeps the repairs for your resources: without it, a client pack may have a player repair the vehicle they stand by. | on `reload` |
| `[weapons]` | `holstered = false` hides the weapons that players carry on their back and at their belt. Everybody sees them otherwise. | on `reload` |
| `[game_rules]` | What the menu of services offers, and its prices: [below](#game-rules). | at a restart |
| `[money]`, `[stats]` | The accounts of the players and what the game may earn; the ranks kept for each character. | at a restart |
| `[scripts]` | The resources folder, the limits of the scripts, the sites they may reach. | at a restart |
| `[images]` | The pictures that players join to a request for help: folder, days, room. | at a restart |
| `[moments]` | Off by default: asks the players to keep the [last fifteen seconds before each of their deaths](server/MOMENTS.md), as small pictures on their own computer. It needs `[images] enabled = true`. | at a restart |
| `[photos]` | The photos that players take and share: their file, how many for each player (200), and the room for all of them (2 GiB). The last quarter of it is for the players known for a week. | at a restart |
| `[listing]`, `[discovery]` | The card of your server, and the lists that carry it. | on `reload` for the words of the card |
| `[[convar]]`, `[[role]]` | The variables of the systems, and who may do what. | on `reload` |
| `[console]` | The remote console. | at a restart |
| `[updates]` | What a server that you start yourself does about a new version: it [installs it at its start](UPDATES.md#a-server-that-you-start-yourself), only tells, or asks nobody. | at a restart |
| `[telemetry]` | Logs, metrics, health. | on `reload` for `log_level` |
| `[limits]` | How many messages each player may send, and how many may wait for one. | on `reload`, but `max_downstream_kbps` |
| `[sync]`, `[database]`, `[identity]` | Updates per second (30, from 10 to 240), copies of the database, the data folder. | at a restart |
| `[probe_responder]` | How often the server answers those who ask whether it is there. | at a restart |

After a `reload`, the server names the tables that wait for a restart. The same command reads
`gateway.toml`. A file with a mistake changes nothing.

Each subject has its own page beside the code: [admissions](server/ADMISSIONS.md),
[explosions](server/EXPLOSIONS.md),
[hour, weather and streets](server/ENVIRONMENT.md), [HUD](server/HUD.md),
[accounts and linking](server/ACCOUNTS.md),
[knowing a PC again](server/MACHINES.md), [listing](server/LISTING.md),
[mods of the players](server/MODS.md),
[the moments before a death](server/MOMENTS.md), [money](server/MONEY.md),
[phone](server/PHONE.md),
[photos that players share](server/PHOTOS.md),
[pictures for a request for help](server/PICTURES.md), [police](server/POLICE.md),
[protection](server/PROTECTION.md), [returning players](server/CONNECTIONS.md),
[remote console](server/REMOTE-CONSOLE.md), [voice](server/VOICE.md).

## The systems

Twelve systems come with every server, in the `systems` folder of the archive and of this
repository ([systems](systems/README.md)). You decide which ones run and how each one is set.
Each one has its own page, with its commands, its settings and what it stores, and
[the systems page](SYSTEMS-GAMEPLAY.md#gameplay-systems) describes them together.

Ten of them are folders to copy into `resources/`. They start with the server, or at once
with `resource ensure <name>`:

```sh
mkdir -p resources
cp -r systems/welcome systems/homes systems/fleet systems/bank resources/
```

| System | What it needs | What you set |
|---|---|---|
| [Welcome](systems/welcome.md) | Nothing. | The role that may use `/announce`: `command.announce`. |
| [Fleet](systems/fleet.md) | `game.mode` and `game.staff`, below. | `fleet.garage` (8 places), `fleet.autosave` (120 s), `fleet.looks`, `fleet.arms` and `fleet.commands` (`on` or `off`). |
| [Homes](systems/homes.md) | Nothing for the door, the interior and the furniture. `game.staff` for the garage. | Each house, from the console. `homes.instance_base` (4000). |
| [Estate](systems/estate.md) | Nothing. | Each building, with `estategrant` and `estatelink` in the console. |
| [Atelier](systems/atelier.md) | Nothing. | The list `options` and the test `allowed`, at the top of its server script. |
| [Arena](systems/arena.md) | Nothing. | The classes of weapons, at the top of its server script. |
| [Hits](systems/hits.md) | `game.hits = "server"`, a published variable. | The reach, the most health, the scale and the rate of each kind of hit: the variables `hits.*`. |
| [Coop](systems/coop.md) | `game.mode = "story"`, and Bank for the rewards. | The points of the route, with `coopmark` in the console. |
| [Bank](systems/bank.md) | Nothing. | The goods, the prices and the rewards, in its server script. The role that may use `/grant`: `command.grant`. |
| [Money](systems/money.md) | `[money] enabled = true`. | The rate and the delays, at the top of its server script. |
| [Moderation](systems/moderation.md) | Goes in a resource of your own, see [staff and moderation](#staff-and-moderation). | `staff.travel`, `staff.protect`, `staff.create`, `staff.remove`. |
| [Anticheat](systems/anticheat.md) | Goes in your settings, see [staff and moderation](#staff-and-moderation). | One of its three profiles, then your own thresholds. |

The values are variables of `server.toml`. Orders about vehicles, looks and weapons go to
the games of the players through one resource, which the server names with two published
variables:

```toml
[[convar]]
name = "game.mode"
value = "freeroam"
scope = "published"

[[convar]]
name = "game.staff"
value = "fleet"
scope = "published"

[[convar]]
name = "fleet.garage"
value = "12"
```

One resource at a time holds that place. Name `fleet`: it offers its functions to every
other resource. The garage of Homes and Moderation need the place for themselves.

### Your first house

Nothing about a house is written in a file. A player stands at each place in the game while
you type in the console, here for a house named `maple` and the player number 12:

```text
housesurvey maple door 12
housesurvey maple inside 12
housegrant maple 12
```

Type the first line when the player stands in front of the front door, the second when they
stand where visitors arrive inside. The third one gives the house to that player, who types
`/enter maple` to go in and out. Add the moving door with `housedoor maple <model>`, a
garage with `housesurvey maple garage 12` and a piece of furniture with
`housefurnish maple 12 <model>`. The models are in the catalogues of the `sdk` folder.

## Game rules

By default, players use what their game offers: characters, outfits, weapons, vehicles,
parts, home marker and garage. Only the spawn of a vehicle from the garage is closed. The table
`[game_rules]` of `server.toml` closes a family, or sells it once in credits that exist on your
server only:

```toml
[game_rules]
starting_credits = 100

[game_rules.features]
weapons = -1      # closed
vehicles = 0      # open
spawn = 35        # sold once, for 35 credits

[[game_rules.menu]]
label = "Garage"
description = "Bring out the vehicle of place 1"
image = "garage"
command = "/garage spawn 1"
```

* A change applies at the next start. `kiwi6-server check` tests it before.
* The families are `characters`, `outfits`, `weapons`, `vehicles`, `parts`, `homes`,
  `garage` and `spawn`.
* Players type `/shop` to see the offers and `/buy spawn 35` to buy one: the price must be
  the exact one.
* `licence_shop = "resources"`, above the tables, closes this shop on a server whose resources
  do the selling. A family with a price then stays closed.
  [Money](server/MONEY.md#running-without-the-built-in-credit-shop) explains it.
* `/menu` shows the cards of the table, 12 at most. A card has a picture: `home`, `garage`,
  `credits`, `person`, or a picture of the catalogue such as `item:01B42DD9`.
* `inventory_weapons = true` lets players show only the weapons that a script of the server
  gave them.

The rules can stand in a file of their own: start the server with the variable
`KIWI6_GAME_RULES` set to its path. It then replaces the table, with the same keys and without
`game_rules` before them. A file that is missing or has a mistake stops the start with the code 3,
and `check` reads it too. A complete one is in
`systems/game-rules.toml`.

## Your own resources

![A resource: its resource.toml, a client script and a server script that talk by events, and client files that each player checks before they run](assets/resources.png)

A resource is a folder in `resources/` with a `resource.toml` and Luau scripts. Each one
runs in a sandbox of its own, with limits on its time and its memory:

```toml
# resources/hello/resource.toml
version = "1.0.0"
server_scripts = ["server.luau"]
```

```lua
-- resources/hello/server.luau
on("playerJoined", function(id, name)
    chat.send(id, "Welcome, " .. name .. "!")
end)
```

`resource ensure hello` starts it, and `resource restart hello` reads its files again, with
nobody leaving. [Scripting](SCRIPTING.md) explains the rest, and
[Customising](CUSTOMISING.md) shows how to dress characters, tune vehicles and give weapons.

## Staff and moderation

A player is a key. `find <name>` prints the key of everyone the server has seen, and the log
names the key of each player it admits or turns away by the allow list. Players copy theirs in the
settings of the menu, as **Player ID**. Give keys a role in `server.toml`, then type `reload`:

```toml
[[role]]
name = "moderator"
members = ["key:<64 characters>"]
allow = ["server.kick", "server.mute", "server.ban", "server.say"]

[[role]]
name = "admin"
members = ["key:<64 characters>"]
allow = ["server.*", "command.*", "staff.admin", "anticheat.exempt"]
```

| Permission | What it opens |
|---|---|
| `server.<command>` | That command in the chat: `/kick`, `/ban`, `/banip`, `/unban`, `/bans`, `/find`, `/mute`, `/unmute`, `/blocks`, `/say`, `/tell`, `/players`, `/bucket`, `/evidence`, `/resource` and `/resources`. |
| `command.<name>` | A restricted command of a system or a resource. |
| `console.connect`, `console.<command>` | The [remote console](server/REMOTE-CONSOLE.md), one command at a time. `console.connect` and `console.update` together also open `/update` in the chat. |
| `staff.admin`, `staff.moderator` | The actions of Moderation that you opened to them. |
| `anticheat.exempt` | Keeps the gameplay rules and their sanctions off the staff. |
| `chat.staff` | The label of `[chat] staff_label` before the name of the player in the chat. |

**Remote console.** Set `[console] bind = "0.0.0.0:30121"`, restart, and open that UDP port
for your staff only. Each member prints a key with `kiwi6-server console --show-key`, you
give that key a role with `console.connect`, and the member connects to the IP address of
the server:

```sh
kiwi6-server console --connect 203.0.113.5:30121 --fingerprint <fingerprint> status
```

A server behind a tunnel answers on its own computer only, with `bind = "127.0.0.1:30121"`: whoever reaches this
port reads the fingerprint of your server. Lead a second tunnel to it, and give your staff the address of
that tunnel.

**Checks.** The server judges what each game reports: teleports, speed, health, bounds of
the map and more. `[world.validation] level` is `off`, `relaxed`, `standard` or `strict`.
The Anticheat system has three ready profiles: copy `compatible.toml`, `strict.toml` or
`off.toml` from [systems/anticheat](systems/anticheat.md) beside `server.toml`, under the
name `server.override.toml`. Nobody is kicked or banned by itself until you write a
threshold in `[world.validation.sanctions]`. Read `evidence <id>` before you choose one.

**Protection.** One table says what the server accepts from the games: their mods, the
vehicles and objects that they create, a weapon that no resource gave, health, moves, hits and
money. Each subject takes `allow`, `watch` or `block`, the mods `any`, `listed` or `none`, and
a preset sets them all:

```toml
[protection]
preset = "protected"     # or "modded", or "open"
teleport = "watch"       # a line of its own wins over the preset
```

`protected` is for a server whose resources give the weapons, create the vehicles and answer
the hits. A list of forbidden models hides a character, a vehicle, a weapon or a piece of
clothing from the other players. Nobody is sanctioned by this table: your resources hear
`ruleBroken` and decide. [Protection](server/PROTECTION.md) has every subject.

**Mods of the players.** `[admission.mods]` accepts every mod, only the ones you list, or none.
The game of each player says what it loads: its mods, the plugins and the scripts of other loaders,
the files that take the place of one of Windows, and those that nobody knows. Start with a trial:
it refuses nobody, and the log names whom the server would have refused, and for which file.

```toml
[admission.mods]
policy = "listed"
action = "disable_or_refuse"   # "disable" lets a player in with a mod that nothing can turn off
allow = ["radio"]              # an id, a file, a file@version, or the sha256:… that the log gives
require_declaration = true
trial = true                   # take it out once the log names nobody that you want
```

A refused player reads, in the language of the menu, which file to remove, and comes back at once: no ban,
no mark. `message = "…"` adds one line of yours under it, such as where to ask. A refused plugin started
during the game puts its player out within seconds. A file that nobody knows, a menu under any name for one,
is only named in the log until you write `unknown = "refuse"`. After an update of the game, go back to
`unknown = "watch"` until a version of kiwi6 knows its new files: they are unknown for every player until then,
and `refuse` keeps everybody out. Nobody sees the mods of the players of the
bridge: `gateway = "refuse"` keeps them out. What a client declares is its word: the checks above are what
stops a cheat. [Mods](server/MODS.md) has the whole table.

**The PC of a banned player.** A key costs nothing to make, and a banned player can come back with a
new one. With `[machine] ask = "declared"`, the menu asks each player once whether your server may
know their PC again. Nothing is read before the answer, and who refuses comes in like the others.
`banpc` then bans the player with the PC. It is a hint, not a proof, and what is kept is personal
data that you answer for: [Knowing a PC again](server/MACHINES.md) says what is read, what is
kept and what to tell your players.

**Pictures of the players.** A resource may let a player join a picture of the game to a
request for help. The player takes it, sees it and sends it: the server cannot take one. It is
kept in `data/images`, for 7 days at most and 100 MiB in all, and no database holds it.
[Pictures](server/PICTURES.md) says what a host has to know.

**The last seconds before a death.** Two players do not agree on how one of them died: your server can ask its
players to keep the last fifteen seconds before each of their deaths, as small pictures on their own computer.
It is off until you turn it on, and each player agrees first, once for your server:

```toml
[images]
enabled = true

[moments]
enabled = true
```

`moments ask 12` asks the player number 12 for the last death. They see the very pictures that would leave, then
send them or not. A refusal disconnects nobody, and a film proves nothing alone: say in your rules what each is
worth, before it happens. [The moments before a death](server/MOMENTS.md) has what is kept, for how long,
and what is left to you.

**Moderation.** The file `staff.luau` of [systems/moderation](systems/moderation.md) goes in
a resource of your own, before your scripts:

```toml
server_scripts = ["staff.luau", "server.luau"]
```

Name that resource in `game.staff`, then open each action to a level, for example
`staff.travel` to `moderator`. Your menu or your commands call `Moderation.travel`,
`protect`, `createVehicle` and `removeVehicle`.

## Backups

The server keeps its databases in the `data` folder and copies them once a day to
`data/backups`: 7 copies by default, `[database] backups_keep`. `backup` makes one now, with
players online. A copy has its name once it is whole, so one that a full disk left unfinished is never
used. Copy the `data` folder somewhere else from time to time, while the server is
stopped: it also holds the key of the server. Leave `data/images` and `data/moments-read` out of that copy, or the
pictures of the players would outlive the days that you set.

To go back, stop the server, keep the current file aside, put the copy in its place under
the same name and start again.

## Appear in the server list

![How a server reaches the list: it signs its card, directories and other servers carry it, and each player checks the signature](assets/server-list.png)

Listing is off until you turn it on. Give the address that players use and a name:

```toml
[network]
public_endpoints = ["play.example.org:30200"]

[listing]
enabled = true
name = "Harbour Nights"
description = "A quiet harbour town"
world = "online"
styles = ["rp", "economy"]
locale = "en"
```

* **The servers hold the list.** Your server gives the list of those it knows on its game port, asks the
  others for theirs, and checks each server at its address before it lists it. Nothing else is needed. To be
  known sooner, give it the address of a server that is listed already, in `[discovery] seeds`. This was
  tested between real servers on one computer: see [In progress](SYSTEMS.md#in-progress).
* **Directories.** `hubs` names directories that show your server as well, such as
  `hubs = ["https://directory.example.org"]`. Each one checks your server from outside on its game port,
  then lists it. The program of a directory comes with the source code, later.
* **The card.** Up to 8 styles, chosen among 16, and the world say what players do on your
  server. The menu shows and filters them in the language of each player, so they have no
  place in the name.
* **The logo.** `icon = "logo.png"` in `[listing]` puts a square picture on the card: a PNG that
  does not move, beside `server.toml`, 128 x 128 advised, 256 x 256 and 16 KiB at most. Players
  receive the file as it is, with any note that a drawing program left in it. A server that the
  menu marks as not verified keeps the initials of its name.
* **The public DHT.** A listed server also announces itself every 15 minutes on the BitTorrent
  mainline DHT, where players and servers that know nobody in common meet. That network is public:
  anyone can read the address of your server there. Write `[discovery] dht = false` to keep it off.
  A server behind a tunnel never announces itself there.
* **Staying unlisted.** With `[listing] enabled = false`, the default, no list shows your server
  and it announces nothing, on the DHT or elsewhere. It still reads the lists of other servers
  and passes on what it knows of them, without a word about itself: `[discovery] enabled = false`,
  or the box **Public server network** of the server manager, stops that too. Players join it with
  its link, as [Invite your players](#invite-your-players) shows. [Listing](server/LISTING.md)
  has the details.
* **Behind a tunnel.** Put the address of the tunnel in `public_endpoints` and write `passive = true` under
  `[discovery]`: the address of your machine stays unknown. The server is in the list all the same, and holds
  it for the others: they ask it for its card at the address of the tunnel, and bring it theirs. It sends
  nothing itself, to no server and no DHT, but to the directories that you name in `hubs`. The server manager
  writes this line by itself. It enters the list as soon as one player, or one server without a tunnel, knows
  it: [Listing](server/LISTING.md#a-server-behind-a-tunnel) says how.

`admissions pause` shows the server as closed in the list until you resume.

## Players of a compatible client

![One UDP port for everyone: kiwi6 clients speak to the server directly, compatible clients go through the bridge, and all of them share the same world](assets/one-port.png)

The server also welcomes players of a compatible client through the compatibility bridge, in
the same process and on the same UDP port. Save this as `gateway.toml` beside `server.toml`
and restart:

```toml
enabled = true
shared_port = true
data_dir = "gateway-data"
```

* Everybody shares one world, one chat and one limit of players.
* The first packet of each client says which protocol it speaks, so there is no second port
  to open.
* `max_per_address` (4) limits the players behind one address. Raise it for a house or a
  venue. Behind a tunnel that brings everybody through one address, leave two for each place of the server and of
  its queue.
* Behind a relay that writes the address of each player (`[network] proxy_protocol`), keep `shared_port = true`: a
  port of the bridge alone does not read that address.
* The bridge listens where the server does: a server that only listens to its own computer opens no other port.
* Keep `gateway-data` private: it holds the key of the bridge.
* These players get a short notice that the server runs kiwi6. With `/link` they bring their
  character over to the kiwi6 client: see [accounts](server/ACCOUNTS.md).
* `client_pack` gives them the client side of your resources: 16 resources, 12 MiB each and
  32 MiB together. A client older than its build 196 plays without the largest ones, and its
  player is asked to update.
* Voice passes both ways: nearby, and in the calls, the groups and the radio of your resources.
  `far_voices = true` is for a client that would not play a voice from far away.
* The bridge takes 64 players until `max_players` says another number.
* What a resource cannot do for these players yet is in
  [the bridge](SYSTEMS-SERVER.md#compatibility-bridge).

The gateway takes every build of the compatible client, older or newer than those of its tests: only
`min_build` in the file refuses one. Builds 198 and 214 were seen in the game on a kiwi6 server, by one person
with simulated players. The other ones, and the voice between the two clients, ran outside the game only:
[what was tested](BRIDGE.md#what-was-tested). Every key of the file is described in
[the guide of the server program](SERVER-PROGRAM.md).

## Server manager

A control panel in the browser runs several servers on one computer: settings, start and
stop, players, bans, resources, maintenance and checked copies. It needs Node.js 20 or newer
and nothing else:

```sh
node server-manager/server.cjs
```

Open the private link that it prints, on the same computer, and keep that link to yourself:
it gives full control. A server that it runs appears by itself in the menu of a game on the
same computer. [Its guide](SERVER-MANAGER.md) covers the rest, remote servers
included.

* **Before a stop**, it checks what comes after. When the settings, the backup or the update would be refused, the
  server stays up, and the page names the file and the line to correct.
* **Your own lines** in `server.toml` and `gateway.toml` stay when it saves. When one of them says something else
  than the form, or stops the server, the page names it.
* **Behind a tunnel**, tick **This server is behind a tunnel: never show the address of my computer** and give the
  address of the tunnel. Players, invitations and lists then get that one alone, and the limits of one address
  leave room for everybody. [Its page](SERVER-MANAGER.md#a-server-behind-a-tunnel) says what else shows
  an address.

![The overview of a server in the kiwi6 server manager: players, queue, tick time, entities, time online, network figures, and how to join, with the address and the invitation to copy](images/manager-overview.png)

The first time, the page offers to create a local server. A form holds the common settings.

| First start | New server |
|---|---|
| ![The first page of the kiwi6 server manager, which offers to create a local server](images/manager-first-setup.png) | ![The form that creates a server in the kiwi6 server manager: name, region, language, player slots, who can join, public address and port](images/manager-new-server.png) |

Each server then has its tabs: overview, players, resources, backups and configuration. For each
player online, the players tab opens their money and what the checks recorded, sends them away, or
bans them for 30 minutes to 4 weeks or until you lift it. The active bans are below, with their
reason, who decided them and the time left.

| Players and bans | Money of a player |
|---|---|
| ![The players of a server in the kiwi6 server manager, each with Money, Record, Kick and Ban, and the active bans below with their reason, their author and the time left](images/manager-players.png) | ![The money of one player in the kiwi6 server manager: their accounts, the change to apply with its reason, and the newest changes](images/manager-money.png) |

| Resources | Backups |
|---|---|
| ![The resources of a server in the kiwi6 server manager, each with its state, its figures and its Restart and Stop buttons](images/manager-resources.png) | ![The backups of a stopped server in the kiwi6 server manager, each with Verify and Restore a copy](images/manager-backups.png) |

Maintenance and updates are at the foot of the overview. The manager installs a new version at the hour you
choose, once the server is empty or with the players inside, or only tells you about it:
[Updates](UPDATES.md#with-the-server-manager).

![Maintenance and updates in the kiwi6 server manager: a planned action, the update mode, the install hour and the result of the last check](images/manager-maintenance-and-updates.png)
These pictures show sample servers and sample players.

## Health and metrics

```toml
[telemetry]
metrics_bind = "127.0.0.1:9100"
```

`/healthz` says that the world still advances, `/readyz` that the server can take players,
and `/metrics` gives its figures to Prometheus. No figure names a player. Keep this address
private. The server manager reads these figures by itself, and starts no server where you wrote this line.

## If something goes wrong

| What you see | What to do |
|---|---|
| The server stops at once with the code 3 | A setting is wrong. The message names the file, the line and the key. `kiwi6-server check` tests a change before you restart. When the message starts with `game rules`, look at the table `[game_rules]`, or at the file of `KIWI6_GAME_RULES`. |
| It stops with the code 4 | The data folder cannot be read, or a newer version wrote it. Put a copy from `data/backups` back, or use the newer version again. |
| Everybody jumps at the same time | Type `status`: it counts the late ticks. [A server that never stops](platforms/smooth.md) says what stops a server, and what to change. |
| `status` says that a damaged database was set aside | A disk or a power cut broke the file. The server runs on the newest whole copy, and what changed since is only in the file that it names. Keep that file elsewhere, and look at the disk. |
| It stops with the code 5 | The port is taken or the address is not one of this machine. Look for a server that still runs. |
| Players get no answer | Open port 30200 for **UDP**, in the firewall and on the router. Try from another network: many routers do not let you reach your own public address from inside. |
| The log says that what a trusted proxy sends is dropped, and nobody comes in through it | The relay does not write the address of each player, or not in the form that `[network] proxy_protocol` names. Set the relay, or write `"none"` when it cannot do it. |
| The eighth player of a house comes in, the ninth does not, and the log says `8 connections come from its address already` | Raise `[network] max_connections_per_ip`. |
| Behind a tunnel, some players cannot come back after a cut | The tunnel gives them all one address. Count two in `[network] max_connections_per_ip` for each place of the server and of its queue, or four with the bridge. The server manager does it by itself. |
| The identity of the server changed | The `data` folder is new or was replaced. Put the old one back, or give your players the new fingerprint. |
| A system or a resource does not start | `resources` shows its state and its error. |
| The log says that a resource keeps 80 percent of its memory | At the limit, its calls fail until it keeps less. Raise `[scripts] memory_mib`, which the line names, or look for what the resource never lets go. |
| The server manager shows a server as **Cannot be read** | The page names the file and the reason. Put it right, then select **Read again**. The other servers run as usual. |
| An older server manager stops with `CHANGED` | A server of this folder is behind a tunnel, or has a line that you wrote by hand. [Undo both with the newer one first](SERVER-MANAGER.md#backup-and-recovery). |
| `/car` or `/garage` answers nothing | Check the two published variables `game.mode` and `game.staff`, then the [game rules](#game-rules). |

## Get help

Hosts help each other in [the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) and [on Discord](https://discord.gg/hXETTSKKeq):
how to set a system, open a port or lead a staff. Give the version of your server and the lines of its log, and
take the addresses of players out of them first.

A fault of kiwi6 can also go on [the page of the problems](PLAYING.md#report-a-problem).
