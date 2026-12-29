# Bridge

The compatibility bridge lets players of a compatible client join a kiwi6 server, and kiwi6 players
join a compatible server. Everybody shares one world, one chat and one limit of players.

## Use it

It is in the two programs that you download, the client and the server. In a server, save this as
`gateway.toml` beside `server.toml` and restart:

```toml
enabled = true
shared_port = true
data_dir = "gateway-data"
```

The first packet of each client says which protocol it speaks, so one UDP port is enough. The bridge
listens where the server does: when the server only listens to its own computer, no other port opens.
[Hosting](HOSTING.md#players-of-a-compatible-client) and [the server
program](SERVER-PROGRAM.md) describe the settings. In the client, the menu marks the
compatible servers of the list, and joining one needs nothing more.

## How it works

* The gateway holds an ordinary kiwi6 session for each of its players. The server applies the same
  admission, the same limits and the same checks to everyone, and needs no special case.
* The gateway takes every build of the compatible client. One that is newer than those of the tests comes in
  as the latest of them, and what it says that the gateway does not know is passed over.
* A player of a compatible client keeps one identity on the kiwi6 server from visit to visit. A
  kiwi6 player keeps one identity on compatible servers, in a file of the profile.
* The client side of your resources reaches these players through a pack that you choose: see
  `client_pack` in the guide of the server program.
* In both directions, the players see each other's place, clothes, weapon, vehicle and actions, and share the
  chat, the events and the hits. The headlights, the indicators, the horn and the siren of a vehicle cross
  as well, and a compatible client is told who killed its player.
* They hear each other nearby, and in a call, a group or a radio channel of a kiwi6 server. When a
  compatible client hears nothing from afar, `far_voices = true` in `gateway.toml` helps:
  [Versions](GATEWAY.md#versions-of-the-other-client) says how.
* A kiwi6 player whose link is cut, or whose server restarts, comes back by themselves on a compatible
  server too.
* On a kiwi6 server, the vehicles, the moves and the protection that a resource orders reach these
  players. The parts of a vehicle, the looks and the weapons on order do not yet: the resource is told
  `unsupported`. [What crosses between the games](GATEWAY.md#what-crosses-between-the-games) has the whole
  list, with what is lost.
* Every message has a size, a rate and a depth that are checked before any work.

## What was tested

Outside the game, on one computer, with real programs at both ends:

| Direction | What was tried | Result |
|---|---|---|
| A kiwi6 player on a compatible server | The client of kiwi6 on servers of builds 194 to 198: joining, places, clothes, weapon, driving and passengers, chat, events, hits, death, voice, return, exclusion, restart | 40 of 40 with builds 197 and 198. 38 of 40 with builds 194 to 196, which do not know a player kept down |
| A compatible client on a kiwi6 server | The network library of build 198, which joined as builds 197 and 198, for the same subjects | 41 of 44 with each build |

The three that failed came from two losses: the name of a kiwi6 player who killed somebody, and the last of
14 changes of clothes within a second. Both are corrected since, each with an automatic test of its own. The
44 trials have not been run again. What a player of build 198 says to a team alone does not pass. The sight
of an explosion passes once both sides allow it, and its hits count without it.
[Versions](GATEWAY.md#versions-of-the-other-client) has the details.

Both directions were also seen in the game itself, by one person at a time with simulated players, and with
build 198 of the compatible client:

| Direction | What was seen |
|---|---|
| A kiwi6 player on a compatible server | The notice before joining, 20 resources received, the world ready in 33 seconds, three players in their place and on the small map, a resource that puts the bars of the game away, the hits until death and the return, the chat, then a kiwi6 server joined without starting the game again |
| A compatible client on a kiwi6 server | Joining by its address and with a command, three kiwi6 players standing and walking, with their name and their health, the clothes both ways, a driven vehicle, the hits given and taken, a kick with its reason, and the return by itself after a restart of the server |

Not seen there yet: the voice between the two clients, a build newer than 198, and a compatible server with
more than 64 resources. The newer builds ran outside the game only. A session with several people is
[still to come](SYSTEMS.md#in-progress).
