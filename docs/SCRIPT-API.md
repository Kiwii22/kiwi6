# The script API

Resources of a server, written in Luau. A resource is a folder with a `resource.toml` and its
script files. The server starts every resource of its `resources` folder, each one in its own
sandbox, all of them on one script thread. The sync thread never waits for a script.

This is version 1 of the script API. It covers what does not depend on the game: players, chat,
commands, permissions, timers, events and exports between resources, storage, outgoing HTTP,
JSON and server variables, and on the players' side the client scripts of a resource with its
page. Resources can also locate sites and control the entities they own. Some functions
of the game need a client that has them.

## A resource

```text
resources/
  welcome/
    resource.toml
    server.luau
```

```toml
# resource.toml
version = "1.0.0"
author = "you"
description = "Greets the players"
api = 1                        # the version of this API that it is written for: 1 is the only one
dependencies = []              # started before this one
shared_scripts = []            # run first on the server, and sent to the clients first
server_scripts = ["server.luau"]
client_scripts = []            # sent to the clients, never run by the server
```

The name of a resource is the name of its folder: letters, digits, `-` and `_`, 64 at most.
Script paths stay inside the folder. A key the server does not read yet is reported in the log
and ignored, so a manifest written for a later version still loads.

```lua
-- server.luau
on("playerJoined", function(id, name)
    chat.send(id, "Welcome, " .. name .. "!")
end)

registerCommand("players", function(source)
    chat.send(source, players.count() .. " players online")
end)
```

## Functions

| Function | What it does |
|---|---|
| `on(event, fn)` | Calls `fn` at each `event`. |
| `emit(event, ...)` | Sends an event to every resource that listens, after the current call and before the next one. Values are copied. The names of the events that the server sends, listed below, are an error: it alone sends them. |
| `registerCommand(name, fn, restricted)` | `fn(source, args, raw)` runs when a player types `/name` or the operator types `name`. `source` is the player's id, 0 for the console. With `restricted`, only the console may run it, and the players of a role that grants `command.<name>`. What `fn` returns goes to a program that asks for it: see [Answers for a program](#answers-for-a-program). |
| `setTimeout(ms, fn)`, `setInterval(ms, fn)` | Timers. Both return an id. |
| `clearTimer(id)` | Cancels a timer. True when there was one. |
| `spawn(fn, ...)` | Runs `fn` as a task of its own, after the current call. |
| `wait(ms)` | Pauses the current task. Works in handlers, commands, timers and tasks. |
| `players.list()`, `players.count()`, `players.exists(id)` | The players on the server. |
| `players.name(id)`, `players.identifier(id)` | The display name, and the stable identifier `kiwi6:<key>`. |
| `players.client(id)` | What the program of a player said of itself when it entered, or when it came back last (`playerBack`), as a table: `kind` (`client`, `gateway` for a player whose game a compatibility gateway let in, or `bot`), `build`, `version`, `game` (the build of its game, or, for a player of a gateway, the name and the build of its client), `locale`, and `capabilities`, where `capabilities[name]` is true for each capability the server retained for the session: `peds-animals-v1` for a game that shows the animals of `peds.place`. `version` is the release of the client as its menu shows it, such as `0.1.3`, and `nil` for a bot, a player of a gateway and a client that is too old to say it. `last_end` is how the last session of the player on this server ended when the player did not end it, one word of [Why a player left](#why-a-player-left), and `nil` otherwise. `capabilities["console-relay-v1"]` is true for a player who came through the relay for a PS5, supplied [until 0.1.1](platforms/ps5.md). A hint for menus and messages, never a proof: the program declares it. `nil` for a player who is not there. |
| `players.mods(id)` | The mods of a player and the files that are loaded in its game, as its client tells them, with what the server did with each. See [The mods of the players](#the-mods-of-the-players). `nil` for a player who is not there. |
| `players.connection(id)` | A text for the connection the player comes through, the same at each visit, and never its address: a ban can then hold a player who comes back with a new key. `nil` and a reason when it can tell nothing: `shared address`, `not known` or `no such player`. A household or a school shares one: read [Knowing a connection again](server/CONNECTIONS.md) before you use it. |
| `players.hosted(id)` | Whether the player comes through a hosting provider, as most VPNs do: `true` or `false`, from a file of address ranges that the operator keeps, and never an address. `nil` and a reason when nobody can tell: `not known`, always for a server without the file or behind a tunnel, `shared address` or `no such player`. A sign, never a proof: see [Connections of hosting providers](server/CONNECTIONS.md#connections-of-hosting-providers). |
| `players.network(id)` | The kinds of network that the player comes through, as a list of the labels that the operator gave: `{ "vpn", "tor" }`, or `{}` for an address that no list holds. Never an address. `nil` and a reason when nobody can tell: `not known`, `shared address` or `no such player`. See [Lists with a label](server/CONNECTIONS.md#lists-with-a-label). |
| `players.path(id)` | The way to the player, as the connection measures it: `{ mtu, rtt_ms }`, the bytes that one packet takes at most and the milliseconds to the player and back. `nil` and a reason when it can tell nothing: `unsupported` for a player of the gateway, `not known` while the connection is lost, or `no such player`. See [The way to a player](server/CONNECTIONS.md#the-way-to-a-player). |
| `players.machine(id)` | What the server knows of the PC a player came from, as a table: `level` is `declared` or `none`, `banned` the number of the ban in force that holds the PC, and `match` how sure that is, `strong`, or `possible` for a hint and for a PC that several players share; both are `nil` without one. The player agreed to be asked, and the program of the player declares the rest: a hint, never a proof. `nil` and `gone` when nobody has the id. Read [Knowing a PC again](server/MACHINES.md) before you use it. |
| `players.machine_keys(id)` | The other players who came from the same PC, the surest first and 16 at most: a list of `{ key, match, last }`, with the identifier of the player, `strong` or `possible`, and its last visit in Unix seconds. Empty at the level `none`, `nil` and `gone` when nobody has the id. A PC is shared, lent and sold: the other one may be a brother. |
| `players.formerIdentifiers(id)` | The identifiers the player had on this server under another client, four at most: a player who came through a compatibility gateway and now plays with the native client. Unlike `players.client`, this is proven: the player signed its entry with the key it held there too. An empty list for everybody else. Give such a player what its former identifier owned, and keep the new one from then on. |
| `players.kick(id, reason)` | Ends the session of a player, also while its connection is lost for now: it then comes back as anybody does. The player [reads the reason](#what-a-player-who-is-turned-away-reads). |
| `bans.add(options)` | Bans a player of the server and waits for it: call it from a task. `key` is the identifier of the player. `length` is a number of seconds, or a text as at the console: `"12h"`, `"7d"`, `"perm"`. Without it, the ban has no end. `reason` has 200 characters at most, and the player reads it. With `machine = true`, the ban holds the PCs of the player too. Returns `true`, the number of the ban and how many PCs it holds, or `false` and why: `key`, `length` or `failed`. The ban stays when the resource stops. |
| `bans.lift(number)` | Lifts a ban, with the PCs it holds, and waits for it. `true`, or `false` and why: `none` when no ban in force has this number, or `failed`. |
| `players.expectMove(id, seconds)` | Tells the anti-cheat that the resource is about to move the player (a spawn, a jail, an event): for `seconds`, 5 by default and 30 at most, where the player goes is no teleport. |
| `players.expectArrival(id, east, north, up, seconds)` | Allows a single landing within 8 m of a server-selected destination in metres, for `seconds`: 120 by default and 300 at most, the time a slow game may need to load its world before it places its player. A game that puts its player somewhere else meanwhile is ordered to that destination by the server itself, on the ground first, then exactly there: a resource has nothing to repeat. Where `teleport` is `block`, that jump is no break of the rule, and the player is followed nowhere but to the destination. Only the player's own position in the current instance qualifies. Never use coordinates supplied by a client. Cancel with `players.expectMove(id, 0)`. `false` when nobody has the id or a coordinate is beyond 100 000 m. |
| `players.expectRevive(id, ms)` | Allows the game of a dead player to bring it back, on a server that [decides who gets up](#a-server-that-decides-who-gets-up): one return, within `ms` **milliseconds**, 10 000 by default and 60 000 at most. Call it before the game is asked to. `0` takes it back. `false` when nobody has the id. |
| `players.heal(id, health)`, `players.revive(id, health)` | Gives a living player this health, from 1 to 1 000 and never more than its character can have, nor than the `max_health` that the server blocks; brings a dead one back where it lies, with this health, or with all of it when it is left out. One call tells the server and the game: no protection takes it for a cheat. `true` once it is on its way, or `false` and why. See [Giving a life](#giving-a-life). |
| `players.setWeapons(id, weapons)` | The weapons the player may hold, on a server that says `inventory_weapons = true` in `[game_rules]` of `server.toml`. A list of 128 at most, each a text of eight hexadecimal digits: `{ "362c337e" }`. It takes the place of the list before, and an empty list leaves the player none. It stays when a lost connection comes back: give it again at each `playerJoined`, and at each change of character. `true` once the server has it; `false`, and nothing changes, when nobody has the id or the list is badly written. |
| `players.giveAmmo(id, weapon, rounds)`, `players.readAmmo(id)`, `players.ammo(id, weapon)` | Adds rounds to a weapon that the player has, or has its game count those of all its weapons. Both give the number of the request, which `player_ammo` answers, or `false` and why. The third reads what the game last said. See [Ammunition](#ammunition). |
| `players.keepWaiting(ticket, text, seconds)` | Has a player who asks to come in wait longer for this resource, and read why. See [A question that takes longer](#a-question-that-takes-longer). |
| `players.allowed(id, permission)` | Whether a role of the server grants the player this permission. Always true for the console (0). |
| `players.position(id)` | Where the character of a player is: x, y and z, in metres. `nil` while the player has no character in the world. |
| `players.heading(id)`, `players.health(id)`, `players.bucket(id)`, `players.entity(id)` | Its heading in degrees, its health, the bucket it is in, and the id of its entity. |
| `players.distance(a, b)` | Metres between two players. `nil` when one has no character, or when they are in different buckets. |
| `players.near(x, y, z, radius, bucket)` | The players within `radius` metres of a point, the nearest first and 256 at most. With `bucket`, those of that bucket only. |
| `players.isAway(id)` | Whether the connection of a player is lost for now. Its character is still in the world, and the player may come back. |
| `players.arrival(id)` | How the player comes into the world: `"saving"`, `"loading"` or `"ready"`. `nil` when the client never said. See below |
| `players.display(id)` | What the game of a player says it displays of the other players, as a table: `state` (`showing` or `blind`), `cause` when it is blind, `expected`, the number of players it was given to display, and `shown`, the number it displays. `nil` when the game never said. |
| `players.shown(id)`, `players.sees(viewer, target)` | The players whose character the game of a player displays, and whether it displays the character of one player. `nil` when the game never said, or when `target` has no character. |
| `players.observe(id, target)`, `players.observing(id)` | Shows a moderator another player through a camera of its own game, for the one resource the operator names; another target takes the place of the one before, and `target` left out ends it. The player that one observes for this resource, `nil` for none. See [Observing a player](#observing-a-player). |
| `players.fly(id, on)`, `players.flying(id)` | Lets the camera of a moderator fly by itself, for the one resource the operator names and a player whose role allows `staff.fly`, or whom the resource checked itself, with `{checked = true}` as a third value; `on` as `false` brings it back. `true`, or `false` and the reason. Whether it flies for this resource. See [Flying the camera](#flying-the-camera). |
| `players.setBucket(id, bucket)` | Moves a player to another bucket, from 0 to 65 535: a world of its own, where the player only meets the players of the same bucket. What the player owned in the bucket it leaves is removed. |
| `players.setArmour(id, points, options)`, `players.armour(id)` | Gives a player armour, a vest on its character that takes up to that many points of its hurts, and reads what is left, `nil` without any. See [Armour](#armour). |
| `players.setStamina(id, options)`, `players.stamina(id)` | Has the breath of a player go and come back faster or slower than its own for a time, as after a drink, and reads how. See [Stamina](#stamina). |
| `wanted.get(id)`, `wanted.set(id, level)`, `wanted.clear(id)` | The wanted level that the police of the game has for a player, from 0 to 6. `wanted.set` answers `true` and the level given, or `false` and why. See [The police of the game](#the-police-of-the-game). |
| `players.hideHolstered(id, hidden)` | With `true`, the others no longer see the weapons that the player carries without holding them. `false` takes that back. `true`, or `false` and `no such player`. See [Weapons out of the hand](#weapons-out-of-the-hand). |
| `players.fitWeapon(id, weapon, part, on)`, `players.weaponParts(id, weapon)` | Puts a part on a weapon of a player, or takes it off with `false`, and the names of the parts on it. See [Parts of the weapons](#parts-of-the-weapons). |
| `weapons.addPart(name, spec)`, `weapons.removePart(name)`, `weapons.parts(weapon)` | The parts that this server has for the weapons. See [Parts of the weapons](#parts-of-the-weapons). |
| `weapons.tints(weapon)` | The names of the colours that a weapon takes. See [Parts of the weapons](#parts-of-the-weapons). |
| `weapons.pieces(weapon)` | The real parts that a weapon takes. See [Real parts of the weapons](#real-parts-of-the-weapons). |
| `players.car(id)` | The vehicle of the server the player sits in, as a table: `object`, its entity id, `driver`, and `seat`, -1 for the driver and 0 and up for the passengers. `nil` on foot, and in any other vehicle. |
| `players.interior(id)` | The house of the game that the player is in, `nil` outside: `room`, the key of the room, and `name`, the one the game files the house under, 8 hexadecimal digits each and the same in every game, `nil` for one that its game does not say. `nil` and why when nobody knows: `no such player`, `not_ready` until its game said something, `unsupported` for a player of a gateway. The program of the player says it: a hint for a text or a sound, never a proof. Look at `players.position` before you give a right. |
| `players.carrier(id)` | What carries the character of a player, that it sits in or stands on: `"vehicle"`, `"boat"`, `"aircraft"`, `"player"` when a script ties it to one, or `"unseen"` for something that no game tells the server of, such as a truck of the street or a train. `nil` when it goes by itself. What it stands on is only known once it goes faster than anybody runs (`foot_mps` of `[world.validation.pace]`), a second or two later; `"unseen"` is what the server makes of the way it gained speed. Ask it before you judge someone who goes fast on foot. |
| `players.weapon(id)` | The number of the weapon in the hand of a player, as its own game says it: `0x5595784f` for empty hands. `nil` and why when nobody knows: `no such player`, `not_ready` until its game said something, `unsupported` for a player of a gateway, `not known` when its game does not say. See [What a game says of its player](#what-a-game-says-of-its-player). |
| `players.visible(id)` | Whether the character of a player can be seen in its own game: `false` once something hides it there that is neither the game nor this engine. Which of the others its game displays is another matter: `players.shown`. `nil` and why when nobody knows, with the reasons above. See [What a game says of its player](#what-a-game-says-of-its-player). |
| `players.carOrigin(id)` | Who made the car that a player drives, then its model: `server`, `street` for one of the traffic, or `game` for one that a script brought, for a call or a mission. `nil` alone when it drives none, `nil` and why when nobody knows, with the reasons above. See [What a game says of its player](#what-a-game-says-of-its-player). |
| `down(id, on, options)`, `is_down(id)` | Keeps the character of a player down until `down(id, false)`. It falls where it stands, and a death meanwhile is taken back where it lies. It then gets up by the movement of the game, within two to four seconds. `is_down` is also true for the moment a heavy blow keeps a character on the ground, and while the server [holds a player dead](#a-server-that-decides-who-gets-up). With `{ ragdoll = false }` it does not fall: a client script plays its pose. `false` and why when another resource keeps it down. `players.down` and `players.is_down` are the same two functions. |
| `attach_player(id, to, options)`, `detach_player(id)`, `attached_to(id)` | Hangs the character of a player on the one of another: at its side (`mode = "escort"`, unless told otherwise), lying across its shoulders (`"carry"`), or where `bone`, `offset` in metres, 2 at most, and `rotation` in degrees say (`"custom"`). A character that is carried keeps the pose of someone who stands: on `player_attached`, a client script can give it a limp one with `anim.play` (dictionary `ambient@scenarios@lite@lying@ground@intoxicateddrugunresponsive@male_a@average@base`, clip `base`, `mode = "loop"`), and `anim.stop` ends it on `player_detached`. A player holds one other. It ends when either dies, leaves, gets in a vehicle or changes bucket, or when they are more than 10 m apart for 3 seconds. `false` and why when it cannot be. `players.attach`, `players.detach` and `players.attached_to` are the same three functions. |
| `props.attach(id, model, bone, offset, rotation)`, `props.detach(number)` | Hangs an object on the character of a player, for everyone to see, and takes it off. `model` is written in hexadecimal digits, `bone` is a name or a number, `offset` in metres, half a metre at most, `rotation` in degrees. With `"both_hands"` for `bone` the character carries it before its chest, in its two hands. Returns the number of the object, or `nil` and why. Only the resource that hung it takes it off. |
| `props.load(car, model, offset, rotation)` | Puts an object on a vehicle of the server, as a crate on the bed of a truck, for everyone to see. `offset` is in metres from the middle of the vehicle, 15 at most along each axis. Returns the number of the object, or `nil` and why. `props.detach` takes it off. See [Crates on a vehicle and in both hands](#crates-on-a-vehicle-and-in-both-hands). |
| `prop.place(options)`, `prop.set(number, options)` | Stands an object in the world for every player near it, such as a chair or a bag on the ground, and changes it. The number of the object, or `nil` and why; `true`, or `false` and why. See [Objects placed in the world](#objects-placed-in-the-world). |
| `prop.get(number)`, `prop.list()` | One object of this resource as a table, `nil` when it has no such object; the numbers of all of them. |
| `prop.remove(number)`, `prop.clear()` | Takes one object of this resource away, `false` when it has no such object; takes them all away and gives how many there were. |
| `peds.create(options)` | Puts a character of the game in the world for every player near it: a guard, a fugitive, a client, an animal. Its number, or `nil` and why. See [Guards, fugitives and other characters](#guards-fugitives-and-other-characters). |
| `peds.go(id, place)`, `peds.follow(id, player)`, `peds.guard(id, options)`, `peds.attack(id, player)`, `peds.flee(id, player)`, `peds.drive(id, options)`, `peds.stay(id)` | Has a character of this resource do that from now on. `true`, or `false` and why. |
| `peds.kill(id)`, `peds.remove(id)` | It dies, by nobody; it leaves the world. `true`, or `false` and why. |
| `peds.get(id)`, `peds.list()`, `peds.all()` | One character of any resource as a table, `nil` when there is none; the numbers of those of this resource; the numbers of all of them. |
| `entities.get(id)` | One entity, as a table: `id`, `net`, `kind` (`player`, `ped`, `vehicle` or `object`), `owner`, `player`, `bucket`, `x`, `y`, `z`, `heading`, `speed` in metres a second, `health`, `model`. The `health` of a vehicle goes from 1 000, like new, to 2, a wreck that does not start: what the worse of its body and its engine has left, as the game that holds it says. A vehicle also has `occupants`, the players inside as `{ player, seat }`, the driver first. Its place follows the player who drives it, to half a second, and stays where they get out. Pushed by more than a metre with nobody at the wheel, it follows the game that holds it. `nil` when there is none. |
| `entities.list(kind)`, `entities.count()`, `entities.owned(player)` | The ids of the entities, of one kind when it is given; how many there are; the ones the game of a player moves. |
| `entities.create(kind, model, x, y, z, options)` | Creates a `ped`, a `vehicle` or an `object` of the server, and waits for it: call it from a task. `model` is the number the game knows the model by. `options` may give `heading` in degrees, `bucket` (0 without it), `owner`, the id of a player of that bucket whose game moves it, and `health` (200 for a ped, 1 000 for the others; for a vehicle, 2 is a wreck, and 1 is taken as not known). Returns the id, or `nil` and a word: `cap_reached:total`, `cap_reached:bucket`, `cap_reached:kind` (the caps of `[world]`), `no_owner`. Without an owner the entity stays where it is until `entities.give`, and a vehicle stands there for the players around: see [Vehicles that nobody holds](#vehicles-that-nobody-holds). The functions that take an id know it at once: a resource may use, give or remove it in the same task. `entities.list` shows it a moment later, once the server told of the world. A resource that creates many does it in turns: 64 of its requests wait at most, see [Limits](#limits). |
| `entities.remove(id)` | Removes an entity from the world, for every player. `true` when the server is asked, `false` when there is no such entity or when it is the character of a player. `entityRemoved` then says `resource`. The game that brought a vehicle out for its player takes it away too, a few seconds later, once nobody sits in it. |
| `entities.give(id, player)` | Gives an entity to a player, whose game moves it from then on. The player is in the bucket the entity is in. Without `player`, nobody owns it: it stays where it is until it is given or removed. `true` when the server is asked, `false` when the entity or the player does not fit. `entityOwner` follows. A vehicle stays with the player who drives it until it gets out, and the call then changes nothing, unless `[sync] driver_keeps_vehicle = false` in `server.toml`. |
| `entities.setBucket(id, bucket)` | Moves an entity to another bucket, with its shared state. An owner who is not in that bucket no longer owns it: give it again once the player is there. `false` when there is no such entity or when it is the character of a player (`players.setBucket` moves a player). `entityBucket` follows. |
| `entities.byNet(net, bucket)` | The id of the entity that the clients of a bucket know by this net id, `nil` when there is none. Without `bucket`, in bucket 0. A client script names an entity by its net id: this is how the server script finds it. |
| `state.setGlobal(key, value, to)`, `state.setPlayer(id, key, value, to)`, `state.setEntity(id, key, value, to)` | Sets a value of the shared state: on the server, on a player or on an entity. `nil` removes it. `to` says who receives a copy: `"everyone"`, the default (for an entity, the players of its bucket), `"player"`, the player the value is set on and nobody else, or `"server"`, no player. An id that nobody has is an error. See [Shared state](#shared-state). |
| `state.global(key)`, `state.player(id, key)`, `state.entity(id, key)` | Reads a value, whoever set it. `nil` when there is none. |
| `state.globals()`, `state.ofPlayer(id)`, `state.ofEntity(id)` | Every key of one place with its value, as a table. |
| `entities.near(x, y, z, radius, kind, bucket)`, `entities.position(id)` | The entities around a point, the nearest first and 256 at most; the place of one. |
| `car_lock(id, locked)`, `car_locked(id)` | Locks a vehicle of the server with `true` and opens it with `false`: no player gets in, and who sits inside may get out. The games hold the lock: one that comes by a gateway to another network is not told of it. `true`, or `false` and why: `no such car`, or `too many locked cars` beyond 512. |
| `car_repair(id)`, `car_upright(id)` | Repairs a vehicle of the server, or puts it back on its wheels where it is, whoever sits in it. The game that holds it does it, and the games around do it to what they show of it. `true` once they are told, or `false` and `no such car`. A game that cannot, without the capability `vehicle-care-v1`, does nothing. The client script of a player may ask as well, with `car.repair` and `car.upright`, for a vehicle the player stands by. A server that sells its repairs sets `player_repairs = false` under `[cars]` in its `server.toml`, and its resources call these instead. A changed game can still repair its own car. |
| `car_break(id, parts)`, `car_mend(id, parts)` | Breaks some parts of a vehicle of the server, or puts them right and no other one: `{ tyres = { 0 }, doors = { 1 }, windows = { 0, 2 } }`, each list with the numbers from 0, and `body = true` for the second. `true` once the games are told, or `false` and why: `no such car`, or `unsupported` when the game of its driver does not know how. See [Parts that break](#parts-that-break). |
| `car_paint(id, colour, paint)` | Gives a vehicle of the server another colour, for everybody who sees it: `car_paint(id, "C01F1F")`. `colour` is 6 hexadecimal digits, red, green and blue. `paint` is 1, the body, when left out, and goes up to 5. See [Painting a vehicle](#painting-a-vehicle). `true` once the games are told, or `false` and why: `no such car`, or `unsupported` when the game of its driver cannot paint. |
| `car_set_fuel(id, share)`, `car_fuel(id)` | Fills the tank of a vehicle of the server, from 0, empty, to 1, full, and reads what is left, `nil` when it has none. `true`, or `false` and why: `no such car`, or `too many tanks` beyond 4 096. See [tanks](#tanks). |
| `car_tune(id, { power, top, grip, brakes, pull })`, `car_tuned(id)` | Tunes a vehicle of the server for whoever drives it, better or worse than it was made, and reads what was asked, `nil` for nothing. Without a tune, `car_tune(id)` gives the vehicle its own again. `true`, or `false` and why: `no such car`, or `too many tuned cars` beyond 1 024. See [Tuned and worn vehicles](#tuned-and-worn-vehicles). |
| `car_engine(id, runs)` | Keeps the engine of a vehicle of the server off with `false`, whoever sits at the wheel, and lets go of it with `true`. `true`, or `false` and why: `no such car`, or `too many stopped cars` beyond 1 024. See [Tuned and worn vehicles](#tuned-and-worn-vehicles). |
| `car_props(id)` | What a vehicle of the server is like, as a table, `nil` when there is none. The server knows `id`, `health`, `locked`, `fuel` (`nil` without a tank), `tune` (`nil` without one) and `engine`, `false` while a resource keeps it off. The rest is what the game of its last driver said, a declaration and never a proof, and is missing until a KIWI6 player has driven it: `model`, 16 hexadecimal digits, `version`, 8 of them and `nil` for the plain one, `plate`, `parts`, a list of 8 digits each, and `broken = { windows, doors, tyres }`, the numbers of the broken ones from 0. What `car_break` and `car_mend` do to one that nobody drives is there at once. A part that the model does not have can be among them: a new car with two doors gives the windows 4 and 5. Compare with what a new car of the same model gives. |
| `car_tow(id, truck, { mode, offset, rotation })`, `car_untow(id, place)`, `car_towed_by(id)` | Hangs a vehicle of the server on another one, on its bed (`mode = "bed"`, unless told otherwise) or behind it by one end (`"hook"`), and takes it off. The third reads what it hangs on, as `{ object, mode }`, `nil` for nothing. `true`, or `false` and why: see [Towing a vehicle](#towing-a-vehicle). |
| `car_adopt(player, { reach, empty })` | Takes over the vehicle of the streets by a player, which only his game has: it becomes one of the server, where it stands, for everybody. The task pauses until his game found it. Gives its id, or `nil` and why. See [Vehicles of the streets](#vehicles-of-the-streets). |
| `cars_kept(resource)`, `car_keep(id)` | The vehicles that an update of the server left and that no resource took back yet: the ids of those that this resource had made, or the resource with that name. The second takes one back: it stays from then on like any other vehicle of this resource. `true`, or `false` and why: `no such car`, or `not kept`. See [Vehicles that stay through an update](#vehicles-that-stay-through-an-update). |
| `doors.lock(id, locked, options)`, `doors.locked(id)` | Locks a door of the map with `true`, opens its lock with `false`, for every player, and gives it back to the game with `nil`. The second reads what a resource asked, `nil` for nothing. See [Doors](#doors). |
| `doors.key(id, player, has)` | Gives a player a key of a door this resource locked, with `true`, or takes it back, with `false`. |
| `doors.open(id, ratio)`, `doors.ratio(id)` | Keeps a door of the map open, from -1 to 1, or shut with 0, and gives it back with `nil`. The second reads what a resource asked, and gives as a second value how far open the door rests in the game of a player near it, once one said so: `nil` until then. See [Doors](#doors). |
| `doors.list()` | Every door a resource asks something of, as `{ id, locked, exit, keys, ratio, opened, resource }`. |
| `chat.send(id, text)`, `chat.broadcast(text)` | A server line for one player, or for everyone. |
| `voice.setRadio(id, channel, options)`, `voice.setCall(id, other)` | The radio channel of a player, a whole number from 1, and the player it is in a call with. `nil` ends either. The channel hears a player while it holds its radio key. With `{ listen = true }` the player hears the channel and never speaks on it; with `{ open = true }` the channel hears all it says, without a key. Not both. See [Voice](server/VOICE.md). |
| `voice.setGroup(id, channel)` | The group of a player, a whole number from 1, `nil` for none: its members hear all it says, wherever they are, without a key. |
| `voice.setRange(id, metres)`, `voice.setMuted(id, muted)` | How far the voice of a player carries, 500 m at most (`nil`: as the server says), and whether anyone hears it. |
| `voice.setBlocked(id, other, blocked)` | Whether a player no longer hears another one, until the session of either ends. Each function of `voice` is `true` once the server has it, and `false` when nobody has the id, or when `other` is nobody or the player itself. |
| `world.indexLocations(points, zones)` | Builds a resource-local, immutable index of declared sites and volumes. See [locations](#locations). |
| `world.time()`, `world.setTime(hour, minute)`, `world.setMinuteMs(ms)` | The hour of the world, the same for every player, and how long one of its minutes lasts. `world.time()` is `{ hour, minute, second, minuteMs }`, or `nil` while the server tells no hour. `world.setTime(nil)`: it tells none any more. See [Environment](server/ENVIRONMENT.md). |
| `world.weather()`, `world.setWeather(name)` | The weather every player sees. `nil`: each game keeps its own. |
| `world.set_snow(share)` | **Not offered yet**: the files of the game hold no snow, so it keeps the level it is given and whitens nothing. `world` has no such name, unless the server runs with `KIWI6_TRIALS=snow` for a trial: a game started with it too then draws flakes that fall around the player. How much snow lies on the world of every player, from `0`, none, to `1`. `true`, or `false` and why. The last resource to ask has its way, and its snow goes when it stops. |
| `world.announce_restart(seconds, away)` | Tells every player that the server restarts in `seconds` and is then away for `away` seconds. It stops nothing by itself. `nil` takes it back. `true`, or `false` and why. See [Announcing a restart](#announcing-a-restart). |
| `light.set(id, options)`, `light.clear(id)`, `light.list()` | Puts a light in the world, for every player of its bucket, or changes the one of that name, and takes one away, or all of this resource without a name. See [Lights and fireworks](#lights-and-fireworks). |
| `area.set(id, options)`, `area.clear(id)`, `area.list()` | Colours a round area on the map of every player of its bucket, with a name, or changes the one of that name, and takes one away, or all of this resource without a name. See [Areas on the map](#areas-on-the-map). |
| `calm.set(id, options)`, `calm.clear(id)`, `calm.list()` | Makes a circle of the world where each game puts fewer vehicles and people of its own in the streets, down to none, for every player, or changes the one of that name, and takes one away, or all of this resource without a name. See [Calm streets](#calm-streets). |
| `world.firework(options)` | Fires a firework that every player of the bucket sees and hears. See [Lights and fireworks](#lights-and-fireworks). |
| `world.traffic()`, `world.setTraffic(share)`, `world.people()`, `world.setPeople(share)` | The vehicles and the people on foot the game puts in the streets by itself, from `0` to `1`. `nil` leaves them to each game. |
| `world.watchBroken(on)`, `world.broken()`, `world.mend(id)` | Hears of the objects of the town that the players break, lists them, and puts one back for everybody. See [What breaks in the town](#what-breaks-in-the-town). |
| `world.set_cops(id, on)` | With `false`, the police of the game leaves this player alone: no officer, no star. `true` takes back what this resource asked. `true`, or `false` and why. See [The police of the game](#the-police-of-the-game). |
| `net.on(event, fn, limit)` | Opens `event` to the players: `fn(id, data)` runs when the client of a player sends it. `limit` is optional, as `{ per_s = 2, burst = 5 }`: see [Events of players](#events-of-players). |
| `net.emit(id, event, data)`, `net.broadcast(event, data)` | Sends an event to the client of one player, or of every player. `net.emit` is false when nobody has this id. |
| `net.emitVisible(id, first, second, event, data, confirm)` | Sends to one connected player only if the server still shows both entities to that player and has sent them in full. Supply two stable entity handles, or the same handle twice. A true return means submitted. Checks both the preceding and new snapshot. Optional `confirm=true` requires a static vehicle or object of the server as the first entity and refreshes its sample at most once every two seconds across all viewers. This keeps it current under normal snapshot budgets. |
| `net.clock()` | The clock of the server, in milliseconds. `net.clock()` of a client script reads about the same number at the same moment, whatever the clock of that computer says: send a time a little ahead, such as `net.clock() + 1500`, for something that several games begin together. `anim.play` and `pair.play` of the client scripts take it. It starts again from 0 after 49 days. |
| `exports(name, fn)` | Offers `fn` to the other resources. `fn` cannot wait: neither `wait` nor a function that pauses the task works in it. |
| `exports.other.name(...)`, `exports.other:name(...)` | Calls the function another resource offered and returns its results. |
| `json.encode(value)`, `json.decode(text)` | JSON. Text that is not JSON decodes to `nil`, and so does JSON nested more than 127 deep. `encode` takes 50 000 parts, 16 levels and 64 MiB of text at most: see [the size of a value](#the-size-of-a-value). |
| `convar.get(name, default)` | A variable of the server configuration. It follows `set` at the console and a `reload`. |
| `print(...)`, `log.info(...)`, `log.warn(...)`, `log.error(...)` | Lines in the server log, under the name of the resource, 16 KiB each: the rest of a longer one is cut. |
| `time.ms()` | Milliseconds since the script thread started. |
| `resource.name`, `resource.version` | The resource itself. |

`down`, `attach_player` and `props.attach` have more to them: their reasons, their bounds, the names
of the bones and the objects are in [characters the server holds](#characters-the-server-holds).

Events sent by the server:

| Event | Arguments |
|---|---|
| `player_arriving` | who: a player asks to come in, and has no id yet. A handler that returns `false` keeps it out. See [Who comes in](#who-comes-in) |
| `playerJoined` | id, name |
| `playerLeft` | id, name, reason, cause: one word each, `cause` often `nil`. See [Why a player left](#why-a-player-left) |
| `playerAway` | id, name: the connection of the player is lost. Its character stays in the world |
| `playerBack` | id, name: the player came back on a new connection, in time. Its client or the server may be another release since: read `players.client` again |
| `playerDied` | id, killer, weapon: the character of the player died. `killer`, the id of the player who killed it, and `weapon`, the number the game gives the weapon, are always `nil` for now. See below |
| `playerRevived` | id: the character of the player lives again after it was dead. See below |
| `playerReviveRefused` | id: the game of a dead player has it stand, which nothing asked for, and the server keeps it dead. See below |
| `player_down` | id, down: a resource starts or stops keeping the character of the player down |
| `player_attached` | id, to, mode: the character of the player hangs on the one of `to` |
| `player_detached` | id, to, reason: it no longer does. The reason is `detached`, `died`, `left`, `vehicle`, `zone` (another bucket), `apart` or `stopped` (the resource) |
| `player_car` | id, now, before: the player got in or out of a vehicle of the server, or took or left its wheel. Each is `{ object, driver }`, or `false` on foot |
| `player_shared_car` | id, origin, model: the player drives a car that this server did not make, and the others are about to see it. `origin` is `street` or `game`, as `players.carOrigin` gives it. A declaration of its game, twice a second at most. See [What a game says of its player](#what-a-game-says-of-its-player) |
| `player_ammo` | id, turn, weapons, why: the game of the player answered `players.giveAmmo` or `players.readAmmo`. `turn` is the number of the request. `weapons` has the rounds by weapon, or is `false` with `why`: `absent`, `refused` or `no answer`. See [Ammunition](#ammunition) |
| `player_explosion` | id, blast: the game of the player made an explosion that the others are about to see. A handler that returns `false` refuses it. See [Explosions](#explosions) |
| `shop_robbed` | id, robbery: the game of the player says that it robbed a shop of the game. A claim, never a proof. See [Robberies of the shops](#robberies-of-the-shops) |
| `door_moved` | id, door, open: the player opened or shut a door that a resource asks something of, and it is so for everybody. `id` is `nil` for a locked door that shut by itself. See [Doors](#doors) |
| `wanted_changed` | id, level, before: the wanted level of the player is another one, whoever changed it. A declaration of its game. See [The police of the game](#the-police-of-the-game) |
| `player_busted` | id, arrest: the police of the game arrested the player. `arrest` has `wanted`, the level it had, and `x`, `y` and `z`. A declaration of its game |
| `ped_killed` | id, victim: the player killed one of the people that the game puts in its world. `victim` has `model`, `weapon`, `nil` when the game does not say, and `x`, `y` and `z`. A declaration of its game |
| `prop_interact` | id, number, data: the player pressed the action key near an object that `prop.place` stood there with `interact`. Only the resource that placed it hears it. See [Objects placed in the world](#objects-placed-in-the-world) |
| `prop_broken` | id, object: the player broke an object of the town, or it broke next to the player. Heard by the resources that asked `world.watchBroken(true)`. See [What breaks in the town](#what-breaks-in-the-town) |
| `player_weapon_part` | id, weapon, name, on: the player put an open part on the weapon in its hand, or took it off. See [Parts of the weapons](#parts-of-the-weapons) |
| `pedHurt` | id, player, points, weapon, left: the player took these points from a character of `peds.create`, which has `left` of its health. `weapon` is the number the game gives it, `nil` when it is not known. See [Guards, fugitives and other characters](#guards-fugitives-and-other-characters) |
| `pedFell` | id, metres, points, left: a character made with `falls = true` fell from this high, which took these points from it. `pedKilled` follows when nothing is left: its `player` is the one who hurt it in the ten seconds before, `nil` when nobody did |
| `pedKilled` | id, player, weapon: it died. `player` killed it with `weapon`, each `nil` when there is none |
| `pedDone` | id, what, why: it is done with what it was told, `go` for one. `why` is `arrived`, `stuck` (30 s without getting nearer), `dead` (the player it attacks), `left` (that player is gone) or `away` (that player is more than 200 m off) |
| `pedGone` | id, why: it left the world and its resource did not ask. `why` is `old` (5 minutes after its death), `removed` (`entities.remove`, or the operator) or `full` (the world has no room for it) |
| `car_fuel_empty` | car, driver: a tank is empty. `driver` is `nil` when nobody drives |
| `car_refuelled` | car, driver, share, before: the driver filled the tank at a pump of the game, up to this share. Told for each part of it while the pump runs, on a server that lets these pumps count. See [Tanks](#tanks) |
| `car_towed` | car, truck: a resource hung a vehicle on another one. See [Towing a vehicle](#towing-a-vehicle) |
| `car_untowed` | car, truck, why: it hangs there no more. `why` is `detached` (a script took it off, or hung it on another truck), `gone` (one of the two left the world), `entered` (a player sits in it), `owned` (`entities.give` gave it to a player) or `stopped` (the resource that hung it) |
| `vehicleKept` | car: an update of the server left this vehicle, since a player sits in it or in one that it hangs together with. Told as a resource starts, to the one that had made it alone. See [Vehicles that stay through an update](#vehicles-that-stay-through-an-update) |
| `ruleBroken` | id, rule, action, value, limit, entity: the game of the player broke a rule of the server, or did what its protection watches. See below |
| `statsChanged` | id, ranks, character: the ranks the server keeps for the character of the player changed, or another sheet is in use. See below |
| `arrival_changed` | id, name, state: the player comes into the world, one step further. See below |
| `playerDisplay` | id, name, state, cause: the game of the player starts or stops displaying the other players, or says it for the first time. See below |
| `player_mods` | id, came, went: the mods of the player, or the files loaded in its game, changed while it plays. Both are lists. See [The mods of the players](#the-mods-of-the-players) |
| `player_network` | id, labels, before: `players.network` answers something else for a player who is in: a list was read again, a mark came, or the player is back through another connection. Each is a list, or `nil` when nobody can tell. See [Lists with a label](server/CONNECTIONS.md#lists-with-a-label) |
| `chatMessage` | id, name, text: a line the server relayed |
| `player_spectate_started` | id, target: the view that `players.observe` asked for is on the screen of the moderator. Only the resource that asked hears it |
| `player_spectate_stopped` | id, target, reason, detail: it ended, or never opened. See [Observing a player](#observing-a-player) |
| `player_fly_started` | id: the camera that `players.fly` asked for flies. Only the resource that asked hears it |
| `player_fly_stopped` | id, reason, detail: the moderator is back at its character, or never left it. See [Flying the camera](#flying-the-camera) |
| `resourceStart` | name: a resource started, this one included |
| `resourceReceived` | id, name, version: the player now holds every client file of the resource. It comes again after each restart of the resource, once for each player: this is how a resource knows who has its new files |
| `resourceRestarted` | id, name, version: the client scripts of the resource start again for a player who never left, without what they knew. Show this player again what the resource shows. See [When the client scripts start again](#when-the-client-scripts-start-again) |
| `resourceStop` | name: this resource is about to stop. What the handler starts may still finish: see below |
| `engineUpdated` | release, previous: the server runs another release of the engine than at its last start. Told once, at the start. See [Releases of the engine](#releases-of-the-engine) |
| `engineAvailable` | release, running: a newer release of the engine is published. Told once for each |
| `entityCreated` | id, kind, owner: an entity entered the world |
| `entityRemoved` | id, kind, owner, reason: it left the world. The owner is the last one it had. The reason is `owner` (its owner deleted it), `left` (its owner left the server), `bucket` (its owner went to another bucket), `operator` (removed from the console), `resource` (`entities.remove`) or `cleanup` (the server took a vehicle nobody used); `nil` when the server gave none |
| `entityOwner` | id, owner, previous: the game of another player moves it now. `nil` stands for the server |
| `entityBucket` | id, bucket, previous: it changed bucket |
| `stateChanged` | scope (`global`, `player` or `entity`), id (`nil` for `global`), key, value, previous: a resource changed a value of the shared state. `nil` stands for no value |
| `imageReceived` | player, ticket, image: the picture that this resource gave a ticket for is on the server, whole and checked. Only that resource hears it: see [Pictures of the game](#pictures-of-the-game) |
| `photo_saved` | player, photo: a photo that the player keeps is on the server, whole and checked. Only the resource whose page the player used hears it: see [Photos of the phone](#photos-of-the-phone) |
| `momentAnswered` | player, ticket, answer, moment: what became of a death that this resource asked for. Only that resource hears it: see [Moments before a death](#moments-before-a-death) |

### Why a player left

The reason of `playerLeft` is one of these words, which never change their meaning:

| Reason | The player |
|---|---|
| `left` | closed the game or left the server |
| `lost` | lost the connection and did not come back within `resume_grace_s` seconds (`[admission]` in `server.toml`, 60 by default). A player who came through the gateway is lost at once: its place is not kept |
| `replaced` | connected again from elsewhere |
| `kicked` | was removed by the staff, a resource or the rules of the server |
| `banned` | was banned while playing |
| `mods` | loaded a mod or a file that the server refuses, and may come back without it |
| `too_slow` | had a connection that could not keep up |
| `shutdown` | was there when the server stopped |
| `closed` | was closed by the server for another reason, a protocol error for one |

`lost` alone does not say whose fault it was. The fourth argument, `cause`, says what the game of the
player did when it was last heard, for `left` and `lost`:

| Cause | The game |
|---|---|
| `frozen` | did not answer the system any more: a freeze |
| `still` | stood still: its pause menu, its map, a scene or a long load |
| `nil` | followed the session until the end, or its client is too old to say it |

The journal of the server has one line for each of them, `player left`, with the same reason. For `left` and
`lost` its field `ended` says how the connection ended:

| `ended` | The connection |
|---|---|
| `goodbye` | was closed by the game, which said so |
| `cut` | broke at once, without a word of the game |
| `silent` | brought nothing more for the time that the server waits: the game stopped, or its network did |

A game that crashes, or a computer that goes off, has no time to say anything. The client then says it
at the next visit, and `players.client(id).last_end` reads it from `playerJoined` on:

| `last_end` | The last session on this server |
|---|---|
| `network` | ended because the server was lost while the game ran on |
| `crash` | ended with a crash of the game |
| `graphics` | ended with a crash in the driver of the graphics card, or on an error it gave |
| `frozen` | ended while the game was frozen, and it never came back |
| `stopped` | ended without a word: the system stopped the game, or the computer went off |
| `nil` | was ended by the player, is not known, or the client is too old to say it |

It is told once, to the server it happened on. Both are hints for a message or for the staff, never a
proof: the program of the player says them. They are one word each, and nothing else of the computer or
of the fault leaves it.

```lua
on("playerLeft", function(id, name, reason, cause)
    log.info(name .. " " .. reason .. (if cause then " (" .. cause .. ")" else ""))
end)

on("playerJoined", function(id, name)
    if players.client(id).last_end == "graphics" then
        chat.send(id, "Your game stopped in the graphics driver last time: an update may help.")
    end
end)
```

Does a crowd stop the game? `players.display` says how many players a game was given to show, and
`last_end` how it ended. This resource puts the two together:

```lua
-- How often a game stops, by how many players are around. `stops` in the console tells it.
local around, minutes, stops = {}, {}, {}
local function group(id)                                  -- nil for a game that does not say what it shows
    local seen = players.display(id)
    if not seen or seen.state ~= "showing" then return nil end
    return if seen.expected == 0 then "alone" elseif seen.expected < 8 then "1 to 7 around" else "8 or more around"
end
local function more(count, name) count[name] = (count[name] or 0) + 1 end

setInterval(60000, function()
    for _, id in players.list() do
        local name = group(id)
        if name and not players.isAway(id) then more(minutes, name) end
    end
end)
on("playerAway", function(id) around[players.identifier(id)] = group(id) end)
on("playerJoined", function(id)                           -- not playerBack: that game never stopped
    local who = players.identifier(id)
    local last, name = players.client(id).last_end, around[who]
    around[who] = nil
    if name and last and last ~= "network" then more(stops, name) end
end)
registerCommand("stops", function()
    for name, count in minutes do
        print(("%s: %d stops in %.1f hours"):format(name, stops[name] or 0, count / 60))
    end
end, true)
```

The hours are those of everyone. The stops are those of players who came back, with a client that
says how the game ended: the real number can be higher. With a `resume_grace_s` of 0 nobody is ever
away, and no stop is counted. The report that a player finds after a crash says how many players the
game was showing: `Players around: 23`.

A player whose connection is lost has not left yet: the place is kept for `resume_grace_s`
seconds, and `playerLeft` only comes when that time ends. In between, `playerAway` says that
the connection is lost and `players.isAway(id)` is true; `playerBack` says that the player came
back. A resource that must not leave a character standing in the world, a fight for one, acts
on `playerAway` without waiting for the end of the delay.

What a resource says meanwhile with `net.emit`, `net.broadcast`, `chat.send` and
`chat.broadcast` waits for the player, and arrives once and in its order when the player is back.
The server keeps the last 1 024 messages of each player for that, 1 MiB at most: when more come,
the oldest are lost and the log says so. An older client does not get them.

After `resume_hide_s` seconds of silence (`[admission]`, 15 by default, 0 for never), the other
players no longer see that character nor the vehicle it drives. The resources still do, and
everybody sees them again when the player comes back.

`playerDied` comes from the game of the player: its character was alive in one state and is dead
in the next. Each death is told once. A player who comes in dead, or comes back dead after a lost
connection, is not told, and nothing is told while the connection is lost. The server does not
judge the hits by itself, so `killer` and `weapon` are `nil` for now: a resource that uses them
treats `nil` as unknown. The resource that decides [the hits between
players](#hits-between-players) knows who hit last. From this event on, `players.health` and
`entities.get` give a health of 0, whatever the game of the player leaves in the body, until
`playerRevived`, where they give the health that it came back with.

`playerRevived` comes from the game of the player as well: its character was dead in one state
and is alive in the next. Each return is told once, also for a player who came in dead. Nothing is
told while the connection is lost. On a server that [decides who gets
up](#a-server-that-decides-who-gets-up), it only comes for a return that the server takes:
`playerReviveRefused` tells the others, once for each death.

`players.car` and `player_car` come from the game of the player too. The server only checks that it
has this vehicle, in that bucket and of that model, and that nobody else is in that seat: it does
not follow where the vehicle goes. Take a seat for a claim, as a [hit](#hits-between-players), where
a player may gain from it.

`ruleBroken` tells the resources what the server saw the game of a player do against its rules,
and what it did: `action` is `"watch"` when it accepted it, `"block"` when it corrected or refused
it, and `"trial"` when it only accepted it because `[protection]` is on trial. `[protection]` in
`server.toml` decides which (see the server's [PROTECTION.md](server/PROTECTION.md)). The server
never sanctions by itself: a resource decides, and a single report is no proof, since a bad
connection or a slow game breaks a rule now and then. The one exception is a subject that the
operator sets to `kick`: a player blocked too often leaves, and `action` is then `"kick"` a last time,
with how many times in `value` and in how many minutes in `limit`. `rule` is one of:

| Rule | What happened | `value` | `limit` |
|---|---|---|---|
| `teleport` | a move longer than any speed allows | metres | |
| `speed` | a speed over the limit of the context, held for 2 seconds; on foot, straight up as well | metres a second | the limit |
| `run`, `drive` | a speed that nobody holds, on foot for 4 seconds or at the wheel for 5 | metres a second | the limit |
| `health` | health that rose faster than regeneration explains | the health | the health before |
| `unhurt` | health that stood 5 hits, over 5 seconds at least | the hits | how many are looked for |
| `max_health` | health over the highest that the server allows | the health | the highest |
| `model` | a model changed again too soon | the new model | |
| `bounds`, `sample_time`, `flags`, `kind` | a state the server cannot take | | |
| `vehicle`, `ped`, `object` | the game created an entity of that kind, or wanted to | its model | for `block`, the most of its kind the player may own |
| `vehicle`, `ped`, `weapon`, with `block` | the game shows a model of `[protection] forbidden_models` | the model, `nil` when it is too long for a script | |
| `weapon` | a weapon that no resource gave (`players.setWeapons`) stays in hand for 3 seconds | the weapon | |
| `hit_dead` | a shot or a blow of a player that has been dead for 5 seconds | the seconds | |
| `hit_weapon` | a hit with a weapon that no resource gave. On another player, only after a resource called `players.setWeapons` for the one who strikes | the weapon | |
| `hit_damage` | a hit that takes more than its weapon does | the damage | the most |
| `hit_far` | a hit out of reach | metres | the most |
| `hit_rate` | more hits than a game asks for | | how many a second |
| `hit_blast` | explosions that hurt somebody, and that the game never told: always `watch`, and never a proof | how many | |
| `money` | the game earned beyond a bound of `[money.game]` | what it earned | the bound |
| `stats` | the game told a rank of an attribute that the server refused | the attribute | |

A rule of the validation is told once a second at most for each player, as its suspicion counts
it, and so is each rule of the hits; an entity of a kind, a weapon, a forbidden model and a refused rank
too; the same weapon, model or rank again a minute later. Only on the server's side.

`entity` says what broke the rule: `{ kind = "player", id = 12 }`, with the kind and the number that
`entities.get` knows. A driver that goes too fast or too far gives its vehicle, and everybody else its
character. `id` is `nil` for a vehicle that the server does not have, as one of the street, and for an
entity that it refused. The rule `money` has no `entity`, nor has an older server:

```lua
on("ruleBroken", function(id, rule, action, value, limit, entity)
    if rule == "teleport" and entity and entity.kind == "vehicle" then
        print("the vehicle of player", id, "jumped by", value, "metres:", action)
    end
end)
```

`playerJoined` tells that the server let the player in. The game then still has to bring its world
up, and `players.arrival(id)` says where that is:

| State | The game |
|---|---|
| `saving` | writes the save of the player before it loads the world |
| `loading` | loads the world, or is about to, or is on the way to the place that the resource of `game.arrival` gives |
| `ready` | shows the player its world: it plays there |

`arrival_changed` comes at each change. A player who is `ready` stays so for the whole session: a
later travel, a pause or a save is no arrival. Without `game.arrival` the player is `ready` once the
files of the server are in and its game has played for a second and a half. With one, a resource that
never gives the place leaves its players `loading`.

```lua
on("arrival_changed", function(id, name, state)
    if state == "ready" then
        chat.send(id, "Welcome, " .. name .. "!")
    end
end)
```

An older client and a player of the gateway say nothing: `nil` is not `loading`. After a restart of
the server the clients say it again once they are back. It is what the client says of itself: treat it
as a hint, never as a proof that the player stands somewhere. A pack reads the same with
`teleport.arrival()`.

A game says what it displays of the other players, when its client reports it. `state` is
`showing` while it displays players and `blind` when it can display nobody; `cause` then says
why, in one of these words:

| Cause | The game |
|---|---|
| `starting` | is not ready yet. The client keeps trying, and says when it displays |
| `unsupported` | is a version in which the client cannot display players |
| `failed` | cannot display players, for another reason |

A player whose game is blind sees nobody while everyone sees its character. The server does
nothing about it by itself: a resource decides, tells the player with `chat.send` or ends the
session with `players.kick`. `players.sees(viewer, target)` answers for one pair of players,
from the last report of the game of `viewer`: a game repeats its report when what it displays
changes, a second apart at most. This is what the game says of itself and the server cannot
check it: treat it as a hint for the player and the staff, never as a proof. A client that
does not report gives `nil` everywhere, which is not `blind`.

What a resource reads of the world is what the server held a moment ago. The server tells the
resources ten times a second, and each function answers at once from what it last told: none
waits. The place of an entity comes from the game of its owner, within the movement rules of
the server (`[world.validation]`). A resource that sells only to a player who stands at the
counter checks `players.position` on the server, not what the client script says.

The id of an entity is never used again, and stays the same when the entity changes bucket.
`net` is the id the clients of its bucket know it by: a client script is told that one.

When a resource stops or restarts, its timers and the tasks that waited end first. Then its
handlers of `resourceStop` run, and what they start has two seconds to end (`stop_ms` in
`[scripts]`): a save in several steps completes, each `store.set` or `db.execute` after the
other. On a restart the new copy only starts once the old one has ended, so it reads what the old
one saved. A resource that is still busy when the time is over is ended, and the log says so.

What a resource asked of the characters ends with it, and so do its locks, its tanks, its objects in
hand and in the world, the characters it made, its views of a player and its tickets for pictures. They
end before `resourceStop` runs: `car_fuel` gives `nil` there, so save the level of a tank as it goes
down. What it asked of a [door](#doors) holds ten seconds more, and so stays through a restart. What the
resource decided for the server stays: the voice of the players, the hour, the weather, the streets, the
shared state and the lists of `players.setWeapons`. Undo in `resourceStop` what must not stay.

The standard Luau libraries are there, except the ones that reach outside the sandbox: no `io`,
no `debug`, no `require`, no `loadstring`. `os` only has `clock`, `date`, `time` and
`difftime`.

## Locations

Create an index during resource initialization and reuse it. Supply up to 16,384 points
with unique `id`, a `type`, `x`, `y`, `z` in metres, a `source` of `native`, `rp` or `map`,
and a `status` of `candidate`, `matched` or `verified`. Optional fields are `role`, `zone`,
`heading` and `icon`. Use a separate record for each entrance, vehicle exit or map pin.
The server resource supplies and verifies these records. It decides which sites to
share with each player and where they can interact. A marker grants no permissions.

```lua
local sites = world.indexLocations({
    {id="pier.1", type="port", role="dock", source="rp", status="verified", x=8, y=4, z=2},
    {id="pier.2", type="port", role="dock", source="rp", status="candidate", x=9, y=4, z=2}
}, {
    {id="pier", x=8, y=5, radius=5, minZ=0, maxZ=4}
})
local at = {x=9, y=4, z=2}
local docks, metres, total = sites:around(at, 30, {role="dock", status="verified"}, 8)
assert(total == 1 and docks[1].id == "pier.1" and metres[1] == 1)
local areas = sites:zonesAt(at)
assert(#areas == 1 and areas[1].id == "pier")
```

- `sites:get(id)` and `sites:zone(id)` return a record or `nil`. Use `sites.count` for the
  point count. `sites:list(filter, cursor, limit)` pages the points in declaration
  order. Start with a nil cursor and stop when the second return value is nil.
- `sites:nearest(at, radius, filter)` returns a point and its 3D distance in metres,
  or two nils. `sites:around(at, radius, filter, limit)` returns the closest points,
  their distances, and the total matching count. Radius is inclusive from 0 to
  48,000 m. Ties use lexical ID order. A limit is an integer from 1 to 256 and
  defaults to 48 for `around` or 100 for `list`. The optional filter combines
  `type`, `role`, `zone`, `source` and `status` using exact matches.
- `sites:contains(id, at)` checks one volume. `sites:zonesAt(at)` returns every
  containing volume in declaration order. The optional second argument of
  `indexLocations` contains up to 1,024 circles or simple polygons. Set `minZ`
  and `maxZ` for both. Supply a circle centre and radius or a `vertices` list
  with 3 to 128 distinct XY corners. Edges count as inside. The point's `zone`
  filter is its declared label, independent of geometric containment.

## Shared state

The shared state holds small values that every resource reads: the weather on the server, a
job on a player, a lock on a vehicle. A server script sets them. The server scripts of every
resource read them, and so do the client scripts of the players who receive a copy. Nothing
that runs with a player can change a value: a client script asks its server script with an
event, and the server script decides.

```lua
state.setGlobal("weather", "rain")
state.setPlayer(id, "job", { name = "police", grade = 2 })
state.setPlayer(id, "cash", 500, "player")    -- this player alone receives it
state.setEntity(vehicle, "locked", true)      -- the players of its bucket receive it

on("stateChanged", function(scope, id, key, value, previous)
    if scope == "entity" and key == "locked" then
        log.info("vehicle " .. id .. (value and " locked" or " unlocked"))
    end
end)
```

- A value is anything `json.encode` writes, 2 048 bytes at most as JSON. A key has 1 to 96
  letters, digits, `_`, `.`, `:` or `-`. One place holds 64 keys, and a server 1 MiB of keys
  and values. A call that passes a bound is an error and changes nothing.
- Setting the value a key already holds changes nothing: nobody is told.
- The values of a player go when the player leaves, those of an entity when it leaves the
  world. The handlers of `playerLeft` and `entityRemoved` still read them, to save them.
- The values belong to the server, not to the resource that set them: they stay when a
  resource restarts. They do not outlive the server: what must last goes to `store` or `db`. Only those of a
  [vehicle that stays through an update](#vehicles-that-stay-through-an-update) do.
- A player who joins receives what it may read, and receives it again after a lost
  connection. An entity that changes bucket keeps its values.
- Two resources that use the same key on the same place share one value. Start the keys of a
  resource with its name (`garage:fuel`) when they are not meant to be shared.
- A server that sets no value sends nothing: the shared state costs nothing until it is used.

A vehicle key is a value kept from the players, and a lock a value they read:

```lua
local function giveKey(vehicle, id)
    state.setEntity(vehicle, "key:" .. players.identifier(id), true, "server")
end

local function hasKey(vehicle, id)
    return state.entity(vehicle, "key:" .. players.identifier(id)) == true
end

-- The client script sends the net id of the vehicle the player aims at.
net.on("garage:lock", function(id, net)
    local vehicle = entities.byNet(net, players.bucket(id))
    if vehicle and hasKey(vehicle, id) then
        state.setEntity(vehicle, "locked", not state.entity(vehicle, "locked"))
    end
end)
```

The client scripts of the players around read `state.entity(net, "locked")` and hear
`stateChanged("entity", net, "locked", value)`; the key stays on the server.

## Client files

The files of `shared_scripts` and `client_scripts` are for the players' side. The server reads
them when the resource starts and offers them to every client: the shared files first, then the
client files, in the order of the manifest. It never runs a client file.

- A client fetches the files it lacks and checks each one against the SHA-256 the server
  announced. A file that does not match is never used.
- When the resource restarts, the clients are told that it stopped, then receive the files as
  they are now. Edit a client file, type `resource restart name`, and every player has it.
- A client file has 1 MiB at most, and any bytes: a script, a page, a picture. A resource has
  256 files and 12 MiB of client files at most. A path has 96 bytes at most: letters, digits,
  `_`, `-` and `.`, with `/` between folders. A resource that breaks one of these limits
  does not start, and `resources` says why.
- Each player may fetch 8 MiB at once, then 4 MiB a second.
- Files travel with the capability `resources-v1`. A client without it is offered nothing.
- A resource with more than 8 MiB of client files needs a client that knows
  `resource-large-v1`. When such a resource starts, the log of the server names it and says that
  earlier clients cannot take it. Such a client is refused when it enters, and its menu asks the
  player to update. One that is already in keeps its session without the resource, and the chat
  tells its player to update.
- A resource may offer its client files to a part of the players only, to try a new version on
  a few of them first:

  ```toml
  [audience]
  permission = "beta.shop"   # the players who hold this permission, through a role
  percent = 10               # and this share of the other players
  ```

  Either key may be left out; an empty table offers the files to nobody. The share is drawn
  from the key of each player and the name of the resource: the same players at each visit, and
  a larger share keeps the players of a smaller one. A change of roles applies at once: a
  player who gains the permission receives the files, a player who loses it is told that the
  resource stopped. A change of the share applies when the resource restarts.
  `resourceReceived` tells the server script who holds the files. The audience decides who is
  offered files, not who may send events: the server script checks what it hears, as always.

## Client scripts

The `.luau` and `.lua` files among the client files of a resource are its client scripts. A
client that runs scripts starts them when it holds every file of the resource, in the order of
the manifest: the shared files first. Each resource has its own sandbox on the computer of the
player, with the limits below and nothing of that computer: no file, no network, no system.

A resource is of one of two kinds on that side:

- A **plain resource** lists its scripts and its files. It has the names of the table below, and
  the functions its host adds.
- A **pack** lists `kiwi6.play.json` first. It runs in the sandbox of the game client, which has
  its own names and many more functions: the prompts and the objective of the game, sounds,
  filters, the character, its look, its weapons, the vehicle, the map.
  [The client API](CLIENT-API.md) lists them one by one, with their bounds and their
  refusals. The table below is not for a pack: some of its names are there too, and may do
  something else. `emit` sends there to the packs of this player alone.

The server script is the same for both, with one difference in the data. A pack sends and hears a
list of values, in an envelope: `{ n = 2, args = { a, b } }`.

```lua
-- On the server.
net.on("shop:buy", function(player, data)
    if type(data) ~= "table" or type(data.args) ~= "table" then
        return
    end
    local item, count = data.args[1], data.args[2]
    net.emit(player, "shop:bought", { n = 2, args = { item, count } })
end)
```

```lua
-- In the pack.
net.on("shop:bought", function(item, count) ui.notify(count .. " " .. item) end)
net.emit("shop:buy", "water", 2)
```

`n` is the number of values, 64 at most, and `args` holds exactly that many: write `false` where
you would write `nil`. While a pack runs, an event in this envelope goes to the packs alone, and
any other to the plain resources alone.

A player runs 64 packs at most, the first ones that start. The others do not run for that player, and
the menu says so. An older client runs 16, and the server tells its player to update. A server that
goes past one of the two limits says it in its log, in the answer of `status` and on the page of its
manager: put several features in one resource rather than one resource each.

The scripts of a pack hold 32 MiB of memory at most, those of another resource 256 MiB, and all of them 512 MiB
together in the game of a player. When they near that, the heaviest rests until there is room for it again, and a
pack that comes then does not start: the menu of the player says how many run. The server names those resources in
its log, in the answer of `status` and on the page of its manager, each until it stops or starts again there. When
others were made lighter, start it again to ask the players anew.

| Name | What it does |
|---|---|
| `net.on(event, fn)` | `fn(data)` runs when the server sends `event` to this player. |
| `net.emit(event, data)` | Sends an event to the handlers the resource opened on the server with `net.on`. One JSON value of 3 968 bytes at most. |
| `ui.send(data)` | Sends one JSON value to the page of the resource, 64 KiB at most. |
| `ui.on(name, fn)` | `fn(data, answer)` runs when the page calls `name`. `answer(value)` answers the page, once; what `fn` returns answers too. |
| `ui.focus(keys, pointer)` | Says what the page takes from the player: the keyboard, the pointer, or neither. The page may give the focus to a field before that, up to three seconds: the first keys then reach it. |
| `state.global(key)`, `state.player(id, key)`, `state.entity(net, key)` | Reads the copy of the shared state that the server sent this player. An entity is named by its net id. `state.globals()`, `state.ofPlayer(id)` and `state.ofEntity(net)` give every key of one place. A client script reads and never sets; it hears `stateChanged(scope, id, key, value)` when a value it may read changes. |
| `hud.hide(...)`, `hud.show(...)` | Hides widgets of the HUD that KIWI6 draws, for a resource that draws its own: `hud.hide("weapon", "health")` for some, `hud.hide()` for all of them. `hud.show` gives them back, some or all. The names: `health`, `armour`, `stamina`, `voice`, `vehicle`, `weapon`, `compass`, `notifications`, `prompts`, `network`, `hint`. What a resource hid shows again when it stops. |
| `money.mine()`, `money.get(account)`, `money.accounts()`, `money.format(amount)` | The accounts of the player, as the server told them last, on a server that keeps money: every balance by account, one of them, the accounts in the order of the server, and an amount written with the decimals and the symbol of the server. A client script reads and never changes them; it hears `moneyChanged(account, balance, change)` for each account whose balance changes, `change` nil the first time. See [Money](server/MONEY.md). |
| `map.route(x, y, z)` | Where the host offers it: leads the player to this point, which shows on the map and the minimap with the look of the one that players set. `map.route()` ends it. The point of the player is left as it is, and the route ends with the resource. When several resources ask, the last one has its way, and the one before gets it back. The game shows no point more than 16 000 m from the centre of the map. A place beyond 1 000 000 m, or one that is not three numbers, changes nothing and writes a warning. |
| `on`, `emit`, `exports`, `wait`, `spawn`, `setTimeout`, `setInterval`, `clearTimer`, `json`, `time`, `log`, `print` | As on the server, between the client scripts of this player. |

- `resourceStart` and `resourceStop` come as on the server. After a restart of the resource the
  client stops the old scripts, fetches what changed and starts the new ones.
- `print` and `log` write in `scripts.log`, beside `host.log` on the computer of the player: the
  time, the weight, the name of the resource and the text, addresses hidden. The player can open
  that file and hand it over. `log.error` and the errors of the scripts go to the log of the
  server too. Of a pack, the server hears what failed and no line: see
  [below](#what-a-client-with-packs-tells-by-itself).
- Nothing of the server is there: no `players`, `chat`, `db`, `store`, `http`, `convar` or
  commands. What a client script needs from the server, it asks with an event, and the server
  script checks who asks.
- A client script is not trusted by the server. Whatever it sends is checked by the server
  script that hears it, as if the player had typed it.
- A script or a page that fails writes a line on the client and one in the log of the server,
  with the client id, the resource and the line, cut at 512 characters: 8 at once for each
  player, then one a second. The resources never hear these lines.
- A page that calls a name always gets an answer or the notice that nothing answers: the
  resource does not run, has no handler of that name, or 64 calls wait already.

### When the client scripts start again

The client scripts and the pages of a resource can start from nothing while their player is still
there: a new release of KIWI6 comes in without closing the game, or the client starts a script again
that went over its limits. The player keeps their place, their character and their session. The
resource hears neither `playerJoined` nor `resourceReceived`, which many resources use to welcome a
player. It hears `resourceRestarted` instead, with the player, the name of the resource and the
version of its files. A release that comes in is a short cut of the connection too: `playerAway`,
then `playerBack`, come before.

Show there again what the player saw, and nothing else:

```lua
local counts = {}

local function show(player)
    net.emit(player, "counter:value", { n = 1, args = { counts[player] or 0 } })
end

on("resourceReceived", function(player, name)
    if name == resource.name then
        counts[player] = 0 -- a visit begins
        show(player)
    end
end)

on("resourceRestarted", function(player, name)
    if name == resource.name then
        show(player) -- the visit goes on
    end
end)
```

- A release comes in on its own during a visit only when every resource with client scripts or a
  page listens to `resourceRestarted`. Otherwise it is ready and waits: it comes in once the player
  leaves the server, or when they ask for it in the menu, which tells them that what the server
  shows starts over.
- The shared state (`state`) comes back by itself. A script that shows only what it reads there, or
  what it asks from the server at its start, needs an empty handler: it says that somebody looked.
- `update_in_game = true` in the table `[scripts]` of `server.toml` allows it whatever the resources
  listen to.
- The event is an answer to what a client says. A resource hears it a few times at once from one
  player, then once a second at most. Give nothing there that a player has once, a reward or a
  welcome.
- A client of a release before this one says nothing, and never changes in an open game.

### What a client with packs tells by itself

A client that runs packs sends two events of its own, in the envelope of the packs. No script of a
pack can send them. A resource with a `ui/index.html` that is no pack has the first one too, as `call`,
when its page loses messages.

| Event | Its values |
|---|---|
| `kiwi6:fault` | The pack, what failed, and the first 200 characters of the error. What failed is `load` (the pack could not start), `call` (one of its functions ended in an error, or its page read too late and lost a message: told once a minute for each pack), `step` (a step went over a limit and is lost) or `rest` (it lost too many, or all the packs hold too much memory together and it is the heaviest: it stops for a moment before it starts again). |
| `kiwi6:arrival` | The times of the arrival that the resource of `game.arrival` gives, once it is over: a table of milliseconds, each one since the player asked to join. The time that one step took is the difference with the one before. `connected`, `pages` (every page is ready), `covered` (the game shows its loading picture) and `world` (the player sees the place, or the way there failed). A moment that did not come is left out. |

```lua
net.on("kiwi6:fault", function(player, data)
    if type(data) ~= "table" or type(data.args) ~= "table" then
        return
    end
    log.warn("pack of player " .. player .. ": " .. json.encode(data.args))
end, { per_s = 2, burst = 10 })
```

### Functions of the host

The program that runs the client scripts may offer functions of its own: what it draws, and
what it knows of the game. Each has a name of one to three words joined by dots. A test client
or another host may offer fewer, so a script looks for a name before it calls it:

```lua
if map and map.route then
    map.route(call.x, call.y, call.z)
end
```

- A function that answers pauses the task that calls it until the host answers, as `db` does on
  the server. What the host refuses is an error in the script.
- A function that answers nothing returns at once.
- The arguments are JSON values, 64 KiB at most together. The calls of one resource that wait
  for an answer are bounded as its requests are on the server.
- No function of the host takes the place of a name in the tables above.
- What the scripts of a resource asked of the host ends when they end: the host is told.

These names of ported resources work as they are: `RegisterNetEvent`, `AddEventHandler`,
`TriggerServerEvent`, `TriggerEvent`, `onClientResourceStart`, `onClientResourceStop`,
`onResourceStart`, `onResourceStop`, `SendNUIMessage`, `RegisterNUICallback`, `SetNuiFocus`,
`Wait`, `CreateThread`, `SetTimeout`, `Citizen.Wait`, `Citizen.CreateThread`,
`Citizen.SetTimeout`, `GetCurrentResourceName`.

## Events of players

A resource and the clients of the players talk through named events. `net.on` opens a name: from
then on its handler runs each time a client sends that event, with the id of the player and the
value the client sent. `net.emit` and `net.broadcast` send an event the other way, to the scripts
that run in the clients.

```lua
net.on("shop:buy", function(player, data)
    if type(data) ~= "table" or type(data.item) ~= "string" then
        return
    end
    net.emit(player, "shop:bought", { item = data.item })
    net.broadcast("shop:news", players.name(player) .. " bought " .. data.item)
end)
```

- A name has 1 to 64 letters, digits, `_`, `.`, `:`, `-` or `/`.
- The value is anything JSON can carry: 16 KiB at most once encoded from a resource, 3 968
  bytes from a client. What a client sends is not to be trusted: check its shape before using
  it, as above.
- Only the handlers of `net.on` hear the players. A handler of `on` never does, so a player cannot
  forge an event that resources send to each other, and `emit` cannot pass for a player.
- Each player may send 64 events at once, then 32 a second. The server drops the rest and counts
  them in the metric `mp_resource_events_total`, under the result `limited`. The hits between
  players have a budget of their own, 60 at once, then 30 a second: a fight does not hold back the
  other events of a player, nor they the fight.
- The client goes slower than that by itself: 20 messages at once, then 15 a second, all its
  scripts together. The others wait for their turn, a few hundred at most: a script that keeps
  sending more is heard later and later, then loses some. Send what changed, a few times a second.
  With `control_per_s` at 40 in the table `[limits]` of the server, the client sends 30 a second.
- A resource may hold one event to less, for each player apart:
  `net.on("shop:buy", fn, { per_s = 2, burst = 5 })` lets 5 through at once, then 2 a second.
  `per_s` is above 0 and at most 1 000, and may be a fraction: 0.1 is one every ten seconds.
  `burst` is a whole number from 1 to 1 000; without it, a second of events. The rest is dropped
  before `fn` runs, counted in `mp_script_events_limited_total`, and reported in the log once a
  minute at most for one player. A value out of bounds is an error where `net.on` is called. The
  limit holds for every handler of that name in the resource; the last one given wins.
- Events travel with the capability `events-v1`. A client without it gets no event and may send
  none.

## Names in vehicles

The client writes the name of each player over its head, as far as a name is read and never through a wall. The players
in a vehicle have theirs too, one over the other, while it goes slowly: above 40 km/h the names fade, and only the voice
of who talks is shown.

- The replicated variable `names.aboard_kmh` changes that speed, in whole kilometres an hour: `0` for no name in a
  vehicle, and a large number such as `999` for names at any speed. It may change while players are there. A moderator
  who looks through `players.observe` or `players.fly` reads every name, whatever the speed.
- `players.client(id).capabilities["names-aboard-v1"]` is true for a player whose game does this: a resource that draws
  labels of its own over vehicles keeps them for the others.

```toml
# server.toml
[[convar]]
name = "names.aboard_kmh"
value = "60"
scope = "replicated"
```

## Hits between players

By default no player can hurt another. A server that wants its players to fight decides the hits
in a resource, and says so with a variable that the clients receive:

```toml
# server.toml
[[convar]]
name = "game.hits"
value = "server"
scope = "published"
```

The game of the player that hits then applies nothing to the character of the other. Its client
asks the server with `kiwi6:hit`, an event that no script of a client can send. A resource answers
with `staff:hurt` to the player that is hit: its game takes the health, which may kill its
character, and plays the reaction. Without a resource that answers, no hit ever lands. Any other
value, or none, and nothing changes: the variable may be set and unset while players are there.

```lua
net.on("kiwi6:hit", function(shooter, hit)
    if type(hit) ~= "table" or type(hit.net) ~= "number" or type(hit.damage) ~= "number" then
        return
    end
    local target = entities.byNet(hit.net, players.bucket(shooter))
    local entity = target and entities.get(target)
    local victim = entity and entity.player
    local metres = victim and victim ~= shooter and players.distance(shooter, victim)
    if not metres or metres > 150 then
        return
    end
    hit.from = shooter
    hit.net = entities.get(players.entity(shooter)).net
    hit.damage = math.clamp(hit.damage, 0, 100)
    net.emit(victim, "staff:hurt", hit)
end)
```

| Field | What it holds |
|---|---|
| `net` | In `kiwi6:hit`, the net id of the character that is hit. In `staff:hurt`, the one of the character that hit. |
| `from` | In `staff:hurt`, the id of the player that hit. |
| `kind` | `bullet`, `melee`, `push`, `vehicle`, `explosion` or `other`. |
| `damage` | The health it takes: a whole number, 10 000 at most. A push takes none, any other hit at least 1. See [the scale](#the-scale-of-the-damage). |
| `raw` | What the game of the player that hits counted, where `damage` is less: see [the blows that put down](#the-blows-that-put-down). Only in `kiwi6:hit`, and left out otherwise. |
| `weapon` | The number the game gives the weapon, as eight hexadecimal digits. |
| `mounted` | `true` for a shot or a blast of a weapon of the vehicle the player rides: `weapon` is then that of the vehicle. Left out otherwise. |
| `bone` | The part of the body, as the game numbers it, from 0 to 65535: 21030 is the head. It numbers the same [bones](#characters-the-server-holds) as those of `attach_player`, `props.attach` and, in a client script, `ped.attach`. Left out when the client does not know. |
| `at`, `impulse` | Where the hit landed, and the speed it gives the character: `{ x, y, z }`, in metres and in metres a second. |
| `ragdoll` | Whether the blow puts the character down. Only for a `melee` hit that takes health. |
| `detail` | Words for the client that is hit: hand them back as they came. They let it leave out a hit that it was told twice, or that comes more than 3 seconds late. |

- A hit is a claim of the game of one player, never a proof. The resource checks the place of both
  players, the pace, and what the weapon may take, and it alone answers: a client reads
  `staff:hurt` from the server, never from another player.
- The server looks at each hit first. What no game does (a shot of the dead, a weapon that nobody
  gave, a victim out of reach, more damage than the weapon takes) is told as `ruleBroken`, and never
  comes here where `[protection]` blocks it: see
  [PROTECTION.md](server/PROTECTION.md#the-hits-that-no-game-does). Its limits are wide: yours
  may be closer.
- A player may ask 30 times a second. A shot that hits several players counts once for each.
- A hit is judged with the place of the players a moment ago (see above): leave some room on the
  distances.
- `playerDied` follows when the health runs out. The resource that let the last hit through knows
  who made it.
- The players nearby see a fight as it goes: each blow with the hands, the feet, a blade or the butt of
  a weapon is shown on the character that gives it, as soon as it begins. These movements take no health,
  and the scripts hear of the hits alone.
- The body of a player starts when `staff:hurt` takes health from it with the `kind` `melee` or
  `bullet`: on the screen of that player as on those of the others. A player who stands still makes the
  movement of the game with the whole body, and has it back at once on a push of the stick or with the
  fists up. One who walks or guards goes on meanwhile. It lasts a second at most, and a second and a half
  when blows follow each other. It does not start while a menu is open, in a scene, in a seat, in an
  animation of a resource, in the air, on the ground or dead, nor while the player runs, strikes, aims,
  shoots or reloads. The shots of a burst have it start twice a second at most. A server that moves its
  players by itself in a fight turns it off with a second variable, written like the first:
  `game.recoil` with the value `off`. It holds from the next blow or shot on.

### The scale of the damage

A character enters the world with 200 of health. The game takes more or less from a body by its
model, and by chance. The client puts that right before it asks, so that a hit is worth the same
whoever is hit:

- Each gun has one strength, what a bullet takes from a chest up close: from 14 to 120, and up to 300
  for all the pellets of a shotgun. It takes less from afar.
  [Hits](systems/hits.md#the-strength-of-each-gun) lists them all.
- An arm or a leg takes six sevenths of it.
- A bullet in the head is told as 200, a whole life. So is one that finishes the body when the game
  does not say where it hit.
- Now and then the game makes a shot critical, by chance, and that shot may finish the body at once.
  It is told as any other shot of the same gun.
- An explosion, a vehicle and flames are told as the game takes them, and so is a blow that leaves the
  body on its feet. A critical blow with a blade or a club is told as 100, and as 200 in the head or when
  it finishes the body. No hit is told above 1 000.
- A weapon that only stuns is told as the health it took, 200 at most, and as 1 when it took none.

These numbers are what the game of the shooter says. The resource has the last word: the `100` of
the example bounds a bullet in the head too. Raise that bound for `bone == 21030` to let a shot in
the head kill at once.

### The blows that put down

The game has blows of its own for somebody who does not fight back, or who lies on the ground, and counts up to
200 for one: a whole life. What shows a player in the game of another never fights back, so that two punches could
kill. The server tells the fall and the health apart:

- With empty hands, a blow for which the game counts 25 or more has `damage` at 23, the most that a plain punch took
  when we measured them.
- With a gun in the hand, `damage` is 70 at most: what a plain blow with the butt takes, whichever gun it is.
- Where the number is made smaller, `ragdoll` is `true`: the character falls, and gets up by itself a moment later.
  `raw` then holds what the game counted. A resource that has a scale of its own reads `hit.raw or hit.damage`.
- A blade or a club takes what the game counts.
- The rules of [PROTECTION.md](server/PROTECTION.md#the-hits-that-no-game-does) look at what the game counted,
  before any of this.
- Nothing is taken twice: a hit still takes the `damage` of the `staff:hurt` that your resource sends, once, and the
  fall takes nothing more.

It is so for the players of every version, and for those who come through the gateway. A server that wants the
number of the game in `damage`, as it was before, sets the variable `game.knockout` to `whole`. It holds from the
next blow on.

### A server that holds the health itself

A game that leaves the hurts out keeps its health. A server may keep its own count of the health
of each player, and show that count to the others, with one more variable:

```toml
# server.toml
[[convar]]
name = "anticheat.server_health"
value = "1"
```

It works only where the server decides the hits (`game.hits` above) and the `health` rule
blocks (`PROTECTION.md` of the server). There are two ways to have it: `health = "block"` in
`[protection]`, which needs no variable, or this variable with `health = "correct"` in
`[world.validation.rules]`: that rule alone is not enough. The server reads what the resources send to
a player and counts it:

| Event | What the server counts |
|---|---|
| `staff:hurt` | The health it holds for that player drops by `damage`. A hurt that the client leaves out does not count: one it cannot read, one whose `detail` is too old or was told twice, one sent while the player is moved, protected, or unheard, as in its pause menu. A hurt sent to everybody at once does not count either, nor one for a player who stands still with an older client. |
| `players.heal`, `players.revive` | The game of that player may rise to that health for 10 seconds. Nothing else is to be sent. |
| `staff:heal` | `{ health = n }`: the game of that player may rise to `n` for 10 seconds. Send it before the client script gives the health, to one player or to everybody. |
| `staff:control` | A protection keeps every hurt out until it ends, a travel while the server expects it (5 seconds, or 9 with `on_foot = true`) and for 10 seconds after. |

```lua
net.emit(patient, "staff:heal", { health = 200 })
```

A heal that no resource told is taken back, so every resource that gives health says so. A
resource orders no hurt for a player that its own client script makes invincible: the server
cannot see that. When a game still tells more health than the server holds after 4 seconds, the
resources hear `ruleBroken` with the rule `health`, once a second at most. Nothing is sanctioned
and nothing is added to the score of the player: the resource decides.

### A server that decides who gets up

The game of a player decides when its dead character gets up, and may do it by itself a few seconds
after the death. A server may decide in its place, with one more variable:

```toml
# server.toml
[[convar]]
name = "anticheat.server_revive"
value = "1"
```

It is off unless written, and needs none of the settings above. A player who died (`playerDied`)
then stays dead and on the ground, for everybody, until something of the server brings it back. Its
game is told to keep it down. When the game has it stand all the same, nobody sees it: its hits and
the vehicle it drives count for nothing, and `playerRevived` does not come. After 1.5 seconds the log
says so and the resources hear `playerReviveRefused`.

| What brings a dead player back | Until when |
|---|---|
| `players.revive(id, health)` | At once: the call allows the return and gives it |
| `players.expectRevive(id, ms)` | `ms` milliseconds later: 10 000 by default, 60 000 at most |
| `staff:heal` with a `health` above 0, to that player or to everybody | 10 seconds later |
| `staff:control` with another character (`dress` with a `model`) | 10 seconds later |
| A move or a landing that the server expects (`players.expectMove`, `players.expectArrival`, `staff:control` with `travel`), when the game has its player stand there | While it is expected: within 8 m of the landing, or more than 8 m from the body |
| A connection that was cut, and comes back with the player alive | Its first state |
| Nothing for 30 minutes | From then on |

```lua
-- A medic brings a player back where it lies.
registerCommand("revive", function(medic, args)
    local patient = tonumber(args[1]) or 0
    if players.expectRevive(patient, 10000) then
        net.emit(patient, "ambulance:revive", { n = 0, args = {} })  -- its pack calls health.revive()
    end
end)
```

Each of them allows one return: the next death needs its own. A heal or another character only counts
for a player who is already dead; `players.expectRevive` also covers a death within its time. Say it
before the game is asked to bring the player back, and before anything that raises it: a respawn at
a hospital, a seat in an ambulance, another character that a client script puts on. A move alone is
not enough: a game that keeps its player on the ground does so wherever the body goes, and lets it up
by itself as soon as the return is allowed. `down(id, false)` allows nothing: it only ends what
`down` asked.

A player who leaves and comes back is not held, nor is anybody when the server starts again: a
resource that remembers its dead keeps them down with `down`. A role with `anticheat.exempt` gets
up as its game likes. A client too old to know the order stands on its own screen only. Where the
server decides the hits, it is hurt again as well, three times at most.

### Giving a life

`players.heal(id, health)` and `players.revive(id, health)` give a life in one call: the server expects
it, then the game of the player gives it to its character. No resource of the player is needed, and
the same call works whatever the server protects.

```lua
local function care(patient, health)
    local ok, why = players.heal(patient, health)
    if why == "dead" then
        ok, why = players.revive(patient, health)
    end
    if why == "unsupported" then
        -- An older client: the server expects this life already, and its pack gives it.
        net.emit(patient, "medic:care", { n = 1, args = { health } })
    end
    return ok, why
end

registerCommand("care", function(medic, args)
    print(care(tonumber(args[1]) or 0, 150))
end)
```

| Answer | When |
|---|---|
| `true` | The life is on its way: the game has 8 seconds to hear it, and 10 to show it. |
| `false`, `"dead"` | `players.heal` of a dead player. Nothing changes: `players.revive` brings it back. |
| `false`, `"alive"` | `players.revive` of a living player. |
| `false`, `"away"` | The connection of the player is lost for now. Ask again when it is back (`playerBack`). |
| `false`, `"unsupported"` | A client older than the function, or a player of a gateway. The server expects the life all the same, for ten seconds: a pack gives it, with `health.set` or `health.revive`. |
| `false`, `"no such player"` | Nobody has the id. |

- A health that is no number from 1 to 1 000 raises an error. The character never has more than it can
  have: `players.heal(id, 1000)` gives it all of it.
- A resource that raises a player by an event of its own, without either function, says it with
  `players.expectRevive` before: the server cannot tell its event from the one of a cheat.
- `true` says that the order left, not that the game took it: `players.health(id)` shows it a moment
  later, and `playerRevived` comes for a return.
- A game may use the ten seconds to rise to that health by itself, and no higher. A game that is
  paused has as much time once it goes on.
- A player that `down` keeps on the ground stays there: `down(id, false)` lets it up. One that a client
  script keeps there with `health.hold` gets up with `players.revive`, whatever the health it is given.

### Explosions

A server may show the explosions of its players to each other: `[explosions]` in `server.toml`, off by
default (see [EXPLOSIONS.md](server/EXPLOSIONS.md)). Before anybody sees one, every resource hears
`player_explosion` and may refuse it:

```lua
local MARKET = { x = 120, y = -40, radius = 60 }

on("player_explosion", function(id, blast)
    local dx, dy = blast.x - MARKET.x, blast.y - MARKET.y
    if dx * dx + dy * dy < MARKET.radius * MARKET.radius then
        return false  -- the others see nothing
    end
end)
```

| Field | What it holds |
|---|---|
| `kind` | What explodes, as the game numbers it: 0 for a grenade, 1 for a sticky bomb, 2 for a bottle of fire, 53 for a flash, and any other that the server lets through, such as 5 for a car that blows up and 38 for a grenade launcher. |
| `x`, `y`, `z` | Where, in metres. |
| `weapon` | The number the game gives the weapon, `nil` when the client does not know it. |

- The answer comes at once. Only `false` refuses, and one is enough. A handler that waits first, or
  fails, refuses nothing.
- When the resources take more than a second to answer, the explosion is over and nobody sees it.
- It is a claim of the game of one player, checked by the server for its kind, its distance and its
  pace. The server tells the resources only what passed.
- This is the sight and the sound alone. What an explosion does to a player comes as a
  [hit](#hits-between-players) of the kind `explosion`, before or after it: a resource that wants no
  damage in a place refuses that hit too. The player who made the explosion sees it whatever is
  answered.

### Robberies of the shops

The shops of the game, their keepers and what is in their tills exist in the game of each player
alone. When a player robs one, its game tells the server once it is over, and every resource hears
`shop_robbed`:

```lua
local STORES = { { name = "Harbour", x = 118.4, y = -42.0 }, { name = "Mill Road", x = -873.1, y = 402.5 } }
local MOST = 400       -- what this server believes of one robbery
local fence = {}       -- until when the fence deals with a player, by identifier

on("shop_robbed", function(player, robbery)
    for _, store in STORES do
        local dx, dy = robbery.x - store.x, robbery.y - store.y
        if dx * dx + dy * dy < 30 * 30 then
            fence[players.identifier(player)] = os.time() + 1800
            local loot = math.min(robbery.amount or 0, MOST)
            log.info(`{players.name(player)} robbed {store.name}: {loot}`)
            return
        end
    end
end)
```

| Field | What it holds |
|---|---|
| `x`, `y`, `z` | Where the keeper stood when the player first threatened it, in metres. |
| `shop` | The sort of shop, from the clothes of its keeper: `convenience`, `liquor`, `fuel`, `general`, `clothes`, `shoes`, `jewellery`, `electronics`, `pawn`, `weapons`, `market`, `thrift`, `crafts`, `cars`, `food`, or `other` when it is not known. |
| `time` | When the server heard of it, in Unix seconds, as `os.time()` gives them. |
| `lasted` | From the first threat to the last sign of the robbery, in seconds. |
| `amount` | How much more money the player carries in its own game, from 1 to 50 000. `nil` when its game showed none: the keeper was held at gunpoint for four seconds at least, and gave nothing that could be seen. |

- It comes when the robbery is over: the player went more than 30 metres away or died, or nothing
  happened for 15 seconds.
- It is a claim of the game of one player, never a proof. The server refuses one more than 60 metres
  from the player, a second one of the same player within a minute, and a second one of the same
  shop, within 25 metres, for three minutes, whoever robs it: with two robbers, the first one told is
  the only one. A changed game can still claim a robbery wherever its player stands. Hold the place
  against your own list, as above, and give no more than what a robbery is worth to you.
- The server has no list of the shops of the game, and the money of `amount` is not on any account of
  the server: it stays in the game of the player. What a player takes from the shelves is not told.
- A shop that a resource made, with a keeper that its client scripts placed, is not one of these: the
  resource knows what happens there.
- The metric `mp_robberies_total` counts them by `result`: `told`, or why one was refused.
- Only a game with the capability `shop-robbery-v1` tells them: look at
  `players.client(id).capabilities["shop-robbery-v1"]`. An older client, a bot and a player of a
  gateway tell none, so do not make a robbery the only way to something.

## Characters the server holds

A resource keeps a player down (`down`), hangs its character on another one (`attach_player`) or
hangs an object on it (`props.attach`). Every game that shows the character shows it so. Each
function answers at once, from what the server last knew, and what a resource asked ends with it.
`down` is `true` when it changed something. `attached_to` gives the player the character hangs on, then
the mode, and `nil` when it hangs on nobody.

```lua
local BAG = "0123456789abcdef"  -- the 16 digits of a held line of sdk/models.csv

-- A player is knocked out for a while: it falls, lies there, and gets up by itself.
local function knockOut(id, seconds)
    if down(id, true) then
        setTimeout(seconds * 1000, function() down(id, false) end)
    end
end

-- A medic takes a player across its shoulders, or puts it down again, with a bag in the hand meanwhile.
local bags = {}
registerCommand("carry", function(medic, args)
    local patient = tonumber(args[1]) or 0
    if attached_to(patient) == medic then
        detach_player(patient)
        return
    end
    local done, why = attach_player(patient, medic, { mode = "carry" })
    if done then
        bags[patient] = props.attach(medic, BAG, "left_hand", { 0.05, 0, 0 })
    else
        chat.send(medic, "Not now: " .. why)
    end
end)
on("player_detached", function(patient)
    if bags[patient] then
        props.detach(bags[patient])
        bags[patient] = nil
    end
end)
```

A player who is down can be carried, and lies again where it is put. A dead one cannot. When a
player dies while `down` holds it, or `down` comes after its death, its character stays where it
fell and is dead for the server until it gets up.

The one who is carried lies across the shoulders with the pose of someone who stands. The pack of its
player gives it the one of a limp body: that pack is the resource `game.arrival` names, with the
licence `characters`.

```lua
-- On the server.
on("player_attached", function(id, _, mode)
    if mode == "carry" then
        net.emit(id, "medic:limp", { n = 1, args = { true } })
    end
end)
on("player_detached", function(id)
    net.emit(id, "medic:limp", { n = 1, args = { false } })
end)
```

```lua
-- In the pack.
local LIMP = "ambient@scenarios@lite@lying@ground@intoxicateddrugunresponsive@male_a@average@base"
net.on("medic:limp", function(limp)
    if limp then
        anim.play(LIMP, "base", { mode = "loop" })
    else
        anim.stop(nil, LIMP, "base")
    end
end)
```

A refusal is `false`, or `nil` for `props.attach`, and one of these reasons. A value that is badly
written, a bone or an angle for one, is an error in the script and changes nothing.

| Function | Reasons |
|---|---|
| `down` | `no such player`, `kept down by another resource`. `false` without a reason: the player already was as asked. |
| `attach_player` | `no such player`, `a player can't be attached to themselves`, `already attached`, `holding someone` (the one to attach holds another), `attached to someone` (the holder is attached itself), `already holding someone`, `not in the same zone` (another bucket, or no character yet), `in a vehicle`, `dead`. |
| `props.attach` | `no such player`, `this player has 8 objects already`, `a resource keeps at most 1024 objects`, `at most 20 objects a second`. `unsupported` with `"both_hands"`, for a player whose game does not raise its arms. |
| `props.load` | `no such car`, `this car has 16 objects already`, `the cars have 512 objects already`, `a resource keeps at most 1024 objects`, `at most 20 objects a second`, `unsupported`. |

| Option | Bounds | Without it |
|---|---|---|
| `mode` of `attach_player` | `"escort"`, `"carry"` or `"custom"` | `"escort"`: at the right of the holder, half a step ahead |
| `bone` | A name, or a number from 0 to 65535, or `"both_hands"` for `props.attach` | The body, for `attach_player`. `props.attach` needs one |
| `offset` | `{ x, y, z }` in metres. For `attach_player`: right, forward and up, 2 at most each. For `props.attach`: along the axes of the bone, 0.5 at most each | The place of the mode, or `{ 0, 0, 0 }` |
| `rotation` | `{ x, y, z }` in degrees around the same axes, -180 to 180 | The one of the mode, or `{ 0, 0, 0 }` |

The names of the bones are `head`, `neck`, `chest`, `pelvis`, `right_hand`, `left_hand`, `right_foot`
and `left_foot`. Any other name is taken as the one the game gives the bone, such as
`SKEL_R_Forearm`: a wrong one is not refused, and the game then finds no such bone. A name has 64
characters at most, and no space. A [hit](#hits-between-players) tells the number of a bone: 21030 is
the head, 22798 the right hand and 34606 the left one. The numbers of other platforms, such as 28422,
57005, 60309 and 18905, name no bone here.

The model of `props.attach` is one of the lines `held`, `objects` or `furniture` of `sdk/models.csv`. The `held` ones
are the things a hand can take: phones, glasses, tools, bags, papers, instruments. `prop.place` lays
them [in the world](#objects-placed-in-the-world) too. The server does not know these lists: it says yes to
any model, and a game that refuses one shows nothing. The points of the hands where things hang are
`PH_R_Hand` and `PH_L_Hand`. When an object does not show, `adapter.log`, beside the game adapter, has a
line `held object: ...` with the reason.

- The two characters have five seconds to come together. After that, more than 10 m between them
  for three seconds ends it, with the reason `apart`.
- `props.detach(number)` is `false` for an object of another resource.
- A game shows an object of 4 m at most on its longest side, and the 16 nearest at a time.
- A `true` says that the server took the order, not that every game shows it: the client of a
  player may be too old, or its game may lack the function.

## Objects placed in the world

A resource stands objects in the world: the furniture of a house, a bag on the ground, whatever the
others may pick up. Every player near one sees it, and the one who presses the action key beside it
is told to the resource.

```lua
local BAG = "0x0123456789ABCDEF"  -- the 16 digits of a line of sdk/models.csv

-- /drop lays a bag at the feet of the player. The first one who presses the key near it takes it.
registerCommand("drop", function(player)
    local x, y, z = players.position(player)
    if not x then return end
    local number, why = prop.place({
        model = BAG,
        x = x, y = y, z = z - 1,  -- the middle of a character is about a metre above the ground
        heading = players.heading(player),
        bucket = players.bucket(player),
        interact = "Take the bag",
        data = { from = players.name(player) },
    })
    if not number then chat.send(player, "Not now: " .. why) end
end)

on("prop_interact", function(player, number, data)
    if prop.remove(number) then
        chat.send(player, "You took the bag of " .. data.from .. ".")
    end
end)
```

Two players may press at the same moment. The second one finds nothing left to take, and
`prop.remove` gives `false`: give something only after a `true`.

| Option | What it is | Without it |
|---|---|---|
| `model` | The 16 hexadecimal digits of a line `objects`, `held` or `furniture` of `sdk/models.csv`, with `0x` or not | An error |
| `x`, `y`, `z` | Where the origin of the model stands, in metres | An error |
| `heading` or `rz`, `rx`, `ry` | How it is turned, in degrees. `heading` and `rz` are the same angle: give one of them | 0 |
| `solid` | `true`: characters and vehicles bump into it | They go through it |
| `frozen` | `false`: the game may push a solid object. Each game then moves its own copy, and the players no longer see it at the same place | It keeps its place |
| `distance` | From how many metres it shows, 1 to 200. The game may stop drawing a small thing sooner | 80 |
| `bucket` | The bucket whose players see it | 0 |
| `only` | The players who see it, a list of 16 ids at most: the games of the others are told nothing of it. In `prop.set`, a list takes the place of the one before, and `false` shows the object to everybody. An empty list shows it to nobody | Everybody sees it |
| `interact` | The words of the prompt, a line of 127 bytes at most. In `prop.set`, `false` takes them away | Nobody can use it |
| `data` | What the resource keeps with the object: a value of 1 024 bytes at most as JSON. It comes with `prop_interact` and `prop.get`, and never leaves the server | `nil` |

`prop.set` changes what its options name and leaves the rest. `prop.get` gives all of them back, with
the number as `id` and both `heading` and `rz`. A value that is badly written is an error in the script
and changes nothing. A refusal is one of these reasons:

| Function | Reasons |
|---|---|
| `prop.place` | `a resource keeps at most 4096 objects`, `the server keeps at most 8192 objects`, `too many at once`: try again a moment later. `no such player`: one of `only` is not on the server |
| `prop.set` | `no such object`, `no such player`, `too many at once` |

- The number of an object is never given again while the server runs. Only the resource that placed
  the object reads it, changes it or takes it away. Two objects of the same model side by side stay two.
- An object goes with its resource, before `resourceStop` runs. Write down what must come back as it
  changes, with `store.set` for one, and place it again at the next start.
- A player is told of an object as it comes near, and finds exactly what is there when it arrives,
  is sent elsewhere, changes bucket or comes back after a lost connection.
- With `only`, a player who leaves is taken off the list, and one who gets that id later sees nothing of the
  object. A player whose connection is lost for a while keeps its place. Only the players of the list can use it:

  ```lua
  -- A parcel that the player and the one who works with it see, and nobody else.
  local parcel = prop.place({
      model = BAG, x = x, y = y, z = z - 1, interact = "Take the parcel", only = { player, mate },
  })
  prop.set(parcel, { only = false })  -- everybody sees it from now on
  ```
- The words show on the prompt of the game, on its action button, keyboard or controller. They are for a
  player on foot, within 2.5 m of the origin of the model, with no page open. The nearest object has
  them. What a pack asks with `hud.prompts` comes before. A pack may also say the words of the objects
  its own way: see `prop.near` in [the client API](CLIENT-API.md).
- `prop_interact` comes once for each press. The server checks it first: the player is alive, on foot, in
  the bucket of the object and within 4 m of it, and the object still has words. It takes four a second
  from one player. What does not pass is dropped, and nobody is told.
- A solid object never appears on the player: it comes once the player is 1.5 m away. Where another
  character or a vehicle stands, it shows at once and becomes solid when there is room.
- The server does not know the lists of models: it says yes to any. A game that refuses one shows
  nothing, and `adapter.log`, beside the game adapter, has a line `placed object: ...` with the reason.
- A player on an older client, or on another client through the gateway, sees no such object and is told
  of none. `players.client(id).capabilities["objects-v1"]` is `true` for the players who see them.

Each limit has its reason:

| Limit | Why |
|---|---|
| 8 192 objects on the server, 4 096 of one resource | The server looks for the objects around each player. Full, with 128 players who walk, that takes about half a millisecond of a tick of 33 ms when the objects are spread over a town, and two and a half when all of them are in one square. Two resources always have room |
| 128 shown to a player, the nearest ones | Each is one more thing for the game to load and draw, beside the characters and the vehicles |
| `distance` of 80 m, 200 at most | A chair further away is a few dots on the screen, and would take the place of a nearer object among the 128 |
| 256 placed or changed at once, then 256 a second | A house is furnished in one go, and a loop without end does not hold the server |
| `data` of 1 024 bytes | It stays in the memory of the server. What is larger goes in the [storage](#storage), and `data` names it |

## Guards, fugitives and other characters

A resource puts characters of the game in the world: the guards of a hideout, a fugitive, a client who waits,
an animal. Every player near one sees it at the same place, doing the same thing. The server says what each one
does, keeps its health, and tells who hurt it and who killed it.

```lua
local GUARD = "0x0123456789ABCDEF"  -- the 16 digits of a line `people` of sdk/models.csv
local RIFLE = 0x12345678            -- the number the game gives the weapon

-- Two guards keep a hideout from everybody but the gang. Whoever kills one is known.
local gang, guards = {}, {}
for post, x in ipairs({ 102.5, 108 }) do
    local id, why = peds.create({ model = GUARD, x = x, y = 240, z = 31, weapon = RIFLE, health = 250 })
    if id then
        guards[id] = post
        peds.guard(id, { radius = 20, except = gang })
    else
        print("no guard: " .. why)
    end
end

on("pedKilled", function(id, player)
    if not guards[id] then return end  -- every resource hears of every character
    guards[id] = nil
    if player then
        chat.broadcast(players.name(player) .. " killed a guard of the hideout.")
    end
    setTimeout(60000, function() peds.remove(id) end)
end)
```

| Option of `peds.create` | What it is | Without it |
|---|---|---|
| `model` | The 16 hexadecimal digits of a line `people` or `animals` of `sdk/models.csv`, with `0x` or not | An error |
| `x`, `y`, `z` | Where it stands, in metres, on the ground or a metre above it | An error |
| `heading` | Which way it looks, in degrees | 0 |
| `bucket` | The bucket whose players see it | 0 |
| `health` | From 1 to 10 000. A shot takes from it what it takes from a player | 100 |
| `weapon` | The number the game gives the weapon it carries, as in `pedKilled` | It has none |
| `accuracy` | How well it shoots, from 0 to 100 | 30 |
| `preset` | The variant of its model, from 1 to 128. 0 is as when left out | The one that the game gives it |
| `harmless` | `true`: what it does to a player takes nothing from that player. The resource counts it itself | It hurts as the game has it |
| `falls` | `true`: a fall takes from its health, nothing up to about 4 metres, all of it from about 12 metres on, a share in between. `pedFell` tells it | No fall hurts it |
| `onHurt` | What it does to a player who hurts it: `"attack"`, `"flee"` or `"nothing"` | It attacks when it has a weapon, and flees without one |

| Order | What it does |
|---|---|
| `peds.stay(id)` | It stands where it is |
| `peds.go(id, { x, y, z, run })` | It goes there on foot, along the paths of the game. With `run = true`, it runs |
| `peds.follow(id, player)` | It stays beside that player, and runs when it is far behind |
| `peds.guard(id, { x, y, z, radius, attack, except })` | It keeps to that place, or where it is without one. It attacks the players who come within `radius` metres, from 1 to 500 (15), but for those of the list `except`, 64 at most, then goes back. It gives up a player once it is twice `radius` from its place, and 60 m at least. With `attack = false` it only stands there |
| `peds.attack(id, player)` | It goes for that player and fights him, with its weapon or its hands, until he is dead |
| `peds.flee(id, player)` | It runs away from that player, until he is 200 m off |
| `peds.drive(id, { model, x, y, z, speed })` | It drives there in a vehicle of that model, which appears around it, at `speed` metres a second from 1 to 60 (15), along the roads. Told something else, it gets out, and the vehicle goes away 15 s later |

A new order takes the place of the one before. `pedDone` says that it came to its end: the character then
stands where that left it. `peds.get` gives `id`, `resource`, `model`, `preset`, `x`, `y`, `z`, `heading`,
`bucket`, `weapon`, `harmless`, `health`, `dead` and `does`, the name of its order. Once it is in the world it
also has `entity`, its id for `entities`, `target`, the player it follows, fights or flees, and `holder`, the
player whose game moves it.

A value that is badly written is an error in the script and changes nothing. A refusal is one of these reasons:

| Function | Reasons |
|---|---|
| `peds.create` | `a resource keeps at most 128 characters`, `the server keeps at most 256 characters`, `too many at once`: try again a moment later |
| The orders | `no such character` (or one of another resource), `it is dead`, `no such player`, `too many at once` |
| `peds.kill`, `peds.remove` | `no such character`. `peds.kill` also `it is dead` |

The first time a resource has no room for one more character, the log of the server says so too.

- The game of a player near it moves a character: the one of the player it fights, else the nearest. When that
  player leaves or goes far, the game of another one takes it over where it is. With nobody within 150 m
  (`handover_distance_m` of `[world]`) it waits there, still. One game moves 16 at most: with more of them around
  a single player, the others stand still. So do those of a game that is paused.
- The health is the one of the server. A hit of a player on a character is a claim of its game: the server takes
  1 000 points a hit at most, 30 hits a second, from 600 m for a shot, a blast or a fire, 20 m for a blow, and for a
  vehicle 50 m and what the two go in a second. The dead neither shoot nor strike. Nothing else hurts a character:
  no passer-by, no other character, and no fall unless it was made with `falls = true`. The lines `weapons` and
  `damage` of `[protection]` stop what [no game does](server/PROTECTION.md#the-hits-that-no-game-does), as
  between players: where `damage` says `block` or `kick`, a hit counts from 330 m, 12 m and 40 m at most, and on top
  10 m and what the two go in a second.
- With `falls = true` the server reads the fall in what the game that moves the character says of it: how high it was,
  how fast it went down and where it lies. The speed is read just before the ground, so `metres` is a little less than
  it fell. Deep water takes nothing from it, nor does what carries it down, or a slope that it goes on down as it lands.
  One that lives goes on with its order.
- A dead one lies there for five minutes, or until `peds.remove`. It takes no more orders.
- A character rides in the vehicle of its own `peds.drive`, alone. It gets into no other one.
- With `harmless` the character attacks as the others see it, and the resource decides what that takes: how near
  it has to be, how much, and how often. See the dog below.
- A game that is older, or lacks a function that this needs, shows none of them, and its player cannot hurt one.
  Such a player may be attacked all the same: the others see it, and it takes nothing from him.
  `players.client(id).capabilities["people-v1"]` tells who sees them.
- The server does not know the lists of models and weapons: it says yes to any. A game that does not know a model
  gives the character back: it stays without a `holder`, and the other games show a plain man.
- They go with their resource, before `resourceStop` runs. Their numbers are never given again while the server
  runs. These characters are not those of `peds.place`, in the client scripts, which one player alone sees.

A dog whose bites the resource counts, 8 points each, every second and a half, from 2 m. `staff:hurt` takes health
on a server where `game.hits` is `server`: see [Hits between players](#hits-between-players).

```lua
local function setDogOn(player)
    local x, y, z = players.position(player)
    local dog, why = peds.create({
        model = "0x0123456789ABCDEF", x = x + 12, y = y, z = z, harmless = true, onHurt = "attack",
    })
    if not dog then return print("no dog: " .. why) end
    peds.attack(dog, player)
    local timer
    timer = setInterval(1500, function()
        local it, x, y, z = peds.get(dog), players.position(player)
        if not it or it.dead or not x then return clearTimer(timer) end
        local metres = math.sqrt((it.x - x) ^ 2 + (it.y - y) ^ 2 + (it.z - z) ^ 2)
        if it.does == "attack" and metres <= 2 then
            local net_id = entities.get(it.entity).net
            net.emit(player, "staff:hurt", { net = net_id, kind = "melee", damage = 8, weapon = "00000000" })
        end
    end)
end
```

## Lights and fireworks

`light.set` puts a light in the world, and everybody around sees it: a sign, a stage, a runway, the
headlights of a wreck. It belongs to the resource, by its name, and goes with it.

```lua
light.set("sign", { x = 120.5, y = -340, z = 28, colour = "#ff3060", intensity = 2, range = 12 })
-- Turned to a place, it lights what it meets there.
light.set("stage", { x = 90, y = -300, z = 40, towards = { x = 100, y = -310, z = 25 }, width = 25 })
light.clear("sign")
```

| Option | What it is |
|---|---|
| `x`, `y`, `z` | Where it is, in metres |
| `colour` | `"#rrggbb"`, `{r, g, b}` from 0 to 255, or `white`, `black`, `red`, `green`, `blue`, `yellow`, `orange`, `purple`, `pink`. White without it. `color` works too |
| `intensity` | How strong it is, 0.01 to 10. 1, the usual one, is a lamp in a room |
| `range` | How far it goes: 0.5 to 50 m, 8 without it. Turned to somewhere: 1 to 100 m, 30 without it |
| `towards`, or `heading` and `pitch` | Where it is turned to: a place, or a direction in degrees, 0 to the north and 90 to the west, with 90 straight up |
| `width` | How wide the beam is, 5 to 90 degrees, 30 without it |
| `bucket` | The [bucket](#functions) it is for, 0 without it |

`world.firework` fires one. It goes up, bursts and falls in three seconds or so. A show is a list of them:

```lua
-- The new year, over the bay.
local COLOURS = { "#ff4040", "#40a0ff", "#ffd040", "#60ff80", "#ff60d0" }
local SHAPES = { "ball", "ring", "willow" }
registerCommand("newyear", function()
    chat.broadcast("Happy new year!")
    for shot = 1, 60 do
        world.firework({
            x = -40 + math.random(-60, 60), y = 210 + math.random(-60, 60), z = 3,
            height = math.random(50, 120), size = math.random(12, 30),
            colour = COLOURS[math.random(#COLOURS)], fade = "#ffffff", shape = SHAPES[math.random(#SHAPES)],
        })
        wait(shot > 50 and 200 or 700)
    end
end, true)
```

| Option | What it is |
|---|---|
| `x`, `y`, `z` | Where it leaves the ground |
| `height` | How high above that it bursts, 20 to 200 m, 60 without it |
| `size` | How far its sparks go, 5 to 40 m, 18 without it |
| `colour`, `fade` | Its colour, and the one it ends in |
| `shape` | `"ball"`, `"ring"` or `"willow"`, whose sparks hang and fall |
| `quiet` | `true` for one without a sound |
| `bucket` | The bucket it is for |

Each function gives `true`, or `false` and why: the name of the option that is wrong, `id`, `options`,
`no such light`, `too many lights` or `too often`. An option that is wrong changes nothing.
`light.list()` gives the names of the lights of this resource.

- The nearest 16 lights are drawn, and they fade out over the last metres before 150 m. A light has no shadow: a round
  one goes through a wall. One that is turned to somewhere is a round light where its beam meets the world: the beam
  itself is not seen in the air.
- The sparks are drawn over the picture, up to a kilometre away. What hides the middle of a firework hides all of it,
  the player and the vehicle it is in too. They wait while the menu of KIWI6 is open or a page has the pointer. Its
  lights and its sound do not, and a page without the pointer, as a HUD, changes nothing. It hurts nobody and breaks
  nothing.
- A player on a client from before 0.1.2 sees the lights and no firework:
  `players.client(id).capabilities["fireworks-v1"]` says who has them. One on another client, through the gateway, sees
  none of it.
  `light.set` of a client script is another thing: a lamp for one player, on the screen of that player alone. It
  says why it is refused in the same words.

## Areas on the map

`area.set` colours a round area on the map of every player, on the large one and on the small one, with a name: a
quarter that a gang holds, the place of an event, a zone that is closed. It belongs to the resource, by its own name for
it, and goes with it.

```lua
local QUARTERS = {
    docks = { name = "Docks", x = 120, y = -340, radius = 180 },
    market = { name = "Market", x = 900, y = 210, radius = 120.5 },
}

local function show(id, colour)
    local at = QUARTERS[id]
    return area.set(id, { name = at.name, x = at.x, y = at.y, radius = at.radius, colour = colour })
end

for id in QUARTERS do show(id, "white") end

registerCommand("claim", function(player, args)
    if not QUARTERS[args[1]] then return chat.send(player, "No such quarter.") end
    local done, why = show(args[1], args[2])
    if not done then chat.send(player, "No: " .. why) end
end)
```

| Option | What it is |
|---|---|
| `x`, `y` | Its middle, in metres |
| `radius` | How far it goes around, 10 to 3 000 m |
| `colour` | `white`, `red`, `orange`, `gold`, `yellow`, `green`, `blue`, `purple`, `pink` or `grey`: those of the map of the game, and no other. White without it. `color` works too |
| `name` | What the map calls it, 64 bytes at most, one line |
| `bucket` | The [bucket](#functions) it is for, 0 without it |

- `area.set` again under the same name changes it. `area.clear("docks")` takes it away, and `area.clear()` all those of
  this resource. `area.list()` gives the names that this resource gave them.
- Each function gives `true`, or `false` and why: the name of the option that is wrong, `id`, `options`,
  `no such area`, `too many areas` or `too often`. An option that is wrong changes nothing.
- A bucket has 32 areas at most, all the resources together. A player hears of them once a second at most.
- It is a drawing: whether a player stands in it is for the resource to say, with `players.position(id)`.
- A game that draws them has the capability `map-areas-v1`. A player on an older client, or on another client through
  the gateway, sees none: `players.client(id).capabilities["map-areas-v1"]` says which one has them.
- **Not seen in a game yet**: how the game draws them, and where it writes the name.

## Calm streets

`calm.set` makes a circle of the world calmer: in it, each game puts fewer vehicles and people of its own in the
streets, down to none. A place for a party, the block around a robbery, the square of a market. The zone belongs to
the resource, by its own name for it, and goes with it. Those of the [configuration](server/ENVIRONMENT.md#calm-zones)
stay beside.

```lua
-- The square is kept for a party: no vehicles of the game, and few of its people.
registerCommand("party", function(_, args)
    if args[1] == "end" then return calm.clear("party") end
    calm.set("party", { x = 120, y = -340, radius = 120, traffic = 0, people = 0.2 })
end, true)

-- The block is calm for ten minutes after the alarm.
registerCommand("robbed", function()
    calm.set("robbery", { x = 900, y = 210, radius = 80, traffic = 0, people = 0.5 })
    setTimeout(10 * 60 * 1000, function() calm.clear("robbery") end)
end, true)
```

| Option | What it is |
|---|---|
| `x`, `y` | Its middle, in metres |
| `radius` | How far it goes around, 10 to 3 000 m. The streets fill again over the 25 m that follow |
| `traffic` | The vehicles of the game that stay, from `0`, none, to `1`, as many as elsewhere |
| `people` | The same for its people on foot. One of the two may be left out, and does not change then |

- `calm.set` again under the same name changes the zone. `calm.clear("party")` takes it away, and `calm.clear()` all
  those of this resource. `calm.list()` gives the names that this resource gave them.
- Each function gives `true`, or `false` and why: the name of the option that is wrong, `id`, `options`,
  `no such zone`, `too many zones` or `too often`. An option that is wrong changes nothing.
- The calmest one counts where two zones meet, and never more than the shares of the whole world.
- At `0` the street is the same for everybody: it only has what the server and the players put in it. Between `0` and
  `1` there are fewer vehicles and people, but each player still has their own: two players do not see the same ones.
- What the street of a player already holds goes away once that player does not see it. Nobody vanishes in front of
  them, and a square that they watch takes longer to empty. The vehicles and the characters of the resources and of the
  players always stay.
- A zone counts in every [bucket](#functions). A player on a client from before calm zones, or on another client
  through the gateway, keeps their streets as they were.

## Armour

A resource gives a player armour: its character puts a vest on, and the hurts of the player take the
points of that armour before its health.

```lua
registerCommand("vest", function(player)
    local worn, why = players.setArmour(player, 100)
    chat.send(player, worn and "Your vest is on." or "No vest: " .. why)
end)

registerCommand("armour", function(player)
    chat.send(player, "Armour: " .. (players.armour(player) or 0))
end)
```

- `players.setArmour(id, points)` goes from 0 to 1 000, and `nil` takes the vest off. The usual vest
  holds 150: once it is on, the points above are gone. `{ item = "63eebfa8" }` as a third value names
  the piece of clothing, by its eight hexadecimal digits; without it, the usual one for that body.
- It answers `true`, or `false` and why: `no such player`, or `this game has no armour` for a game that
  cannot. The points protect from the moment they are given, also while the character cannot put the
  vest on, in a vehicle or while it changes clothes.
- The armour takes the bullets, the blows and the explosions, except on the head. Any other hurt takes
  the health alone.
- A resource that decides the [hits](#hits-between-players) orders the whole `damage` and counts no
  armour itself: the game of the player that is hit takes the armour first, and the health what is left
  of the hurt. A server that holds the health counts it the same way.
- `players.armour(id)` follows what the game says is left. The points outlive a death. They end with the
  session of the player, or with the resource that last gave them.
- The vest of an outfit, or one the player finds in the game, protects from no other player.

A client script reads the same points with `armour.get()`: what is left, and the most the clothes of the
player can hold. `armour` is `nil` in a game that cannot.

## Stamina

A resource has the breath of a player go faster and come back slower for a time, after a drink or a wound, or the
other way round.

```lua
registerCommand("drink", function(player)
    local tired, why = players.setStamina(player, { left = 0.3, drain = 2, recover = 0.5, seconds = 120 })
    if not tired then
        chat.send(player, "It does nothing to you: " .. why)
    end
end)

registerCommand("coffee", function(player)
    players.setStamina(player, nil)
end)
```

- `drain` is how fast the breath goes, and `recover` how fast it comes back: 1 as its own, 2 twice as fast, 0 not at
  all, 5 at the most. One that is left out is 1.
- `left` is what the player has left at once, from 0 to 1 of the most that its character can have. It is given once,
  and the breath then goes on from there. Without it, nothing changes at that moment.
- `seconds` is how long that lasts, a day at most. Without it, it lasts until another call. `nil` in the place of the
  table ends it, and the character tires as its own again.
- It answers `true`, or `false` and why: `no such player`, or `unsupported` for a game without the capability
  `player-stamina-v1`. Such a player tires as before. A value out of its range is an error of the script.
- `players.stamina(id)` reads `drain`, `recover` and the `seconds` left, or `nil` for a player who tires as its own.
  The last call counts, whichever resource made it. It ends with its time, with the session of the player, or with
  the resource that made it. It outlives a death.
- Nobody else sees it, and it makes nobody run faster: no rule of the server counts it.
- **Not seen in a game yet**: a breath that goes and comes back as the server says.

A client script reads the breath itself with `stamina.get()`: what is left, and the most.

## The police of the game

The police of the game goes after the players that break its laws. [`[police]`](server/POLICE.md) in
`server.toml` says how far for everybody, and a resource goes on from there for one player.

```lua
on("wanted_changed", function(player, level, before)
    if level > before then chat.send(player, "The police wants you: " .. level .. " of 6.") end
end)

on("ped_killed", function(player, victim)
    local _, granted = wanted.set(player, math.min(6, (wanted.get(player) or 0) + 1))
    log.info(player, "killed", victim.model, "with", victim.weapon or "?", "stars", granted)
end)

registerCommand("pardon", function(player)
    local done, why = wanted.clear(player)
    chat.send(player, done and "The police forgets you." or "Not now: " .. why)
end)
```

- `wanted.set(id, level)` gives a level once, from 0 to 6, and the game goes on from there: its officers may
  raise it, and it falls when the player gets away. It answers `true` and the level given, which is never above
  the `max_wanted` of the server. A level that is no whole number from 0 to 6 is an error.
- `wanted.clear(id)` takes the stars away, as `wanted.set(id, 0)` does. The police leaves the player alone for nine
  seconds, so that the officers who are still there do not bring the stars back.
- `world.set_cops(id, false)` has the police of the game leave a player alone: a player on duty, a scene, an
  event. It lasts until the resource says `true`, stops, or the player leaves. A player that two resources keep
  out of it is out of it until both are done.
- `false` comes with a reason: `no such player`; `unsupported` for a game that is too old, or that comes through
  the compatibility gateway; `off` when the settings of the server leave no star, or no officer, to give back;
  `kept off by another resource`.
- `wanted.get(id)` is the last level that the game of the player said, or `nil` and why. A level that was just
  given is there a second or two later: `wanted_changed` tells it. Two levels given to one player within eight
  seconds are done one after the other, and only the last one counts: the game loads again what is around the
  player each time.
- `ped_killed` is about the people that the game of that player makes by itself, its officers and its animals
  included, within 100 metres of it. The games look for them only while a resource listens. The characters of a
  resource, and the players, are not among them. Where the games share the people of their streets, no game
  declares the ones that a player kills there: the server tells them itself, once each, whoever walks them, within
  the same bounds. `model` and `weapon` are written with 16 and 8 hexadecimal digits.
  Each is told once, when the game calls it dead: an officer who was shot may lie there for a while with some life
  left, and nothing is told of him until then.

**These events, and `wanted.get`, are the word of the game of the player.** The server bounds them, a level by
`max_wanted`, an arrest by a chase it heard of less than a minute before, a victim by its distance, and all of them
by their number, but it sees none of it. A modified game may keep silent about a star, or invent a victim. Let
them change the scene: a chase, a message, a call to the players of the police. Do not give anything of value for
them alone.

A client script reads the level of its own player with `wanted.get()`. `wanted` is `nil` in a game that cannot.

## Weapons out of the hand

The others see the weapons that a player carries on its back and at its belt, as its own game shows them:
four at most. No resource has to ask for it. One may hide those of a player, such as an officer in plain
clothes:

```lua
registerCommand("plainclothes", function(player)
    players.hideHolstered(player, true)
end)

registerCommand("uniform", function(player)
    players.hideHolstered(player, false)
end)
```

- The others see the change at the next word of the player's game, a moment later. The weapon in the hand
  is always seen.
- The weapons stay hidden while one resource at least asks it: `false` takes back what this resource asked,
  and nothing else. All of it ends with the resource, and when the player leaves the server. A connection
  that is lost and comes back changes nothing.
- It answers `true`, or `false` and `no such player`.
- On a server that says `inventory_weapons = true` in `[game_rules]`, the others only see the weapons of
  `players.setWeapons`. On any server, a weapon that the game does not have is left out. One that the player
  has no more is gone at once, and the others are shown new ones twice a second at most.
- `holstered = false`, in the `[weapons]` table of `server.toml`, hides those of everybody.

An older client neither says what its player carries nor shows it for the others: the weapon in the hand is
all there is, as before.

Only firearms are seen out of the hand: two long guns on the back, one across the other, and one handgun, in the
holster of an outfit that has one. Blades, tools and grenades are not, for the game shows none on a body. Up to 32
weapons are shown at a time, on the players within 100 m and those of the nearest ones first. A player in a vehicle
is seen without them.

## What a game says of its player

The game of a player says which weapon is in its hand, whether its character can be seen, and who made the car that
it drives. `players.weapon`, `players.visible` and `players.carOrigin` read it, with nothing to set. The other
players see the weapon, and hear nothing of the rest.

```lua
-- The weapons that each player had in its hand, by the digits that a hit names them with, and when it had them last.
local held = {}
setInterval(250, function()
    for _, id in players.list() do
        local weapon = players.weapon(id)
        if weapon then
            held[id] = held[id] or {}
            held[id][string.format("%08x", weapon)] = time.ms()
        end
    end
end)
on("playerLeft", function(id) held[id] = nil end)

-- A shot with a weapon that was not in the hand for two seconds: the game of this player contradicts itself.
net.on("kiwi6:hit", function(shooter, hit)
    local had = held[shooter]
    if not had or type(hit) ~= "table" or hit.kind ~= "bullet" or hit.mounted then return end
    local last = had[tostring(hit.weapon)]
    if not last or time.ms() - last > 2000 then
        log.warn(players.name(shooter) .. " shoots with " .. tostring(hit.weapon) .. ", which is not in its hand")
    end
end)

on("player_shared_car", function(id, origin, model)
    if origin == "game" then
        log.warn(string.format("%s drives a car that a script brought it: %08x", players.name(id), model))
    end
end)
```

**What it is worth.** The program of the player says all of it, and a modified one says what it likes. An answer that
looks right proves nothing, and one that looks wrong tells your team whom to look at: do not ban for it alone.

- **The weapon** is the one in the hand, whoever gave it, a few tenths of a second ago. The shots that the server sees
  come from the same program: they can contradict the weapon, as in the example, and never confirm it. Compare the
  bullets alone: what is thrown or explodes lands seconds after it left the hand, and a weapon of a vehicle
  (`mounted`) is in no hand. A server that gives the weapons itself has better: with `players.setWeapons`, it notices a
  weapon that no resource gave, and may refuse its hits. See [PROTECTION.md](server/PROTECTION.md).
- **The character** that the others see is their own copy: a player who hides its character in its own game hides
  nothing from them. So `false` does not mean that nobody sees the player. It means that something meddles with that
  game, for two seconds without a break. `true` comes back at once. What hides a character for a good reason never
  gives `false`: a change of character or of its look, a moderator who observes, a vehicle, a player who aims, a camera
  that stands too close. The answer is `nil` and `not known` meanwhile.
- **The car** is looked at once, when the player goes to it. `server` is a vehicle of this server, that `players.car`
  names. `game` is one that a script made: of the game, or of another mod of the player. A car that its script let go
  of before that counts as one of the street. A client script may have the player get out, with `seat.leave()`.

An older client says the weapon alone: the two others give `nil` and `not known`, but for a vehicle of the server.

**Not seen in a game yet**: what the game answers for a character that another mod hides, and for the cars of its own
calls and missions.

## Vehicles that nobody holds

The game of one player holds a vehicle of the server: it makes its body, and the others show what that
player drives. One that no game holds stands there all the same for every player around: a vehicle that a
resource created and gave to nobody, and one whose player left the server or took another one.

```lua
local parked
spawn(function()
    -- The model by the last 8 digits of its key. Each game sets the vehicle down on the ground there.
    parked = entities.create("vehicle", 0x2349C98F, -1205.4, 310.2, 14.6, { heading = 90, health = 800 })
    if parked then car_set_fuel(parked, 0.4) end
end)
on("resourceStop", function()
    if parked then entities.remove(parked) end
end)
```

- Each game around makes it from what the server knows of it: its last place, its parts and its paint, its
  plate, its version, what is broken on it, its health, its tank and its lock. A motorcycle rests on its stand. A
  damaged one looks damaged, and a wreck, a `health` of 2, does not start until somebody repairs it. One that no player ever had
  comes with the parts, the paint and the plate that the first game around drew for it: the server keeps
  those, and every player sees the same vehicle.
- The first player who gets in has it from then on: it drives, and `players.car` and `entities.get` follow.
  When two get in at once, the server keeps the first, and the game of the other makes its player get out. It
  takes the licence `vehicles`, and nobody gets in after `car_lock(id, true)`.
- Once a player has left it, it stands there for everybody again, for `abandoned_s` seconds (`[cars]` of
  `server.toml`, 180 when the line is left out). One that a resource had made for a player, with the order
  `create`, stays as long as that player is on the server. One that no player ever had stays until the resource
  removes it, or stops.
- The one of a player whose line is cut stands there for everybody too once the others see that player no more, some
  fifteen seconds after its last word. It has it again when it comes back, unless somebody else took it meanwhile.
- It is the games that show it no more after that: the entity stays, with its last place, until
  `entities.remove`. Another order `create` brings it out again.
- A game makes the 24 nearest, 200 m from its player at most, and keeps them up to 300 m. They count among
  the cars that `[cars]` shares out.

A game does it with the capability `vehicle-free-v1`, on a server whose `game.mode` is `freeroam`. A player
with any other client sees such a vehicle only while somebody drives it.

Nobody has said the paint and the plate of one that no player drove yet: each game draws its own. The first game
that draws it tells the server, with `vehicle-drawn-v1`, and every player then sees that one.

## Tuned and worn vehicles

`car_tune` says how a vehicle of the server runs, for whoever drives it, and `car_engine` whether its engine starts:

```lua
-- How worn a vehicle is, from 0, new, to 1. Your resource counts the kilometres, the hits and the repairs.
local function wear(car, much)
    car_engine(car, much < 1) -- a ruined one does not start
    return car_tune(car, {
        power = 1 - 0.5 * much, -- half of its own at the end
        top = -40 * much,       -- and 40 percent less speed
        brakes = 1 - 0.6 * much,
        pull = 0.3 * much,      -- its steering pulls to the right
    })
end

registerCommand("wear", function(player, args)
    local seat, much = players.car(player), tonumber(args[1])
    if not seat or not seat.driver or not much then
        return chat.send(player, "At the wheel: /wear, and from 0 to 100.")
    end
    local _, why = wear(seat.object, math.clamp(much, 0, 100) / 100)
    chat.send(player, if why then "Not all of it: " .. why else "Worn.")
end)

registerCommand("service", function(player)
    local seat = players.car(player)
    if not seat or not seat.driver then return end
    car_repair(seat.object)
    car_tune(seat.object)
    car_engine(seat.object, true)
end)
```

| Number | From | To | Left out |
| --- | --- | --- | --- |
| `power`, how hard its engine pulls | 0.4 times its own | 1.5 times | 1 |
| `top`, its top speed | -60, for 60 percent less | 25, for 25 percent more | 0 |
| `grip`, how well its tyres hold | 0.4 times its own | 1.5 times | 1 |
| `brakes`, how hard they hold | 0.3 times its own | 1.3 times | 1 |
| `pull`, to which side its steering pulls while it rolls | -1, to the left | 1, to the right | 0 |

- Each call says all five: what is left out is as the vehicle was made. The end of the resource that tuned it last gives
  it its own again. A number out of these bounds, or another name in the table, is an error.
- The game of the driver does it while the player has the wheel, and it wins over `car.tune` of a client script. It
  takes the capability `vehicle-tune-v1`, `vehicle-wear-v1` too for less power, less speed and other brakes, and
  `vehicle-pull-v1` for `pull`. A game does the part of it that it knows, and drives the rest as the vehicle was made.
- `true, "unsupported"` says that the game of its driver does not do all of it. The tune is kept: the next driver whose
  game can has it whole.
- The rule of the [protection](server/PROTECTION.md) for the speed goes up by as much as `power`, `top` and `grip`
  do, for whoever sits in the vehicle. It never goes down: nobody is at fault with a worn one that rolls down a hill.
- `car_engine(id, false)` is for a flat battery, a breakdown or a bill to pay. The engine stops at once, the vehicle
  rolls on until it stands, and no key starts it. It ends with `true`, with the vehicle, or with the resource that said
  it last. An empty [tank](#tanks) keeps an engine off as well, whatever is said here.
- Every KIWI6 game keeps the engine off, those of before too. A client that comes by a gateway to another network only
  knows an empty tank: `car_engine` answers `true, "unsupported"` for a vehicle that has none.

**Not seen in a game yet**: less power, less speed, other brakes and a steering that pulls. Until then a game offers
the first three only on trial, under the name `wear`, and the last one under `pull`: see
[Functions on trial](CLIENT-API.md#functions-on-trial). The engine that is kept off is the one of an
empty tank, which games have shown.

## Parts that break

A vehicle can come out broken, and be put right one part at a time:

```lua
-- A wreck for the garage. Its body has 400 left of 1 000.
local wreck
spawn(function()
    wreck = entities.create("vehicle", 0x2349C98F, -1205.4, 310.2, 14.6, { heading = 90, health = 400 })
    if wreck then car_break(wreck, { tyres = { 0, 1 }, doors = { 0 }, windows = { 0, 1 } }) end
end)

local kinds = { tyre = "tyres", door = "doors", window = "windows" }
registerCommand("mend", function(player, args)
    local kind, number = kinds[args[1]], tonumber(args[2])
    if not wreck or not kind or not number then
        return chat.send(player, "/mend tyre 0, /mend door 0 or /mend window 0")
    end
    local done, why = car_mend(wreck, { [kind] = { number } })
    chat.send(player, if done then "Put right." else "Not now: " .. why)
end)

registerCommand("bodywork", function()
    if wreck then car_mend(wreck, { body = true }) end
end)
```

| Name | Numbers |
| --- | --- |
| `windows` | 0 to 7, the windscreen and the rear one among them |
| `doors` | 0 to 5, the bonnet and the boot among them |
| `tyres` | 0 to 7 |
| `body` | `true`, for `car_mend` alone: its dents, its engine and its `health` |

- The numbers are those of `car_props(id).broken`. Which one is which goes by the model: break one, and look. One that
  the model does not have changes nothing. Another name in the table, or a number out of these bounds, is an error.
- With nobody at the wheel both always answer `true`: the server keeps what is broken, and every player around sees it,
  those with a game of before too, some three seconds later there. Call `car_break` right after `entities.create`: the
  vehicle comes out broken.
- With a driver, his game does it and tells the others. It takes the capability `vehicle-break-v1`, and the answer is
  `false, "unsupported"` without it: ask him to get out.
- One that a player of an older game parked is mended for the others, and as it was for him, until another player takes
  it.
- The game repairs a whole vehicle and nothing less. For one part it does that, and breaks at once all that was broken
  beside it. So the dents go and the engine is as new with any part, and `health` stays what the body had. The
  [protection](server/PROTECTION.md) knows it: nobody is at fault for an engine that came back.
- A wreck stays one, whatever is put right on it, until `body = true` or `car_repair`.
- An order `create` makes the vehicle in the game of one player: break it once he has it, after `player_car`.

**Not seen in a game yet**: the parts of a vehicle that a player holds, broken and put right one by one. The ones of the
vehicles that nobody holds are broken and put right as those of a driver are for the others, which games have shown.

## Vehicles of the streets

The traffic is the one of each game: the vehicle that stands before one player is in no other game. `car_adopt` makes it
one of the server, where it stands and as it is. Every player sees it from then on, and a resource does with it all that
it does with its own:

```lua
-- The mechanic works on the vehicle that he stands by, whoever left it there.
registerCommand("service", function(player)
    local car, why = car_adopt(player, { reach = 4, empty = true })
    if not car then return chat.send(player, "No vehicle to work on: " .. why) end
    local like = car_props(car)
    car_mend(car, { tyres = like.broken.tyres, body = true })
    chat.send(player, "Done, plate " .. (like.plate or "unknown") .. ".")
end)
```

- It takes the vehicle of the streets that the player drives, or else the nearest one within `reach` metres of him: 5
  when it is left out, 15 at most.
- With `empty = true` the people of the game who sit in it get out first, and walk away. Without it, one with somebody
  inside is refused. One with a player inside is refused in both cases, unless he is the one who drives it.
- The task pauses until the game of the player answered: about a second, up to ten more while people get out. Call it
  in a command, in an event or in a `spawn`, as `entities.create`.
- The vehicle does not move and does not blink for that player: his game keeps its body. The others see it two or three
  seconds later. It is then as one that [nobody holds](#vehicles-that-nobody-holds): anybody may drive it, and
  `car_lock`, `car_tow`, `car_tune` and `entities.remove` take its id. It goes when the resource stops, unless a player
  had it by then.
- What it is like is what the game of that player says: a declaration, never a proof. Check `car_props(id).model`
  against the models that you pay for. One of a model that the server
  [forbids](server/PROTECTION.md#forbidden-models) is `refused`, and its forbidden parts are left out.
- `nil` comes with one of these words: `no such player`, `nothing there`, `occupied`, `of a player` (another player
  brought that one: ask his game), `busy` (his game looks for one already, or gave one a moment ago: ask again a second
  later), `refused` (it cannot say how that one is), `no answer`, `unsupported`, or the word of `entities.create` when
  the server has no room. A `reach` out of its bounds is an error.
- A game gives one with the capability `vehicle-adopt-v1`. The answer is `unsupported` for a player with any other
  client: he sees the one that another player gave as every vehicle that nobody holds.

**Not seen in a game yet**: a vehicle of the streets that is taken over.

### Cars that stand parked

Each game parks its own cars along the streets as well. The players who are near each other share a part of them, unless
`[cars]` of `server.toml` says `shared_parked = false`:

- The first car that a game shows at a place stands there for all of them, with its parts, its paint and what is broken
  on it. That game keeps the one it has. Each of the others takes its own away, out of the sight of its player when it
  can, and makes that one.
- The first player who gets in has it, as every vehicle that [nobody holds](#vehicles-that-nobody-holds). Your resources
  hear of it then, with `entityCreated`. He may leave it where he wants: it stands there for everybody for
  `abandoned_s` seconds, then the server removes it. One that nobody took goes back to the streets once the players are
  gone.
- `car_adopt` takes one over as any other vehicle of the streets, and it stays as long as your resource wants it to.
- Its plate is another one in each game until somebody gets in or a resource takes it over. The others then see it blink
  once, unless they had that plate.
- A player who has another one within 250 m shares those that stand within 40 m of him, and sees those of the others from
  120 m. The vehicles that the players brought or left come first, and a quarter of `copies` stays free for them.
- A game does it with the capability `vehicle-parked-v1`. A player with any other client keeps the streets of his own
  game, and sees such a car from the moment that somebody drives it.

With `false`, every game parks its own, as before.

## Towing a vehicle

A truck takes another vehicle of the server along, on its bed or behind it by one end. Every player around sees it
there, in the bends too, however far the truck goes:

```lua
-- Where a vehicle stands on this truck, in metres from the middle of the truck. Each model of truck has its own place.
local BED = { x = 0, y = -2.1, z = 0.35 }
local loads = {} -- by truck, the vehicle on it

local function truckOf(player)
    local seat = players.car(player)
    return seat and seat.driver and seat.object
end

registerCommand("load", function(player)
    local truck = truckOf(player)
    if not truck then return chat.send(player, "Take the wheel of a truck first.") end
    local at = entities.get(truck)
    for _, car in entities.near(at.x, at.y, at.z, 15, "vehicle", at.bucket) do
        if car ~= truck and not car_towed_by(car) then
            local done, why = car_tow(car, truck, { offset = BED })
            if done then loads[truck] = car end
            return chat.send(player, if done then "Loaded." else "Not loaded: " .. why)
        end
    end
    chat.send(player, "No vehicle within 15 m.")
end)

registerCommand("unload", function(player)
    local truck = truckOf(player)
    if truck and loads[truck] then car_untow(loads[truck]) end
end)

on("car_untowed", function(car, truck, why)
    if loads[truck] == car then loads[truck] = nil end
end)
```

- `offset` is in metres from the middle of the truck: `x` to its right, `y` ahead and `z` up, 15 at most along each.
  On a bed it is where the middle of the underside of the vehicle stands, however high the vehicle is: one offset does
  for all those that a truck carries. On a hook it is where the truck holds the vehicle, by the underside of the end
  that faces it. That end goes up, and the wheels of the other one stay on the ground.
- `rotation` is in degrees: `{ z = 180 }` loads it the other way round, and has a hook hold its tail.
- While it hangs nobody gets in, not even with `seat.put` of a client script, and nothing meets it: a player walks
  through it. It keeps its place in a bend, on a hook too: it does not swing.
- It hangs on the truck, not on its driver. It stays there when the driver gets out or leaves the server, goes with the
  next one who drives the truck, and follows the truck to another bucket. `entities.get` has it where the truck is.
- `car_untow(id, { x, y, z, heading })` stands it there. Without a place, one from a bed stands on the ground 9 m behind
  its place on it, and one from a hook where it was. Anybody may drive it from then on.
- It comes off by itself when one of the two leaves the world, and the other stays. So it does when somebody sits in it
  all the same, as a player who got in at that very moment, and when `entities.give` gives it to a player: that player
  has it, where it was.
- Both stay as long as it hangs, however long ago their drivers left them. The `abandoned_s` seconds of each begin again
  once it is off.
- `car_tow` again on the same truck gives it another place, and no event follows. Hung on another truck, it comes off
  the first one: `car_untowed`, then `car_towed`.
- `false` comes with one of these words: `no such car`, `same car`, `another bucket`, `occupied` (somebody sits in it),
  `owned` (the game of a player moves it by itself), `chained` (it carries one, or the truck hangs on another), `full`
  (8 on one truck), `too many towed cars` (256), `unsupported`, and `not towed` from `car_untow`. An `offset` left out,
  a number out of its bounds or another name in the table is an error.
- A game shows it with the capability `vehicle-tow-v1`. A player whose game has it not does not see the vehicle while
  it hangs, and sees it again once it is off. `unsupported` says that the driver of the truck would not see it, or
  nobody there when it has no driver. No player of a compatibility gateway sees it.
- Before an order `create` brings such a vehicle out for a player, take it off.

**Not seen in a game yet**: the vehicle on its truck. Until then a game offers it only on trial, under the name `tow`
(see [Functions on trial](CLIENT-API.md#functions-on-trial)), and the answer is `unsupported` without it.

## Crates on a vehicle and in both hands

A resource puts an object on a vehicle of the server, as a crate on the bed of a truck, and in both hands of a player.
Every player around sees it there:

```lua
local CRATE = "60338674346D1BE4" -- the digits of an `objects` line of sdk/models.csv
-- Where the crates stand on this truck, in metres from the middle of the truck. Each model of truck has its own places.
local PLACES = { { x = 0, y = -1.5, z = 0.4 }, { x = 0, y = -2.1, z = 0.4 }, { x = 0, y = -2.7, z = 0.4 } }
local hands = {} -- by player, the crate that it carries
local beds = {}  -- by truck, the crates on it

local function truckBy(player)
    local x, y, z = players.position(player)
    return x and entities.near(x, y, z, 6, "vehicle", players.bucket(player))[1]
end

registerCommand("take", function(player)
    if hands[player] then return chat.send(player, "Your hands are full.") end
    local crate, why = props.attach(player, CRATE, "both_hands")
    if not crate then return chat.send(player, "No crate: " .. why) end
    hands[player] = crate
    local bed = beds[truckBy(player) or 0]
    if bed and #bed > 0 then props.detach(table.remove(bed)) end
end)

registerCommand("put", function(player)
    local truck = truckBy(player)
    if not hands[player] or not truck then return end
    local bed = beds[truck] or {}
    local place = PLACES[#bed + 1]
    if not place then return chat.send(player, "This truck is full.") end
    local crate, why = props.load(truck, CRATE, place)
    if not crate then return chat.send(player, "Not loaded: " .. why) end
    table.insert(bed, crate)
    beds[truck] = bed
    props.detach(hands[player])
    hands[player] = nil
end)

on("playerLeft", function(player) hands[player] = nil end)
on("entityRemoved", function(id) beds[id] = nil end)
```

- `props.load(car, model, offset, rotation)` puts one on a vehicle. `offset` is in metres from the middle of the
  vehicle: `x` to its right, `y` ahead and `z` up, 15 at most along each. Nothing says how high the bed of a truck is:
  try a place, and keep it with the model.
- It stays there whoever drives, when nobody does, and in another bucket too. It goes with the vehicle, with the
  resource that put it there, or with `props.detach`.
- A vehicle has 16 at most, and all of them 512. A game shows the 48 on the nearest vehicles, up to 150 m away, and one
  of 12 m at most on its longest side.
- `props.attach(id, model, "both_hands")` has a player carry one before its chest, and its two arms come up. `offset`
  and `rotation` then start from the middle between the hands of a character that stands: to its right, ahead and up,
  and no further than half a metre from its chest.
- The arms go down for a weapon, a fight, a fall and a seat, and come up again after. The object stays before the
  chest meanwhile: take it off when the player gets in a vehicle, if that is not what you want. The player walks, runs
  and jumps as before.
- These objects go through everything, as those of `props.attach` do: nothing bumps into them, and a player walks
  through a loaded truck bed. To have one lie on the ground, take it off and use
  [`prop.place`](#objects-placed-in-the-world).
- A game shows the first with the capability `vehicle-load-v1`, the second with `props-both-hands-v1`. `unsupported`
  says that no player of the bucket would see it on the vehicle, or that the game of that player does not raise its
  arms. An older game shows nothing on the vehicle. It shows the crate before the chest of another player with the arms
  down, or nothing for a line `furniture`.

**Not seen in a game yet**: an object on a vehicle, and the arms that carry one. Until then a game offers them only on
trial, under the names `load` and `carry` (see [Functions on trial](CLIENT-API.md#functions-on-trial)), and the answer
is `unsupported` without them.

## Parts of the weapons

A server has its own parts for the weapons: an object that hangs on the weapon in the hand, a colour of the
weapon, or both; or a [real part](#real-parts-of-the-weapons) of the weapon. The player and the others see them. A part changes neither the shots, nor the sound, nor the
rounds of the weapon: what one is worth belongs to the resources.

```lua
weapons.addPart("light", {
    label = "Lamp",
    slot = "rail",                              -- one part in each slot: a new one takes the place of the other
    weapons = { "298d4e30" },                   -- left out: any weapon
    model = LAMP,                               -- an `objects` or `held` line of sdk/models.csv
    position = { x = 0.12, y = 0, z = -0.03 },  -- metres, from the point the weapon is held by
    rotation = { x = 0, y = 0, z = 90 },        -- degrees
    open = true,                                -- the player may put it on by itself
})
weapons.addPart("gold", { label = "Gold", slot = "finish", tint = "gold" })

registerCommand("gold", function(player)
    local ok, why = players.fitWeapon(player, "298d4e30", "gold", true)
    if not ok then log.info(why) end
end)

on("player_weapon_part", function(player, weapon, name, on)
    -- Keep it with the weapon, in your own storage.
end)
```

- `weapons.addPart(name, spec)` offers a part, or changes the one of that name. A name and a slot have 1 to
  32 letters, digits, `_` or `-`; without `slot`, the part has one of its own. It needs a `model`, a `tint`,
  or both. A `tint` is the colour of the weapon: a name of `weapons.tints()`, or a number from 0 to 31 for one of
  the first 32 of them. A model that `sdk/models.csv` has as `furniture` alone is never shown on a weapon. A
  position goes to half a metre along each axis. A value out of bounds is an error of
  the script. Otherwise it answers `true`, or `false` and `this name is taken` (by another resource) or
  `a server offers at most 64 parts`.
- `weapons.removePart(name)` offers it no more and takes it off every weapon: only the resource that offers it
  may. All of its parts go when it stops.
- `weapons.parts(weapon)` lists what the resources offer for a weapon, or all of it: `name`, `label`, `slot`,
  `open`, `resource` and `weapons`, `nil` for a part that names none: it goes on any weapon, and a colour alone on
  those that take it.
- `weapons.tints(weapon)` lists the names of the colours that a weapon takes, or all of them without `weapon`. The
  list is empty for a weapon that takes none: the game draws those in one way only. Three kinds of names are in it:
  a colour, matt as `wasabi`, or `wasabi-gloss` and `wasabi-metallic`; a metal, as `gold`; and a pattern, as
  `camo-12`. They are names of this server and the same for every player: a menu shows its own `label`.
- `players.fitWeapon(id, weapon, part, on)` answers `true`, also when it is so already, or `false` and one of
  `no such player`, `no such weapon`, `no such part`, `this weapon does not take it`,
  `this weapon takes no colour`, `this weapon does not take this colour`,
  `this weapon has 6 parts already` and `this player has 48 parts already`. A weapon is named by the eight
  digits that `players.setWeapons` takes. The player need not have it: the parts show once it holds that weapon.
- `players.weaponParts(id, weapon)` gives the names, in the order they were put on, or `nil` and why.
- The parts of a player last until it leaves. Put them back in `playerJoined` from what your resource keeps.
- The others see the parts of the weapon in the hand. The weapons on the back and at the belt have none.
- A client script lets the player put on an `open` part with `weapon.fit`: see the guide of the client scripts.
  The server checks that the part is open and that the weapon is in the hand. `player_weapon_part` tells the
  resources after.

The weapon has its own colour again once the part is off, on the back, and when the player gives it back. A part
with a `model` and a `tint` shows its object on a weapon that takes no colour; a part that is a colour alone is
refused there. Two colours in two slots: the last one put on shows.

An older client shows the weapons without their parts, or without their colours, and its scripts have no
`weapon.fit`.

**Not seen in a game yet**: where a part hangs on each weapon.

### Real parts of the weapons

The game has its own sights, magazines and ends of the barrel. A part with a `piece` is one of them, and goes in place
of the one that the weapon has there:

```lua
weapons.addPart("zoom", { label = "Scope x3", piece = "zoom-3x", open = true })
weapons.addPart("drum", { label = "40 rounds", piece = "mag-40-metal", weapons = { "298d4e30" } })
```

- `weapons.pieces(weapon)` lists the ones that a weapon takes, or all of them without `weapon`: `name`, and `slot`,
  which is `optic`, `magazine` or `muzzle`. They are names of this server and the same for every player.
- A `piece` is a part alone: with a `model`, a `tint` or another `slot` than its own, it is an error of the script.
  An object goes in a part of its own, in another slot. `weapons.parts` gives the name in `piece`.
- `players.fitWeapon` answers `false` and `this weapon does not take this piece` on a weapon that has none of that name.
- The weapon has its own part again once the piece is off, put away, and when the session ends.
- It is the look alone: a magazine of 40 gives no more rounds, a suppressor leaves the sound as it is, and a scope does
  not change how the weapon aims.

The server tells them to every player near, also to one who comes later. **On the weapon of another player they were not
seen in a game yet.** A game that does not have a part yet tries again for a minute. With `parts-off` in `KIWI6_TRIALS` the server has none: `weapons.addPart` answers `false` and
`this server has no pieces: KIWI6_TRIALS says parts-off`, and `weapons.pieces` gives an empty list. A game with that name,
or an older one, shows the weapon as it is, and its scripts do not have the part in their list.

## Ammunition

The game of a player holds its ammunition. A resource asks that game to add some, or to count it, and
hears the answer in `player_ammo`:

```lua
local PISTOL = "362c337e"
local asked = {}

registerCommand("rounds", function(player)
    local turn, why = players.giveAmmo(player, PISTOL, 30)
    if turn then
        asked[turn] = true
    else
        chat.send(player, "No rounds: " .. why)
    end
end)

on("player_ammo", function(player, turn, weapons, why)
    if not asked[turn] then return end
    asked[turn] = nil
    chat.send(player, if weapons then `{weapons[PISTOL]} rounds now.` else "No rounds: " .. why)
end)
```

| Function | What it does |
|---|---|
| `players.giveAmmo(id, weapon, rounds)` | Adds `rounds`, a whole number from 1 to 9 999, to a weapon named by its 8 hexadecimal digits. The weapon then holds 9 999 at most. The number of the request, or `false` and why. |
| `players.readAmmo(id)` | Has the game count the rounds of every weapon of the player. The number of the request, or `false` and why. |
| `players.ammo(id, weapon)` | The rounds that the game said last for this weapon, `nil` when it said nothing of it. Without `weapon`, a table of all of them by weapon. It asks the game nothing. |

- `player_ammo` gives the weapon that `giveAmmo` named, or all those that `readAmmo` counted. A weapon
  without rounds, such as a knife, is not among them.
- `why` is `absent` when the player does not have this weapon, `refused` when its game did not do it, and
  `no answer` when its connection was lost, or after a minute. In that last case the rounds may be there or
  not: nothing gives them a second time by itself. Count them before you give any again.
- The functions answer `false` and `no such player`, `this game does not tell its ammunition` for an older
  client and for a player of a gateway, or `too many requests for this player` beyond 8 that wait. A weapon
  or a number badly written is an error.
- A count is what a game says, never a proof, and no rule of the server watches the rounds. Where they are
  worth something, keep your own count of what you gave.

## What breaks in the town

The town of the game is not the same thing for two players: a post that one breaks still stands for the other.
A resource may hear which one broke, and have it put back:

```lua
world.watchBroken(true)

on("prop_broken", function(player, object)
    log.info(players.name(player) .. " broke " .. object.model)
    setTimeout(5 * 60 * 1000, function() world.mend(object.id) end)
end)
```

- While one resource at least watches, each game looks at the objects within 20 metres of its player, four times
  a second. Without `world.watchBroken(true)` nobody looks at anything.
- `object` is `{ id, model, x, y, z, bucket, player, sure }`: `model` in sixteen hexadecimal digits, and the
  place where the town has it whole, also when a vehicle threw it. `sure` is `true` when the game says that the
  player did it, or the vehicle it drives. With `false` it broke within 8 metres of the player, whoever did it:
  do not fine anybody for that.
- An object is told once, by the first game that says it. When that one is not sure, and the game of the player
  who did it speaks later, the event comes once more, with the same `id`. One that was broken before the
  player came near is not told, unless that player broke it. `world.broken()` lists the last 512,
  and forgets them all when nobody watches any more. `player` is `nil` there for one who left.
- `world.mend(id)` answers `true`, or `false` and `no such object`. Every game of that bucket mends it once its
  player is within 60 metres, for five minutes; one that comes later finds the town as its own game makes it. The
  game is asked to mend the object. When it does not, small things, 12 metres at most, are taken away for a moment
  and made again, but never where a script keeps that model away.
- What a game says is not proof: the server only checks that the object is within 100 metres of the player.

What is only knocked over or pushed is not broken for the game, and neither is a window of a building: it is part of
the building, not an object. Doors and what the scripts place are left out. An older client says nothing and mends
nothing.

**Not seen in a game yet**: which objects the game knows as broken, and which it mends.

## Tanks

A vehicle of the server has a tank once a resource fills it with `car_set_fuel`. It empties as its
driver goes, a full one in 60 km, and `car_fuel_empty` follows when nothing is left. By default an empty
tank stops no engine, and the pumps of the game fill nothing. Three variables change that:

```toml
# server.toml
[[convar]]
name = "fuel_range_km"
value = "60" # the kilometres that a full tank goes, 60 without this; 0: driving empties nothing

[[convar]]
name = "fuel_empty_stops_engine"
value = "1" # an empty tank stops the engine, which does not start again before it is filled

[[convar]]
name = "fuel_from_pumps"
value = "1" # the pumps of the game fill it as well: without this, only a resource does
```

```lua
registerCommand("refuel", function(player)
    local car = players.car(player)
    if not car or not car.driver then return end
    chat.send(player, "It held " .. math.round((car_fuel(car.object) or 0) * 100) .. " %.")
    car_set_fuel(car.object, 1)
end)
```

This tank is the one of the server. It ends with the vehicle, or with the resource that last filled it.
In a game with the capability `vehicle-tank-v1`, the gauge shows it to the driver and to the passengers, and
what a resource puts in shows at once. What the driver puts in at a pump of the game does not count, and the gauge is
back at its level a few seconds later. In any other game the gauge keeps a level of its own.

With `fuel_from_pumps`, a pump of the game fills this tank too, up to a full one. The server takes the
word of the game for it: it sees neither the pump nor where the vehicle stands, and a modified game may
claim fuel it never bought. `car_refuelled` tells each part of it, so that a resource has its driver pay,
or takes it back with `car_set_fuel`:

```lua
on("car_refuelled", function(car, driver, share, before)
    local price = math.floor(share * 80) - math.floor(before * 80)
    if price > 0 and driver and not money.remove(driver, "cash", price, "fuel") then
        car_set_fuel(car, before)
    end
end)
```

## Painting a vehicle

A workshop of a resource paints a vehicle of the server with one call, and everybody who sees the vehicle sees it:

```lua
registerCommand("paint", function(player, args)
    local seat = players.car(player)
    if not seat or seat.driver ~= player then return chat.send(player, "Take the wheel first.") end
    local colour = args[1] or ""
    if #colour ~= 6 or colour:find("%X") then return chat.send(player, "/paint C01F1F") end
    local done, why = car_paint(seat.object, colour)
    if not done then chat.send(player, "Not painted: " .. why) end
end)
```

- The game has no colour of one's own: the vehicle takes the nearest one that the game has. Two colours close to
  each other may come out the same.
- Paint it with its driver at the wheel. The game of the driver tells the others what the vehicle looks like, and
  the garage keeps the colour with it. With nobody at the wheel, each game around paints what it shows: a player who
  comes later than ten seconds after sees the former colour, until somebody who saw the new one drives.
- `unsupported`: the game of the driver cannot paint, and would give the vehicle back to everybody as it was. It is so
  for an older client and for a player of a compatibility gateway. `players.client(id).capabilities["vehicle-paint-v1"]`
  is `true` for a player whose game can.
- A colour that is badly written, or a paint that is none of 1 to 5, is an error of the script. Check what a player
  types, as above.
- A delivered vehicle that waits for its first driver is painted too. A vehicle that a client script put on show with
  `kiwi.parked` is none of the server's and has no number: that script paints it, with `kiwi.paint(slot, "C01F1F")`.

## Doors

The doors of the map are the same in every game, and each has a number: 16 hexadecimal digits. A resource
locks one, says who has a key, or keeps one open. It is so for all the players, in every bucket, those
who come in later included.

```lua
local house = "a6609124a31e7ae0"

local function hand(player)
    if owns(player, house) then doors.key(house, player, true) end
end

doors.lock(house, true)
for _, player in players.list() do hand(player) end -- those who were there before the resource
on("playerJoined", hand)

on("door_moved", function(player, door, open)
    if door == house and open then log.info(players.name(player), "opened the house") end
end)
```

A client script finds the number of a door with `world.doors(5)`: the doors around the player, the
nearest first (see the functions a game offers, in [the client API](CLIENT-API.md)).

- `doors.lock(id, true, options)` shuts the door and holds it. With `{ exit = true }`, the default,
  whoever is inside may leave: inside is where the game counts an interior. With `exit = false` it holds
  them too: a cell, or a door between two rooms. `close_after` is how many seconds the door stays open
  once somebody opened it and nobody is within 2 m any more: 5 by default, 3 600 at most, and 0 for
  never.
- `doors.lock(id, false)` opens the lock, also of a door the game locks itself. The keys then change
  nothing, and count again once it is locked. `nil` gives the door back to the game, and its keys go.
- A player with a key opens and shuts a locked door as any other. It then stands open for everybody, until
  somebody shuts it or `close_after` is over. A key ends with the lock, and when its player leaves: give it
  again at each `playerJoined`, and to everybody as the resource starts.
- `doors.open(id, ratio)` keeps a door where it says, and no player moves it: 0 is shut, 1 and -1 are wide
  open, one way and the other, the same for all the players. One that slides has a single way. Whoever is
  inside still leaves by one that is kept shut: only `doors.lock` with `exit = false` holds them. A door that
  is locked stays shut: the ratio counts once it is unlocked.
- `doors.open` is enough for a door that the game bars by itself, such as the one of a home: it opens, and is barred
  again once you give it back. The games that do it have the capability `map-doors-v2`.
- `doors.ratio(id)` gives two values: what you asked, and how far open the door rests in the game of a player near it,
  once it moves no more. The second one is `nil` until a game said so, for a door that moves by hand, and again after
  each change that you ask. It tells that something keeps a door from moving:

  ```lua
  doors.open(house, 1)
  setTimeout(5000, function()
      local asked, rests = doors.ratio(house)
      if asked == 1 and rests and math.abs(rests) < 0.5 then log.warn("the door did not open") end
  end)
  ```
- These functions are for all the players at once. To hold a door in the game of one player alone, or by its model and
  its place, a client script has `kiwi.door`: see [the client API](CLIENT-API.md).
- A game never shuts a door on somebody who stands in it, player or passer-by: it waits until they are
  out. A door of two leaves is two doors, unless the game keeps one of them still: that one is a piece of
  the wall, and has no number.
- A door belongs to the first resource that locks it or keeps it open, until it gives both back with
  `nil` or stops. What it asked, keys included, holds ten seconds after it stopped: a resource that starts
  again and asks the same moves nothing. Another resource may take the door from the moment it stopped.
- `door_moved` follows for the doors a resource asks something of. A door nobody asks anything of opens in the
  game of whoever pushes it and in those of the players near it, when both have the capability `live-doors-v1`:
  no resource hears of it.
- The server has no map: it learns where a door is from the games that move it, and takes the word of
  one that has a key, or that moves an unlocked door. Whoever leaves without a key is believed only
  within 4 m of where a key last showed the door to be. Until then their own game lets them out all the
  same, and the others still see the door shut.
- In `doors.list()`, `locked`, `exit` and `ratio` are `nil` for what nobody asked, and `keys` are the ids of
  the players. `opened` says whether the door stands open, `nil` for one that is neither locked nor kept
  open and that no player moved yet. `resource` is `nil` for a door whose resource just stopped.

Each function answers `true`, or `false` and why:

| Reason | What happened |
|---|---|
| `a door is 16 hexadecimal digits` | The number is not one of a door |
| `another resource holds this door` | The first resource that asked has it |
| `this resource has no lock on this door` | `doors.key` comes after `doors.lock` |
| `no such player` | Nobody has this id |
| `this game does not follow the doors` | The player has no capability `map-doors-v1`: an older client, a compatibility gateway, or a game that lacks the function |
| `a door has at most 256 keys` | |
| `a resource keeps at most 1024 doors`, `the server keeps at most 2048 doors` | |
| `at most 64 changes a second` | Beyond the 2 048 a resource may make at once |

A player whose game does not follow the doors keeps the doors of its own game: it may walk through one
that is shut for the others, and what it opens is open for itself alone. Check on the server what a
door protects: a lock is for the eyes and the feet of the players, never a proof that somebody is
outside. A game that was tampered with walks through any door, opens an unlocked one from afar, and can
claim to be inside a house with `exit = true` once it stands at a door that a key opened before: with
`exit = false` only a key opens it. Look at `players.position` in `door_moved` before you give anything.

## The mods of the players

A client says which mods it has, and what else is loaded in the game of its player: when the player
enters, then whenever it changes. `[admission.mods]` of the server decides what happens
([MODS.md](server/MODS.md)), and `players.mods(id)` reads all of it from `playerJoined` on:

| Field | What it holds |
|---|---|
| `declared` | `true` when the client says which mods it has. |
| `scanned` | `true` when it said everything that is loaded in its game. `false` for an earlier release, for a player of a gateway, and for the first seconds of a client that still looks. |
| `known` | How many files of known software are loaded there, such as drivers and overlays. The client never names them. |
| `list` | The others, as below: 64 mods and 64 other files at most. |

| Field of a mod or a file | What it holds |
|---|---|
| `name` | The id of a `mod`, or the name of a file, never its folder. |
| `version`, `sha256` | Its version, and the digest of its bytes in 64 hexadecimal digits. Each may be `nil`. |
| `kind` | `mod`, `plugin`, `proxy`, `script`, `unknown` or `part`: the guide of the server tells them apart. |
| `managed` | `true` when the client can keep it off. |
| `server` | What the server did: `accepted`, `watched` (it is not known, and the player plays), `off` (the client keeps it off), `left_on` (it is not accepted and stays on), `refused` (the player leaves for it) or `trial` (the server would have acted, but it is on trial). |

`player_mods(id, came, went)` tells a change, with what came and what went in the same form. A mod whose
fate changed is in both. A `refused` one comes right before the `playerLeft` of the player.

```lua
-- Shows the team what comes into the games, ready to copy into [admission.mods].
on("player_mods", function(id, came)
    for _, file in came do
        if file.server ~= "accepted" then
            local digest = file.sha256 and " sha256:" .. file.sha256 or ""
            local line = players.name(id) .. ": " .. file.name .. digest .. " (" .. file.server .. ")"
            for _, member in players.list() do
                if players.allowed(member, "staff.mods") then
                    chat.send(member, line)
                end
            end
        end
    end
end)
```

This is the word of the client, which a modified one can falsify: a clean list is no proof, and an odd
file is no proof of a cheat either. A player who is refused at the door never entered, and only the log
of the server names its files.

## Who comes in

`player_arriving` asks the resources about each player who proved its key, before the player has a
place or an id. A handler that returns `false` keeps the player out:

```lua
on("player_arriving", function(who)
    if store.get("closed") and not store.get("member:" .. who.identifier) then
        return false, "The town is closed to visitors tonight."
    end
end)
```

| Field of `who` | What it holds |
|---|---|
| `ticket` | The number of this arrival, for `players.keepWaiting` |
| `name`, `identifier` | The display name and the stable identifier, the one of the account for a [linked client](#linked-clients) |
| `former` | What `players.formerIdentifiers` gives |
| `connection`, `connection_reason` | What `players.connection` gives: the id, or `nil` and why there is none |
| `hosted`, `hosted_reason` | What `players.hosted` gives: `true` or `false`, or `nil` and why nobody can tell |
| `network`, `network_reason` | What `players.network` gives: the list of labels, or `nil` and why nobody can tell |
| `machine` | What `players.machine` gives, with the list of `players.machine_keys` in `machine.keys`. `nil` on a server that is older than this |
| `client` | What `players.client` gives |

- `return false, reason` ends the attempt, and `return false, reason, "banned"` tells the client that
  it is a ban. The reason has 200 characters at most, and the player
  [reads it](#what-a-player-who-is-turned-away-reads). Anything else that a handler returns lets the
  player in.
- One refusal is enough, whatever the other handlers say.
- A handler may pause, to read the storage for one. The server waits for 3 seconds at most, from when
  the resources look at the player, unless one of them
  [asks for more](#a-question-that-takes-longer). A handler that fails, or that does not answer in time,
  keeps nobody out: the player comes in, and the log says so when the time ran out. Look again at `playerJoined`
  when nobody may come in by mistake.
- Nobody comes in unasked because a resource restarts. While one starts or stops, or keeps all of them
  busy, no resource looks at anybody: the player waits for 3 seconds, or 20 after a wait in the queue,
  then is told that the server is busy, and may try again. The same goes for a player about whom a
  resource was still asked when it stopped. One who waited in the queue keeps its place meanwhile, and
  is asked about once more.
- A resource that is stopped, or that does not start again because of an error in its files, keeps
  nobody out. The log has the error, and `resources` says which ones run.
- As long as no resource has listened to `player_arriving`, nobody is asked about anybody, and an
  arrival waits for no script. Listen as soon as the resource starts, not after a pause: the server
  lets nobody in before its resources ran.
- Resources are asked about 32 players at once, and the next ones wait for their turn: answer quickly.
  A player whose turn does not come within 5 seconds, or 20 for one who waited in the queue, is told
  that the server is busy, and may try again. A crowd lets nobody in unasked.
- The question comes after the bans and the whitelist of the server, and before the queue. A player who
  waited there for a second or more is asked about again when its place comes.
- A player who comes back in time after a lost connection keeps its place, and nobody is asked.
  `players.connection` and `players.client` then tell of the new connection.
- Nobody is asked either about a player who is still there when its program joins again from the same
  connection, as a gateway does when a game places its player elsewhere.
- To keep out a player who is there, or whose connection is lost for now, end its session as well with
  `players.kick`: the next attempt is asked about. In the second case its place is free once it tried
  to come back, or when its time to do so is over.
- A player whom you ban at the very moment it enters comes in all the same: `playerJoined` tells of it.
- Two attempts of one key come one after the other, and a refused one leaves the player who is already
  there alone.

[Knowing a connection again](server/CONNECTIONS.md) has a whole example: a ban that a new key
does not get around.

### A question that takes longer

A resource that asks another service about a player may need more than 3 seconds.
`players.keepWaiting(ticket, text, seconds)` has the player wait for the answer, and read why in the menu:

```lua
on("player_arriving", function(who)
    players.keepWaiting(who.ticket, "Looking for your file at the town hall...", 15)
    local ok, answer = pcall(http.get, "https://town.example.org/file/" .. who.identifier)
    if ok and answer.status == 404 then
        return false, "The town hall has no file for you yet."
    end
end)
```

- `text` is one line of 200 characters at most. `seconds` goes from 1 to 30, 10 when it is left out: from
  now, the time the resource expects to need. The player comes in as soon as the handlers have answered.
- Call it again to show another text, or for more time. A call never makes the wait shorter, and 30
  seconds after the resources began to look at the player, it comes in as it does after 3 without a call.
- A client that shows no such text, such as an older one, and a player of a gateway wait 6 seconds at
  most, and read nothing: the game of a player of the gateway shows no words before that player is in.
  The player of a console reads them on its screen.
- It gives `true`, or `false` and why: `nobody waits` (the player was answered already, or the ticket is
  not one), `text`, `seconds`, or `too often` past the [limit](#limits) of the actions of one call. It never
  raises an error: a handler that fails lets its player in.
- A player who waits keeps one of the 32 turns. Ask for more time only about those who need it: when a
  crowd arrives, the others wait behind them.

## Announcing a restart

A player whose server stops comes back by itself: the KIWI6 client asks for the server again after
5, 10, 20 and 30 seconds, then every 30 seconds, for 10 minutes. Chance moves each of these waits a
little, so that a full server does not get everybody in the same second. The player may stop it or try at once.
Nobody comes back after leaving, a kick or a ban, nor once the server refuses the player.

`world.announce_restart(seconds, away)` says when that is. The menu of the players counts down to the
restart, and their first try waits until the server is back. It only tells: stop the server as usual when the
time has come.

```lua
-- restart_in 10: the server restarts in ten minutes, and is away for about one.
registerCommand("restart_in", function(source, args)
    local minutes = tonumber(args[1]) or 5
    local told, why = world.announce_restart(minutes * 60, 60)
    if told then
        chat.broadcast("The server restarts in " .. minutes .. " minutes.")
    else
        print("not announced: " .. why)
    end
end, true)
```

| Argument | Bounds |
|---|---|
| `seconds` | A whole number from 0 to 3 600, or `nil` to take the restart back |
| `away` | A whole number from 0 to 300. Left out or 0: the players ask again after five seconds |

| Reason of a `false` | What happened |
|---|---|
| `a whole number of seconds from 0 to 3600` | `seconds` is something else |
| `an absence is a whole number of seconds from 0 to 300` | `away` is something else |
| `no restart of this resource` | `nil`, and the players have none that this resource announced |

- The last announcement replaces the one before, whichever resource made it, and ends when that resource stops.
- A player who comes in later counts down to the same moment.
- An older client ignores it, and so does a player of the gateway: say it in the chat as well. On an older
  server the function is `nil`: `if world.announce_restart then`.
- The operator needs no resource for it: `update in 5` and `handover notice 300`, on the console of the
  server, count down in the menu and say it in the chat, in the language of each player.
- For your resources a player who comes back is one who left: `playerLeft` with `shutdown` at the stop,
  `playerJoined` with a new id afterwards. Keep in your storage what must not be asked again, the chosen
  character for one.
- After `update` or `handover` a KIWI6 player never left: `players.list()` has it when your resource loads, with
  the same id, and `playerBack` says when its game is there. What your resource held in memory is gone, as
  after any start: write it down in `resourceStop`.
- Read the place, the health and the vehicle of that player half a second after `playerBack`, not as your
  resource loads: until then `players.position`, `players.health` and `players.car` may give `nil`.
- The vehicles that players sit in stay: see
  [Vehicles that stay through an update](#vehicles-that-stay-through-an-update). The others go with the program, like
  the characters and the objects that your resource made: make them again as it loads. No other entity ever gets the id
  of one that went.

### Vehicles that stay through an update

After `update` or `handover`, the next program has the vehicles that players sit in, under the same ids: their drivers
go on. One that hangs on such a vehicle with `car_tow` stays too, and so does one that carries it. The resource that had
made them hears `vehicleKept` for each as it starts, and says with `car_keep` which ones it wants:

```lua
local owners = {} -- the vehicles of this garage, each with the identifier of its owner

registerCommand("car", function(player)
    local x, y, z = players.position(player)
    local car = entities.create("vehicle", 0x2349C98F, x + 3, y, z)
    if not car then return end
    owners[car] = players.identifier(player)
    state.setEntity(car, "garage:owner", owners[car], "server")
end)

on("vehicleKept", function(car)
    local owner = state.entity(car, "garage:owner")
    if owner and car_keep(car) then owners[car] = owner end
end)

on("resourceStop", function()
    for car in pairs(owners) do entities.remove(car) end
end)
```

- It has all that your resources had asked of it: its lock, its tank, its tune, its engine, what it hangs on, what is
  broken, how it looks and its values. Ask nothing again, but for its objects of `props.load`.
- One that no resource takes back stays while somebody sits in it, and goes a minute after the last one got out:
  `entityRemoved` says `cleanup`. `cars_kept("garage")` lists those of another resource, for one that replaces it.
- What `resourceStop` asks of a vehicle that stays does nothing to it: the `entities.remove` above takes away the
  others. What it writes in its values is lost: write them as they change.
- As your resource loads, `entities.get` knows them and `entities.list` not yet. `players.car` gives `nil`: `player_car`
  says who sits where as each player comes back.
- An empty vehicle goes with the program, and so does a trailer that the game hooked by itself: the server knows only
  what `car_tow` hung.
- A player of a gateway comes in anew after an update, on foot for the server: what they drove goes after its minute.

### What a player who is turned away reads

The menu of the player says in its language that they were banned or excluded. Under it, it shows the
reason that the server gave, under “Message from the server”. The same words come after a refusal of
`player_arriving`, `players.kick`, and the `kick` and `ban` commands of the console.

```lua
on("player_arriving", function(who)
    local ban = store.get("ban:" .. who.identifier)
    if ban then
        return false, "Banned until " .. os.date("!%d %B, %H:%M UTC", ban.ends) .. ": " .. ban.reason, "banned"
    end
end)
```

- It is one line of plain text, 200 characters at most. HTML shows as it is written, and an address is
  no link. Line breaks and control characters go: put a space between two sentences.
- Write it in the language of your players: nobody translates it. Without a reason, the player only
  reads the sentence of the menu.
- A button beside it copies it as it is: a code that the player gives to your team has its place there.
- After `ban <who> 2h <reason>` of the console, the menu also gives the end of the ban, at the clock of
  the player. A resource writes the end of its own ban in the reason, as above.
- Do not write anything there that the player may not know, such as who reported them.
- A player may hide these messages in the settings of the menu, but never the end of a ban. A client
  that is too old to show them only has the sentence of its menu, and a player of a gateway reads the
  reason in the window of its own client.

## Observing a player

A moderator can watch the character of another player through a camera of its own game. One
resource may ask for it, the one the operator names:

```toml
# server.toml
[[convar]]
name = "kiwi6.observation_resource"
value = "staff"
```

The variable stays on the server: with another `scope`, nobody observes. The server does not
check who asks: the resource checks the right of the moderator (`players.allowed`) first.

```lua
local asked, why = players.observe(moderator, target)
```

`asked` is `true` once the server takes the request, `nil` with a reason otherwise: `not allowed` (the
variable does not name this resource), `no such player`, `a player can't spectate themselves`, or
`spectating` (the target observes, or somebody observes the moderator).
`player_spectate_started` comes when the view is on its screen. `player_spectate_stopped` comes when
the view ends, or within 7 seconds when none opened, 22 for a player who is far away. Meanwhile the
character of the moderator stays where it is and the other players do not see it. The moderator hears who
speaks around the player observed, and nobody hears it, but its radio channel while it holds the radio key:
see [Voice](server/VOICE.md). `players.observe(moderator)` ends the view.

The view stands behind the player observed, or outside and behind the vehicle that it is in. An
aircraft or a boat that is larger than a car is seen from further away, the whole of it in the picture.
The mouse or the right stick turns it, and the wheel of the mouse brings it nearer or takes it away.
Left alone for two and a half seconds, it goes back behind the player and keeps its distance. A wall
in the way brings it nearer, or back behind. The names are read from the camera, those of the people
in the vehicle one above the other. A player who came through the gateway has the camera of its own
game instead: `player_spectate_started` comes when that game is there, or a second and a half after
it was sent there when it does not say.

The target may be anywhere in the bucket. When the game of the moderator has not loaded that place, its
picture goes black, the camera goes there, and the view opens once the city and the target are loaded,
within 15 seconds. From then on the world goes with the target, on foot and in a vehicle. The character
stays where it is, held, and nothing hurts it. At the end the picture is black again until the ground
around the character is loaded, four seconds at most.

**Not seen in a game yet**: the view of a player who is far away. Until then a game goes there only on
trial, under the name `far` (see [Functions on trial](CLIENT-API.md#functions-on-trial)). Without it, and
with a client from before, such a target gives `distant` at once.

During a view, another target takes the place of the one before: call `players.observe` again, without
ending anything first. The first view closes, `player_spectate_stopped` tells of it with the reason
`replaced`, and the next one opens, with its own `player_spectate_started`. For a moment in between,
the moderator is back at its character. The target that is already in view changes nothing, and gives
`true`.

- `nil` and a reason: nothing changed, and the view before goes on.
- `true`, then `player_spectate_stopped` for the new target: the server or the game refused it. The view
  before is over all the same, and the moderator is back at its character. `players.observing` gives
  `nil`: ask for a target again.

The reason of `player_spectate_stopped` is one of these words:

| Reason | What happened |
|---|---|
| `stopped` | The resource ended the view |
| `replaced` | The resource asked for another target, which takes its place |
| `left` | One of the two players left, or its connection was lost |
| `zone` | They are not in the same bucket, or no longer |
| `hidden` | The target may not be seen by the moderator |
| `spectating` | One of the two already observes, or the moderator is being observed |
| `resource` | The variable does not name this resource, or has another scope |
| `changed` | Something else decided who sees the character of the moderator |
| `unsupported` | The game or the client of the moderator cannot observe |
| `in a vehicle`, `not in the world yet`, `busy` | The moderator, or the target, cannot for now. The detail says why, when there is one |
| `timeout` | The game of the moderator did not answer in time |
| `failed` | Its game could not show the view |

When it is the game of the moderator that refused or ended the view, a fourth argument says what
was in the way, so that the resource can tell the moderator what to do:

| Detail | What was in the way | What helps |
|---|---|---|
| `menu` | A menu, a page or the phone of the moderator | Close it |
| `vehicle` | The moderator is in a vehicle | Get out |
| `inside` | The moderator is in an interior | Go outside |
| `down` | Its character is dead or on the ground | Wait until it is up |
| `moving` | Its character moves, falls or climbs | Stand still |
| `busy` | A journey, a garage, an outfit or a script holds its character | Wait until that is over |
| `world` | Its world loads, or its game is paused | Wait a moment |
| `camera` | The game refused the camera, or gave the screen to another one | Try again, then restart the game |
| `old` | Its game or its client lacks what a view needs | Update them |
| `distant` | The target is not loaded in its game, or was not in time, most often because it is too far away | Try again, or go closer |
| `unseen` | Its game cannot show the target for now: dead, in an interior, changing | Try again in a moment |
| `view` | There is no clear place for the camera near the target | Try again in a moment |
| `late` | Its game did not answer in time | Try again |

The detail is `nil` when the server ended the view, with an older client, and for a player whom a
compatibility gateway let in. Keep a sentence for the reason alone, and for a word you do not know:
a later version may add some.

## Flying the camera

A moderator can also fly the camera by itself, to look at a street or a vehicle where no player stands.
It is asked for by the resource that `kiwi6.observation_resource` names, as above, and for a player whose
role allows `staff.fly`:

```toml
# server.toml
[[role]]
name = "moderators"
members = ["key:0000000000000000000000000000000000000000000000000000000000000000"]
allow = ["staff.fly", "command.fly"]
```

```lua
-- /fly goes, /fly again comes back.
registerCommand("fly", function(id)
    local ok, why = players.fly(id, not players.flying(id))
    if not ok then net.emit(id, "staff:told", {n = 1, args = {"No flight: " .. why}}) end
end, true)

on("player_fly_stopped", function(id, reason, detail)
    log.info(players.name(id) or id, "is back:", reason, detail or "")
end)
```

`players.fly(id)` gives `true` once the server takes the request, or `false` with a reason: `not allowed`
(the variable does not name this resource), `no permission`, `no such player`, or `spectating` (another
player of this resource observes this one). `players.fly(id, false)` ends a flight, and nothing else: it
gives `true`, a flight or not. A flight and a view of a player take the place of each other, as two views
do. During a flight `players.observing(id)` is `nil`.

A server that names its moderators in the game keeps them in its own database, and no role knows them. Its
resource checks the rank itself, then, and says so in the call:

```lua
registerCommand("fly", function(id)
    if players.flying(id) then
        players.fly(id, false)
    elseif is_moderator(id) then -- from your database
        players.fly(id, true, {checked = true})
    end
end)
```

With `checked`, nobody asks for `staff.fly`, and a change of the roles leaves the flight alone: end it
with `players.fly(id, false)` when the player loses that rank. The last call says who answers for a flight:
`players.fly(id)` during this one asks for the role, and without it gives `no permission` and changes
nothing. A `checked` that is neither `true` nor `false`, or any other word in its place, is an error. A
server from before 0.1.2 does not read the third value: it asks for the role as well.

| Hand of the moderator | What the camera does |
|---|---|
| The mouse, or the right stick | Looks around |
| The four keys that walk, by their place on the keyboard, or the left stick | Goes where it looks, back and aside |
| The space bar and the left control key, or the right and the left trigger | Goes up and down |
| The wheel | Goes faster or slower, from 1 to 80 metres a second, 12 at first |
| The left shift key, or the press of the left stick | Goes four times as fast while it is held |

- The camera starts behind the character, or from where a view of a player was a moment ago.
- It goes 2 000 metres away from the character at most. The server refuses a place beyond it.
- The character stays where it is, held, and nothing hurts it. The server shows it to nobody meanwhile,
  as for a view. The moderator meets the players around the camera and hears them speak, and nobody hears it,
  but its radio channel while it holds the radio key.
- A menu, a page with the keys or the chat leaves the camera where it is: it goes on afterwards.
- At the end the character is let go once the ground around it is loaded again, within four seconds.
- The server checks the permission when it is asked for, and each time the roles change: one taken back
  ends the flight, with the reason `no permission`, unless the resource said `checked`. The end of the
  resource, a journey, the death of the character or a lost connection ends it too.
- Each flight is in the log of the server with the moderator, how long it lasted and how far it went.

`player_fly_stopped` has the reasons and the details of `player_spectate_stopped`, and `no permission`.
`unsupported` is the answer of a client from before, of a game without what a flight needs, and of a
player whom a compatibility gateway let in: keep `players.observe` for them.

## Storage

Each resource has its own tables and its own values by key, in one SQLite file of the server
(`resources.db` in the data folder, see `[scripts] storage`). A resource cannot read the tables of another.
These functions pause the task until the server answers, like `wait`. An error of the database
is an error in the script: `pcall` catches it.

| Function | What it does |
|---|---|
| `store.get(key, default)` | The value kept under `key`, or `default`. |
| `store.set(key, value)` | Keeps a value: anything `json.encode` accepts. `nil` removes the key. |
| `store.delete(key)` | Removes the key. True when it held a value. |
| `store.keys(prefix)` | The keys that start with `prefix`, in order, 1 000 at most. |
| `db.query(sql, values)` | The rows of a `SELECT`, each one a table by column name. |
| `db.single(sql, values)`, `db.scalar(sql, values)` | The first row, or its first column. |
| `db.execute(sql, values)` | Runs an `INSERT`, `UPDATE` or `DELETE`. Returns the rows changed and the id of the inserted row. |
| `db.transaction({ { sql, values }, ... })` | Runs every statement or none. |
| `db.transactionExactlyOne({ { sql, values }, ... })` | The same, for a debit or a transfer: each statement must change exactly one row. One that changes none, or more than one, is an error, and nothing of the batch stays. |

Values replace the `?` of the statement, in order: `db.query("SELECT * FROM bank_accounts WHERE
owner = ?", { identifier })`. Never build a statement by joining text.

An empty value is `db.NULL`: `db.execute("INSERT INTO bank_notes(owner, note) VALUES (?, ?)",
{ identifier, note or db.NULL })`. A `nil` between two values does the same, but a list of Luau
cannot end with `nil`: the statement would then lack a value, which is an error. In a row that comes
back, an empty column is `nil`.

Tables are named after the resource: the resource `bank` owns the tables that start with
`bank_` (a `-` in the name becomes `_`). A resource creates and changes its tables in its
manifest, never from a script. The server applies each migration once, in order, before the
first request of the resource, and keeps a copy of the file before it does:

```toml
[[migration]]
id = 1
name = "accounts"
sql = ["CREATE TABLE bank_accounts(owner TEXT PRIMARY KEY, cents INTEGER NOT NULL) STRICT"]

[[migration]]
id = 2
name = "account names"
sql = ["ALTER TABLE bank_accounts ADD COLUMN label TEXT"]
```

An applied migration never changes: add a new one with the next id. To use storage, a resource
name starts with a lowercase letter and has at most 31 lowercase letters, digits, `-` and `_`.
An export cannot wait, so it cannot call these functions: read what it needs beforehand.

### Files

A resource also has a folder for whole files, among the data of the server: `resources.files/<resource>`,
next to `resources.db`. It survives restarts and updates of the resource, and no other resource reaches it.
These functions pause the task too, and an error of the disk or a bound that is reached is an error in the
script.

| Function | What it does |
|---|---|
| `data.read(path)` | The text of the file, `nil` when there is none. A file that is no text is an error. |
| `data.read(path, "buffer")` | Its bytes, whatever they are, in a `buffer` of Luau. |
| `data.write(path, value)` | Writes the file, text or a `buffer`, in the place of the one before. Its folders are made. A server that stops in the middle leaves the file before, never half of one. |
| `data.list(prefix)` | The paths that start with `prefix`, all of them without it, in order. |
| `data.exists(path)` | Whether there is a file. |
| `data.remove(path)` | Erases it. True when there was one. |
| `data.rename(from, to)` | Gives it another path, in the place of the file that has it. True when there was one. |

A path is `folder/file.txt`: letters without accents, digits, `_`, `-` and `.`, 96 bytes at most. It never
leaves the folder of the resource, no part of it starts or ends with a dot, and the names that a system
keeps for itself, such as `con` or `nul`, are refused everywhere. Some systems take `A.txt` and `a.txt` for the
same file: write them in lowercase. A file holds 1 MiB at most, a resource 1 000 files and 64 MiB.

```lua
-- Each day has its journal; the plan of a house is made of bytes.
data.write("plans/12.json", json.encode({ sofa = { 4, 2 } }))
local plan = json.decode(data.read("plans/12.json") or "{}")
local cells = buffer.create(256)
buffer.writeu8(cells, 0, 7)
data.write("plans/12.bin", cells)
print(buffer.readu8(data.read("plans/12.bin", "buffer"), 0), #data.list("plans/"))
```

The daily copies of the server hold its database alone: a backup of the whole data folder holds these files
too. A `buffer` stays in its resource: an event or an export carries text and tables.

## Money

On a server with `[money]`, the accounts of each player (cash, bank, dirty money and the
others the server names) are the ones the game shows. Every resource reads and changes them,
and hears each change: [the money of your server](server/MONEY.md) has the settings,
the rules of the game and the details. These functions pause the task until the server answers,
like `wait`.

| Function | What it does |
|---|---|
| `money.get(player, account)`, `money.all(player)` | One balance, or every account. |
| `money.add`, `money.remove`, `money.set` `(player, account, amount, reason)` | Gives the new balance, or `nil` and `"funds"` or `"full"`. |
| `money.move(player, from, to, amount, reason)` | Between two accounts of a player. |
| `money.transfer(from, to, account, amount, reason)` | Between two players. |
| `money.exchange(player, { dirty = -1000, cash = 700 }, reason)` | Several accounts at once, all or none: laundering, fees, chips. |
| `money.transferWatch(id, identifier, subject, ready)` | Registers readiness for durable game transfers or checks for a pending transfer with `ready=false`, for the resource that `transfer_resource` in `[money]` names. Available only to the configured transfer resource. `money.gameTransfers` is true on a server that knows both functions. |
| `money.transferAck(id, identifier, subject, token)` | Acknowledges the pending token for that player and character after the resource commits both balances. Persist the token with those balances and deduplicate replays. See [money](server/MONEY.md). |
| `money.accounts()`, `money.history(player, count)` | The accounts as the server describes them, and the newest changes. |

The events `moneyChanged(player, account, balance, change, reason, identifier)` and
`moneyRefused(player, cause, cash, bank, why)` come for every change and for each change of
the game that the server refused. The system [money](systems/money.md) launders
dirty money.

A transfer that the game makes between two accounts of a player comes as two `moneyChanged`, with the
reason `transfer`. A resource that hears
`moneyGameTransfer(player, from, to, amount, fromBalance, toBalance, identifier, seq)` gets this one
event instead of the two. `seq` is a text, the number of the transfer. `money.gameTransfers` is `true` on a server that
knows this event.

## Character ranks

On a server with `[stats]`, the game of each player tells the ranks of the attributes the server
follows, as the game makes them move; the server checks them, keeps them and gives them back to
the game at the next session. Resources read them, hear each change, and choose whose ranks they
are on a server where a player has several characters. The two functions pause the task until the
server answers, like `wait`.

| Function | What it does |
|---|---|
| `stats.get(player)` | The ranks kept now: `{ character = key, ranks = { { attribute = 4, rank = 12 }, ... } }`, by attribute. `character` is `nil` for the sheet of the player. `nil` before the game session of the player gave its plan, or when the server keeps no rank. |
| `stats.character(player, key)` | From now on, the ranks of the player are the ones of the character `key`, a text of 1 to 64 bytes: the server writes the ranks of the sheet before, reads the ones of this character and gives them to the game. `nil` goes back to the sheet of the player. Gives `true`; an error when the player has no game session that keeps ranks. |

The event `statsChanged(player, ranks, character)` comes when the session gives the plan of a
sheet, and at each change of a kept rank after it. A rank that rose faster than the server allows
is told as `ruleBroken` with the rule `stats`, its attribute as the value.

A character the server never saw starts at rank 0 for each followed attribute: it does not take
the ranks the game still shows of the character played before it. Without a call to
`stats.character`, each player keeps one sheet, as before. A resource that
lets the player choose a character calls it at the choice, before the character comes into the
world, and again at each change of character: what the game tells in the three seconds after the
change is taken for the character before and not kept. The server writes the ranks at most every
5 seconds, and once more when the session ends or the server stops.

## Pictures of the game

A player can join a picture of the game to a request for help. Nothing is taken and nothing leaves
without the player: they ask for the picture in the page of your resource, see exactly what would
be sent, then send it, take another one or give up. The server keeps it for seven days at most,
apart from every database and every copy it makes: [the pictures of the
players](server/PICTURES.md) says what a host has to know.

On the server, every function answers at once:

| Function | What it does |
|---|---|
| `images.expect(player, { seconds = 60 })` | A ticket, a text: the client of this player may send one picture with it, once, within that time (1 to 600 seconds, 60 left out). The server refuses every picture that comes without one. A player holds four tickets at most, the oldest gives way. `false` and the reason when there is none: `the client of this player sends no picture`, also when its game takes none and for an id that nobody has, `too many pictures of this player are kept already` (32), `no room is left for another picture`, `the folder of the pictures cannot be used now`, or `no such player` for a number that is no id. An error for a time out of bounds. |
| `images.url(image, player)` | The address where the page of this player reads the picture, for two minutes. It is of no use to anybody else. `nil` when the picture is not kept any more. `false` and the reason: `the client of this player shows no picture`, also for an id that nobody has, or `no such player` for a number that is no id. An error when the server cannot tell now: keep the number and try again later. |
| `images.delete(image)` | Erases the picture now. True, or false when there was none of this number: that is no fault. An error when it could not be erased: try again later. |

The event `imageReceived(player, ticket, image)` comes once the picture is there: a true JPEG,
within the limits. `image` is its number, a text to keep with the request. Hear it with `on`, never
with `net.on`. A picture that no handler hears of is erased at once, and the tickets of a resource
end with it. Erase yourself a picture that comes with a ticket you do not wait for any more.
`images` is `nil` on a server that keeps no pictures.

In the client scripts of a pack (see [Client scripts](#client-scripts)), never in those of a plain
resource:

| Function | What it does |
|---|---|
| `screen.capture()` | Asks the game for its picture and returns a number at once, or `false` and the reason. It takes a gesture of the player in the page of the resource, less than two seconds before: neither a script nor the server takes one alone. One picture at a time, a new one replaces the last. A JPEG of 1 280 points a side and 200 KiB at most, with nothing else in the file. |
| `screen.capture_url(number)` | What to give to an `img` of the page. `nil` while the game takes it: ask again every 100 ms, for three seconds at most. `false` and the reason when it is lost. |
| `screen.capture_send(number, ticket)` | Sends it to the server. True at once, or `false` and the reason. The page must have shown the picture, and the player must have acted in it again since then, in the last 30 seconds: neither the click that took the picture, nor the second one of a double click, nor a key that stays down sends it. Open the button that sends one second after the picture shows: a click that comes sooner may be taken for a double one. The picture stays: another try may follow, with another ticket. |
| `screen.capture_forget(number)` | Forgets it, true when it was there. It is forgotten by itself after three minutes, when its page stops or starts over, and with the session. |

The event `captureSent(number, sent, reason)` tells what became of each sending: `sent` is true when
the server has the picture, and `reason` says why not. A new try takes back the one still on its
way, which is told as not sent; if it had just arrived all the same, `imageReceived` says so. The
reasons are short words for your log: show the player your own.

| Name | Reasons |
|---|---|
| `screen.capture` | `the player did not ask for it`, `too soon after the one before`, `another one is being taken`. |
| `screen.capture_url` | `the game did not take it in time`, `the game cannot take a picture now`, `the picture could not be made`, `another one took its place`, `it was kept too long`, `its page stopped`, `it was forgotten`. |
| `screen.capture_send` | The ones of `screen.capture_url`, and `it is not ready`, `the player did not see it`, `the player did not ask for it`, `not a ticket of the server`. |
| `captureSent` | `another one took its place`, `the connection to the server was cut`, `the server did not answer in time`, `the server does not know this ticket`, `the server refused the size of the picture`, `the server refused the content of the picture`, `the picture took too long to arrive`, `the server could not keep the picture`. |

Where one side takes no picture, the functions are not there: test `screen and screen.capture` before
you show a button. `images.expect` gives no ticket to a client that
shows pictures and takes none, unless it is of an earlier version, which does not say so. The player's
client writes each picture taken and each one sent in its own journal.
[Customising](CUSTOMISING.md#a-picture-with-a-request-for-help) has a whole example.

## Photos of the phone

A player takes photos, with the camera of the phone of the game or with a button of your page, keeps
those it wants on the server, and your resource decides who else sees them: a message, a wall, a file
of the police. A photo leaves the game only after a gesture of the player in your page. The server
keeps it until your resource or the operator erases it: [the photos of the
players](server/PHOTOS.md) says what a host has to know.

On the server, every function answers at once. A player is its id, or its identifier, which also
reaches a player who is away:

| Function | What it does |
|---|---|
| `photos.share(id, player)` | Lets this person see the photo, from now on and in its later sessions, for as long as the photo is kept. True, or `false` and the reason: `no such photo`, `no such player`, or `it is shared with too many people` (1 000 at most). |
| `photos.unshare(id, player)` | Takes that back: no page of this player loads it any more. A page that shows it already may keep it until it changes. True when it was shared. |
| `photos.src(id)` | What to give to an `img` of the page of a player who may see it, `nil` when it is not kept. It is of no use to anybody else, and stays the same for the life of the photo: keep the number, or this. |
| `photos.get(id)` | The photo as `{ id, width, height, bytes, by, at }`: `by` is the identifier of the player who took it and `at` the time it came, in Unix seconds. `nil` when it is not kept. |
| `photos.list(player)` | The photos of this resource that this person took, the newest first, each as `photos.get` gives it. |
| `photos.remove(id)` | Erases it for everybody. True when it was there. |
| `photos.count(player)` | How many photos of this person the server keeps, for all the resources, and how many it keeps at most. |

A resource reaches the photos that came to it, and no other. They are still there after a restart of the
resource or of the server. The event `photo_saved(player, photo)` has the photo as `photos.get` gives it.
Hear it with `on`, never with `net.on`: a resource that does not listen to it takes no photo. `photos`
is `nil` on a server that keeps none.

In the client scripts of a pack, never in those of a plain resource:

| Function | What it does |
|---|---|
| `phone.photo(side)` | Asks for the picture of the game: no page, no menu, no chat of KIWI6 is in it, but the map and the hints of the game are. `side` is its longest side, 64 to 1 024 points, the widest without it. A phone in the hand of the character goes away first, for about two seconds, and comes back. It takes a gesture of the player in the page of the resource, less than five seconds before. True, or `false` and the reason. |
| `phone.photo_poll()` | `nil` while there is none. Then once for each photo `{ id, src, width, height }`, or `false` and the reason. The photos that the player takes with the camera of the phone of the game come here too: it is square, without the buttons around it. They go to the last resource that asked, within five seconds: ask every 100 ms while you wait for a photo, and only then. |
| `phone.photo_save(id)` | Keeps it on the server, for this resource. It takes a gesture of the player in the page, made after the photo was taken and less than five seconds before: the click that takes a photo never sends it. Show the photo first, with a button of its own. True when it leaves, or `false` and the reason: `"full"` means that the player has no room left on the server. |
| `phone.photo_drop(id)` | Forgets a photo that was not kept, true when it was there. |

A photo that is not kept waits in the memory of the game: eight at most for each resource, until the
pack stops or the session ends. Its `src` is the same before and after it is kept. The event
`photo_saved(id, saved, reason)` of the client tells what became of each photo that the player keeps: the
client sends one that a cut stopped twice more by itself, and the server has it once. When it is not kept,
it is still there for another try.

| Name | Reasons |
|---|---|
| `phone.photo` | `invalid size`, `the player did not ask for it`, `too soon after the one before` (two seconds), `another one is being taken`, `too many photos wait`. |
| `phone.photo_poll` | `the game did not take it in time`, `the game cannot take a picture now`, `the phone was still out`, `the picture could not be made`, `too many photos wait`. |
| `phone.photo_save` | `the player did not ask for it`, `full`, `it was forgotten`, `the server has it already`. |
| `photo_saved` | `full`, `the resource takes no photo`, `the server refused the size of the photo`, `the server refused the content of the photo`, `the photo took too long to arrive`, `the server could not keep the photo`, `the connection to the server was cut`, `the server did not answer in time`. |

```lua
-- server.luau: a photo goes to the player that its author chose
on("photo_saved", function(player, photo)
    log.info(players.name(player) .. " keeps a photo of " .. photo.bytes .. " bytes")
end)
net.on("phone:send", function(player, data)
    local args = type(data) == "table" and data.args
    if type(args) ~= "table" or type(args[1]) ~= "string" or type(args[2]) ~= "number" then return end
    local photo, to = photos.get(args[1]), args[2]
    if not photo or photo.by ~= players.identifier(player) then return end   -- its own photos alone
    if photos.share(photo.id, to) then
        net.emit(to, "phone:photo", { n = 2, args = { player, photos.src(photo.id) } })
    end
end, { per_s = 1, burst = 3 })
```

```lua
-- client.luau
local stop                                                     -- set while a photo is awaited
local function wait_for_photo()
    stop = stop or set_interval(100, function()
        local photo, why = phone.photo_poll()
        if photo == nil then return end
        stop() stop = nil
        SendNUIMessage({ photo = photo or nil, why = why })    -- the page shows <img src="...">
    end)
end
if phone and phone.photo then                                  -- not with an older client or server
    RegisterNUICallback("take", function(_, reply)
        local ok, why = phone.photo()
        if ok then wait_for_photo() end
        reply({ ok = ok, why = why })
    end)
    RegisterNUICallback("keep", function(photo, reply)
        local ok, why = phone.photo_save(photo.id)
        reply({ ok = ok, why = why })
    end)
end
on("photo_saved", function(id, saved, why) SendNUIMessage({ kept = saved and id or nil, why = why }) end)
net.on("phone:photo", function(from, src) SendNUIMessage({ from = from, received = src }) end)
RegisterNUICallback("send", function(message, reply)
    net.emit("phone:send", message.photo, message.to)
    reply({ ok = true })
end)
```

The four functions are there when the game of the player can take a picture and the server keeps photos:
test `phone and phone.photo`. The client writes each photo taken and each one sent in its own journal. A
page shows a photo and cannot read its bytes.

## Moments before a death

Two players do not agree on how one of them died. On a server with `[moments]`, the game of each player
who agreed keeps small pictures of the last fifteen seconds before its deaths, on its own computer. Your
resource asks for one death. The player reads who asks and why, sees the pictures, and sends them or not.
The server keeps what comes for seven days at most: [the moments before a
death](server/MOMENTS.md) says what a host has to know, and what a refusal is worth.

On the server, every function answers at once. `moments` is there on every server:

| Function | What it does |
|---|---|
| `moments.ask(player, { by = "Nova", why = "Report 41", death = 12, seconds = 120 })` | Asks the player for a death. The number of this ask, a text, or `false` and the reason. `by` is who asks, as the player reads it: 1 to 32 letters, always given. `why` is one line of 120 letters at most, and may be left out. `death` is one of `moments.of`, the last one without it. `seconds` is how long the player has to answer, 30 to 600, 120 without it. An error for a value out of bounds. |
| `moments.of(player)` | The deaths that this player can be asked for, the oldest first: `{ death, at, pictures, seconds }`, with `at` in Unix seconds and `seconds` the time that the pictures cover. An empty list when nothing is kept. `false` and the reason: `off`, `unsupported` or `no such player`. |
| `moments.url(moment, player)` | The folder where the page of this member of your team reads the pictures, for ten minutes after they came: `1.jpg` is the first and `<pictures>.jpg` the last. It is of no use to anybody else. A picture shows as soon as it is there: ask again for one that fails, every half second. `nil` when the film is not kept any more, `false` and the reason when this client shows none. An error when the server cannot tell now. |
| `moments.delete(moment)` | Erases the film now, also once `[moments]` is turned off. True, or false when there was none of this number. An error when it could not be erased: try again later. |

| `moments.ask` gives | When |
|---|---|
| `off` | The server asks for no moment: see `[moments]` in its configuration. |
| `unsupported` | The client of this player keeps none. |
| `no such player` | Nobody has this id. |
| `nothing kept` | No death can be asked for. A player who did not agree and one who did not die give the same answer. |
| `busy` | This player is asked already, or eight players are. |
| `full` | Four films of this player are kept, or the server has no room for another. |

The event `momentAnswered(player, ticket, answer, moment)` comes once for each ask, within the time given
and a short while more:

| `answer` | What it means |
|---|---|
| `sent` | The film is on the server, whole and checked. Its number is `ticket`: keep it with the report. `moment` describes it as `moments.of` does; it is `nil` for every other answer. |
| `refused` | The player chose not to send it. Nothing else happens: what it is worth is for your team to say. |
| `late` | No answer in time. |
| `lost` | The player left for good, the film was gone, or it did not come whole. |
| `busy` | The player was asked three times in the last ten minutes, or left this death twice without an answer: it read nothing of this one. |

Hear it with `on`, never with `net.on`. A film that no handler hears of is erased at once, and what a resource
asked for ends with it. A death that was sent or refused cannot be asked for again. Check the rights of whoever
asks yourself, and write who asked for what in your own journal.

```lua
-- server.luau: /moment 12 41 asks player 12 for its last death, for the roles that grant command.moment
local asked = {}                                               -- by ticket: the moderator who waits
registerCommand("moment", function(moderator, args)
    local player = tonumber(args[1])
    if moderator == 0 or not player then return end            -- the console has a command of its own
    local why = args[2] and "Report " .. args[2]
    local ticket, refused = moments.ask(player, { by = players.name(moderator), why = why })
    if not ticket then return chat.send(moderator, "Nobody was asked: " .. refused) end
    asked[ticket] = moderator
end, true)
on("momentAnswered", function(player, ticket, answer, moment)
    local moderator = asked[ticket]
    asked[ticket] = nil
    if not moderator then return end
    if answer ~= "sent" then return chat.send(moderator, "No film: " .. answer) end
    local folder = moments.url(ticket, moderator)              -- <img src="{folder}1.jpg">, then the others
    if folder then net.emit(moderator, "moment:show", { folder = folder, pictures = moment.pictures }) end
end)
```

## Linked clients

A player who changes client or computer keeps its character: `/link` in the chat makes another
client open the same account, and `players.identifier(id)` then gives the identifier of that
account, whichever client the player uses. A resource has nothing to change for it. These
functions are for a server that puts the codes in its own pages:
[one account for a player](server/ACCOUNTS.md) has the settings, the commands and the
words. A player is its id, or its identifier, which also reaches a player who is away.

| Function | What it does |
|---|---|
| `players.linkCode(player)` | A new code for the account of the player, as `K7QM-2XPA`, good once and for a few minutes. Show it to that player alone. |
| `players.link(id, code)` | Makes the client that a connected player uses a device of the account of that code, and gives the identifier of the account. The session ends a few seconds later, and the player joins again under the account. |
| `players.devices(player)` | The devices of the account, the oldest first, each `{ device, since, here }`: its identifier, when it was linked in Unix seconds, and whether the player uses it now. |
| `players.unlink(player, device)` | Takes a device off the account, and gives its identifier. Without `device`, the one that the player uses now. |

These functions pause the task until the server answers, like `wait`. What the server refuses gives
`nil` and a word, `"code"` for a code that opens nothing. An id that nobody has is an error, except in
`players.link`, which answers `"gone"`. Never log a code, and never send it to another player.

The events `accountLinked(player, account, device)` and
`accountUnlinked(player, account, device)` come when a link is made or removed, whoever did it.
`account` and `device` are identifiers, and `player` is the id of the player who uses that device
now, `nil` when nobody does.

## Outgoing requests

A resource reaches other services over HTTP: a webhook, a web API, a site of the community.
Nothing leaves the server unless its operator lists the host in `server.toml`:

```toml
[scripts]
http_allow = ["chat.example.com", "*.example.org", "http://127.0.0.1:3000"]
```

| Function | What it does |
|---|---|
| `http.request({ url, method, body, headers })` | Sends the request and pauses the task until the answer: `{ status, body, headers }`. |
| `http.get(url, headers)` | The same with `GET`. |
| `http.post(url, body, headers)` | The same with `POST`. A table is sent as JSON. |

```lua
on("playerJoined", function(player, name)
    local answer = http.post("https://chat.example.com/api/webhooks/...", { content = name .. " joined" })
    if answer.status >= 300 then
        log.warn("webhook refused: " .. answer.status)
    end
end)
```

A host that is not listed, a failed connection and a late answer are errors in the script:
`pcall` catches them. An answer with an error status is not an error: read `status`.
Redirections are not followed. Addresses are `https`, unless the entry of the operator starts
with `http://`. Keep keys and webhook addresses in server variables (`set`), not in the script.

## Permissions

The operator declares roles in `server.toml`:

```toml
[[role]]
name = "moderator"
members = ["key:<64 hexadecimal characters, as the console command players shows>"]
allow = ["server.kick", "server.mute", "command.care", "bank.audit"]
```

This role may type `/kick` and `/mute`, which the server has by itself, and `/care`, a restricted
command of a resource. `bank.audit` is a name that a resource made up.

A permission is a dotted name. `command.<name>` opens the restricted command `<name>` of a resource,
`command.*` every restricted command, `*` everything. A resource checks any name it likes with
`players.allowed(id, "bank.audit")`. A restricted command (`registerCommand(name, fn, true)`)
runs for the console and for the players granted `command.<name>`; the others are told they
may not. The same roles open commands of the server itself to players, typed in the chat:
`server.kick` opens `/kick`, and so on (see [Admissions](server/ADMISSIONS.md)). The console command `reload` reads the roles again without a restart.

## Limits

Each limit protects the server and the other resources. The first four are set in the
`[scripts]` table of `server.toml`, with the key named beside each.

| Limit | Default | When it is reached |
|---|---|---|
| Memory of one resource (`memory_mib`) | 256 MiB | The allocation fails with an error in the script. The calls work again once the resource keeps less. From 80 percent on, the log of the server names the resource, what it keeps and the setting: `keeps 214 of 256 MiB of memory`. It says so once, and again only after the resource went under 70 percent. |
| Time of one call: an event, a command, a timer (`call_ms`) | 100 ms, without the pauses of the machine | The call ends with `time budget exceeded`. `pcall` cannot keep it alive. A long loop, such as one that saves every player, gives way in between: after `wait(0)`, the time starts anew. |
| Time of each file at start (`start_ms`) | 2 s | The resource does not start. |
| Time to end what `resourceStop` started (`stop_ms`) | 2 s | The resource is ended, with a warning in the log. |
| Actions of one call (chat lines, kicks, log lines, events) | 256, or 8 for each place of the server when that is more | The call ends with an error. |
| Events of one player | 64 at once, then 32 a second | The server drops the rest. |
| Hits of one player | 60 at once, then 30 a second, apart from its other events | The server drops the rest. |
| Events of one name from one player | none, or the limit given to `net.on` | The server drops the rest before the handlers run. |
| One event | 16 KiB of JSON from a resource, 3 968 bytes from a player | `net.emit` fails; the client refuses to send. |
| Client files of one resource | 256 files, 1 MiB each, 12 MiB together | The resource does not start. |
| Timers and waiting tasks of one resource | 4 096 | `setTimeout`, `spawn` and `wait` fail. |
| Vehicles locked, and vehicles with a tank | 512, and 4 096 | `car_lock` and `car_set_fuel` answer `false` and why. |
| Vehicles tuned, and vehicles whose engine is kept off | 1 024 each | `car_tune` and `car_engine` answer `false` and why. |
| Vehicles that hang on others | 256 on the server, 8 on one truck | `car_tow` answers `false` and why. |
| Requests about the ammunition of one player | 8 that wait, one minute each | `players.giveAmmo` and `players.readAmmo` answer `false` and why; `player_ammo` says `no answer`. |
| Vehicles one player has put in order (`car.repair` and `car.upright` of its scripts) | 3 at once, then 1 a second | The script hears `too often`. |
| Doors locked or kept open | 2 048 together, 1 024 by a resource, 256 keys each, 2 048 changes at once, then 64 a second | `doors.lock`, `doors.open` and `doors.key` answer `false` and why. |
| Doors one player moves | 8 at once, then 4 a second | The server drops the rest. |
| People of the game one player kills (`ped_killed`) | 16 at once, then 4 a second, 250 m away at most | The server drops the rest. |
| Objects hung on the players and put on vehicles | 8 on a player, 16 on a vehicle, 512 on all the vehicles, 1 024 by a resource, 20 a second | `props.attach` and `props.load` answer `nil` and why. |
| Objects placed in the world | 8 192 on the server, 4 096 by a resource, 256 at once, then 256 a second for each resource | `prop.place` answers `nil` and why, `prop.set` answers `false` and why. |
| Parts of the weapons | 64 on the server, 6 on a weapon, 48 on a player | `weapons.addPart` and `players.fitWeapon` answer `false` and why. |
| Parts one player puts on or takes off | 4 at once, then 2 a second | The script hears `too often`. |
| Objects of the town known as broken | 512 | The oldest is forgotten, and stays broken. |
| Objects one player says broken | 32 at once, then 16 a second | Its game says them again later. |
| Characters of `peds.create` | 256 on the server, 128 by a resource, 16 moved by the game of one player, 128 made or told at once, then 64 a second for each resource | `peds.create` answers `nil` and why, the others `false` and why. |
| Hits of one player on these characters | 60 at once, then 30 a second, those on the players among them, 1 000 points each | The server drops the rest. |
| Lights of the world | 256 on the server, 128 by a resource, 128 changes at once, then 32 a second | `light.set` answers `false` and why. |
| Fireworks of one resource | 12 at once, then 6 a second | `world.firework` answers `false` and `too often`. |
| Coloured areas of the map | 32 in a bucket, 256 on the server, 64 changes at once by a resource, then 8 a second | `area.set` answers `false` and why. |
| Calm zones of the resources | 32 on the server, 32 changes at once by a resource, then 4 a second | `calm.set` answers `false` and why. |
| Requests of one resource waiting for the server: `db`, `store`, `data`, `http`, `entities.create` and the others that pause the task | 64 | The next one is an error in the script: `too many requests wait for the server`. |
| One stored value | 64 KiB of JSON, key of 128 bytes | `store.set` fails. |
| One query | 10 000 rows, 4 MiB, 5 s | The query fails as a whole. |
| One outgoing request | 10 s, 256 KiB sent, 1 MiB read, 32 headers | The request fails. |
| Pictures of the game | 200 KiB each, 32 kept for each player, 100 MiB together (`[images]` in `server.toml`), 64 KiB a second for each player | `images.expect` gives `false`. |
| Moments before a death | One ask at a time for a player, 8 for the server, 4 films kept for each player, 2 MiB each | `moments.ask` gives `false` and why. |
| A value that leaves a resource, `json.encode` included | 50 000 parts, 16 levels, 64 MiB of text | The call fails, and the error names the limit. Functions do not cross. See [the size of a value](#the-size-of-a-value). |
| One line of `print` and `log` | 16 KiB, and 512 characters in `scripts.log` of a player | The rest is cut. |
| Lines of the client scripts of one resource in `scripts.log` | 256 at once, then 4 a second | The file says how many are missing. |
| Answer of a command to `ask` | 256 KiB of JSON, 10 s | Whoever asked reads `too_large` or `no_answer`, and nothing of the answer. |
| Answer of `player_arriving` | 3 s from when the resources look at the player, 30 s with `players.keepWaiting`, and 6 s then for a program that does not show the text | The player comes in, with a warning in the log. |
| Wait of an arriving player until the resources look at it | 3 s, or 20 s after a wait in the queue | The player is told that the server is busy, and may try again. |

An error in a resource is written in the server log with the name of the resource, and counted.
The other resources keep running.

### The size of a value

A value that a resource passes on is copied first: to an export and back, to `emit`, `net.emit`,
`json.encode`, `store`, `state` and `db`. The copy counts its **parts**: one for each value, one for
each table and one for each name (a key that is not the place of a value in a list). A list of 49 999
numbers is as large as it gets, and so is a list of 4 545 rows of five columns, at eleven parts a row.
Each value given to a function is counted on its own.

| Where | Parts | Levels | Size | What the error says |
|---|---|---|---|---|
| Exports, both ways; `emit`; `json.encode`; what `db` and `store` are given | 50 000 | 16 | 64 MiB of text | `a value of more than 50000 parts (...) cannot leave its resource`, `a table nested more than 16 deep ...`, `a value of more than 67108864 bytes of text ...` |
| `net.emit` to the players | the same | 16 | 16 KiB of JSON | `this event carries 16384 bytes of JSON at most, and this value has 18001` |
| `net.emit` of a player | the same | 16 | 3 968 bytes of JSON | the same words, with 3968 |
| `json.decode` | none | 127 | the memory of the resource | `nil` |
| `store.set` | the same | 16 | 64 KiB of JSON | `a value holds 65536 bytes of JSON at most, and this one has 70002` |
| `state` | the same | 16 | 2 048 bytes of JSON | `a value of the shared state holds 2048 bytes of JSON at most` |
| What a query is given | the same | 16 | 256 places, 1 MiB for one, 4 MiB together, 64 KiB of SQL | `... exceeded max_parameters with 300 ..., at most 256` |
| What a query gives | none | 2 | 10 000 rows, 128 columns, 4 MiB | `... exceeded max_rows with 10001 rows, at most 10000` |

A query may thus give more than one copy takes: 10 000 rows of five columns are 110 001 parts. Read
such a table by pages, or pass it on in pieces:

```lua
local rows = db.query("SELECT id, name, price FROM items ORDER BY id LIMIT 5000 OFFSET ?", { page * 5000 })
exports.shop.addItems(rows) -- 5 000 rows of three columns: 35 001 parts
```

## Console

| Command | What it does |
|---|---|
| `resources` | Every resource: state, calls, errors, calls cut for time, memory. |
| `resource start <name>` | Reads the folder and starts the resource. |
| `resource stop <name>` | Stops it. Refused while a started resource depends on it. |
| `resource restart <name>` | Stops it, reads its files again and starts it. Players stay connected. |
| `resource ensure <name>` | Starts it whatever its state: a started one is restarted. |
| `start`, `stop`, `restart`, `ensure <name>` | The short forms of the four above. |
| `ask <token> <command>` | Runs a command of a resource and gives what it returns: see below. |
| any other line | Runs as a command of a resource when one registered it. |

### Answers for a program

A panel that drives the server runs a command of a resource and reads what it returns:

```lua
registerCommand("notes", function(source, args)
    local kept = store.get("notes:" .. tostring(args[1]))
    if not kept then
        return nil, "no notes on this player"
    end
    return kept
end, true)
```

```text
ask 7f3a notes kiwi6:5d1c…
```

The handler runs as for any line of the console, with the source 0, and may pause. Whoever asked gets
its answer whole, and nobody else does: no log has it. What the handler prints still goes to the log.

- The token is chosen by the asker: 1 to 64 visible ASCII characters. It comes back with the answer, so
  that several questions can be open at once.
- The answer is the first value that the handler returns, anything `json.encode` writes, and `null` when
  it returns nothing. `nil` or `false` followed by a text is a refusal, and the text its reason.
- On the JSON console and on a [remote one](server/REMOTE-CONSOLE.md), `data` holds
  `{"token": …, "answer": …}`, or the token alone without an answer. `text` holds the token, a space,
  then the answer as JSON on one line, or the reason. What would act on a terminal is written there by
  its number, such as `\u007f`.
- On the JSON console, the answers may come in another order than the lines: `seq` and the token tell
  whose they are. The other lines do not wait for them.
- The plain console writes its answers where it writes the log. When that output is kept in a file, use
  the JSON console or a remote one.
- 8 questions run at once; the others wait for their turn, for 9 seconds at most, and 256 are open at
  most. An answer has 10 seconds in all, that wait included, and 262,144 bytes as JSON. It is never
  cut: a longer one is an error.

| Code | What happened |
|---|---|
| `ok` | The answer is there |
| `refused` | The command said no, for the reason in the text |
| `failed` | The command ended with an error, or returned what has no JSON form |
| `too_large` | The answer is over the limit. Give it in pages |
| `no_answer` | It did not come in time, or the resource stopped meanwhile. The command may have done its work |
| `busy` | 256 questions are open already, those of every asker, or the turn of this one did not come. The command did not run: ask later |
| `unknown_command` | No resource has this command, or the server has one of this name, which answers without `ask` |
| `usage` | The token or the command is missing |
| `denied` | On a remote console, no role opens the command to this key |

## Releases of the engine

A resource knows which release of the engine it runs on, and when a newer one is published:

```lua
log.info("engine " .. convar.get("engine.release", "?"))

on("engineUpdated", function(release, previous)
    log.info("the engine went from " .. previous .. " to " .. release)
end)

on("engineAvailable", function(release, running)
    log.warn("release " .. release .. " is published, this server runs " .. running)
end)
```

- `engine.release` is there from the first line of a script. `engine.newest` names the newer release
  once one is known, and is absent until then: a resource that starts late reads it there.
- The log says both, and the answer of `status` has them as `release` and `newest_release`.
- While it runs, the server only tells: it installs nothing and stops nothing. One that its operator starts
  installs a newer release before anybody can join, unless `[updates]` in `server.toml` says otherwise.
- It looks once an hour, on the hosts and with the key that its build names. A release counts when its
  publisher signed it. A build that names neither never looks, and `engineAvailable` never comes.
- `mode = "off"` under `[updates]` in `server.toml`, or `KIWI6_UPDATES=off` in the environment, stops
  the looks and the installs. `engineUpdated` still comes.

A resource tells the team, and the team decides. This one writes to the members of a role that has the
permission `team.engine`, when a release is out and when one of them comes in:

```lua
local function tell(id)
    local newest = convar.get("engine.newest")
    if newest and players.allowed(id, "team.engine") then
        chat.send(id, "Release " .. newest .. " is out. On the console of the server: update in 5")
    end
end

on("engineAvailable", function()
    for _, id in players.list() do tell(id) end
end)
on("playerJoined", tell)
```

No resource gives the order itself. `update in 5`, on the console of the server or on its remote console,
tells the players five minutes before and lets the new program in with the players inside. A player whose role has
`console.connect` and `console.update` types `/update in 5` in the chat, then `/update confirm` and the number that
KIWI6 shows at the bottom left of the screen. A script of the game that sends `/update` with `execute` starts nothing:
it does not read that number.

## Coming from another platform

These names work as they are: `Wait`, `Citizen.Wait`, `CreateThread`, `Citizen.CreateThread`,
`SetTimeout`, `Citizen.SetTimeout`, `AddEventHandler`, `TriggerEvent`, `RegisterCommand`, `RegisterNetEvent`,
`RegisterServerEvent`, `TriggerClientEvent`,
the events `playerJoining` and `playerDropped` (with `source` and the reason),
`GetPlayers`, `GetPlayerName`, `GetNumPlayerIndices`, `DropPlayer`, `GetConvar`,
`GetConvarInt`, `GetCurrentResourceName`, `IsPlayerAceAllowed`, `SetResourceKvp`,
`SetResourceKvpInt`, `SetResourceKvpFloat`, `GetResourceKvpString`, `GetResourceKvpInt`,
`GetResourceKvpFloat`, `DeleteResourceKvp`,
`PerformHttpRequest`,
`SetDoorLocked`, `IsDoorLocked`, `SetDoorOpen` and `GetDoorOpen` (`doors.lock`, `doors.locked`,
`doors.open` and `doors.ratio`),
`exports.resource:name()`.

What differs:

- Handlers of `on` and `net.on` receive the player as their first argument. The global `source`
  only exists in the handlers of `playerJoining` and `playerDropped`, and in those of a name
  opened with `RegisterNetEvent`: there the client sends a list of values, which the handler
  receives as its arguments.
- `TriggerClientEvent(name, -1, ...)` sends to everyone. It sends a plain list, which a
  [pack](#client-scripts) does not hear: for a pack, use `net.emit` or `net.broadcast` with
  `{ n, args }`.
- `emit` delivers after the current call, not inside it.
- State bags are the [shared state](#shared-state): `GlobalState.weather = "rain"` becomes
  `state.setGlobal("weather", "rain")`, `Player(id).state.job` becomes
  `state.player(id, "job")`, and `Entity(e).state` becomes `state.entity(id, key)`. Only a
  server script sets a value, and each value says who receives it.
- The database is SQLite, with `?` for values. Tables are created by migrations in the manifest.
- The language is Luau. Lua 5.4 bitwise operators, `goto` and `<close>` are not in it.
- Functions of the game are the ones the host of a player offers to the client scripts: see
  “Functions of the host”. The server has none.
