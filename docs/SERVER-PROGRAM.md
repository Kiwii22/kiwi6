# The server program

Run `kiwi6-server` in the server folder. With no arguments the first run creates the native `server.toml`, identity and logs, using the native presets. Later runs reuse them. The program runs the native server and optional compatibility gateway in one process. It starts no separate gateway service.

```text
kiwi6-server
kiwi6-server check --config ./server.toml
kiwi6-server run --config ./server.toml --gateway ./gateway.toml --console json
```

An explicit file must exist. Without `--gateway`, the server looks beside the native configuration for `gateway.toml`. A missing default file leaves the compatibility listener off. So does `enabled = false`, and the rest of the file can stay: the server then opens its native port only, makes no folder for the gateway, calls no directory of the other network and says nothing about it. An unknown key or a number out of range is still refused, and so is a file that announces a gateway without an `enabled` line. The `check` command requires an existing native file, validates the configuration and the game rules that `KIWI6_GAME_RULES` names, without binding sockets or sending announcements, and does not check reachability or port availability. Use `help` in the console for native commands. Use `quit`, Ctrl+C or SIGTERM on Unix for an orderly stop. Closing stdin leaves the service running.

## Local gateway

Save this as `gateway.toml` for a loopback gateway on a system-assigned UDP port. The native listener is configured separately under `[network]` in `server.toml`. For a fully local run, set the native `bind` to `"127.0.0.1:0"` and leave native publication disabled.

```toml
enabled = true
listen = "127.0.0.1:0"
data_dir = "gateway-data"
locale = "en"
max_per_address = 4
```

The optional file accepts up to 16 KiB of UTF-8 TOML and rejects unknown keys. Relative gateway identity paths are resolved beside that file. Keep this directory private and persistent to retain the gateway identity. The ready output shows both bound addresses and fingerprints. In JSON mode the native ready event gains a nullable `compatibility` object with `listen`, `fingerprint`, `link` (the start of its join links), `max_players` and `announcing`. The latter indicates an enabled registration loop. Directory confirmation is asynchronous.

The embedded gateway always connects to the actual bound native port over loopback and pins the running native server's fingerprint. A native wildcard bind maps to loopback in the same address family. Interface-only binds and proxy-only native admission cannot serve this adapter. No upstream or trust override can be set in the optional file.

The gateway shares native capacity with direct clients. Its connections share the local source address. Optional `max_players` defaults to the smaller of 64 and the effective ceiling: with no number, a server of 200 places takes 64 players through its gateway. The ready output then says so and names the line to change. The ceiling respects native `admission.max_players`, the native limit of connections for this computer (`network.max_local_connections`, or `network.max_connections_per_ip` when it is unset) and the gateway limit of 1024. Publication reserves one connection in the per-IP limit for the upstream availability check. The program never raises native limits. Native admission may still refuse new sessions as direct clients join.

Two more optional lines are `min_build`, the oldest build of the compatibility client let in, and `resync = true`, which follows the place a compatibility client says it was moved to. The latter is experimental and off by default. Keep it for trusted test servers: a client cannot prove why its place changed.

### Read the file again

The console command `reload` reads `gateway.toml` with `server.toml`. These lines hold at once, for the players who come next: `max_players`, `max_per_address`, `max_joins`, `notice_every_min`, `min_build` and `resync`. `guest_shows_on_foot_ms` and `guest_shows_in_vehicle_ms` hold at once for everybody. Nobody who plays is put out. The other lines wait for the next start, and the answer names those that changed:

```text
> reload
configuration read again: ...; gateway: 128 players at most; restart to apply: gateway locale
```

When either file is wrong, or when the file of a running gateway is gone, nothing changes and the answer says why.

### One port for both kinds of clients

Add `shared_port = true` to take the compatibility clients on the native port. The native server then listens for both kinds of clients on the address under `[network]` in `server.toml`; the gateway opens no socket of its own and `listen` is unused. Each client is recognised by the protocol name it offers in its first packet, so each protocol keeps its own certificate and transport settings, and the ready output shows the native address for both. Open one UDP port only: a listed server serves the server list there too (`[discovery]` in `server.toml`).

```toml
enabled = true
shared_port = true
data_dir = "gateway-data"
```

The native limits apply to every client on that port: handshakes in progress, the proof of address under load and `network.max_connections_per_ip`. A compatibility client holds one place of its own address there, and its session one place of this computer, as before. With an announcement, the gateway address may be the same as the native one.

Keep one port behind a relay that writes the address of each player before its datagrams (`[network] proxy_protocol` in `server.toml`): the native port reads that header for both kinds of clients, and a port of the gateway alone reads none. That is why `require_proxy = true` asks for `shared_port = true` here. The gateway of the server needs no header to speak to it, wherever the relay stands. A gateway that runs apart, as a program of its own, writes none: a server that waits for one from its address drops what it sends, and says so once in its log.

### Notice for compatibility clients

Every compatibility client receives a short notice as a server message: the
server runs natively, and where to get the native client. While `/link` answers
on your server (`[accounts]` in `server.toml`), the same message says to type it
first: the player keeps their character with the native client. The gateway
passes `/link` and `/unlink` on, and shows the answer to that player alone:
[Accounts](server/ACCOUNTS.md) explains it all. The gateway also
offers a small resource that shows this notice on screen, once: when the player
first walks, or after 45 seconds when the player stands still. With a client
pack, those 45 seconds start when your server moves the player to its place:
a jump of more than 5 metres, faster than any vehicle. Your loading page then
does not hide the notice, which comes five minutes after the join at the
latest. Set `notice_resource = false` in the root of `gateway.toml` to stop
offering that resource; the server message is still sent.

That resource also puts the notices of your server on screen, for a server that
has no page of its own to show them. When your pages show them already, set
`server_notices_on_screen = false` in the root of `gateway.toml`: the players
would read each notice twice. What the gateway says about KIWI6 still comes.

On a server that decides who gets up (the variable `anticheat.server_revive` of
`server.toml`), that resource also keeps the character of a dead player on the
ground until the server lets it up. Without the resource, or with a client from
before scripts could do that, the player may stand on their own screen: everybody
else still sees them on the ground, and their hits do not count.

After that, a player who tries something that needs the native client gets a
short reminder, at most once every `notice_every_min` minutes, however much the
player tries in between:

```toml
notice_every_min = 20
```

The default is 20 and the maximum 1440. `0` turns the reminders off.

`/kiwi6` does not count for this limit: a player who types it gets the notice
again, up to three times in a row and then once every two seconds. The console
has it at once; on screen it waits for the end of the message that is showing.

### Where the others are shown

A compatible game shows what it is told about a tenth of a second later, and a state is a little old when it comes. These
lines say how late the game shows a player on foot, and a KIWI6 player in a vehicle, in milliseconds. The gateway then
tells it where that player will be by that time, as KIWI6 does for its own players: from the last states and from what
that player does with the controls, and never further than 300 milliseconds:

```toml
guest_shows_on_foot_ms = 0
guest_shows_in_vehicle_ms = 100
```

These are the defaults. `0` turns it off: a compatible game is told where that player was, and shows the player that much
later. The maximum is 250. A number above what the game takes shows the others ahead of where they are.

On foot, keep `0`. Any other number may bring a player who runs straight on closer to where he is, and costs jerks: the
game carries the body past the place where he turns or stops, and pulls it back. That line holds for the compatible players
among themselves too.

In a vehicle the game follows, and `100` is what it takes. Nobody knows a crash in advance: a vehicle that is shown where
it is goes a little further on that screen, and comes back.

### Voices from afar

The players of both clients hear each other nearby, and by the call, the group and the radio channel that
your resources give them. A compatibility client may place the voice of somebody far away at the body of its
speaker, where nobody hears it. For such a client, set this in the root of `gateway.toml`:

```toml
far_voices = true
```

The gateway then offers a small resource whose page plays the voices of a radio, a call or a group. It is
off by default. The command line of the bridge alone has `--far-voices`. [GATEWAY.md](GATEWAY.md) tells
what passes.

### Versions of the compatibility client

The gateway was tried without the game, with the network library of builds 197 and 198 of that
client. It admits the other builds too, without a setting: try a new one before you count on it. What
such a game says that the gateway does not know is passed over, and the log names its build for the
first player, the 10th, the 100th and so on. Only `min_build` refuses a build. When
your server is busy or does not answer in time, a client of build 198 asks again by itself, and an
earlier one stops: its player has to try again. [GATEWAY.md](GATEWAY.md) tells what does not
pass from one network to the other.

### Client resources for compatibility clients

The default gateway only offers its notice. To give compatibility clients the
players' side of your resources, set `client_pack = "client-pack.json"` in the
root of `gateway.toml`. The path is relative to the settings file. The pack
works on a public listener and with a directory entry. Only use an
operator-reviewed, client-only file. Never put server scripts, configuration,
save files or secrets in the pack: every admitted guest can read the entire
contents of every offered bundle.

```json
{
  "id": "town-v1",
  "from_client": ["town:ready"],
  "to_client": ["town:open"],
  "resources": [
    {"name":"map","scripts":["map.luau"],"files":{"map.luau":"net.emit('town:ready')"}}
  ]
}
```

In `server.toml`, set the replicated or published convars `game.mode` to
`freeroam` and `game.compat_pack` to the exact pack id. Both chat and resource
events must be negotiated. When a pack is configured, a new guest is refused
if any of these requirements is missing. The gateway logs which requirement
failed. Leave out `client_pack` to run a gateway with only the notice.
Loading or fetching a bundle never executes its scripts on the server.

The gateway reads the file at startup and again whenever it changes, within a
few seconds and without a command. Clients that are in keep their session: a
resource that went or changed is stopped on their side, and one that came or
changed is announced, fetched and started. A resource that did not change is
left alone. Replace the file in one step, by writing beside it and renaming.
A malformed file leaves the last readable file in place. To switch to a new
pack id, replace the file first, then set `game.compat_pack` to the new id on
the native server. Until then, the last pack successfully selected by the
server stays available while its id is selected. Changing the setting to
an unavailable id stops the resources on connected clients. Selecting the
pack again starts them without a reconnect.

When a resource of the server starts again, the one of the same name in the pack starts
again in the games that have it, even when none of its files changed: what its scripts
knew of the server went with the resource. The resource of the server needs client files
of its own for that, in `client_scripts` or `shared_scripts`. One that only stops leaves
the games as they are. The server never says `resourceReceived` of a player who came through
the gateway: let the script of the pack say that it is there, with an event that
`from_client` lists.

```luau
-- map.luau of the pack above: said at each start, so the server knows whom to tell what it holds.
net.emit("town:ready")
```

The two lists authorize exact event names by direction. A trailing `?` maps
to `_request` on the native side. Native handlers must use the envelope
`{"n":2,"args":[null,42]}`, check the authenticated sender and validate all
actions. The gateway never takes an identity from these arguments. Chat,
gateway control and built-in commands are not resource routes. The pack
limit is 32 MiB, 16 resources, 12 MiB of file content and paths per resource;
a larger one is refused with its size.

What travels is the JSON message of a resource, a little longer than its
content. Every compatible client takes a message of 12 MiB at most; the games
since build 196 take longer ones. The gateway says in its log, when it reads
the pack, which resources go past that. An earlier game then plays without
them, and a text asks its player to update, in the language of the gateway.

### Shared addresses and NAT

The optional top-level `max_per_address` setting in `gateway.toml` defaults to 4 and accepts integers from 1 through 1024. It counts active connections and joins in progress from the same incoming IPv4 address or IPv6 /64. IPv4-mapped IPv6 addresses count against their IPv4 address. A household, venue or carrier NAT can share this allowance. If several legitimate players use the same address, choose enough room for their simultaneous joins and for a replacement connection while an old session closes. Larger allowances let a single source occupy more places. Behind a tunnel that brings everybody through one address, leave two for each place of the server and of its queue: when the tunnel starts again, all the players come back while the gateway still counts the connections that they lost.

`max_joins` is how many joins the gateway takes at the same moment, all addresses together, from 1 through 1024. Leave it out to take as many as `max_players`, and 64 at least: when a full server starts again, all its players come back in the same second. A join above that number is told that too many players are joining at once, and a game of build 198 or later asks again by itself.

In `server.toml`, `network.max_connections_per_ip` independently limits connections arriving at the native server. All embedded gateway sessions share its loopback source budget, including any direct native clients using that same local address. Behind a tunnel on this computer, a compatibility player on a shared port holds two of these connections, that of its game and that of the gateway: leave four for each place there. Set `network.max_local_connections` to give this computer a budget of its own, so that the limit for every other address can stay low on a public server. Changing `max_per_address` leaves the native budget, total player capacity and other admission checks unchanged.

Bans of an address or a network hold for compatibility players too. The embedded gateway tells the native server the address of each game: the console records it, a banned address is refused with the reason, and a new ban ends the sessions open from it. Through a gateway that runs as a program of its own, all the players come from one address, and a ban of that address would refuse them all. Give such a gateway a file with `--banned-addresses`: one address or network a line, read again when it changes.

## Replacing the program while players are in

Nobody has to leave for a new release. The world stands still for a second or two, and the KIWI6
players keep their place. `update` does it all; `handover` is for a program that you put in place
yourself. Nothing happens until you type one of them, in the console of the server or in its remote
console. In the game, `/update in 5` in the chat does the same for a player whose `[[role]]` allows
`console.connect` and `console.update`: it types the number that KIWI6 then shows on its screen, and it
alone reads the answer.

### `update`

| Command | What it does |
|---|---|
| `update` | Looks for a newer release and downloads it while everybody plays. It checks the signature of its publisher, has it read your settings, then says what is ready. |
| `update now` | The new program takes over in five seconds, the time that the players read of it, or at once when nobody is there. |
| `update in 5` | The same in five minutes, from 1 to 60. Type it again with another number to move it. |
| `update cancel` | Calls it off, until the last second. |

The KIWI6 clients count down in their menu. The chat tells everybody, in the language of each: at
the order, then five minutes, one minute and ten seconds before, and when it is called off.

When the time comes, the server checks the release once more, keeps what the players have and ends.
If it cannot keep it, on a full disk for instance, it goes on with its players instead: the update is
called off, they hear it, and the log says why. The new program starts on the same port:

- the KIWI6 clients come back by themselves, with their place, their health and what they drive;
- the players of the compatibility client are told that the server stopped, and their game
  connects again by itself. They come in as after any other stop.

What the resources made goes with the program, as at any stop, and they make it again as they load.
The vehicles that players sit in stay: each goes on under its driver, with its lock, its fuel and what
a resource hung on it, and the resource that made it has it again. One that no resource wants any
more goes a minute after nobody is in it.

The log then says how many are back, and after how long. The answer of `status` has it under
`comeback`.

If the new program does not get ready, the one before comes back by itself, with the databases as
they were when it left them. Places are kept for 30 seconds: past that, the players come in as new
ones. `update` then says that this release did not start here before, and only an order tries it
again. As the program that runs may come back, it has to accept your settings too: write those that
only the new release knows once it runs.

`update now` also lets in a newer program that you put in place yourself. Nothing is kept of the one
before then: if the new one does not start, put the other back.

`update` says why when it cannot do it: the updates are off in `[updates]`, the account of the server
may not write beside its program, or a manager started this server and updates it itself. An order
that fails also calls off the update that was planned, and the players hear that the game goes on.

### Under a service

`update` asks nothing of the service that started the server. On Linux and macOS the process number
stays the same: from the first update on, the program that the service started stands above the
server, passes the signals on to it and ends with its exit code. On Windows two programs are there
from the start.

In a container, `update` changes the program of that container alone. One that you make again from its
image starts with the release of the image, then takes the newest one, as at any start.

`quit` ends with the exit code 0 and `handover` with 6. In a systemd unit, `Restart=on-failure` thus
starts the next program after `handover`, and leaves the server stopped after `quit`. A server that is
not newer than 0.1.1 ends both with 0: to leave it with `handover`, its unit needs `Restart=always`.

### `handover`

`handover` ends the program and leaves its players to the next one. Put the new program in place
first, then send the command and start the new program at once, with the same configuration and the
same data directory: a service that restarts what ends does it by itself. The players come back as
after `update`.

The server first tries everything that this needs. If something fails, on a full disk for instance,
it answers why and goes on with its players, who hear that the game goes on.

`handover notice 300` tells them five minutes before, in the menu and in the chat, and
`handover notice off` takes it back. It only tells: send `handover` when the time has come. A second
number says how many seconds the server will be away, for the countdown.

Between the two programs, the data directory holds `handover.json`, with the resume tickets of
the players. The next program deletes it before using it, and ignores it after 30 seconds. On
Linux and macOS only the account of the server can read it. On Windows the file has the
permissions of the data directory: keep that directory closed to other accounts.

A server whose port the system chooses, with `:0` at the end of `bind`, keeps the one that its players
know. A gateway of its own port does not: give its `listen` a number.

## Optional signed directory entry

Registration is independent from native publication. For a public installation configure the actual reachable UDP listeners and forwarding first. The following template uses placeholder names and keeps registration disabled. Supply the real values and opt in separately with `announcement.enabled = true`.

```toml
enabled = true
listen = "0.0.0.0:30201"
native_public_address = "native.example.org:30200"
# build_url = "https://downloads.example.org/client"

[announcement]
enabled = false
site = "https://directory.example.org"
gateway_public_address = "gateway.example.org:30201"
name = "Town"
# Put "[kiwi6]" before the name. The name holds 48 characters at most, the mark included.
mark_name = true
# 300 characters at most. Empty: a sentence that presents the gateway.
description = ""
# 8 tags at most, 20 characters each. Empty: "kiwi6" and "compatibility". Keep "kiwi6" in your
# own tags: kiwi6 players see from it that the server is made for them.
tags = []
```

Registration requires distinct public native and gateway addresses, a display name and a directory origin. HTTPS is required outside literal loopback fixtures. Validation checks syntax and rejects local address literals without resolving DNS. Operators must verify external reachability. The public native address supplies the join link in the player notice. An optional HTTPS `build_url` names a page of your own. Without it the notice names the page of the releases, or the community in a build that is no release. The server does not download the build.

Only the gateway endpoint appears in the signed compatibility listing. Its player count is the number of players of the whole server, whichever client they use, out of `admission.max_players`. The directory receives no player names, native destination or build link. On an orderly stop the server lets an in-flight refresh finish, requests signed removal, closes the gateway, then stops the native server. Removal errors surface after both listeners have been shut down. Forced termination cannot guarantee removal.

With publication enabled, `admissions pause` also suspends compatibility directory refreshes. The announcement worker checks native admission state in memory once per second. It completes any in-flight request, then requests signed removal once. A failed removal is logged and retried at the ordinary 30-second heartbeat interval while the pause persists. A successful removal suppresses further directory traffic until admissions resume. `admissions resume` allows a fresh listing with the same gateway identity, subject to any longer directory retry delay. The local gate takes effect independently of remote visibility. A brief pause between samples may never appear in the directory. Existing players stay connected.
