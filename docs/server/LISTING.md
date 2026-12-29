# Appearing in the server list

A server is private until its owner lists it. A listed server needs no
directory: it serves the list of the servers it knows, its own entry first, on
the UDP port of the game. Players and other servers read it there, and no other
port has to be open. Every entry is signed with the key of the server that it
describes, so nobody can publish your server under another name or address.

## List a server

```toml
[network]
bind = "[::]:30200"
public_endpoints = ["play.example.org:30200"]

[listing]
enabled = true
name = "Harbour Nights"
description = "Night races around the harbour."
tags = ["drift", "weekend"]
styles = ["racing"]
locale = "en"

[discovery]
seeds = ["friends.example.org:30200"]
```

| Setting | Effect |
|---|---|
| `network.public_endpoints` | The addresses that players use, as `host:port`, four at most. The server never guesses them: without one, a listing is refused at startup. |
| `listing.enabled` | Puts the server in the list. Off by default. |
| `listing.name` | The name in the list, 64 characters at most. Required. |
| `listing.description` | A few words about the server, 2,000 characters at most. The menu shows and searches the beginning of them, about 200 letters. The list and the home page have room for one line: start with what a player looks for. |
| `listing.icon` | The logo of the server: a square PNG that does not move, 128x128 advised, 256x256 and 16 KiB at most. The path starts beside `server.toml`. The file is given to players as it is, metadata included. One replaced while the server runs is announced within `listing.interval_s` seconds. [What players see](#what-players-see) says who shows it. |
| `listing.hubs` | Directories to register with as well. It may stay empty while `[discovery]` is on. |
| `discovery.enabled` | Makes the server a directory: it serves the list of the servers it knows on the game port, reads the lists of other servers and takes in their servers after the checks below. On by default for every server, listed or not. `enabled = false` refuses: the server then serves, reads and exchanges no list. In the web console, it is the box **Public server network**. |
| `discovery.seeds` | Game addresses of servers that are already listed, 32 at most. A new server starts from them. It can stay empty: the DHT below and the servers that a release asks first lead to the others. |
| `discovery.dht` | Announces the server on the BitTorrent mainline DHT about ten seconds after its start, then every 15 minutes. On by default for a listed server; `dht = false` turns it off. The server announces only when the DHT sees it at one of its `public_endpoints` and its port is 1024 or above. The server also reads the DHT to find other lists: once a minute at most while it knows fewer than `discovery.max_peers` servers, then every 30 minutes; a server that is not listed reads it and announces nothing. As often, a server of a release looks for those that the client of this release asks first, while it does not hold them: one behind a tunnel is on no DHT. `dht = false` turns this off too. |
| `discovery.allow_private` | Accepts the addresses of a local network. Only for a network of your own and for tests. |
| `discovery.passive` | Answers only: the server sends nothing itself, to no server and no DHT, but to the directories of `listing.hubs` that you chose. They see the address it sends from and publish only `public_endpoints`. For a server behind a tunnel whose real address must stay unknown: see [A server behind a tunnel](#a-server-behind-a-tunnel). `true` refuses `seeds` and `dht = true`. `false` lets the server speak from its start. Without the line, a listed server only answers until it knows that one of its `public_endpoints` is its own address. |

The comments of `server.toml` describe the other fields, with their limits.

## Every server is a directory

A running server keeps a list even when it is not listed itself: it reads the
lists of its seeds, of the servers that they name and of the DHT, checks every
server it finds there as described below, and serves the result on its game
port, with no entry of its own until it is listed. A player who knows any running
server therefore sees every server that this one knows, and no server is
central. The list is kept in `discovery/hub.sqlite` of the data
folder. When that file is damaged, the server sets it aside under a name that
ends in `.damaged-` and the time, says so in its log and starts a new list: the
other servers announce themselves again. To refuse the role:

```toml
[discovery]
enabled = false
```

## A server behind a tunnel

What a server sends shows the address that it sends from. Behind a tunnel or a
proxy, that is the real address, the one that the tunnel hides. Such a server is
in the list all the same, and holds the list for others, without sending
anything:

- **It is listed.** The other servers ask it for its entry through the address of
  its tunnel, before the one they have is too old, and pass it on.
- **It holds the list.** Servers and players that know it bring it the entries of
  the others. It keeps 256 at most, 64 from one network, and gives them with a
  note that nobody checked them there. Each reader asks those servers itself
  before it believes their entry.

Put the address of the tunnel in `public_endpoints`, and write `passive = true`
when the real address must never show:

```toml
[network]
bind = "[::]:30200"
public_endpoints = ["my-tunnel.example.net:16440"]

[discovery]
passive = true
```

Without the `passive` line, a listed server starts as if it said `true`. It
begins to speak once it knows that an address of `public_endpoints` is its own:
at its start when the machine sends from it, or later when the DHT sees the
server there. The log says which of the two it does. To find out, it asks the
DHT for the address that it is seen at, and tells it nothing about the list.
Behind a tunnel the two addresses differ, so the server goes on answering only.

The first server of all still has to be found by someone: see below.

## How players find it

The menu of a player reads the lists of the servers that this player knows:
those that a release of the client asks first, those of `servers.txt`, the
favorites, the last ones joined and those that answered an earlier search. One
that answers is enough to see every server on its list. One on a local network
is asked when the player joined it by its IP address or made it a favorite: a
name that was only joined is asked at a public address alone. The menu also asks
the DHT, at its first search, then every ten minutes, and each time that no known
server answers. It gives the listed servers that announce themselves there. A new
server therefore needs one of these.

- **Another listed server.** Name one in `discovery.seeds`, or ask its owner to
  name yours. Each one then enters the list of the other. Both read other lists
  again every `discovery.exchange_interval_s` seconds and learn new servers
  from them, so one seed is enough to start.
- **The servers that a release asks first.** Their addresses come with the program.
  A new server asks them for their entry by itself as soon as it speaks, then brings
  them its own and those that it knows, within two minutes. There is nothing to set,
  and they can be behind a tunnel. One that does not run KIWI6 yet is asked less often,
  and found within ten minutes once it does.
- **The DHT.** It helps players who know no server yet, and servers that know
  nobody in common. It is a public network: anyone can read the address of your
  server there.
- **A directory** that the players use, in `listing.hubs`.
- **A player who knows it.** The menu of a player who joined the server, or keeps
  it in the favorites, brings its entry to the lists that lack it.

A server that only answers announces itself nowhere. It is in the lists as soon
as one player or one server that speaks knows it. Until then its players use the
join link.

Before a server that speaks takes another one in its list, it checks the
signature, the rules for names and texts, and that the server with this key
answers at the public address. If a firewall or a router drops the UDP port, the
server stays out of these lists.

## What a dishonest server can do

Nobody can publish a server under the name or the address of another one: each
entry is signed by the server that it describes, and the server at an address has
to prove its key there. A list can leave servers out, so the menu asks several
and keeps the most recent entry of each server. One network has a bounded number
of places in each list, so a flood does not push the others out. A server decides
alone what it says of itself: its name, its texts and its number of players.

## What players see

| Server | In the menu |
|---|---|
| In the lists of other servers, and it answered the menu at its address | What the server signed about itself: name, beginning of the description, number and weight of its files, number of players. |
| In the lists of other servers, and it has not answered yet | The same, with the mark **Not verified**. It comes after every other KIWI6 server, and its players are left out of the total. |
| Listed by a directory that the player uses | No mark. Only a directory gives the verified owner and the featured place. |
| Not listed | No row. Players use the join link. A search that finds nothing offers **Add a server by address**. |

The menu asks each server of the lists itself, on its game port, and takes the
mark away once the server proved its key there. The mark is no judgement on the
server: a firewall in between is enough to keep it. The identity is verified in
every case: the game only joins a server that holds the key of its entry.

The logo shows on the card of a server that a directory lists: the directory keeps a
copy. It shows too for a server that came with the client and for one that answered
the menu: the client asks that server for it on its game port, once in a run, when
the menu shows its card. The image has to be the one that the server signed. A
server marked **Not verified** keeps the initials of its name.

The card of a server also says whether it accepts the mods of the players: every
one, some or none. The server signs it with the rest of its entry, from
`[admission.mods]`: see [the mods of your players](MODS.md).

A listed server tells its own players too how many they are, when the number
changes and ten seconds apart at least: the clients read one replicated variable,
`server_players`, such as `"12 64"`, the players and then the places. The friends of
a player see it outside the game, with the name of the server, unless the player
hides it. A client that does not know the variable ignores it. A server that is not
listed never sets it, and is not named there.

## Give the join link

```text
kiwi6://join/play.example.org:30200?fp=FINGERPRINT
```

Replace `FINGERPRINT` with the one that the console prints on its `ready` line.
The player pastes the link in **Add a server by address**, and the server stays
in the favorites. This works for a server that is in no list. A bare address
works only for a listed server, which then proves its identity with its list.

## Change or leave the list

`reload` applies what `[listing]` shows at once: name, description, tags,
styles, language and the like. `enabled`, `hubs`, `interval_s`, `[network]`
and `[discovery]` wait for a restart. To leave, set `listing.enabled = false`
and restart. The server then has no entry and announces nothing. It still serves
the servers it knows, unless `discovery.enabled` is `false` too.

A server that stops says so to the servers and directories it announced itself
to. One that loses its network leaves the lists within ten minutes.

## When nobody sees the server

| Check | Why |
|---|---|
| The UDP port, from another network | The address in `public_endpoints` must lead to the port of `network.bind`. |
| A seed that is listed and running, or `discovery.dht` | Without either, the server waits for a player or a server that knows it. |
| The log at startup | It names a setting that was refused and a DHT that could not start, and says when the server only answers. |
| `discovery.allow_private` on every server | On a local network only. Other servers refuse private addresses without it. |
