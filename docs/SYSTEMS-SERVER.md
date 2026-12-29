# The systems of kiwi6: the server

What the owner of a server runs: staff and checks, the server program, the server manager, updates, the
directory, the bridge and security.

This is one of the four pages of [The systems of kiwi6](SYSTEMS.md). Numbers are the defaults of the
code unless the text says otherwise, and a setting written as `[table] key` belongs to
`server.toml`. What is not finished is in one place: [In progress](SYSTEMS.md#in-progress).

* [Staff, moderation and server checks](#staff-moderation-and-server-checks)
* [Running a server](#running-a-server)
* [Server manager](#server-manager)
* [Versions and updates](#versions-and-updates)
* [Directory service](#directory-service)
* [Compatibility bridge](#compatibility-bridge)
* [Security by design](#security-by-design)

## Staff, moderation and server checks

### Roles

A role gives a list of keys the commands they may use. `server.kick`, `command.*` and
`console.*` are patterns that a role can hold. A role opens 16 commands of the server in the
chat, the commands of the resources and the [remote console](#remote-console). With `chat.staff`
it also puts the label of the staff before the name of its players in the chat.

* Set: `[[role]] name`, `members`, `allow`, and `[chat] staff_label`. Read again by `reload`.

### Bans

Each ban has a number, an author, a reason and a date. It names a player, a key, an address
or a whole network, for some minutes, hours, days, weeks or for good. An IPv6 address is
banned with its /64. The player reads the reason and the end of the ban in the menu.

On a server that asks its players to [know their PC again](SYSTEMS-PLAYERS.md#knowing-a-pc-again),
`banpc` holds the PC of the player too.

* Console and chat: `ban`, `banip`, `banpc`, `unban`, `bans`.
* Scripts: `bans.add`, `bans.lift`.
* Set: `[admission] bans`.

### A banned player who comes back

A new key costs nothing. So a resource can know the connection of a player again, by a text
that stays the same at each visit and never tells the address. It also says who may come in,
before the player does: a new key from the connection of a banned player can stay out, while
an older account is only reported. An address that several players share, a tunnel for one,
gives no text. Resources that do not answer within 3 seconds keep nobody out.

With a file of address ranges that you keep, a resource also knows who comes through a hosting
provider, as most VPNs do. kiwi6 supplies no such list, and behind a tunnel nobody can tell. A yes is
a sign, never a fault.

* Scripts: the event `player_arriving`, `players.connection` and `players.hosted`.
* Set: `[network] shared_addresses`, `[connections] hosting_ranges`.
  [Knowing a connection again](server/CONNECTIONS.md).

### Players behind a VPN

Give the server lists of addresses, each with a label of yours, such as `vpn` or `tor`: it then knows through
what kind of network each player comes. Behind a tunnel that hides the addresses, a program of your machine
can mark them instead. The server keeps the labels that you refuse out by itself, before it sends a file, and
the player reads why; or your resources decide. It reads a list again when it changes, asks nobody, and tells
no address. It comes with no list, and a player of whom nothing is known comes in.

* Set: `[[connections.networks]]`, `[connections] network_marks`, and `[admission.networks]` with `refuse`, `except`
  and `message`.
* Scripts: `players.network`, the event `player_network`, and `players.path` for the room and the delay of the line.
* Console: `network`, `network <player>`. [Lists with a label](server/CONNECTIONS.md#lists-with-a-label).
* Status: tested with simulated players, not yet with a real tunnel.

### Kick with a reason

The server closes the session and sends the reason with it. The menu of kiwi6 tells its players, in
their language, that they were sent away, with the words of the staff below. Players of a compatible
client read them too. A player who comes back at once goes behind the queue.

* Console and chat: `kick <player> [reason]`.
* Scripts: `players.kick`.

### Mute

`mute` cuts the chat and the voice of a player for a given time or until `unmute`. `blocks`
lists who no longer hears whom.

### Search of players

`find <text>` lists the players the server has seen, with their play time and their last
visit.

### Private addresses

Logs and answers show a /24 or a /48, never a full address. The last address of a player is
forgotten after 30 days.

* Set: `[database] ip_retention_days`.

### Log of the staff

Each staff command is written with the key that ran it, from the chat as from the remote
console.

### Checks on the server

Teleport, speed, health, highest health, change of model, edges of the map, clock, flags and
kind. The server judges them on its own clock, with a speed for each kind of movement. Each
rule allows, flags, corrects or rejects.

One state says little, so the server also cuts the way of a player in slices of a second. A speed that
nobody holds, over 8 m/s on foot for four seconds or 64 m/s in a car for five, is told as such. The 53
models of the game that go faster have a limit of their own: one of them driven flat out raises no alarm.
A fall, a passenger, a late line, a truck or a train that carries the player are not taken for it. Neither
is a player who wakes up elsewhere after a death, or whom the server sends somewhere, for a teleport.

* Set: `[world.validation] level` (`off`, `relaxed`, `standard` or `strict`),
  `[world.validation.rules]`, and the table `[world.validation.pace]`, by kind of vehicle or by model.
* Scripts: `players.carrier` says what carries a player.

### Suspicion score

Each break adds points, at most once per rule and per second, and time forgives 6 points a
minute. Nobody is kicked or banned until the owner writes a threshold. The ladder then goes
from a kick to a ban of the length you set.

* Set: `[world.validation.points]`, `[world.validation.sanctions]`.

### Evidence

`evidence <player>` shows the last breaks of a player: the rule, the values that broke it
and how long ago.

### Protection by subject

One table says what the server accepts from the games of its players: their mods, the vehicles
and objects that a game creates, a weapon that no resource gave, health, moves, speed, hits and
earned money. Each subject is allowed, watched or blocked. Three presets set them all: `protected`,
for a server whose resources run everything, `modded` and `open`. A list of up to 4,096 forbidden
models hides a character, a vehicle, a weapon or a piece of clothing from the other players.

* **What a block does.** A teleport and a speed that nobody holds are brought back, with the vehicle. The
  server keeps the health itself: a player who stands still loses life as any other, and a heal does not
  forget the hits around it. A weapon that no resource gave is hidden, and its hits on a character of the
  server reach nobody. Those on another player stop too, once a resource has said with
  `players.setWeapons` what the one who strikes may hold.
* **The hits that no game does** stop at the server: a blow from too far, a shot of a dead player, more
  damage than the weapon takes, more than thirty hits a second. A player whose health no hit lowers is
  told to the resources.
* **A trial.** `trial = true` blocks nothing and says what it would have blocked.
* **Putting out.** The server sends nobody away, unless a subject says `kick`: a player blocked three
  times in ten minutes then leaves, without a ban. Otherwise the resources hear what happened and decide.
* **The players of the bridge** may have lines of their own.

A server whose full protection holds for every player bears a shield in the list.

* Set: `[protection] preset`, one line for each subject, `trial`, `kick_after`, `kick_within_min`,
  `forbidden_models` and `[protection.gateway]`. Left out by default.
* Scripts: the event `ruleBroken`, and `players.heal`, which gives health back without a suspicion.
  [Protection](server/PROTECTION.md).
* Status: tested with simulated players, not in a session of the game yet.

### Who gets up after a death

A game brings its dead player back by itself after a few seconds, and a cheat does it at once.
With one variable the server decides: a player who died stays dead and on the ground, for
everybody, until something of the server brings them back, such as a medic, the staff or a move
that a resource asked for. When their game has them stand all the same, nobody sees it, and
their hits and their driving count for nothing. Nobody is sanctioned: the resources hear each
refusal once. The players of the bridge follow the same rule. After 30 minutes the game decides
again, so that nobody stays down for ever. Tested with simulated players, not in the game yet.

* Set, off unless written: the variable `anticheat.server_revive`.
* Scripts: `players.revive`, which brings a player back where they lie, `players.expectRevive`, and
  the events `playerRevived` and `playerReviveRefused`.
  [Protection](server/PROTECTION.md#the-return-of-a-dead-player).

### Watching a player

A moderator sees another player through a camera of their own game. Meanwhile their character
stays where it is, unseen and silent. A refusal names what was in the way: an open menu, a
vehicle, a target that is too far. Since 0.1.2, the target may also be in a plane, a helicopter or a boat: the camera
stands further back from a large one. One resource may ask for it, the one that the owner names, and
it checks the right of the moderator first. The same resource lets the camera of a moderator fly by
itself, to look at a street where no player stands. Watching a player was seen in the game, by one person with
a simulated player. A target in a plane, a helicopter or a boat, and the flight, are
[still to see](SYSTEMS.md#in-progress).

* Set: the server variable `kiwi6.observation_resource`, and the permission `staff.fly` for the flight. A resource that
  knows its moderators by itself asks for the flight with `{checked = true}` instead.
* Scripts: `players.observe`, `players.observing`, `players.fly`, `players.flying`, and the events
  `player_spectate_started`, `player_spectate_stopped`, `player_fly_started` and
  `player_fly_stopped`.

### Pictures for a request for help

A player joins a picture of the game to a request for help, when a resource offers it. They take
it, see exactly what would leave, then send it or not: the server cannot take one. It is a JPEG of
1,280 points a side and 200 KiB at most, with nothing else in the file. The server keeps it for 7
days at most, in a folder of its own, outside every database and every copy that it makes.

* Set: `[images] enabled`, `folder`, `keep_days` (7) and `total_mib` (100).
* Scripts: `images.expect`, `images.url`, `images.delete`, the event `imageReceived`, and
  `screen.capture` with its companions in the client. [Pictures](server/PICTURES.md).

### The last seconds before a death

Two players do not agree on how one of them died. A server can ask its players to keep the last fifteen
seconds before each of their deaths: about three small pictures of the game a second, on their own
computer, sealed for their account, for seven days at most. Each player agrees first, once for each server,
and no picture is taken while they write or while the menu is open. When the team asks for a death, the
player sees the very pictures that would leave, then sends them or not. Without a yes nothing leaves, and a
refusal disconnects nobody. Such a film helps to judge, and proves nothing alone.

* Set, off by default: `[moments] enabled`, with `[images] enabled`. Read at a restart.
* Console: `moments`, `moments <player>`, `moments ask`, `moments read` and `moments erase`.
* Scripts: `moments.ask`, `moments.of`, `moments.url`, `moments.delete` and the event `momentAnswered`.
  [The moments before a death](server/MOMENTS.md).
* Status: [in progress](SYSTEMS.md#in-progress).

### Moves of the server are not cheating

A script says that it is about to move a player, and for how long: up to 30 s for a move, up
to 300 s for a landing after a loading. A respawn or a scene of the game counts once, then
the server follows it. A role can exempt the staff.

* Scripts: `players.expectMove`, `players.expectArrival`.
* Set: the permission `anticheat.exempt`.

## Running a server

### Start without configuration

With no command, the server runs the folder it starts in and writes its settings, its key
and its logs there the first time. It picks them for the machine: 32 players and one thread
for the snapshots on a computer that may also run the game, 128 players and half of the
processors, from 2 to 8, on a Linux machine with no desktop. `kiwi6-server check` validates
the files without starting anything.

### Strict settings

An unknown key stops the start and is named with its line, so a typing mistake never hides.
`server.override.toml` is read over `server.toml`, key by key: the panel can own one and you
the other.

### Live reload

`reload` applies the checks, the chat, the limits of the world and of the players, who may come in,
the mods, the roles, the linked accounts, the listing, the HUD, the map, the police, the phone, the
hour, the weather, the variables and the file of the bridge at once. Its answer names what waits for
a restart, such as the money, the moments and the ranks of the characters.

### A damaged database

After a power cut or a disk that fails, the server does not start on a broken file. It sets it aside,
takes the newest daily copy and goes on. `status`, the log and the panel say so until the owner moves the
broken file away. A copy has its name once it is whole: one that a full disk or a power cut left
unfinished never replaces the database. A full disk at the hour of the copy does not keep the server from
starting.

* Set: `[database] backups_keep` (7).

### A new program while people play

`update` gets the new version ready while everybody plays. `update in 5` tells the players, in their menu and
in the chat, and lets the new program in five minutes later. The kiwi6 clients come back by themselves and
keep their place. Whoever sits in a vehicle that a resource made goes on in it, and the one that hangs on it
follows. The players of the bridge read why the server stops, and their game connects again by itself.
A version that does not start gives its place back to the one before, with its databases and its players.
A server that cannot keep what the players have stays open, and says why.

`handover` does the same for a program that you put in place yourself, and `handover notice 300` tells the
players five minutes before. The server manager offers both kinds of change: once the server is empty, or
with the players inside.

* Console: `update`, `handover`. In the chat: `/update`, with the permissions `console.connect` and
  `console.update`.
  [The server program](SERVER-PROGRAM.md#replacing-the-program-while-players-are-in).

### Remote console

A member of the staff runs console commands from another machine. They prove a key instead of typing a
password, and a role opens each command. Every command is written in the log. It listens on a port of its
own and is off by default. Behind a tunnel, it answers on the computer of the server only, and a second
tunnel leads to it.

* Set: `[console] bind` and the permissions `console.connect` and `console.<command>`.
  [Remote console](server/REMOTE-CONSOLE.md).

### Answers for a web panel

`ask <token> <command>` runs a command of a resource and gives what it returns to whoever
asked, whole, under the token that they chose. A panel of yours then reads the data of your
resources from the console of the server, near or remote. No log keeps the answer.

* Console: `ask`. [Reading the answer of a
  resource](server/REMOTE-CONSOLE.md#reading-the-answer-of-a-resource).

### A console for programs

With `--console json` the server speaks one JSON object per line: ready, log, reply,
stopping and fatal. Each answer has a result word, and the exit codes never change meaning.
The panel of kiwi6 uses nothing else.

### Metrics and health

`/metrics` for Prometheus, `/healthz` and `/readyz` for a supervisor. No label ever names a
player.

* Set: `[telemetry] metrics_bind`, for example `"127.0.0.1:9100"`.

### Robots that try a server

Before the players meet a change, robots do: up to 64 of them enter the server with the client of the
players and no game. They run the scripts that the resources give to players, load the pages, with a
browser when you name one, then say what failed. They do not play: a script that asks something of
the game is told that this game does not do it.

* The tool comes later, with the source code.

### Logs

Readable lines on the console and one JSON object per line in daily files, kept 30 days. A
full log queue never holds the world back.

* Set: `[telemetry] log_level`, `json_logs`, `log_retention_days`.

## Server manager

A control panel in the browser, on the computer that runs the servers. It needs Node.js 20 or newer and no
other package. It listens on this computer only, and its private link gives full access. It speaks French
and English, has a day and a night look, works from the keyboard and loads nothing from the Internet.
Another language keeps the chosen server, the open tab and what you are writing. When a server does not
start or stops by itself, the page keeps the cause, with a button to what repairs it. One whose files
cannot be read is named with the file and the reason, and the others open as usual. Every refusal is said
in words. [Server manager](SERVER-MANAGER.md).

### Several servers from one page

The panel runs several servers on one machine. Each has its own folder, ports, region and
key, and its own state: players, queue, tick times, network.

Start it with `node server-manager/server.cjs`.

### Settings without editing files

Capacity, queue, threads, ports, game mode, styles, tags, description, mods of the players, money and
bridge in one form. The panel checks the files before the server starts. It never writes your
`server.override.toml`, and what you write by hand in `server.toml` and `gateway.toml` stays when it
saves. When a line of yours stops the server, the page names it. A panel that is cut off while it saves
opens again on the former settings or on the new ones, never on some of both.

### Open to other players

One box opens a server to the Internet: the panel asks for its public address, fixes its
ports and can register it on up to eight lists. It reminds you which ports to open and never
touches a firewall.

Another box is for a server [behind a tunnel](SERVER-MANAGER.md#a-server-behind-a-tunnel): the
panel asks for the address of the tunnel, and players, invitations and lists get that one alone, never the
one of your computer.

### Planned stops

Plan a stop, a restart, a backup or an update up to 24 hours ahead. The panel closes the entries first and
lets the players finish. It checks what comes next before the server stops: when that would be refused,
the server stays up, and the page names the file and the line to correct.

### Safe updates

You name the new program and its SHA-256 sum. The panel makes a backup, verifies it, then
changes the program. The operation survives a restart of the panel.

The panel also looks for new versions itself, and installs them at the hour you choose, once the
players have left. It takes only a package that a signed manifest names. When the new version does
not start, the previous one comes back with the data as they were. The panel can also only tell
you, or only download, and you can keep a server on the version it has:
[Updates](UPDATES.md#with-the-server-manager).

Start it with `--candidate <file> --sha256 <sum>`, or choose with
`--updates off|notify|download|install`.

### Backups that are verified

A backup holds the identity, the database, the resources and the settings, with a SHA-256 sum for each
file. It leaves out the logs, the program and the pictures of the players. The panel verifies it at any
time and restores a copy beside the running server, as many times as you want, each in a folder of its
own. One that was cut off before its end is shown as incomplete, and never restored. When a line of yours
keeps data outside the folder of the server, or when a server holds more than a backup takes, the page
names what to look at.

### Players, money and resources

Kick with a reason. Ban for 30 minutes, 12 hours, 7 days, 4 weeks or until you lift it, and
lift a ban from the list of the active ones. Read what the checks recorded about a player. Read
and change their money, with its last 20 changes. Start, stop or restart a resource. The last 40
operations on each server stay in view.

### Servers on other machines

The panel drives up to 32 servers on other machines through their remote console, with its
own key and the permissions that their roles give it.

### Servers of this computer in the menu

Each server started on this computer appears in the menu of the game on the same computer,
with nothing to type, while it accepts players.

Turn it off with `--no-discovery`.

## Versions and updates

### Automatic update

On since 0.1.1. The client looks for a new version every hour, downloads it while the player
plays, at 256 KiB/s during a session and 1 MiB/s outside, and runs it after one or two more starts. Since
0.1.2, a new version can also come in [while the game is open](UPDATES.md#without-closing-the-game), which no
session of the game has shown yet. A version is installed only when a list signed by kiwi6 names that exact
file. Three addresses serve the same files, and each one replaces the others. A version that does not reach the world in
three starts gives its place back to the previous one.

A server that you start yourself looks each time it starts, before anybody can join. It copies its databases,
runs the new program, and takes the previous one back when the new one does not get ready. A server that the
manager runs is updated by it: the manager looks every six hours and installs at the hour that the host chose,
once the server is empty or with the players inside. It can also only tell, or only download.

* Players: the switch `Install updates automatically` in the settings.
* Hosts: the table `[updates]` of `server.toml`, or the mode in **Updates**, at the foot of the overview of
  the server manager. [Updates](UPDATES.md#updating-a-server) has both.
* Status: [in progress](SYSTEMS.md#in-progress).

### A server that knows its release

`status` names the release that runs. A resource reads it, and hears when the program changed or
when a newer one is published. While it runs, the server only tells: it installs nothing without an order.

* Scripts: the variables `engine.release` and `engine.newest`, the events `engineUpdated` and
  `engineAvailable`.

### Signed releases

The publisher of kiwi6 signs the list of a release: versions, files, sizes and sums. A version can be
withdrawn, and it stays refused from then on.

* [Updates](UPDATES.md#where-new-versions-come-from) says who checks it, and when.

## Directory service

A list of servers that a community hosts for itself. Servers do not need one to be found:
they also [list each other](SYSTEMS-PLAYERS.md#servers-that-list-each-other). The program of a
directory comes later, with the source code.

### Servers checked from outside

Servers announce themselves with a signed message every 60 s. The directory probes each
address from outside before it lists it, checks the key again every 6 hours and removes a
server after three failures. It holds up to 10,000 servers.

* Set: `hub.toml`.

### An order with no favours

The list sorts the servers by players online, then by the time they were online over the
last day. Those with signs of fraud go behind the others. No payment changes a place.
Servers and clients also read a signed list of 512 servers, which keeps the ones known the
longest.

### Integrity signals

Seven signals, such as a probe that contradicts the announced players, the same tags on
several servers or a sudden jump of the population. They add up to 100 points and expire
after 30 minutes. From 50 points, the server goes behind the others and stays listed: a
person decides on anything stronger.

* Set: `[integrity]` and `[integrity.weights]`.

### Fair limits

Each address has its own limits for reads, announcements, reports and connections, with
bounded memory. One source cannot add more than 64 new servers an hour.

* Set: `[limits]`.

### Listing rules

The program refuses download links in names and descriptions. The owner of the directory
adds rules of their own, for paid advantages or piracy for example. Those terms are stored
as salted hashes, so the file does not show them.

### History without players

The number of players of each server, every five minutes for a day and every hour for a
week, kept across restarts, with no identity of a player.

### Reports and audited moderation

Players report a server with a reason. The administrator reads the reports, confirms an
owner, features a server, removes it or restores it. Each decision is written in a trail
kept for a year.

## Compatibility bridge

The bridge lets players of a compatible client join a kiwi6 server, and kiwi6 players join
compatible servers. It is part of the same programs and is off on a server until the owner
turns it on. [Bridge](BRIDGE.md). Nothing else in kiwi6 needs it:
[with or without the bridge](GATEWAY.md).

### Two clients in one world

Both see and hear each other, with the same chat, the same commands and the same resources. The
vehicles, the moves and the protection that a resource orders reach both, and so do the hits that
the server decides. The voices of a call, of a group and of a radio channel cross too. So do the
clothes, each piece with the pack that it comes from, the headlights, the indicators, the horn and the
siren, and the name of who killed a player.

The parts of a vehicle, the looks and the weapons on order are for the kiwi6 client: for a
player of the bridge, the resource is told `unsupported`. The vehicles that a compatible client
asks for by itself do not pass.

In the other direction, a kiwi6 player on a compatible server is seen with their clothes, their
weapon, their vehicle and what they do. They hear and are heard, and they receive the resources of
that server. They see the vehicles that it makes, also the parked ones, and can drive them.

Both directions were seen in the game, by one person at a time with simulated players, and with builds 198
and 214 of the compatible client. Outside the game, a kiwi6 client joined compatible servers of builds 194 to 198,
and the network library of the compatible client joined a kiwi6 server. The voice between the two clients, and
the vehicles that a compatible server makes, ran there only.
[What was tested](BRIDGE.md#what-was-tested) has the results, and
[what crosses between the games](GATEWAY.md#what-crosses-between-the-games) the whole list,
with what stays behind.

* Set: `gateway.toml` beside `server.toml`, with `enabled = true`.
* Scripts: `players.client` names the client of a player of the bridge, with its build.

### The same address for everyone

With `shared_port = true` the server takes both kinds of clients on the same UDP address. The first packet
of each one tells them apart. The bridge listens where the server does: on a machine whose server only
listens to itself, it opens no port on the other addresses.

### The world passed on

The hour, the weather, the streets and the police of the server also reach the players who
come through the bridge.

### Bans and reasons

A ban or a kick holds for the players of the bridge as for the others, and they read the
reason.

### Files read again

The files offered to a compatible client are read again within seconds of a change. Nobody
reconnects. One resource holds up to 12 MiB, and the whole file up to 32 MiB with 16 resources. A
client older than its build 196 plays without the largest ones, and its player is asked to update.

* Set: `client_pack` in `gateway.toml`.

### Pause

Pausing the entries withdraws the server from the compatible lists and keeps everyone who
plays. A player who reconnects during the pause keeps their place.

## Security by design

### Memory safety

Protocol, world, server, scripts, resources, client, voice, customisation and game rules
hold no unsafe code. What remains is in the UDP socket, the protection of the
key and the edge that talks to the game.

### Parsers under random input

14 fuzzing targets and property tests feed random bytes to what reads the network or a
setting: datagrams, messages, probes, proxy headers, names, bans, console lines, settings,
announcements.

### One TLS stack

One implementation of TLS, no OpenSSL, dependencies from one registry with a list of
accepted licences that a tool checks.

### Limits before work

Size, rate, count and depth are checked before the work starts, in the server, the
directory, the menu and the panel.
