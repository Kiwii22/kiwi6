# The systems of kiwi6: the world

What the players of a server share and what the server sets: synchronisation, characters, vehicles, weapons,
places, the hour and the weather, and money.

This is one of the four pages of [The systems of kiwi6](SYSTEMS.md). Numbers are the defaults of the
code unless the text says otherwise, and a setting written as `[table] key` belongs to
`server.toml`. What is not finished is in one place: [In progress](SYSTEMS.md#in-progress).

* [World synchronisation](#world-synchronisation)
* [Players, characters and outfits](#players-characters-and-outfits)
* [Vehicles](#vehicles)
* [Weapons](#weapons)
* [Places, instances and doors](#places-instances-and-doors)
* [Hour, weather, streets and police](#hour-weather-streets-and-police)
* [Money and licences](#money-and-licences)

## World synchronisation

### Fixed tick

The world advances 30 times a second. The updates of the players are built in parallel on 4
threads. With 256 simulated clients, the 99th percentile of a tick stayed near 8 ms, a
quarter of the time it has.

The command `status` says how long what a player does waits on the machine, and how many ticks were late.
[A server that never stops](platforms/smooth.md) says what to do when everybody jumps at the same time.

* Set: `[sync] tick_hz` (10 to 240), `build_threads`.

### Interest management

Players and vehicles are sent up to 500 m away, people up to 300 m, objects up to 200 m.
Something leaves a little further than it enters, 10 percent, so that nothing blinks at the
edge.

* Set: `[world.relevance]`.

### Delta updates

Each client receives what changed since the last state it confirmed, in datagrams that fit
its own path. A lost datagram is never sent again: the next one carries the newest state.

### Priorities and budget

The budget of each player follows what their line carries, under a cap of 480 kbit/s. A tick
always has room for one full packet: with 60 ticks a second, that makes about 600 kbit/s. Within
the budget, the nearest, the fastest and the most important come first. Nothing waits more than
one second.

* Set: `[limits] max_downstream_kbps`.

### Smooth movement

Positions are placed between two known states on the clock of the server, over a delay that
follows the jitter of the line, between 50 and 250 ms. Each game then carries them on to the
present, on foot and at the wheel. The next state says where the others really were: the
difference is given back along their way, and nobody walks backwards. A vehicle follows the
curve on which it turns or brakes. Only a gap of more than 25 m is a jump.

Since 0.1.2, a start, a stop, a turn, a jump, a gesture or a wound does not wait for the next turn of the server, when
the server and both players have this version. The game tells it again at once when it is lost on the way to the
server, which passes it on at once to the players within 60 m, up to a limit for each player. The lights, the horn, the
siren and the doors of a vehicle, and the clothes, go the same way.

* Status: seen in the game on foot and at the wheel, with a simulated second player on the same computer. The lights,
  the horn, the siren, the doors and the clothes that do not wait ran outside the game only.

### Lost players leave the screen

A player whose line is cut stays where they were on the screens of the others, for twelve seconds at most since
0.1.2. After that, they and the vehicle that they drive are hidden: the server does it too after 15 s. They come back
with the connection, where the server kept them.

When it is your own line that is cut, the others stay on your screen for twelve seconds at most, since 0.1.2. Each one
goes on as soon as the server speaks of them again.

* Set: `[admission] resume_hide_s`.

## Players, characters and outfits

### Other players in full

Each player sees the others with their character and its variant, up to 32 pieces of clothing, the vest, the
weapon or the phone in hand, the weapons on the back and at the belt, and what they do: aim, shoot, walk, run,
jump, climb, fall, dive, reload, drive, get out of a vehicle by its door. Up to 128 players within 400 m, in the
street as inside a building. The game asks where they are at each of its pictures.

Since 0.1.2, the body of a player on foot is at their place, and its legs keep up. It climbs what they climb, falls
and gets up as they do. In the water it is at their place too, and as deep as they are. One who already runs when
you arrive can show behind it for an instant.

A player who crouches has a knee on the ground there. Since 0.1.2, one who walks crouched is seen crouched
too, at their place. One who aims keeps the weapon up, standing, walking, and once stopped. One who runs
holds it low. One who reloads does it with their hands, whatever the rest of their body does.

The head of a player who stands turns towards where they look. The thing in the hand of one who drinks, eats or works is the one that they hold in their own game, once the server and
both players have a version that is not older than 0.1.2. From the second time on, a weapon comes out in their hand as they take it. The mouth of a
player within 15 m moves while their voice is heard, whatever version they have.

One who gets into a vehicle walks to its door, opens it and sits down, and gets out by it, once neither player
has a version older than 0.1.2. In a roll or under a parachute, a player is seen where they are, without the movement. kiwi6 also has the
movement of one who slides over to the seat beside theirs, who jumps out of a moving car or who climbs a ladder: nobody
has seen these three in the game yet.

One who strikes is seen doing it: a punch, a kick, a shove, a guard, a dodge, a blade or the butt of a gun, once neither
player has a version older than 0.1.2. It is a movement and takes no health by itself. Whoever is hit by hand or by a bullet flinches, and
can still walk and strike back.

* Set: the replicated variable `game.recoil`. With `off`, nobody flinches.
* Status: seen in the game by one person, with a simulated second player: the knee on the ground, the walk of one who
  crouches, the climb, the fall, the swim, the blows, the door of a vehicle, the hands of one who reloads, the flinch,
  and the aim with a pistol and a rifle, from 6 and 30 metres. Not seen yet: a player who speaks, who drinks from the can
  that they really hold, whose weapon comes out as they take it, who changes seat, who jumps out of a moving car or who
  climbs a ladder, and `game.recoil` set to `off`.

### Names above the players

The name of each player stands above the head, for the 32 nearest within 120 m, with a gauge
of their health, a mark while they talk and the number that the server gave them. That number
is the one that commands such as `/give` ask for. A server may write [another name](#names-given-by-the-server)
there. The players in a vehicle have theirs too, one over the other, while it goes slowly: up to 40 km/h, or the
speed that the server sets.

* Set: the replicated variable `names.aboard_kmh`.
  [An example](SCRIPT-API.md#names-in-vehicles).

### Names given by the server

A resource writes the name that a player goes by on the server over their head, in place of the one of
their launcher: the name of a character, with a colour of its own if it wants. An empty name hides
everything over that player, who stays unknown until they say who they are. Each game shows what its own
pack asked, so two players may read two names over the same head.

* Scripts: `chat.set_tags` in a client pack, 64 names at a time.
  [An example](SCRIPTING-WORLD.md#names-over-the-heads).
* Status: seen in the game over a simulated second player, in several alphabets.

### Players on the map

The other players nearby can show as points on the map of the game. This is off by default:
the owner shows them to everybody, or a resource shows them to the players it chooses, such as
its moderators or a team. A point follows its player and leaves with them.

* Set: `[map] players`, read again by `reload`.
* Scripts: `map.players(on)` in a client pack.

### Map of the game

In free roam the whole map is open, with the icons of the places of the game, its shops and
its banks. A server in story mode keeps the map of each player, where the parts that they have
not been to are dark. After the session, the players find the map of their story as it was.

* Set: `[map] story` and `icons`, read again by `reload`.
* Scripts: `map.icons(on)` in a client pack. `waypoint()` reads the point that the player set.

### Characters

A server gives a player any character of the catalogue, 1,013 models with up to 128 variants
each, and reads back the one the game really shows. The player takes the body that the
character was made for, a man's or a woman's, so that the clothes fit. A menu asks how many
variants a model has, and offers no other.

* Scripts: the orders `dress` and `variants` of a server resource; `skin.set`, `skin.current`,
  `skin.preset` and `skin.variants` in a client pack.
* Status: the characters were seen in the game, and the number of their variants was right there for the five
  models tried.

### Outfits piece by piece

A look of up to 32 pieces goes on the character, from a catalogue of 6,311 wearables. The
answer lists the pieces the game really wears. A piece that did not go on is named with its
reason: made for the other body, unknown to the game, late, refused. Each piece is worn in a cut that
the game has for it, since 0.1.2: some shirts, hoodies and shoes showed holes. A new look can also take
off what the look before it left. A look that something cut short goes on by itself, for ten
minutes, and one that comes while the player is in a menu waits for its end. A player who comes back to
life has their look on again at once. A hat that they take off in the clothes menu of the game stays off,
and the pack hears of it. Only the resource that the server selected can read and dress a player. Clothes
follow the version of the game: after an update of the game, they can wait for a new version of kiwi6.

* Scripts: the orders `dress` and `look`; `skin.outfit` and the event `look_changed` in a client pack.
* Status: the looks were seen in the game. So was their return after a death, and a hat taken off in the menu
  of the game, which stays off. Glasses and a mask taken off there are still to see.

### Body shape and kept looks

A script makes twelve parts of the body thinner or fatter, slighter or stronger, as far as the
clothes still follow, and the players nearby see it. A script also keeps up to eight whole looks
of the character under a name, and puts one back on: a uniform for the shift, then the clothes
from before.

* Scripts: the order `body`; `skin.body`, `skin.keep`, `skin.restore` and `skin.forget` in a
  client pack. [Customising](CUSTOMISING.md#body) has the names and the values.

### Fitting room previews

A client script shows a model, a hairstyle, a colour or a whole outfit on the character,
turned to any angle. The player confirms before anything is worn.

* Scripts: `kiwi.fit`, `kiwi.style`, `kiwi.outfit`, `kiwi.offerwear`.

### Gestures, movements and objects

A resource gives its player a gesture over whatever the legs do: hands up, a wave, a finger
that points, arms crossed. The hands go up in a vehicle too, since 0.1.2. It changes the walk: drunk,
hurt, or lame of one leg. It plays a movement or a scenario of the game, and has its player sit on a
chair, a bench or a sofa that stands there. It hangs an object on a character, eight for each player at
most, or hangs one player on another: led by the side, carried on the shoulders, or held at a place it
chooses. In a house, it has the player sleep, take a shower, watch television, look in a fridge, wash
their hands or cook, always dressed. The players nearby see all of it.

* Scripts: `ped.pose`, `ped.walk_style`, `ped.sit`, `ped.home`, `anim.play` and `anim.scenario` in a client pack;
  `props.attach` and `attach_player` on the server, with
  [an example](SCRIPTING-WORLD.md#something-in-the-hand). The catalogue names 1,532 objects made to be
  held.
* Status: a player who sits was seen in the game, in ten postures. A kerb, steps or a low wall, a weapon
  in the hand of who sits, a player led or carried by another, and the gestures of a house are not yet
  recorded there.

### A gesture of two players

One player hands something over and the other one takes it, at the same moment and face to face. The
server names the moment by its own clock, which every game reads. Each game then turns its player to the
other one and stands them at the distance of the gesture, by 1.5 m at most and never through a wall. Since
0.1.2, their hands come closer. The same gesture does for a handshake.

* Scripts: `net.clock` on both sides, `pair.play` in a client pack.
  [An example](SCRIPTING-WORLD.md#a-gesture-of-two-players).
* Status: seen in the game with a simulated second player. A session with two real ones is
  [still to come](SYSTEMS.md#in-progress).

### A vest

A resource gives a player a vest with points. The character puts it on, the others see it, and its
points take the bullets, the blows and the explosions before the health, except on the head. The usual
vest holds 150 points. One without any left goes by itself.

* Scripts: `players.setArmour` and `players.armour` on the server; `armour.get` in a client pack.
  [An example](SCRIPTING-WORLD.md#a-vest).

### Appearance checked by the server

The server checks the model, the outfit, the weapon, the vehicle and the parts that each
client declares. What the player has no [licence](#priced-licences) for is removed before
anyone else receives it. Each game draws its own player by itself: this rule holds for what
the others see. It needs [game rules](HOSTING.md#game-rules): without any, nothing is closed.

### Solo save left alone

During a session, the automatic and scripted saves of the solo game are held back, so
playing online does not overwrite the progress of the player. The pause menu still saves by
hand. The place, the look, the health and the weapons of the story character are put aside on
arrival and given back at the end.

The game loads its last save once on the way into free roam and once on the way out, and the
story goes on from there. From one server to the next, the world stays: two such changes took
14 and 12 s in the running game. A server that keeps the icons of the game off, see the
[map](#map-of-the-game), skips both loads: the story then rests until the player loads a save.

### Free roam and story

A server runs in the world of free roam or in the world of the story. The menu shows it and
filters by it, and the client refuses a server whose declarations contradict each other.
Free roam opens the orders on vehicles, looks and weapons. No mission of the story starts
there, and none puts its marker on the map. The shops of the game and its photo mode still
work.

* Set: `[listing] world` and the published variable `game.mode` (`freeroam` or `story`).

## Vehicles

An order is a message that the resource named by `game.staff` sends to the game of one
player, and the game answers with what it did. [Customising](CUSTOMISING.md) describes every
order. [Fleet](SYSTEMS-GAMEPLAY.md#fleet) sends them for the other resources.

### Vehicles on order

The server makes a vehicle appear beside the player, on the street, or at an exact place up
to 80 m away, with a list of parts and a plate of 1 to 8 signs. The answer names what was
really fitted and what the plate says. Anything that blocks the order, such as a place already
taken, comes back with its reason. A boat, a plane, a helicopter and a trailer come out at an exact
place only: a boat on water deep enough for it, an aircraft on level ground. Some models have
versions, such as a patrol car with its markings and its siren, and the order names one.

* Scripts: the order `create`, or `exports.fleet.give`.

### Parts on order

Up to 320 parts per order on a vehicle that is already there: fit them, keep only those,
read what is fitted, list what each slot accepts. The catalogue matches 36,566 parts to 325
vehicle models, in 198 slots and nine groups, from the engine and the wheels to the paint, the
lights and the plates.

* Scripts: the orders `fit`, `read` and `slots`, or `exports.fleet.fit`.

### Vehicles that nobody drives

A resource puts a vehicle in the street for everybody, and one whose driver left stays there. Every game
around makes it from what the server knows: its place, its parts and its paint, its plate, what is broken
on it, its health, its tank and its lock. A motorcycle rests on its stand, a damaged vehicle looks
damaged, and a wreck does not start until somebody repairs it. One that nobody drove yet has the paint,
the rims and the plate of the first game that drew it, for every player. The first player who gets in
drives it. A game shows the 24 nearest, 200 m away at most.

* Scripts: `entities.create("vehicle", model, x, y, z, options)`, with `car_lock` and `car_set_fuel`, on
  the server. [How it works](SCRIPT-API.md#vehicles-that-nobody-holds).
* Set: `[cars] abandoned_s` (180), how long one stays after its driver left.
* Status: seen in the game by one person. A car that the server set down, and one that its driver left, stand
  on the road at their place. When the player comes back from afar, each is there once, with the same paint
  and the same plate, on its wheels within six seconds. A helicopter that its pilot left is there once too. A
  player who gets in one that nobody has driven yet, several players around one, a motorcycle on its stand and
  the damage are still to see.

### Tuned vehicles for everyone

The vehicles of the other players show up to 512 fitted parts, their six doors and their
engine. They also show what the driver does and what happens to them: headlights, full beam,
indicators, siren and horn, broken windows, doors torn off and flat tyres. Parts go on 8 at a
time every 125 ms, so a fully tuned vehicle never stalls a frame. The game does not let anybody
read dents and dirt: each player keeps their own.

The front wheels of the 12 nearest cars, 60 m away at most, turn as much as the bend asks, and point ahead on
a straight road. Since 0.1.2, the brake lights of a car come on with the foot of its driver, and its engine works as
the driver speeds up, once the server and both players have this version. That is for cars alone.

* Status: the front wheels were seen in the game by one person, from outside and from the seat of a passenger,
  with a simulated driver. The brake lights and the engine are still to see, with a real driver.

### Passengers

Passengers sit in the vehicle of the driver and move with it. Each game names the driver that
its player rides with, so two identical vehicles side by side are never mixed up. When two
players claim the same seat, every game settles it the same way.

When a client does not name the driver, kiwi6 finds the vehicle of the passenger by its model,
its place, its speed and its direction.

* Status: the named driver is not yet recorded in a running game.

### Room for the vehicles

The game keeps about a hundred vehicles made by scripts, and kiwi6 shares these places out. The
player's own vehicle and the one they ride in always find one. Then come up to 80 copies of the
vehicles of the others, the nearest first. A vehicle that its driver left stays for 3 minutes.

* Set: `[cars] copies`, `keep_own`, `keep_ride`, `priority_m`, `abandoned_s`, read again by
  `reload`.

### Control of the vehicle

The pack that the server chose reads the health of the body and of the engine and the plate, starts and
stops the engine, repairs, opens doors, sets the hazard lights, changes the power (1 to 1.5), the top speed
(0 to 25 percent more) and the grip (0.4 to 1.5, road vehicles only), holds the siren with or without its
sound, sounds the horn, has the traffic make way, and clears the street of the traffic of the game. For a
race, it lets the vehicles of the other players through without a shock. It also lights the indicators of
one side, turns a searchlight to where the driver looks, for everybody to see, says which seats are free,
and reads what the player does with the wheel and the pedals.

All who sit in a vehicle hear the station of its driver, with nothing to set. The driver switches the
radio off and on for everybody, and a passenger can switch it off for themselves alone. Any pack reads the
radio, and one that runs in the game of the driver tunes it for all of them. A pack adds stations of its
own, eight for a server, and plays its music there: all who sit in the vehicle hear the same moment.

* Scripts: `car.health`, `car.plate`, `car.engine_async`, `car.repair_async`, `car.door_async`,
  `car.lights_async`, `car.spotlight`, `car.horn`, `car.emergency`, `car.seats`, `car.controls`, `car.tune`,
  `car.contacts`, `car.clear_street`; `car.radio`, `car.set_radio` and `car.add_station` for
  [the radio](SCRIPTING-WORLD.md#one-radio-in-a-car), with [an example](systems/radio.md).
* Set: the published variable `game.arrival`. [Scripting](SCRIPTING.md#vehicle) lists every
  function.
* Status: the one radio was seen in the game by one person, at the wheel and beside a simulated driver: the
  station, the silence, the music again, and a passenger who switches theirs off alone. Nobody has listened to
  it there yet. The change of grip, the sound of the siren, the indicators of one side, the searchlight, the
  horn and a station of the server are not yet recorded in a running game.

### Care of the vehicles

A player on foot repairs a vehicle of the server that they stand by, or puts it back on its wheels,
whoever brought it out. The server checks the distance and that nobody is at the wheel, and takes three
orders at once from a player, then one a second. A server that sells its repairs keeps them for its own
resources. The stock cars of the police, which wait for a key that nobody has, start like the others when
the server brings them out.

* Scripts: `car.near`, `car.repair`, `car.upright` and `car.unlock_keys` in a client pack;
  `car_repair` and `car_upright` on the server.
  [An example](SCRIPTING-WORLD.md#the-care-of-a-vehicle).
* Set: `[cars] player_repairs`, read again by `reload`.
* Status: seen in the game: the repair, a vehicle put back on its wheels, and six cars of the police that
  started without their key. A server that keeps the repairs for its resources is not recorded there yet.

### Locks, tanks and seats

A vehicle on order belongs to the server. A resource locks it: nobody gets in, and whoever sits inside may
get out. The players of the bridge are not told of the lock. It fills the tank, which empties with the
distance: a full one lasts 60 km, and an empty one can stop the engine. It knows who sits where, seats a
player and makes them get out by the door. It also seats somebody who is kept down or carried, such as a
patient in an ambulance. The fuel gauge of the game follows the tank.

* Scripts: `car_lock`, `car_locked`, `car_set_fuel`, `car_fuel` and `players.car` on the server;
  `car.fuel`, `seat.put` and `seat.leave` in a client pack.
* Set: the variables `fuel_range_km` (60) and `fuel_empty_stops_engine`.

### Paint and engine from the server

A workshop paints a vehicle with one call, and everybody who sees the vehicle sees the nearest colour that
the game has. The server also says how one vehicle runs, its power, its top speed and its grip, for whoever
takes the wheel, and its own limits of speed follow. It keeps an engine off, for a breakdown or a bill to pay.
It breaks the tyres, the doors or the windows of a vehicle, and puts them right one at a time.

* Scripts: `car_paint`, `car_tune`, `car_tuned`, `car_props`, `car_engine`, `car_break` and `car_mend` on the
  server. Examples: [the paint](SCRIPT-API.md#painting-a-vehicle), [the
  engine](SCRIPT-API.md#tuned-and-worn-vehicles), [the
  parts](SCRIPT-API.md#parts-that-break), and the workshop of
  [Fleet](SYSTEMS-GAMEPLAY.md#fleet).
* Status: not seen in a running game yet.

### Five garage places

Each player has five numbered places in each instance. They keep the vehicle the player
drives with its parts and its plate, put the parts back on the same model, or bring the
vehicle itself when the server allows it.

* Players: `/garage save|load|spawn|clear <1 to 5>`. `/garage` alone belongs to
  [Fleet](SYSTEMS-GAMEPLAY.md#fleet).
* Set: `garage` and `spawn` in the [game rules](#priced-licences).

## Weapons

Orders work as they do for [vehicles](#vehicles). A client pack is the part of a resource
that runs in the game: see [Scripting](SCRIPTING.md).

### Weapons on order

The server gives one of 117 weapons with 1 to 9,999 rounds, as far as the game lets a character
carry them, puts it in hand or leaves it in the bag, lists what the player carries and reads the
magazine. Each answer says what the game really holds.

* Scripts: the orders `arm`, `kit`, `arms` and `inspect`, or `exports.fleet.arm`.

### Weapons in a client pack

The pack that the server chose gives, equips and fills the weapons of its own player, and
takes one away, in the hand or stowed. When the game cannot do something, the pack hears in a
few words why.

* Scripts: `weapon.give_async`, `weapon.equip_async`, `weapon.remove_async`,
  `weapon.carried_async`, `weapon.inspect_async`, `weapon.kit_async`, `ammo.fill_async`,
  `ammo.stock_async`.
* Set: the published variables `game.arrival` and `game.staff`.
  [Scripting](SCRIPTING.md#weapons) lists every function.

### Weapons of the server inventory

A server that keeps its own inventory lists the weapons of each player. A weapon that is not
in the list, and its shots, are never shown to the others. A client pack can go further in the
game of the player: such a weapon does not fire, is put away, then leaves the character,
wherever it came from. That is off until the pack asks for it.

* Set: `inventory_weapons = true` in the [game rules](#priced-licences).
* Scripts: `players.setWeapons(id, keys)`, 128 keys at most; `weapon.inventory_only(true)` in a
  client pack.

### Weapons on the back and at the belt

The others see the weapons that a player carries without holding them, as the game of that player shows
them: two long guns on the back, and a handgun in the holster of an outfit that has one. A resource hides
those of one player, such as an officer in plain clothes, and a setting hides those of everybody.

* Scripts: `players.hideHolstered` on the server.
  [Weapons out of the hand](SCRIPT-API.md#weapons-out-of-the-hand).
* Set: `[weapons] holstered`, read again by `reload`.
* Status: no session of the game has shown it yet.

### Parts for the weapons

A server has parts of its own for the weapons: a lamp, a scope, a colour. The player and the others see
them on the weapon in the hand. They are looks: the shots, the sound and the rounds stay as they are. A
server offers 64 parts, a weapon takes 6, one in each slot, and the player may put on those that the
resource leaves open.

* Scripts: `weapons.addPart`, `players.fitWeapon`, `players.weaponParts`, `weapons.tints` and the event
  `player_weapon_part` on the server; `weapon.parts` and `weapon.fit` in a client pack.
  [An example](SCRIPT-API.md#parts-of-the-weapons).
* Status: seen in the game by one person: an object on a rifle, which follows it as its player walks, aims and
  shoots, on their own weapon and on the one of a simulated second player. Before 0.1.2, a colour did
  not show. The new way to put one on was seen in the game, and a colour that a resource gives is still to be
  seen there.

### Ammunition

A resource adds rounds to a weapon that the player has, or has the game count them, and hears the answer.
The count is the word of the game: a server where rounds are worth something keeps its own.

* Scripts: `players.giveAmmo`, `players.readAmmo`, `players.ammo` and the event `player_ammo`.
  [An example](SCRIPT-API.md#ammunition).
* Status: no session of the game has shown it yet.

## Places, instances and doors

### Instances

A player, a house, an interior or a match moves to its own copy of the world. Players of one
instance never see, hear or touch those of another.

* Scripts: `players.setBucket`, `players.bucket`.
* Console: `bucket <player> <instance>`.

### Moving a player

The server moves a player to a point, on the ground under it or at an exact height. A cover
hides the screen while the place loads, and the checks of the server are told in advance. A driver
takes the vehicle along, or leaves it behind when the server says so: to a prison or to a hospital, a
player comes alone and on foot, and the server then hears whether they are there, or why not.

* Scripts: the order [`travel`](CUSTOMISING.md#travel), with `on_foot`, and `players.expectMove` on the
  server. A client pack brings its player to the place of arrival with `teleport.to`, once.
* Status: the travel that leaves the vehicle behind is not yet recorded in a running game.

### Arrival chosen by the server

One resource chooses where each player arrives, once, however long their game takes to load. A cover with
artwork hides the trip, and the game starts loading the place while the player is still in the menus. The
server lets that landing pass for the time that the resource says, 300 s at most. A resource may ask once
more for an arrival that the game could not make, for the same place or for another.

* Set: the published variable `game.arrival`, with the name of the resource.
* Scripts: `players.expectArrival` on the server, then `teleport.to` in a client pack or
  `kiwi.arrive(x, y, z)` in a plain client script.

### Doors

Every door of the map has a number, the same for every player. A resource locks it for everybody, hands
out its keys, has it close by itself after a passage, or keeps it open or shut. Whoever is inside still
gets out, unless the resource wants a cell. A pack finds the doors near its player. A resource keeps
1,024 doors and the server 2,048, with 256 keys for each.

Since 0.1.2, a door that no resource holds is shared too: when a player pushes it, it opens for the players within
60 m, and shuts behind that player, once the server and both players have this version. Who comes later finds it
as it is.

* Scripts: `doors.lock`, `doors.key`, `doors.open`, `doors.list` and the event `door_moved` on the
  server; `world.doors` in a client pack. [An example](SCRIPTING-WORLD.md#doors).
* For one player alone, a plain client script holds a door that it finds by its model within 2.5 m of a
  point: `kiwi.door(slot, model, x, y, z, state)`. [Homes](SYSTEMS-GAMEPLAY.md#homes) builds its front
  doors on it.
* Status: the door of a shop and a gate were seen in the game by one person, with a simulated second player who pushes
  them. Not seen yet: a real second player who does it.

### Objects of the server

A resource stands an object in the world: the furniture of a house, a bag on the ground. Every player
near it sees it, up to 200 m away, solid or not, with the words of its action key. The server hears who
pressed, and only the first one can take what lies there. A resource may show an object to some players
only, 16 at most, and the games of the others hear nothing of it. A resource places 4,096 objects, the
server 8,192, and a player sees the 128 nearest ones.

* Scripts: `prop.place`, `prop.set`, `prop.remove` and the event `prop_interact` on the server;
  `prop.near`, `prop.prompt` and `prop.use` in a client pack.
  [An example](SCRIPTING-WORLD.md#objects-that-everyone-sees).

### Previews, scenery and the view

A pack shows its player where an object would stand, half transparent, before the server places it. It
knows what the player looks at, how large a model is and where the ground is. It takes the furniture of
the game off the screen, and holds the view of the player for a shop window or a scene, up to 60 m
away. All of it is for that player alone, and ends with the resource.

* Scripts: `props.create`, `props.aim`, `props.dimensions`, `props.ground`, `world.hide` and
  `camera.set` in a client pack. [Examples](SCRIPTING-WORLD.md#a-place-chosen-by-the-player).

### Houses furnished otherwise

The game keeps what stands in a house in sets. A pack turns them on and off around a place: the house
is empty, or in another style, for the players that its server chooses. It is as before when the resource
stops. The server also hears which house of the game a player is in, as the game of that player says it.

* Scripts: `world.interior`, `world.interior_state` and `world.interiors_clear` in a client pack;
  `players.interior` on the server. [An example](SCRIPTING-WORLD.md#another-style-for-a-house).

### Characters for one player

The customer who waits for a taxi, the shopkeeper, the guard at your side: a pack stands them in the game
of its player alone, 16 for a pack and 32 in all. They walk around what is in the way, ride beside a
player or behind, follow one on foot, and do a scenario of the game. Nothing hurts them, a real player
always has the seat first, and they go with the pack. A pack also lists the people of the game around,
and has the guards and the police of the game leave its player alone.

* Scripts: `peds.place`, `peds.ride`, `peds.chase`, `peds.scenario_at`, `peds.act`, `peds.near` and
  `peds.ignore_player` in a client pack. [An example](SCRIPTING-WORLD.md#characters-for-one-player).
* Status: seen in the game, except the list of the people around, and the guards and the police that leave
  the player alone.

### Animals for one player

A dog that follows, a cat on a wall, a hen in a yard: a pack places the 112 animals of the catalogue as it
does the characters, in the game of its player alone. They sit, lie down, eat and bark, follow a player at
the same pace, go to somebody, threaten without hurting, and stand on the back of a truck. The pack counts
the hits of its player on them. Nobody rides one: the game has no function for it.

* Scripts: `peds.place`, `peds.act`, `peds.chase`, `peds.go`, `peds.look`, `peds.meet`, `peds.attack`,
  `peds.ride` and the event `ped_hit` in a client pack.
  [An example](CLIENT-API.md#animals-for-one-player).
* Status: tried in the game with a tool of the engine: their models, the ground under them and the way they
  follow. The rest is not recorded there yet.

### Characters that everybody sees

The guards of a hideout, a fugitive, a client who waits, a dog: a resource puts characters in the world,
and every player near one sees it at the same place, doing the same thing. They stay, walk, follow, guard
a place, attack, flee or drive. The server keeps their health and says who hurt them and who killed them.
A fall hurts them too, when the resource wants it. The game of a player near one moves it, and another one
takes over when that player leaves. The server holds 256, a resource 128, and one game moves 16. With 100
simulated players around 256 of them in one street, 99 ticks out of 100 took less than 6 ms.

* Scripts: `peds.create`, `peds.go`, `peds.follow`, `peds.guard`, `peds.attack`, `peds.flee`,
  `peds.drive`, and the events `pedHurt`, `pedFell`, `pedKilled`, `pedDone` and `pedGone` on the server.
  [An example](SCRIPT-API.md#guards-fugitives-and-other-characters).
* Status: tested with simulated players, not seen in a running game yet.

### Counters of the shops

A server keeps its own shops at the counters of the game. The pack says where they are and hears when the
player stands at one. It puts the shop of the game to sleep there, or hears what that shop sold and gives the
money back. It also reads what the player carries. The server hears of a robbery of a shop of the game: where
it was, how long it lasted and what was taken.

* Scripts: `shops.place`, `shops.block`, `shops.sales`, `shops.refund`, `inventory.watch` and
  `inventory.list` in a client pack; the event `shop_robbed` on the server.
  [A whole example](systems/counters.md).
* What a game says is never a proof: the server checks the place, takes its own price and says no.
* Status: no session of the game has shown it yet.

### Lights and fireworks

A resource puts lights in the world for everybody: a sign, a stage, a runway, 256 for a server and the 16
nearest on the screen. It also fires fireworks, a ball, a ring or a willow of any colour, seen from a
kilometre away. They hurt nobody and break nothing.

* Scripts: `light.set`, `light.clear` and `world.firework` on the server.
  [An example](SCRIPT-API.md#lights-and-fireworks).
* Status: no session of the game has shown it yet.

### What breaks in the town

A post that one player breaks still stands for another. A resource that asks for it hears what broke and who
did it, and has every game around mend it.

* Scripts: `world.watchBroken`, `world.broken`, `world.mend` and the event `prop_broken` on the server.
  [An example](SCRIPT-API.md#what-breaks-in-the-town).
* Status: no session of the game has shown it yet.

### Objects, people and parked vehicles

A plain client script places objects, people and parked vehicles in the world of its own player: 32 slots
per resource, shown from 100 m, solid when asked. A vehicle stands at the height that the script gives, or on
the ground there.

* Scripts: `kiwi.prop`, `kiwi.npc`, `kiwi.parked`.

### Markers, labels and map marks

Each client pack holds up to 16 shapes on the ground, 16 texts in the world and 256 marks on
the map, and it can light a place. A mark takes one of the icons of the game and a colour. The
nearest 16 shapes and 16 texts show, and all of it ends with the resource.

A script also puts the point that the player sets on their own map, and takes it away.

* Scripts: `marker.set`, `label.set`, `light.set`, `map.marks`, `map.waypoint`, `map.route`.
* A plain client script has `map.route`: a point with the look of the one that players set on
  their map. Whether the game draws the way to it is not yet recorded in a running game.

### A street, the water, a safe place

A pack asks the game for the nearest street where a vehicle fits, with its direction, for the height of the
water, or for a place where a player can stand. Near a road, that place may be a pedestrian crossing, which
the game counts as a pavement. The game looks in the world that it loaded, around the player.

* Scripts: `world.road`, `world.water_height` and `world.safe_spot` in a client pack.
  [The answers](CLIENT-API.md#the-map-and-the-world).
* Status: seen in the game by one person: the height of the sea, and a safe place near a road and near a
  house. The street under a bridge is still to see.

### Passages

The player types `/enter <name>` at an entrance, and the resource has five seconds to take
them through. No script can move a player this way without that command.

* Scripts: `kiwi.passage(id, x, y, z, heading)`.

### Protection and health

The server protects a player for up to 5 minutes. A client pack heals its own player or gets them back up,
protects them for as long as it runs, or keeps them down until help comes, on their screen and on the
others. The server brings back to life whoever is down, those that a pack keeps there too. A protection or
a hold ends with the resource. Any pack reads the health of its player, and the breath they have left.

* Scripts: the order `protect` and the functions `down`, `players.heal` and `players.revive` on the
  server; `health.set`, `health.revive`, `health.down`, `health.hold`, `ped.set`, `health.sample` and
  `stamina.get` in a client pack.

### Return marker

Each player saves one private return marker per instance and shows it again on the map.

* Players: `/home`, `/home save`, `/home clear`.
* Set: `homes` in the [game rules](#priced-licences).

### Orders that never pile up

An order that the game did not take within 40 s is answered, not left hanging: a game that
loads or is paused takes it late. The work of a resource stops with it, and the next order waits
for the one before.

## Hour, weather, streets and police

The server sets the world once and every game follows it. Each setting is left out by
default, which leaves the game as it is. At the end of the session the game gets its own
world back. [Environment](server/ENVIRONMENT.md),
[Police](server/POLICE.md).

### One hour for everyone

One clock for everyone: the hour at the start, and the length of a minute, from 0.1 s to an
hour. At 2,000 ms a day lasts 48 minutes. Zero stops the clock.

* Set: `[environment] time`, `minute_ms`.
* Scripts: `world.setTime`, `world.setMinuteMs`.

### Nine weathers

Sunny, clear, clouds, overcast, fog, drizzle, rain, thunder and hurricane. Every player sees
the same sky, and a change reaches those who are there at once.

* Set: `[environment] weather`.
* Scripts: `world.setWeather`.

### Streets

The vehicles and the people that the game puts in the streets, each from 0 (none) to 1 (as
many as the game does alone). Since 0.1.2, a circle of the map can have shares of its own: the
square where the players meet, the street of a market. At 0 the streets are empty, and nobody
vanishes in front of a player. Since 0.1.2 too, players who are near each other share a part of them, and of the parked cars. A host can turn that off.

* Set: `[environment] traffic`, `people`, and `[[environment.calm]]` for each circle, 32 at most.
* Scripts: `world.setTraffic`, `world.setPeople`, `calm.set`, `calm.clear`, `calm.list`.
* Status: the circles, and what the game used to leave in the streets at 0, are tried with a
  stand-in for the game. Nobody has seen them in the game yet.

### Police of the game

A server whose players do the police work turns off the officers of the game and the wanted
level, or sets its ceiling from 0 to 6. The game can still bring an officer back by itself,
so the client repeats the order during the session.

A resource also reads and gives the wanted level of one player, has the police leave a player alone, and
hears when a level changes, when the police arrests a player, and when a player kills a passer-by. When it
takes the level away, the officers who are there leave the player alone.

* Set: `[police] officers`, `max_wanted`.
* Scripts: `wanted.get`, `wanted.set`, `wanted.clear`, `world.set_cops`, and the events `wanted_changed`,
  `player_busted` and `ped_killed`. [An example](SCRIPT-API.md#the-police-of-the-game).
* Status: the level that a resource gives was seen in the game by one person. The officers who leave the
  player alone when the level goes, and the police that comes back once the resource lets it, are still to see.

### Phone of the game

A server that draws a phone of its own keeps the one of the game closed, for everyone or for one
player from a script. The button still reaches your resources. Left out, the player keeps the
phone of the game, and the others see it in their hand. [Phone](server/PHONE.md). A resource can
also put [a page of its own](SYSTEMS-PLAYERS.md#a-page-on-the-phone) on it.

* Set: `[phone] game` and `shown`, read again by `reload`.
* Scripts: `input.game_phone` and `phone.page` in a client pack.

## Money and licences

### Accounts

Off by default. Once `[money] enabled` is `true`, the server keeps 1 to 8 accounts for each
player, cash, bank and dirty money unless you name others, with bounds for each. A transfer
moves both sides or neither. Amounts are whole numbers of the smallest unit, so nothing is lost
in rounding. When a game makes a character again, with a wallet that is empty for a while, no account
moves for it.

* Set: the table `[money]` and `[[money.accounts]]`; `settles_s`, the seconds that a character has to
  settle (30).
* Scripts: `money.get`, `add`, `remove`, `set`, `move`, `transfer`, `exchange`.
* Console: `money <player>`. [Money](server/MONEY.md).

### History of every change

Each change is written with its source and its reason, and kept 90 days. Scripts and the
console read the newest first.

* Set: `[money] log_days`.
* Scripts: `money.history`.
* Console: `money <player> history`.

### Priced licences

Characters, outfits, weapons, vehicles, parts, home marker, garage and vehicle spawn. Each
family is open, closed or sold once, in credits that exist on this server only and are apart
from the [accounts](#accounts). The player types the exact price to confirm, pays once, and
keeps the licence under their key. The same table gives the menu of actions of the server: 12
cards at most, each with a picture.

* Players: `/shop`, `/buy <name> <price>`, `/menu`.
* Set: the table `[game_rules]`, or a file named by the variable `KIWI6_GAME_RULES`.
  [Hosting](HOSTING.md#game-rules) shows both.
