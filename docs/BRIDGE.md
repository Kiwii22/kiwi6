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
* The gateway takes every build of the compatible client. One that is newer than build 198 comes in as that
  one, and what it says that the gateway does not know is passed over.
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

## Builds

* A kiwi6 server takes every build of the compatible client: only `min_build` in `gateway.toml` refuses one.
* A kiwi6 client gives a compatible server the build that this server asks for.

[Versions of the other client](GATEWAY.md#versions-of-the-other-client) has the details.
