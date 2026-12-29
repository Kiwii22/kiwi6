# The systems of kiwi6: gameplay and scripts

The twelve gameplay systems that come with every server, four examples to copy, the script API that they are
written on, storage, and the libraries and tools for developers.

This is one of the four pages of [The systems of kiwi6](SYSTEMS.md). Numbers are the defaults of the
code unless the text says otherwise, and a setting written as `[table] key` belongs to
`server.toml`. What is not finished is in one place: [In progress](SYSTEMS.md#in-progress).

* [Gameplay systems](#gameplay-systems)
* [Scripts](#scripts)
* [Storage and files](#storage-and-files)
* [Libraries and developer tools](#libraries-and-developer-tools)

## Gameplay systems

Twelve systems come with every server, in [`systems/`](systems/README.md). They are written in Luau
on the script API of the engine, the same one that your own resources use. The owner of the
server sets each one: which ones run, with which values, and who may do what.

A system runs when its folder is in the `resources/` folder of the server.
`resource ensure <name>` starts it while the players stay connected. Its values are
variables of `server.toml`:

```toml
[[convar]]
name = "fleet.garage"
value = "12"
```

Vehicles, looks, weapons and staff moves are orders that one resource gives to the games of
the players. The server names that resource with two published variables,
`game.mode = "freeroam"` and `game.staff = "fleet"` for example. Fleet offers all its
functions to the other resources, so naming `fleet` serves the whole server.

`<player>` in a command is the number of a player. `players` prints it in the console, and
in the chat for a role with `server.players`. It stands over the head of a player for the others, and
nobody sees their own in this version.

### Homes

A house that belongs to a player. The front door locks, unlocks and opens for everyone at
once, and the holder shares keys and takes them back. Behind it there is a private interior
in an instance of its own, up to 16 pieces of furniture that only its visitors see, and a
garage that keeps a car with its parts. Nothing is written in a script: the staff stands at
each place and surveys it from the console.

* Players: `/enter <house>`, `/house lock|unlock|open|key|unkey|car|park <house>`.
* Console: `housesurvey`, `housedoor`, `housefurnish`, `houseempty`, `housegrant`,
  `housecar`, `houses`.
* Set: `homes.instance_base` (4000), the first instance it uses. The garage needs
  `game.staff = "homes"`; the door, the interior and the furniture do not.
* Off by default: `homes.visits`, for a guest that the holder invites for ten minutes, and `homes.interior`,
  for a holder who furnishes the house from inside.
* Limit: the games hold the front doors of 4 houses. Every other house works without a door
  that moves.
* [Its page](systems/homes.md) has every command, every setting and what it
  stores.

### Fleet

What a player drives, wears and carries, kept by the server under the key of the player: it
is there again at the next visit, from any computer.

* **Vehicles.** A vehicle near the player, or at an exact place up to 80 m away, with up to
  320 parts: paint, rims, tints, neon, livery, body and performance. The game answers with
  the parts it really fitted, and the system names those that did not take. The staff or a
  resource may choose the plate, 1 to 8 signs that the game draws as the vehicle comes out. One
  vehicle per player at a time.
* **Garage.** Up to 8 vehicles per player with their parts and their plate. A vehicle that is out
  is read again every 120 s, so a change is kept even when its owner leaves with it.
* **Looks.** A character model, one of its variants and up to 32 pieces to wear. The saved
  look comes back on arrival.
* **Weapons.** A weapon with 1 to 9,999 rounds. What a player carries is kept, up to 64
  weapons, and given back on arrival.
* **Workshop.** Neon, exhaust flames, engine, transmission, boost, suspension, large wheels, rims, tyre
  width and racing builds, by name and by step, on the vehicle that the player drives.

Players type `/garage`, `/car <name>`, `/park`, `/look save|back` and `/arms [save|back]`.
The console has `fleet`, `dress`, `keep` and `arm`. Set `fleet.garage` (8, and 0 closes it),
`fleet.autosave` (120 s), `fleet.looks`, `fleet.arms` and `fleet.commands` (`on` or `off`).
A shop, a job or a house drives all of it through 26 exports, `exports.fleet.give` and the
others, answered by the event `fleet:done`. [Customising](CUSTOMISING.md) shows them at
work. [Its page](systems/fleet.md) has every command, every setting and what it
stores.

### Arena

A match on any open space. 52 weapons in eight classes have their own damage, range,
magazine, reserve, cadence and reload time. A client sends a direction, never a hit: the
server finds the target from its own positions, in the same instance, and keeps health,
rounds and score. Nothing touches the save of the player.

* Players: `/arena join [weapon]`, `/arena status|reload|leave`, `/equip <weapon>`.
* Set: the weapon classes at the top of its server script.
* Scripts: the event `arena:hit` gives the shooter, the target, the weapon, the damage and
  the health left.
* [Its page](systems/arena.md) has the figures of each class and every command.

### Hits

Fights between players, under the rules of the server. The game of a player never hurts another
one by itself: it tells the server what its player did, and this system refuses the hit or says
what it is worth. The game of the player who is hit takes the health. Two games that disagree are
judged by the places that the server knows. A hit has a kind (`bullet`, `melee`, `push`,
`vehicle`, `explosion` or `other`), each with a reach, a most health, a scale and a rate. A player
who arrives or stands again has a moment of peace, places can be free of fights, and the
players of one group do not hurt each other. A refused hit has a reason, and the log can say what
became of each hit.

A gun is worth the same whoever it hits: a bullet in the chest takes from 14 to 120, by the gun, and
all the pellets of a shotgun up to 300, out of the 200 of a new character. It takes less from afar,
six sevenths of that in an arm or a leg, and a whole life in the head. The most and the scale that
you set have the last word.

* Needs the published variable `game.hits = "server"`. `sets game.hits off` stops the fights at
  any time, players in the game included.
* Set: `hits.reach.<kind>`, `hits.most.<kind>`, `hits.scale.<kind>`, `hits.rate.<kind>`,
  `hits.protect`, `hits.zones`, `hits.group`, `hits.falls`, `hits.vehicle_speed` and `hits.log`.
* Console: `hits` says that the server decides and counts what landed and what was refused;
  `hits test <player> <health>` sends a hit to the game of that player.
* Scripts: the events `hits:landed`, `hits:refused` and `hits:killed`, and
  `exports.hits.protect` and `exports.hits.last`.
* It cannot judge what the server does not know: a wall between two players, the weapons that a
  player holds, the vest of an outfit. [Its page](systems/hits.md) says where its limits are.

### Coop

A route for two players in story mode. One invites, the other accepts within 30 s. Both
stand at each point and confirm within 20 s of each other, and the checkpoint of each pair
is kept between visits. At the end each player claims one reward, paid once per player
through the bank.

* Players: `/coop invite <player>`, `accept`, `route`, `ready`, `status`, `claim`, `leave`.
* Console: `coopmark <1|2> <player>` surveys a point where that player stands.
* Needs the published variable `game.mode = "story"`.
* Scripts: the event `coop:checkpoint`.
* [Its page](systems/coop.md) has every command and how to survey the two points.

### Estate

Property on the buildings of the world. The staff registers a building and its holder, then
a second point: the door becomes a passage between the two. The holder shares and revokes
keys. A revoked key never traps a visitor inside.

* Players: `/estate locate|use <house>`, `/estate share|revoke <house> <player>`,
  `/estate clear`.
* Console: `estategrant <house> <player>`, `estatelink <house> <player>`.
* Scripts: the event `estate:access`, for a housing resource with rules of its own.
* [Its page](systems/estate.md) has every command and what it stores.

### Atelier

The fitting room of a server. Players see pictures, characters, styles, outfits, rims and
paints before anything is worn or fitted, and keep eight looks each. The catalogue stays on
the server: a client sends a name from that list, never an identifier, a price or the number
of another player.

* Players: `/atelier <name>`, `/atelier save|load|delete <1 to 8>`.
* Set: the list `options` and the test `allowed` at the top of its server script say what is
  offered and to whom.
* [Its page](systems/atelier.md) has every command and how to write the list.

### Moderation

The staff actions of a server: move a player, protect a staff member for 1 to 300 s, create
and remove a vehicle. Each action is closed until the owner opens it to the admins, to the
moderators or to one permission. Each request and its result go to the log. When a staff
member leaves or loses the role, what they set is taken back.

* Set: `staff.travel`, `staff.protect`, `staff.create` and `staff.remove`, each `off`,
  `moderator`, `admin` or `permission`; `staff.seconds` (60). Roles give `staff.admin` and
  `staff.moderator`.
* Scripts: `Moderation.travel`, `protect`, `createVehicle`, `removeVehicle`, `role` and
  `can`, for the staff menu of the server.
* [Its page](systems/moderation.md) has every function and setting.

### Anticheat

Three profiles ready to use on top of the [checks of the engine](SYSTEMS-SERVER.md#checks-on-the-server).
`compatible` keeps unknown mods off and corrects what breaks the rules of the world.
`strict` accepts no mod, asks every client to declare what it loads and uses the strict
level. `off` leaves only the rules that protect the server itself. The first two let no
client create vehicles, people or objects.

* Set: copy the profile beside `server.toml` as `server.override.toml`, or merge it there.
* No profile kicks or bans anyone until the owner writes a threshold.
* The shorter way is one table, [`[protection]`](SYSTEMS-SERVER.md#protection-by-subject): a preset,
  then the subjects that you want otherwise.
* [Its page](systems/anticheat.md) has what each profile does and where its limits
  are.

### Bank

Accounts, a shop and job rewards. Each operation is a single row that holds the money and
the goods together, under a receipt number: the same order sent twice is charged once. The
server checks the price, and each item has a limit per player.

* Players: `/balance`, `/bag stock <item>`, `/bag buy <item> <price> <receipt>`,
  `/bag use <item> <receipt>`.
* Console, and roles with `command.grant`: `grant <player> <amount>`.
* Set: the goods, their prices and the rewards in its server script.
* Scripts: the events `bank:reward`, `bank:order` and `bank:committed`, and
  `exports.bank.balance`.
* [Its page](systems/bank.md) has every command, the prices and what it stores.

### Money

The wallet of each player on the [accounts of the server](SYSTEMS-WORLD.md#accounts): what they hold, gifts
to another player, and dirty money turned into cash at 70 percent, 50,000 at most every 300
s. It writes large changes and refused earnings in the log.

* Players: `/wallet`, `/give <player> <amount>`, `/launder <amount>`.
* Needs `[money] enabled = true`. The rate and the delays are at the top of its server
  script.
* [Its page](systems/money.md) has every command and setting.

### Welcome

Greets each player by name, says who is online and lets the staff speak to everyone.

* Players: `/players` names who is online, `/whoami` shows your own name and key, for a role
  or a request to the staff.
* Console, and roles with `command.announce`: `announce <text>`.
* [Its page](systems/welcome.md) has the lines to change.

### Four examples to copy

Beside the systems, four small resources show what a server can do with the game. Each is made to be
copied and changed.

* [Counters](systems/counters.md): shops of your own at the counters of the game, paid from the
  accounts of the server.
* [Phone](systems/phone.md): messages and photos between players, on a page of your own on the
  phone in the hand.
* [Phone home](systems/phone-home.md): the home screen of your server on that phone, with a
  wallpaper for each player, icons and calls to your services.
* [Radio](systems/radio.md): a radio station with your own music, in every vehicle.
* Status: the phone was seen in the game. The three others are not recorded there yet.

## Scripts

Server scripts and client packs are written in Luau, a fast and typed form of Lua. The
[script API](SCRIPT-API.md) lists every function of the server, and
[Scripting](SCRIPTING.md) covers the packs that run in the game.

### Resources

A resource is a folder with a `resource.toml` and Luau files. Each one runs in a sandbox of
its own, on a thread that the simulation never waits for.

* Set: `[scripts] enabled`, `dir` (`resources`).

### Limits per resource

Each resource has 256 MiB of memory, 100 ms per call, 2 s per file at the start, 256 actions
per call and 4,096 timers. A server of more than 32 places allows 8 actions for each place. A
resource that goes over is stopped alone. The server and the other resources go on. The log of the server
names a resource that keeps 80 percent of its memory, with the setting to raise. A value that one
resource hands to another has 50,000 parts, 16 levels and 64 MiB of text at most: past that, the caller
gets an error that names the limit.

* Set: `[scripts] memory_mib`, `call_ms`, `start_ms`, `stop_ms`. A `server.toml` that is already there keeps
  the values written in it.

### Live restart

One resource starts, stops or restarts while the server runs. The players stay connected and
receive its new files. Before it ends, a resource has two seconds to save.

* Console: `resource start|stop|restart|ensure <name>`.

### Events and exports

Events between resources, functions that one resource offers to the others, timers and tasks
that wait. Values are copied and never shared, so one resource cannot break the data of
another.

* Scripts: `on`, `emit`, `exports`, `setTimeout`, `setInterval`, `spawn`, `wait`.

### Network events with limits

An event that a client may send is opened by its name, with a rate for each player. All
events together, a player sends 64 at once, then 32 a second. The server receives up to
3,968 bytes per event and sends up to 16 KiB. What a pack sends while the line is full waits
its turn, in order.

* Scripts: `net.on(event, fn, {per_s, burst})`, `net.emit`, `net.broadcast`.

### Players from a script

Read the players with their name, key, position, heading, health, instance and vehicle. Measure
distances, list who is near, move a player to another instance, remove one with a reason. A resource also
decides who comes in and has a player wait with a word, reads what their client can do and how their
arrival goes, and hears why they left: a cut, a crash, a freeze, a kick or their own choice.

* Scripts: `players.list`, `near`, `distance`, `position`, `health`, `car`, `setBucket`,
  `allowed`, `kick`, `client`, `arrival`, `keepWaiting`, and the events `player_arriving`,
  `playerJoined` and `playerLeft`.

### Down, carried and escorted

A player stays down until somebody helps. Another one takes them across the shoulders or leads them by the
side, and seats them in a vehicle. A resource also hangs an object on a body, a tool or a box for instance.
Everyone nearby sees it. The one who is carried is let go when either dies, leaves, gets in a vehicle or
changes instance. A player kept on the ground and an object in the hand were seen in the game. One who is
carried or led is [not recorded there yet](SYSTEMS.md#in-progress). [An
example](SCRIPTING-WORLD.md#down-carried-led).

* Scripts: `down`, `is_down`, `attach_player`, `detach_player`, `props.attach`, `props.detach`, and
  the events `player_down`, `player_attached` and `player_detached`. The first four exist as
  `players.down`, `players.is_down`, `players.attach` and `players.detach` too.
* Limits: one carried player at a time, 8 objects on a player, 1,024 for a resource.

### Vehicles from a script

Create a vehicle that stands there for everybody, lock it so that nobody gets in, seat a player in it, give
it a tank that empties as its driver goes, repair it, put it back on its wheels, paint it, say how it runs,
and read who sits where. A vehicle that stands there, the lock, the seats and the tank were seen in the game.

* Scripts: `entities.create`, `car_lock`, `car_locked`, `car_set_fuel`, `car_fuel`, `car_repair`,
  `car_upright`, `car_paint`, `car_tune`, `car_props`, `players.car`, the `occupants` and the `health` of
  `entities.get`, and the events `player_car` and `car_fuel_empty`. In a pack: `seat.put`,
  `seat.leave`, `car.fuel` and `car.tune`.
* Limits: 512 locked vehicles, and 4,096 with a tank.

### Shared state

Values set on the server, on a player or on an entity. Every resource reads them. They go to
everyone, to one player or to nobody. Each value has up to 2,048 bytes, with 64 in one place
and 1 MiB in all.

* Scripts: `state.setGlobal`, `state.setPlayer`, `state.setEntity` and the readers.

### HTTP requests

A resource calls the hosts that the owner listed and no others. Redirects are not followed,
a request lasts 10 s at most and reads up to 1 MiB.

* Set: `[scripts] http_allow`.
* Scripts: `http.get`, `http.post`, `http.request`.

### Permissions

`players.allowed(id, "police.arrest")` checks any name that a [role](SYSTEMS-SERVER.md#roles) grants. A
command declared as restricted opens with `command.<name>`.

### Familiar names

`RegisterNetEvent`, `TriggerClientEvent`, `RegisterCommand`, `Citizen.Wait`, `CreateThread`,
`GetPlayerName`, `SetResourceKvp`, `PerformHttpRequest` and more work as written. A script
moves over piece by piece and not in one rewrite.

### Client scripts

The client files of a resource run on the side of the player in their own sandbox: no file,
no network, no access to the system. When one fails, the reason is written in the log of the
server.

* Set: `client_scripts` in `resource.toml`.

### Client packs

A pack adds the functions of the running game: the player and their health, characters and animals for that
player alone, names over the heads, weapons, the vehicle, lights, markers and map marks, the counters of the
shops, choices by looking, previews of objects, the furniture of a house, the view of the player, photos, a
page on the phone, pages and keys. A pack starts only when its files are complete and checked.
What it holds in the game ends with it. A few functions are [on trial](SCRIPTING.md#functions-on-trial):
they stay closed until the game starts with their names.

* Set: the file `kiwi6.play.json` in the resource. [Scripting](SCRIPTING.md) explains it,
  [Scripting the world](SCRIPTING-WORLD.md) has examples, and [the client API](CLIENT-API.md) the whole
  list.

### Movements, sounds and choices

A pack plays the movements and the scenarios of the game, gestures of the arms, the side of its player in
a gesture of two, another way to walk, and sound files of its own, at a place of the world or on a player.
The volume of a sound that plays changes without a step, and a sound may start in its middle: whoever
arrives late hears what the others hear. It offers up to three choices on the buttons of the game, writes
what to do next, and puts a look of the game over the picture. The players nearby see the movements. The
movements, the gestures of the arms, the one of two players, the walks, the choices and the looks were
seen in the game. The sounds are [not yet recorded there](SYSTEMS.md#in-progress).

* Scripts: `anim.play`, `anim.scenario`, `pair.play`, `ped.pose`, `ped.sit`, `ped.walk_style`, `sound.play`,
  `sound.volume`, `hud.prompts`, `hud.objective`, `screen.filter` and `ui.game_notice`, in
  [Scripting](SCRIPTING.md#movements-and-gestures).

### Packs that recover

An error in one call costs that call, and so does work that takes too long: the timers, the events and
the keys behind it wait for the next step. After 5 such steps within a minute the pack rests for 1 s,
then for 5, 20 and 60 s if it goes on, and starts afresh with its page.

* Scripts: the event `kiwi6:fault` tells the server which pack failed, what failed and why.
* Log: `scripts.log`, [on the computer of the player](INSTALL.md#files-on-your-computer), has what failed in a pack
  and what its `print` and `log` write.

### Commands of scripts

Commands that packs register work from the chat of the game and from the other packs,
whichever pack starts first.

* Scripts: `register_command`, `execute`, `commands_list`.

### Tests with part of the players

The client files of a resource go first to the players who hold a permission, and to a share
of the others. The share is drawn from the key of each player, so the same ones keep it.

* Set: `[audience] permission` and `percent` in `resource.toml`.

## Storage and files

### A database for each resource

Each resource has its own values and SQL tables. No other resource can read them. Its
migrations run once, in order, after a copy of the data. A slow query never holds the world
back. `db.NULL` stands for an empty value.

* Set: `[[migration]]` in `resource.toml`, `[scripts] storage`.
* Scripts: `store.get`, `store.set`, `db.query`, `db.single`, `db.scalar`, `db.execute`.

### Transactions

A group of statements goes through together or not at all. The strict form cancels the whole
group unless each statement changes exactly one row: a payment that finds no account takes
nothing.

* Scripts: `db.transaction`, `db.transactionExactlyOne`.

### Database of the server

One file holds the players seen, the bans and the money. It is copied every day and before
each change of format, and 7 copies are kept. If the file is damaged, the server starts from
the newest good copy and says so.

* Set: `[database] backups_keep`.
* Console: `backup`.

### Files for the players

Each client file is checked by its SHA-256 sum before it is used. A resource sends up to 12
MiB and a server up to 64 MiB. Above 8 MiB, an older client goes without the resource, and the log
of the server says so. Each player fetches 8 MiB at once, then 4 MiB a second. In a session of the
real game, 10 resources arrived in 0.56 s.

### Cache

Files stay on the computer of the player, up to 512 MiB, and serve at the next visit. The
ones used longest ago leave first.

## Libraries and developer tools

Building blocks for a program of your own: another server, another client, a tool. They come with the source
code, later. The `kiwi6-server` program runs without them, and no setting turns them on.

### Native client library

The network client of kiwi6 as a library with a C interface, for Windows, Linux and macOS. A client
without a screen speaks JSON lines, for tests and tools.

### Regional server

Joins accounts, storage and a protected scene. A reload of the data keeps every connection,
and a save that fails delays an update instead of dropping players.

### Inventory and missions

Items and mission rewards are granted once, even when the server restarts between the
receipt and the grant.

### Deferred payments

Salaries and transfers are reserved first and collected once, even by a player who was away,
and never overdraw an account.

### Complete looks with a checkout

A character or a vehicle keeps its complete look in the database of the region, and one
price buys one complete look. An editor handles up to 128 controls of the face, the hair,
the body and the clothes.

### Support tickets

Requests from the players with roles, private notes and an audit, checked against the live
session at each action.

### Data replaced live

Queries and data are replaced while the server runs. Balances and reservations survive the
change and a restart.

### Timers on a budget

10,000 timers run in order and never early, with a limit of starts and of time for each
tick.

### Cleanup of abandoned vehicles

Removes the abandoned vehicles of the traffic near players, with protections, at most once a
minute in one place.

### A network that misbehaves on purpose

A UDP relay for tests adds delay, jitter, loss, disorder, limits and cuts, from named kinds
of lines, the same way each time.
