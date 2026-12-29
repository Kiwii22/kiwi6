# The systems of kiwi6: for players

What a player meets: the connection, the identity, the list of servers, the menu, voice and chat, and what
shows on the screen.

This is one of the four pages of [The systems of kiwi6](SYSTEMS.md). Numbers are the defaults of the
code unless the text says otherwise, and a setting written as `[table] key` belongs to
`server.toml`. What is not finished is in one place: [In progress](SYSTEMS.md#in-progress).

* [Connection and network](#connection-and-network)
* [Identity and access](#identity-and-access)
* [Server list and discovery](#server-list-and-discovery)
* [The menu in the game](#the-menu-in-the-game)
* [Voice and chat](#voice-and-chat)
* [HUD, pages and input](#hud-pages-and-input)

## Connection and network

### One UDP port

Movement, voice, files, the status probe, the server list and the compatibility bridge share
one UDP port, on IPv4 and IPv6 at once. There is one port to open and nothing else to set.
Without IPv6 on the machine, the server falls back to IPv4.

* Set: `[network] bind` (`"[::]:30200"`).

### Encrypted transport

Everything travels over QUIC with TLS 1.3. There is no early data and no resumed handshake:
each connection proves the identity of the server again.

### Weak and lossy lines

The congestion control ignores small isolated losses. It slows down above 5 percent of loss
over one second, on persistent congestion, when the network asks for it, or when the round
trip passes twice its minimum plus 50 ms. Positions that could not leave in time are
dropped: after a stall, the player gets the present and not seconds of the past.

### Session resume

A player whose line drops keeps the place, the character and the vehicles for 60 s, and
comes back without the queue with a ticket that works once. After 3 s without an answer, a
line over the game says that the connection is cut and that kiwi6 is trying to get back.
After 15 s of silence the others no longer see the character standing still. In the tests, 60
simulated clients out of 60 were back within 3 s of a 2 s cut.

After that, and when the server stops or restarts, the client comes back by itself: it knocks at the
server after 5, 10, 20 and 30 s, then every 30 s, for 10 minutes, each wait moved by chance so that a full
server does not get everybody in the same second. It enters once the server answers with the same key. The
player stops it or tries at once from the menu. A resource announces a restart and how long it takes with
`world.announce_restart`, and the client waits for that long, also when one long absence follows another.

* Set: `[admission] resume_grace_s` (60), `resume_hide_s` (15).

### One clock

Each client follows the clock of the server. It keeps its 16 newest samples, trusts the one
with the shortest trip, and leaves out the time that a request waited in the server.

### Flood protection

Above 64 handshakes in progress, a new address proves itself before the server does any work
for it. Above 4,096, new ones are refused until some end. One client can make the server
hold 256 KiB at most.

* Set: `[network] retry_above_handshakes`, `max_handshakes`.

### Limits per address and per player

An address holds 8 connections, opens four times as many a minute at most, and an IPv6 address counts with
its whole /64. Each player may send 20 control messages and 120 datagrams a second, and receives 480 kbit/s
at most, or about 600 on a server with 60 ticks. Fifty breaks of these limits within 10 s end the session. A
client that stops reading is closed once 256 messages wait for it.

* Set: `[network] max_connections_per_ip`, `max_local_connections` and the table `[limits]`.

### Behind a protection service

The server reads PROXY protocol v2 and the Simple Proxy Protocol, from the networks you
trust only. Bans and limits then see the real address of each player, replies leave through
the proxy that brought the player, and the address of the machine stays hidden. The players of
the compatibility bridge come the same way, on the port that it shares with the server.

A tunnel that brings everybody through one address needs room there for all of them, twice: they come back
together when it starts again. The [server manager](SERVER-MANAGER.md#a-server-behind-a-tunnel)
counts it by itself.

* Set: `[network] proxy_protocol` (`none`, `proxy-v2` or `spp`), `trusted_proxies`,
  `require_proxy`, `public_endpoints`.

### Status probe

A directory asks a server for its state on the game port itself. The question fills 1,200
bytes and the answer is never larger, so the port cannot be used to flood somebody else.
Each address gets 5 answers a second.

* Set: `[probe_responder]`.

### Announced shutdown

`quit`, Ctrl+C and SIGTERM do the same thing: the server tells each client that it stops and
when to try again, saves the data, then closes. Closing the input of the console leaves the
server running.

### Versions that live together

Client and server compare the features they know and use those they share. A newer client
joins an older server, and an older client joins a newer one.

* Set: nothing. `[admission] min_client_minor` stays at 0: every release so far speaks the same protocol,
  so any other value refuses everybody.

## Identity and access

### Player identity

No account and no password are needed. Each player is an Ed25519 key made on their own
computer. To join, the client signs a fresh challenge bound to that one connection, so a
proof cannot be used a second time or somewhere else. What a server keeps about a player,
from bans to garages, belongs to that key.

### Server identity

Players recognise a server by the fingerprint of its key and not by its address. A server
can change machine, address or certificate and stay the same server. When the identity
behind a known address changes, the client refuses to join until the player confirms it.

* Set: `[identity] data_dir`. Keep that folder: losing it changes the fingerprint.

### Protected profile

On Windows, the account of the system protects the key of the player before it is written. A
profile that cannot be read is never replaced by a new identity.

### Profile on another computer

The menu writes the profile to a file and its code to another one. Both are needed to import
it on another computer. An import never replaces an identity that is already there.

* Set: `Settings` in the menu.

### Account linking

A server knows a player by the key of their client. Another client, or another computer, has
another key, and the server meets a stranger with no character, no money and no car. Linking
keeps the character: the player types `/link` where they play today, gets a code good once, and
types it where they play next. From then on both open the same account, for the server and for
every resource.

* Players: `/link`, `/link <code>` and `/unlink`.
* Set: `[accounts] link`, `commands`, `code_minutes` (10) and `max_devices` (4).
* A ban, a mute and the allow list hold the whole family of linked clients. Nothing is ever
  deleted: what a client had under its own key comes back with `/unlink`.
* Console: `devices <player>`. Scripts: `players.linkCode`, `players.link`, `players.devices`
  and `players.unlink`, and the events `accountLinked` and `accountUnlinked`.
* [Its page](server/ACCOUNTS.md) has the codes, the file of the links and how to move
  the players of a compatible client.

### Same player as with another client

A player who already used a compatible client on this computer is asked one question: keep
the character, or start fresh. The first answer makes them the same player on the servers
they went to with that client, with the same character, money and vehicles and no code to
type. The key of the other client stays where it is: kiwi6 reads it only after that answer,
and never writes it anywhere.

* Players: the settings of the menu change the answer, from the next join.

### Community sign in

Optional, set by each server, and new. The owner of a server can let players sign in with an
account of a community service, so that the same character follows them to any client or
computer with no code to type. The client opens a page of the service in the browser, the
player accepts, and the server asks the service itself whose account it is. The first sign in
gives the account of the client its community account. A later one, from another client, makes
that client a device of the account, as `/link` does.

* In the menu, the player chooses the account they enter with: this computer or the community
  service. The browser opens, and the join goes on by itself once they are done there.
* The key of the client always works. A client whose account has a community account, or that is
  already a device of an account, is not asked again, and the service is not contacted when it
  joins.
* Three modes: off (the default), optional and required. Required refuses a player with no such
  account, so the players who come through the bridge cannot join: keep optional while the bridge
  is open.
* The owner creates an application on the service, writes its id in `server.toml` and its secret
  in a file or an environment variable, never in `server.toml`.
* It has only been tested against a simulated provider. A first sign in with the real service is
  still to be recorded.
* [Its page](server/ACCOUNTS.md) has the settings, the modes and what happens when the
  service does not answer.

### Knowing a PC again

A banned player can come back with a new key: a key costs nothing to make. A server may ask its
players to let it know their PC again, and a ban can then hold the PC too. The menu asks once, in the
language of the player: who asks, what is read, what for, for how long and whom to write to. Nothing
is read before the answer, and a player who refuses comes in like the others. The server gets prints
of a few components, never their numbers, turns them into marks with a secret of its own, and erases
them 30 days after the last visit.

* Off until the owner sets it. It is a hint, never a proof: a modified client can lie. A PC that
  several players share is told to the staff, and refuses nobody.
* Players: the servers that know the PC are in the settings of the menu, with a button to withdraw.
  Linux, macOS, consoles and the players of the bridge are never asked.
* Set: the table `[machine]`, with `ask`, `operator`, `contact`, `refuse` and `keep_days`.
* Console: `banpc`, `machines`, `machines forget`. Scripts: `players.machine`,
  `players.machine_keys`, `bans.add`, `bans.lift`.
* [Its page](server/MACHINES.md) says what is kept and what a host owes to the players.

### Admission

A server takes up to 4,096 players by setting. The first start writes 32 on a computer that
may also run the game, and 128 on a Linux machine with no desktop. A client has 10 s to
speak and 30 s to finish. Each refusal carries its cause, and the menu explains it in the
language of the player: an update to install, a mod or a name that is not accepted, an
account to sign in with, a ban, an allow list, a full server or one that restarts.

Under the cause stands what the server itself wrote, 200 characters at most, with no link: the reason
of a kick or of a ban, or the words of a resource that keeps a player out. The end of a ban is
written in the time of the player. A setting hides these words.

* Scripts: the event `player_arriving`, which lets in, refuses or bans, and `players.keepWaiting`,
  which tells a player why they wait. Set: `[admission] max_players`, `hello_timeout_s`, `admission_timeout_s`.

### Queue

When the server is full, up to 256 players wait in a queue. The menu and a small notice over the game
tell each of them their place in it until one is free, and no limit of the join counts that time. The
server list shows how many wait. A player who dropped within the last 120 s goes first. A player of a
compatible client waits 12 seconds, then reads their place and tries again.

* Set: `[admission] queue_max`, `reconnect_grace_s`.
* In the menu: the place in the queue, and the button that leaves it.

### Live admissions

The owner pauses entries or changes the limits while the server runs. The players inside
stay, those who wait are told, and a player who lost the line may still come back.

* Console: `admissions status`, `pause`, `resume`, `limits <players> <queue>`.
  [Admissions](server/ADMISSIONS.md).

### Allow list

With a list of player keys, everyone else is refused and told so. The log of the server names
the key of each player that the list turns away, ready to be added. Players read their own in the
settings of the menu, as `Player ID`, with a button that copies it.

* Set: `[admission] whitelist`.
* Console: `find <name>` prints the key of everyone the server has seen.

### Names

A name has 1 to 32 characters in any script, up to 64 by setting. Control characters,
invisible formatting and stacked accents are refused.

* Set: `[admission] display_name_max`.

### One session per player

When a player connects a second time, the new session takes the place of the old one. A
player who comes back within a day keeps the same number.

### Mods of the players

The game of each player says what it loads: the mods of kiwi6, the plugins and the scripts of other loaders,
the files that take the place of one of Windows, and those that nobody knows, each with its name, its
version and its digest. It looks again whenever something loads, and every minute. The server accepts any, a
list, or none. It then keeps a refused mod off for the session, or refuses the player, and the menu names
the file to remove, with a line of yours under it when you write one. A mod of the kiwi6 folder starts only
once a server has accepted it. One that something else started cannot be turned off: the server lets its
player in with it, or refuses them. A trial refuses nobody and writes whom the rule would have refused.

A server is never told a folder, the programs of the computer or the name of a known one, such as
the graphics driver: they are only counted. The settings of the menu show the player all that is
told. Nobody sees the mods of the players of the bridge: one line lets them in or keeps them out.

* Set: `[admission.mods] policy`, `action`, `allow`, `deny`, `message`, `unknown`, `gateway`,
  `require_declaration`, `require_loaded`, `trial`.
* Scripts: `players.mods`, and the event `player_mods`. [Mods](server/MODS.md).

## Server list and discovery

### Signed listing

A server describes itself and signs the result: a name, a description of 2,000 characters,
banner, icon, rules, 8 links, 16 tags, region, language, world and up to 8 of 16 styles,
with the players online, the queue, whether it has voice, whether it accepts mods, and whether its
[protection](SYSTEMS-SERVER.md#protection-by-subject) holds in full. It renews the card every 60 s.
The menu shows and searches the beginning of the description, about 200 letters. The banner, the rules
and the links are for the page of a directory: the menu shows none of them.
The menu shows styles and filters in the language of each player, so a server never writes
them in its name.

* Set: the table `[listing]`, with `enabled`, `name`, `description`, `tags`, `styles`,
  `world`, `region`, `locale` and `hubs`. A server is private until `enabled` is `true`.
* [Appearing in the server list](server/LISTING.md) is the guide.

### Servers that list each other

A listed server serves the list of the servers it knows on its own game port: no other port
to open and no directory in between. It checks each server it hears of by signature and by a
probe of its address, reads the lists of the others every 300 s and announces itself to 16
of them at most. The menu then asks each server of the list itself, and marks as **Not verified**
one that has not answered. Readers have limits of their own, 32 at once and 1 MiB/s for all of them,
and never take the place of a player.

* Set: the table `[discovery]`, with `enabled` (on for every server), `seeds`, `max_peers` (16),
  `exchange_interval_s` (300), `dht` and `passive`. A server that is not listed announces nothing. It
  still reads the lists of the others, unless `enabled = false`.
* `passive = true` is for a server behind a tunnel whose own address must stay unknown. It contacts nobody
  but the directories that you name, and it is in the list all the same: the others ask it for its card at
  the address of the tunnel, and bring it theirs, 256 at most, so it holds the list too. The server manager
  writes the line by itself. Without it, a listed server only answers until it knows that no tunnel hides it.
* A listed server also announces itself every 15 minutes on the public BitTorrent DHT, where
  anyone can read its address, unless a tunnel hides it or `[discovery] dht = false`. This is how
  players and servers that know nobody in common meet.
* A list can leave servers out, and never invent one: each card is signed by its server, and the server at an
  address proves its key there. One network has a bounded number of places in a list.
* [Its page](server/LISTING.md) says how to list a server, how players find it and how to
  leave the list.
* Status: tested between local servers, [in progress](SYSTEMS.md#in-progress).

### A list nobody can alter

The menu asks for up to 12 lists at a time, from directories and game servers alike. One server in
the favourites or the history is enough to learn the others. Each entry is signed by the
server it describes and valid for 10 minutes. The menu checks each signature and keeps the
newest entry: a list can leave a server out, it cannot change one or hide it from the other lists.

### Servers that come with the client

A file named `servers.txt` beside the files of the client holds one join link and a name per
line, 64 servers at most:

```text
kiwi6://join/play.example.org:30200?fp=<fingerprint> My server
```

A community ships its client with its servers already in it. Those servers are in the menu
from the first start, and the fingerprint in the link proves that the game reached the right
one. A player who holds a link needs no file: [Find by address](#find-by-address) takes it.

### Checked servers first

Servers that a directory has checked from outside lead the list. Those that only other
servers list form a group of their own below them, and the Home tab never puts them forward.

## The menu in the game

### Menu over the game

F8 opens the menu over the running game: Home, Servers, Favorites, History and Settings. There is no other
program to start. The key belongs to the menu and never reaches the game. A player who needs F8 for
something else takes another key: F1 to F12, Insert, Pause or Scroll Lock. Escape goes back one step for
each press, and a question that comes by itself waits a moment before it takes an answer.

* Players: `Settings`, then `Keys`, in the menu.
* When the view of the menu ends or freezes, kiwi6 makes it again, three times a minute at
  most, and the game goes on. A press on the key also frees a player from a page that froze.
* Where the game cannot draw the menu, the same pages open in the browser of the system, at an
  address that only this computer reaches. A line in the game gives it when no browser opens. On a
  busy computer kiwi6 first waits for the view and makes it again, for four minutes and a half in
  all, and the key of the menu brings it back over the game later.

### A sharp menu

On a screen that Windows enlarges, at 125, 150 or 200 percent, the menu and the pages of the servers are
drawn at the real points of the screen, up to 5120 by 2880, and small letters stay sharp. When a part of
that fails, the view of before takes over by itself.

* Players: a game started with the environment variable `KIWI6_VIEW=window` keeps the view of before. See
  [If something goes wrong](INSTALL.md#if-something-goes-wrong).

### Home

The server of the running session leads the page, with a button back to the game. Without a
session, the last server played leads it, ready to join again. A new player sees the featured
server there, or the busiest open one. Below are the featured servers, or the most played
ones. The side shows the nickname, the microphone, the favourites or the servers played
recently, and the key of the menu.

### Search and filters

`/` or F3 goes to the search, which reads names, descriptions, addresses, regions,
languages, tags and styles in the language of the menu. Filters: free roam or story, 16
styles with the number of servers in each, language, tag, open slots and featured. The list
sorts by recommendation, players, name or queue, from its own menu or by a click on the title
of a column. It holds 10,000 servers and refreshes every minute. A search that finds nothing offers
to add a server by its address.

* Keyboard: the arrows, Page Up, Page Down, Home and End move in the list. Enter joins, Space
  opens the details and F keeps the server in the favourites.

### Server card

Beginning of the description, players and queue, region, styles, tags, voice, game mode, language, version,
allow list, mods accepted or not, verified owner, address, and the number and size of the files the
server sends. A shield, **Protected**, stands on a server whose full protection holds for every
player. The fingerprint opens with a click.

### Join with a review

Before joining, the player sees the server, the nickname they will carry and the state of
their microphone, then confirms. The address and the fingerprint open with a click. A player
who is already on a server reads that this join leaves it.

One click is enough. When the game is not ready, the menu waits for it, two minutes at most,
and says what it waits for: the world loads, the game saves, the character is down, the game
is paused. When the player has something to do in the game, the page shrinks to a notice and
the game keeps its keys.

When something stops a connection, the menu names the cause: an update to install, a server that is offline,
full or restarting, a ban, an allow list, an identity that changed, a mod or a name that is not accepted,
files that did not check. It shows the words of the server below. It offers to try again when that can help.
After the connection, it names the mods that the server kept off, those that still run and those that could
not start.

### Loading page

It shows the name of the server, the step under way, the seconds that passed, a bar that
never goes back and the share of the files already there. It gives way when the game shows
the arrival or when the server opens a page of its own. After 75 s whatever the server does, the
wait for the game not counted, the keys go back to the game: while it still loads, the page becomes
a notice that says what it waits for. Escape cancels the connection.

* Scripts: `players.arrival` and `teleport.arrival` say where an arrival stands, `saving`,
  `loading` or `ready`, and `arrival_changed` tells each step. When the server orders the arrival,
  the event `kiwi6:arrival` gives the times of each entry, in milliseconds since the click.

### Find by address

A link of the form `kiwi6://join/host:port?fp=<fingerprint>` opens the card of its server,
listed or not, and the menu only accepts the server that holds that key. An address alone is
enough for a server of the list, whatever the filters show, and for one that publishes a
signed card at that address. For any other server the menu asks for the link.

A server that no list knows goes to the favourites, so its link is pasted once.

### Session bar

During the connection the menu shows each step and the files loaded out of the total. During
the game it shows the server and a button to leave. When the line drops, it says that kiwi6
is trying to get back. When a session ends, the reason stays 12 s over the game with the words of
the server, then in the menu until the player closes it, with a button to join again. A kick, a ban
and a choice of the player never make the client come back by itself. `/disconnect` leaves from the
chat.

### Favourites and history

Up to 500 favourites and the 30 servers joined last, each with its live card when the list
has one. They stay on the computer of the player. A history cleared by mistake comes back
with one click, for 8 s.

### Languages

English, French, Indonesian, German, Spanish, Italian, Dutch, Polish, Brazilian Portuguese, Turkish,
Russian, Arabic, Thai, Japanese, Korean, Simplified Chinese and Traditional Chinese. A test refuses a
language with a missing line. The menu opens in English and the player chooses another language in the
settings. The words that kiwi6 draws over the game follow the menu, with the names of the keys, and so
do the answers of the server in the chat. The fifteen languages other than English and French still wait
for a reading by people who speak them.

### Accessibility

Night, day or system theme, high contrast, reduced motion, opaque panels, an interface from 80 to 150
percent, text from 90 to 200 percent, and palettes for red and green or blue and yellow deficiencies. A
preview shows each choice at once. With high contrast, a test holds every text of the menu at a ratio of 7
to 1, in each theme and each palette. A contrast theme of the system is followed without a setting. What
kiwi6 writes over the game takes the same text size, contrast and panels. In a small window or with large
letters, the words stay inside their buttons, in every language.

### Controller

The stick and the pad move between the elements on the screen, with a dead zone and a
repeat. A confirms and joins, B goes back, X opens the details of a server, Y keeps it in the
favourites, and the shoulder buttons change tab. A opens a list, and left and right move a
slider.

### Player settings

Language, appearance with its preview, the key of the menu, the microphone and the talk key with a level
meter, the nickname, profile export and import, the mods found on the computer, the pictures kept before a
death, and updates. Leaving the settings keeps what was changed, and one click takes it back.

### Help and reports

`Help` answers the usual questions: the pointer, the view, the controls, the microphone.
`Report a problem` prepares a short text to paste in a message, with technical details only:
no name, no server, no key. When the game closed by accident, the menu says so at the next
start and offers to copy the report that kiwi6 kept on the computer. kiwi6 sends none of this
by itself.

* A server can also offer to join a picture of the game to a request for help. The player
  takes it, sees it, then sends it with a second gesture or not at all:
  [how it works](SYSTEMS-SERVER.md#pictures-for-a-request-for-help).
* A server may ask to keep [the last seconds before each
  death](SYSTEMS-SERVER.md#the-last-seconds-before-a-death) on the computer of the player. The menu asks
  once for each server, and a no changes nothing else. The settings show what is kept, with a switch for
  each server and a button that erases.

## Voice and chat

Voice runs inside the client and the server, with nothing else to install. It is built and
tested between simulated clients. It still has to be confirmed by people talking in a real
session: see [In progress](SYSTEMS.md#in-progress).

### Proximity voice

A voice carries 25 m by default and up to 500 m. It comes from the side where the speaker
stands and fades with distance. When many people talk, each player hears the nearest ones:
one voice goes to 64 listeners at most.

* Set: `[voice] enabled`, `range_m`, `max_listeners`. With 64 listeners, one speaker costs
  the server about 300 kB/s.

### Radio channels

A channel carries at any distance. A player may talk with a key, talk all the time or only
listen, and the voice sounds like a radio. Whoever stands near a player who speaks into the
radio hears them too, unless the setting turns that off.

* Players: the radio key is Caps Lock, held, until the player chooses another one, a button of the
  controller, two of its buttons held together, or none, in the settings of the menu. `RADIO` stands on the
  screen while it carries.
* Scripts: `voice.setRadio(id, channel)`, with `{listen = true}` or `{open = true}`, and
  `voice.radio_held()` in a client pack.
* Set: `[voice] radio_nearby`.

### Voice groups

Every member of a group hears the others at any distance, with the plain sound of a voice.

* Scripts: `voice.setGroup(id, channel)`.

### Calls

Two players hear each other at any distance until a resource ends the call.

* Scripts: `voice.setCall(id, other)`.

### Range per player

Each voice may carry its own distance, up to 500 m.

* Scripts: `voice.setRange(id, metres)`.

### Mutes and blocks

The staff mutes a player for a time or until told otherwise. A resource blocks one voice for
one listener. A player silences another one on their own computer when the server allows it. A resource may
also let its players choose how loud they hear each of the others, from silence to twice as loud, near or
far, on the radio and in a call. Nobody else hears a difference, and it lasts until the player leaves the
server. Between two players of a compatible client who stand near each other, neither a block nor a range of
their own holds.

* Scripts: `voice.setMuted` and `voice.setBlocked`; `voice.mute` and `voice.volume` in a client pack.
* Set: `[voice] local_mute`.

### Sound

Opus, mono, 48 kHz, up to 24 kbit/s in frames of 20 ms. Lost frames are concealed and the
buffer follows the line, from 2 to 6 frames. The server routes the voices and never decodes
them.

### Microphone under control

At first start the microphone is on, with push to talk on the N key: the others hear the player
only while that key is held. For the first 20 seconds of a session on a server that plays voice,
a line on the screen names the key to hold and where the settings are, or says that the
microphone is off or that none was found. The player can turn the microphone off, choose another
key or a button of the mouse, or choose an open mode that only sends when they speak. `MIC`
stands on the screen while the voice leaves, and the names of those who talk stand under it, six
at most. A microphone that gives nothing for five seconds of talk is told once. The test shows the
level and plays the voice back to the player alone.

### Chat

A line goes to everyone in the same instance, or to the players within 30 m. Each player has
8 lines per 10 s. `say` speaks for the staff and `tell` writes to one player.

* Players: T opens the chat.
* Private lines, off by default: with `[chat] private` on, `/msg <player number> <text>` (or
  `/pm`) reaches that player alone, in the same instance, with the same checks as a public line.
* Words, none by default: a line that holds a word of `[chat] blocked_words` is refused, and its
  writer is told so.
* Staff, no label by default: the text of `[chat] staff_label` stands before the name of the
  players whose [role](SYSTEMS-SERVER.md#roles) allows `chat.staff`.
* Bug reports, off by default: with `[chat] bug_reports` on, `/bug <text>` writes one report per
  player and minute to a file in the data folder of the server. The operators read them with
  `bugs` and `bug <number>`. Nothing is sent outside the server.
* Set: the table `[chat]`, with `enabled`, `everyone`, `nearby_m`, `per_10s`, `log` and the four
  lines above.

### Commands in the chat

A line that starts with a slash goes to the resources or to the server, never to the other players. Roles
open the restricted ones. One that the server does not know is answered in the language of the player.

* Scripts: `registerCommand(name, fn, restricted)` on the server,
  `register_command(name, fn)` in a client pack.

## HUD, pages and input

### Status panel and chat box

A small panel at the top of the screen shows the mode, the players nearby and the health. Chat
lines stay for ten seconds, seven at most.

* Players: `/k6hud panel off`, or `Hide the KIWI6 status panel` in the settings of the menu.

### HUD switches

The server hides the whole HUD of kiwi6 or a part of it, live. A resource hides it while it
runs. A player hides the parts they do not want. What the server hides stays hidden.

A pack that draws its own also puts away the money, the bars or the small map of the game, and knows where
that map stands on the screen. The game has them back when the pack stops.

* Players: `/k6hud on|off` for everything, or
  `/k6hud panel|health|network|hint|voice|weapon|notifications on|off` for one part.
* Set: `[hud] enabled`, `hidden`.
* Scripts: `hud.hide`, `hud.show`. [HUD](server/HUD.md). In a client pack: `hud.hide("map")`,
  `hud.map` and the event `hud_map`.

### Pages in the game

A resource ships its own pages. They run over the game in a sandbox of their own, with no
network and no access to the menu. A page starts only when every file matches what the
server announced. In a session of the real game, 8 pages were ready in under 300 ms.

Each page has a process of its own. One whose script never ends is closed after about ten seconds,
with a line that names it, while the game, the menu and the other pages go on. It opens again when its
resource needs it, and stays closed the third time.

* Scripts: `client_scripts` in `resource.toml` and the file `kiwi6.play.json`.
  [Scripting](SCRIPTING.md) explains both.

### Pages and scripts that talk

A script sends a message to its page, and the page calls its script and waits for the
answer, 12 s at most. A message that a busy page missed is sent again, and a call that
arrives twice counts once. The script asks for the keyboard and the pointer, and gives them
back when the page closes.

A phone or a map may also stay open while the player walks or drives: the game keeps its keys, and the
hands of the character stay still, so that a click on the page fires no weapon.

* Scripts: `SendNUIMessage`, `RegisterNUICallback`, `SetNuiFocus`, `SetNuiFocusKeepInput`,
  `input.game_hands`, `ui.show`, `ui.hide`, `ui.notify`.
* Status: the hands that stay still were seen in the game with a controller, on foot, at the wheel and after a
  death. A keyboard and a mouse are still to be tried there.

### Pictures of the game in a page

A page names a picture of the game on an element, and the client puts it there from the game of the
player, out of 3,848: vehicles, rims, weapons, objects, properties, animals, brands, places. It is a part
of the page, which scrolls and fades with it, and a page has as many as it wants. No image travels with
the resource. An older client draws 24 at a time, over the page.

* Pages: `data-kiwi6-picture="vehicle:<key>"` on an element. The keys are in
  `sdk/images.csv` of the server package. [An example](SCRIPTING.md#pictures-of-the-game).

### Photos of the players

A player takes a photo in the game, keeps it on the server with a second gesture, and a resource says
who else sees it: in a message, an album, an advert. A script never takes one alone. Each player keeps
200 photos and the server 2 GiB, in a file apart from its database, until somebody erases them. The last
quarter of that room is for the players known for a week, so that newcomers cannot fill it. A photo
has no public address: only the players it is shared with receive it, in their session.

* Set: the table `[photos]`. [Photos](server/PHOTOS.md).
* Console: `photos`, `photos read`, `photos erase`, `photos forget`.
* Scripts: `phone.photo`, `phone.photo_poll` and `phone.photo_save` in a client pack;
  `photos.share`, `photos.src`, `photos.list`, `photos.remove` and the event `photo_saved` on the
  server. [An example](SCRIPTING-WORLD.md#photos).

### Choices and objectives

A pack offers up to three choices on the buttons of the game, with the keyboard and with the controller, and
writes what to do next on the line that the game keeps for it. A choice may stand on a key of the keyboard,
such as E. A short message needs no page. All of it makes way for a menu, a page or a loading screen, and
leaves with the resource.

* Scripts: `hud.prompts`, `hud.prompt_pressed`, `hud.objective`, `ui.game_notice`.

### Choosing by looking

The player looks at another player, a vehicle or a thing from near enough, and a label stands by it with
the key: E, or the right arrow of a controller. With three people at a counter, the label is on the one
that is chosen and on no other. Several actions on the same thing take turns with the wheel of the mouse.
The server looks again at who stands near whom, and decides.

* Scripts: `target.add`, `target.remove`, `target.clear` and the event `target_selected` in a client
  pack, 16 choices for a pack and 32 in all. [An example](SCRIPTING-WORLD.md#choosing-by-looking).
* Status: seen in the game on a player. A vehicle and a thing are not recorded there yet.

### A page on the phone

A resource puts a page of its own on the phone that the character holds: messages, a bank, a taxi. The up
arrow takes the phone out. The arrows, Enter and the mouse use the page, a text field takes the keyboard,
and outside of it the player still walks and drives. The camera of the game opens from the page. The page
lives on while the phone is away, so that a message is not lost. Where the game cannot show it, the phone
stays the one of the game.

A resource can also leave the phone as it is and add an icon to its home screen, beside those of the
game: chosen, it opens a page of the resource. There is room for fourteen.

* Scripts: `phone.page`, `phone.send`, `phone.open`, `phone.close`, `phone.camera`, `phone.app` and
  `phone.app_open` in a client pack. [An example](SCRIPTING-WORLD.md#a-page-on-the-phone), and two whole
  resources: [a phone](systems/phone.md) and [an icon](systems/phone-home.md).

### Looks over the picture

A pack puts a look of the game over the picture: hurt, drunk, drugged or night vision, as
strong as it asks, coming on within 10 s at most. The look ends when the player dies and
when the resource stops. A player who wants a calm picture gets none of them.

It also takes the picture to black and gives it back, for a shower, a night or a travel. The black hides
the world: the chat, the pages and the menu stay above it. Nobody is left in the dark: the picture comes
back by itself 10 s after the last call, at a death and when the menu opens.

* Scripts: `screen.filter(name, {strength, ms})` and `screen.fade(on, {ms})`.
* Players: `calm = 1` under `[screen]` in `hud.ini`, or the animation effects of Windows turned
  off. [Playing](PLAYING.md#the-screen) shows the file.

### Sounds of a resource

A resource ships its own sounds, `.mp3` or `.wav` files of 1 MiB at most. Each one plays for the
player it is meant for, everywhere, at a place, or on a player who moves. With a place, it fades
with distance and carries 200 m at most. Eight sounds play at once.

A script makes one that plays softer or louder without a step, and whoever arrives late hears it
where the others are. Music that loops is best a `.wav`: an `.mp3` has a short silence between two
turns.

* Scripts: `sound.play`, `sound.move`, `sound.volume`, `sound.stop`, `sound.playing`.
* Players: `volume` under `[sound]` in `hud.ini`, from 0 to 100.

### Keyboard, controller and typing

A client pack reads keys and combinations of buttons, and takes the typing for itself only
while it needs it. The other resources and the game do not receive what is typed there.

A page that has the keys hears each press of the controller. It can also leave the rest to the client, which
then moves from button to button, clicks and scrolls in it.
[Pages, keys and voice](CLIENT-API.md#pages-keys-and-voice) says how.

* Scripts: `input.down`, `input.pressed`, `input.action_pressed`, `input.pad_pressed`,
  `input.text`, `input.capture`, and `input.pad`, which reads the sticks, the triggers and the kind of
  controller.

### Pages that yield to the game

While a player arrives, and for 25 s after, the menu and the pages leave the processor to
the game, so that the world shows sooner. After that they share it. A menu or a page that
the player uses comes first. There is nothing to set.
