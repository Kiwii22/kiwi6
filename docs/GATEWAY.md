# With or without the bridge

KIWI6 needs nothing of what this page describes: its servers, game packs, scripts,
pages, chat, voice and menu work without it. The bridge lets the players of another
network keep their client and enter a KIWI6 server. The same option lets the KIWI6
client enter a server of that network.

The bridge is in the programs that you download: in the server, off until `gateway.toml` turns it on, and in
the client, for the compatible servers of its list.

This page is about servers and networks. The mods of two networks never run in the same
game, with or without the bridge: KIWI6 then stays at rest and tells the player.

## Turn it off

One setting on each side is enough.

| Side | Setting | Effect |
|---|---|---|
| Server | `enabled = false` in `gateway.toml`, or no such file | Only the port of KIWI6 is open. No folder, no request to a list, not a word in the log. The rest of the file can stay. |
| Player | `KIWI6_COMPATIBILITY=off` in the environment of the game | The menu has no server, text or choice of the other network. Its list is not asked, the files of its client are not read, its servers cannot be joined. |

`KIWI6_COMPATIBILITY_DIRECTORY=off` only empties the list of the menu.

## Versions of the other client

[What was tested](BRIDGE.md#what-was-tested) has the builds and the results.

**A KIWI6 client on a compatible server**

- It states build 195 first. A server that admits another build alone names it in its refusal:
  the client asks once more with that one, and remembers it for that server while the game runs.
- A server may offer 512 resources at most, 32 MiB together.
- A server that is busy or slow for a moment is asked again by itself, after 2, 4 and 8 seconds,
  for 15 seconds at most. The player may give up meanwhile. After that the menu says that the
  server restarts and that a later try may pass.
- The menu tells why a session ended: the player was excluded or banned, the server stopped, or the
  same player came in from another game. It says the same of a join that ends that way while the
  files of the server still come in.
- After a stop or a lost link the player comes back by itself, as to a server of KIWI6. The client
  first asks whether a server with the same key is there, without a word about the player. A server
  that announces its restart by excluding everybody does not get them back: the client cannot tell
  it from another exclusion.
- A server that no list shows is joined by the invitation link of its network, under
  **Find by address** in the menu.
- Each resource of the server may dress the player, as in the game of that network. `skin.set` takes the
  key that `skin.preset` gave, or none for a look that the game chooses. Once the look is on,
  `skin.current` and `skin.preset` say which one it is, its key in lower case.

**A compatible client on a KIWI6 server**

- Nobody is refused for the build of their game. One that is newer than build 198 comes in as that
  one, and what it says that this gateway does not know is passed over. The log names such a build
  with its first player, its 10th, its 100th and so on. Only `min_build` in `gateway.toml` refuses a
  build: leave that line out, as it is by default, to take everybody. When a game is not let in, a line
  of the log gives its build and the reason, once a minute for each reason.
- A game from before build 196 cannot take the largest resources: it plays without them, and its
  player is asked to update.
- A player who comes in while the world of its game still loads is in the list at once, and in the world
  once that load is over. Until then `players.position` gives nothing for it, as for any player who has no
  place yet.
- On arrival, its player reads what the KIWI6 mod adds and where to get it. `build_url` in `gateway.toml`
  names a page of your own, and always wins. Without it a release names its download page, and a build for
  tests keeps the link of the community.
- When this server is busy or does not answer in time, a client of build 198 asks again by
  itself. An earlier one stops there, and its player tries again.
- A full server that starts again lets all its players in at once: the bridge takes as many joins at the
  same time as the server has places, and 64 at least. `max_joins` in `gateway.toml` names another number,
  1 to 1024. One join too many is told to try again in a moment. With `shared_port = true`, a client that
  knocks while the server still starts waits for its bridge.
- A ban of a compatible server names the key of its player, one of this server the identifier of that
  player here. `kiwi6-server identifiers` reads such keys, one a line, and prints each with its
  identifier, whether the player came or not. Run it in the folder of the server, which may run meanwhile.
- What a player of build 198 says to its team alone is not passed on. The very first player of a
  bridge is the exception: it is always heard around.

**Voice**

| From | To | Nearby | Call, group | Radio channel |
|---|---|---|---|---|
| Compatible client | KIWI6 client | yes | yes | yes, see below |
| KIWI6 client | Compatible client | yes | yes | yes |
| Compatible client | Compatible client | yes | yes | yes, see below |

That is on a KIWI6 server, where `voice.setCall`, `voice.setGroup` and `voice.setRadio` decide as
for any player. A player who is silenced there is silent for both kinds, near and far. Each game
hears a voice once: from its speaker when they stand near, by the call, the group or the radio
otherwise.

- A compatible client does not say that its player holds a radio key. It is heard on its channel when
  it talks to its team, or while a resource of the client pack says so:
  `net.emit("kiwi6:voice:radio", true)`, then `false` at the end. An open seat,
  `voice.setRadio(id, channel, {open = true})`, needs neither.
- The game of a compatible player knows the players around them only. The gateway tells it of who
  speaks to them from afar, and takes them back ten seconds after their last word.
- That game may place such a voice at the body of its speaker, too far to be heard. If your players
  hear nothing by radio, set `far_voices = true` in the root of `gateway.toml`: the gateway then
  offers a small resource whose page plays these voices. When that page cannot play, the voices go on
  as without it. The volume of voices in the settings of the other client does not change what the
  page plays.
- `voice.setRange` and `voice.setBlocked` do not apply between two compatible clients that stand
  near each other.
- A KIWI6 client on a compatible server speaks to the players nearby. That network names no channel,
  call or group to it, so its radio key does nothing there.

**Explosions**

The players of the two networks see each other's explosions once both sides pass them on. This is
off by default on both. A compatible server says so to each client that asks, from
build 198 on: an earlier one never answers, and nothing is sent to it. On a KIWI6 server with a
bridge, the [`[explosions]` table](server/EXPLOSIONS.md) decides for the players of the
other clients too. Without it the hit itself crosses like any other, and the explosion stays where
it was made.

## What crosses between the games

Players of the two clients meet on a KIWI6 server with a bridge, or on a compatible server. This holds
on both, unless a line says otherwise. Three lines were tested outside the game only: the vehicles that a
compatible server makes, the vehicle that a resource gives near a compatible player, and the marks on the
ground.

| What | How it crosses |
|---|---|
| Body and moves | The body, its pace, what it does, the weapon in its hand and where it aims. A player whose own game keeps it on the ground lies for everybody. A jump, a climb, a crouch or an aim is told with the place of the same moment, both ways. A start, a stop, a turn, a gesture, a weapon taken in hand, other clothes or the lights of a car go on at once, without waiting for the next tick of the KIWI6 server. That server tells a compatible game where a vehicle will be once it shows it. For a player on foot it does not, unless you set it: see [Where the others are shown](SERVER-PROGRAM.md#where-the-others-are-shown) |
| Clothes | 32 pieces at most, each with the pack it comes from. The game of whoever looks needs that pack too: without it, KIWI6 shows the piece as if no pack had been named. A KIWI6 client does not tell a compatible server the packs of its own clothes |
| Vehicles | The driver and the others aboard, the model, how it leans, its doors, headlights, indicators, horn and siren. The other network has no word for a siren that turns in silence: it is heard there |
| Vehicles that a compatible server makes | A KIWI6 player sees them, also those that nobody drives, with their parts and colours, their plate and their lock. They get in by hand, drive one for everybody and leave it where they stop. One that is made for them comes out near them. It goes when that server takes it away, under its driver too |
| A vehicle that a resource gives near its player | On a KIWI6 server, the compatible game looks for level room in sight, with no wall and nothing in the way for a car six metres long, and the vehicle comes out there. For a longer one, name the place with `exact`. Without any room, the resource hears `refused`. A game that cannot look places the vehicle by itself |
| Marks on the ground | `marker.set` of a script of the client pack: low, seen through, and on the ground under the place. The other client has five colours: another one becomes the nearest. A script that says an `alpha` asks that game itself, and is left as it is |
| Chat, voices, hits | All of them. For explosions, see above. A blow of the hands that puts a player down takes as little on both sides: see [the blows that put down](SCRIPT-API.md#the-blows-that-put-down) |
| Blows hand to hand | That a player strikes, and at whom, both ways. Which movement it is does not cross: each game shows a usual one, with what that player holds. Nor do a guard, a dodge and a start under a blow |
| Who killed a player | On a KIWI6 server, a compatible client is told the name once a hit of that player arrived |
| Weapons | On a KIWI6 server whose [game rules](HOSTING.md#game-rules) say `inventory_weapons = true`, nobody sees one that no resource gave |

What stays behind, and what to do meanwhile:

| What | Why | Meanwhile |
|---|---|---|
| The order of a compatible server that keeps a player on the ground | It only goes to games that take the attached objects of that network: KIWI6 does not | Do it from a client script, as below |
| The `down` of a KIWI6 server, for a player with a compatible client | The gateway does not hand it to that game. The KIWI6 players see that player lie, its own game and the other compatible clients do not | The same |
| What is broken on a vehicle. Its plate and its paint, unless a compatible server made it | The state of a compatible game says nothing of them | Nothing |
| The traffic that compatible games share | A KIWI6 client has its own traffic in the same streets | One of theirs shows once a player has sat in it |
| The colours of a vehicle whose parts a compatible server does not tell | Each game picks its own | Dress it from a script of that server |
| What a KIWI6 player burns in the tank of a vehicle of a compatible server | The gateway does not tell it to that server. The player reads what the server says of the tank | Nothing |
| How far the front wheels of a vehicle are turned | KIWI6 does not send it, and tells a compatible game nothing of it. What a compatible game says of it goes to the other compatible games alone | Nothing |
| The lock that `car_lock` puts on a vehicle | The gateway does not tell it to a compatible game | Nothing |
| Objects in the hand or on the body, gestures, a player who sits or whom another one carries | How that network says them is not known here. Between two compatible clients, what their states say crosses as it is. An object in the hand does not | Nothing |
| Presets that the other network calls by a name, pieces that fell off, the shape of the body | The same | Dress the player by pieces |
| Sounds of the `stream/` folder of a compatible resource | They do not come with its other files | Put them in its page, as Base64 |
| The filters `hurt`, `drunk` and `night_vision` | The other client does not have them. It is given its own for `drugged` | Read what `screen.filter` answers |
| `seat.*`, `car.tune`, `health.hold` and a few more, on a compatible server | It does not say which resource may use them: see [Rights](CLIENT-API.md#rights) | Nothing |
| Snow on the ground, marks of another size | KIWI6 draws neither yet, on any server | Nothing |

**A player whom the server keeps on the ground.** Have the script of the server tell a client script,
which does it in both games, and everybody sees the player lie. On a KIWI6 server that script goes in
the client pack of the gateway, whose `to_client` lists the event:

```luau
-- The server sends "medic:down" to the player, with true or false.
net.on("medic:down", function(down)
    pcall(function() health.down(down == true) end)
end)
```

The scripts that a gateway gives the compatible clients start again with the resources of the server:
[Client resources](SERVER-PROGRAM.md#client-resources-for-compatibility-clients) says
when.

## Turn it off for good

Bring your players over first, while the gateway still runs: with `/link`, as
[Accounts](server/ACCOUNTS.md) explains, or with a script that reads
`players.formerIdentifiers`. The links made before stay. Once the gateway is off or
gone, nothing ties a player to the key of the other client any more: whoever did not
come over starts as a new player, and a ban given to that key does not hold the new one.

The gateway keeps, in its data directory, the keys it saw. In the folder of the server:

```sh
kiwi6-server identifiers --seen     # who came with a compatible client
kiwi6-server identifiers --native   # who came with the KIWI6 client
```

Each line holds the key of the compatible client, then the identifier of the player on this server.
The second list has the players who first came with the KIWI6 client: their game proves the key that
the other client left on the same computer, four at most for each player. It misses who never had
that client, who did not let KIWI6 read its key, and who came while the gateway was off: they have no
key to keep. Keep the data directory, or what these two commands print, when you turn the gateway off.

Players and servers that already have KIWI6 keep working together: the protocol of KIWI6 does not change.
