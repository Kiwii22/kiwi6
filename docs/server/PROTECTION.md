# The protection of your server

A server decides, subject by subject, what it accepts from the games of its players: the mods
they bring, the vehicles and objects their games create, the weapons in their hands, their
health, their moves, their hits and the money their games earn. `[protection]` holds these
choices in one table, with a preset for the common cases. A roleplay server whose resources run
everything blocks what they do not give; a server of mods accepts it all and only wants to know.

```toml
[protection]
preset = "protected"
teleport = "watch"
```

The file that `init` writes holds the table as a comment: uncomment `[protection]` and the lines
you want.

## Subjects

Each subject takes one of four words:

| Word | What the server does |
|---|---|
| `allow` | Accepts it, and says nothing. |
| `watch` | Accepts it, and tells the resources. |
| `block` | Corrects or refuses it, and tells the resources. |
| `kick` | The same as `block`, and a player that is blocked again and again leaves: see [putting a player out](#putting-a-player-out). |

| Subject | What it covers | `block` |
|---|---|---|
| `mods` | The mods a player may bring: `none`, `listed` (those of `[admission.mods] allow`) or `any`, in place of the three words. [MODS.md](MODS.md) has the rest of that table. | |
| `entities` | The vehicles, the people and the objects that the game of a player creates. | The game creates none: the resources do. |
| `weapons` | A weapon in hand that no resource gave with `players.setWeapons`, and a hit with one. | The weapon is hidden from the other players, the client refuses it to the scripts, and its hits reach no resource: those on another player, once a resource has called `players.setWeapons` for the one who strikes. A client script that calls `weapon.inventory_only(true)` also has it put away: it does not fire. |
| `health` | Health that rises faster than a game gives it back, or over `max_health`. A meal or a drink gives 50 at once, then the game may give 20 a second: `health_slack` and `health_gain_per_s` of `[world.validation]`. A second meal within two seconds is a break, and so is a health that climbs fast by small steps. A revival, where the game brings back a character that died, is none. Also [a health that no hit lowers](#a-health-that-no-hit-lowers), which is only told. | The server holds the health of each player itself, and puts it back: see [below](#the-health-that-the-server-holds). |
| `teleport` | A move longer than any speed allows. | The server holds the player where it was, for everybody, and orders its game back there: see [below](#a-player-that-is-put-back). |
| `speed` | A speed that nobody holds for several seconds: see [below](#a-speed-that-nobody-holds). | The game is ordered to bring the player back where it began, with what it drives. |
| `damage` | The hits between players, and the ones that no game does: see [below](#the-hits-that-no-game-does). `watch` is no word for it: the server does not see the hits that the games decide. | The server decides each hit: a resource answers them. The ones that no game does never reach it. |
| `money` | What the game earns beyond the bounds of `[money.game]`. `kick` is no word for it. | The change is refused. |

## Presets

| Subject | `protected` | `modded` | `open` |
|---|---|---|---|
| `mods` | `listed` | `any` | `any` |
| `entities` | `block` | `watch` | `allow` |
| `weapons` | `block` | `watch` | `allow` |
| `health` | `watch` | `watch` | `allow` |
| `health`, over `max_health` | `block` | `watch` | `allow` |
| `teleport` | `block` | `watch` | `allow` |
| `speed` | `watch` | `watch` | `allow` |
| `damage` | `block` | `allow` | `allow` |
| `money` | `block` | `watch` | `allow` |

`protected` is for a server whose resources give the weapons, create the vehicles, the people and
the objects, and answer the hits (`kiwi6:hit`): a server whose resources do not writes the line
of that subject, or its hits never land and its players hold no weapon. Its resources also tell
every move they make (`players.expectMove`, `players.expectArrival`): a player that something else
moves is brought back, or on to the place where a resource awaits its landing. It also refuses the
player whose refused mods would stay on (`[admission.mods] action = "disable_or_refuse"`).
`health` stays `watch` there because a resource that heals or revives a player raises its
health: the server does not take that back. No care goes over `max_health`, so that part stays
blocked. A `health` line decides both. A line written in the table wins over the preset. A server
whose `[world.validation] max_health` is `0` sets no highest health: nothing goes over it, and the
variable `protection` says `max_health=allow`. A preset never loosens a bound that `[money.game]`
writes itself (`max_income` or `max_income_per_hour`): what the game earns beyond it stays
refused, and the variable says `money=block`, unless the table writes its own `money` line.

## Trying it first

`trial = true` blocks nothing and puts nobody out. Where the server would have, the resources hear
`ruleBroken` with the action `trial`, and the log says it too. Turn it on with the table that you
want, play for a few days, then take the line out once every line of the log is a cheat:

```toml
[protection]
preset = "protected"
speed = "kick"
trial = true
```

A game that goes on is not brought back during a trial, so it may be told more often than it would
be. The hits stay the server's to decide, and the wrong ones go through. No mod is refused nor kept off
either: the log names those that would have been. `trial = false` in `[admission.mods]` keeps the mods
out of the trial. Like the rest of the mods, their trial begins and ends with a `reload`, for the players
who join from then on.

## Putting a player out

The server puts nobody out unless a subject says `kick`. It then blocks as `block` does, and counts:
a player blocked `kick_after` times in `kick_within_min` minutes, all subjects that say `kick`
together, is disconnected with a message. It is no ban: it may come back at once.

```toml
[protection]
preset = "protected"
teleport = "kick"
speed = "kick"
kick_after = 3         # from 1 to 100; 3 unless written
kick_within_min = 10   # from 1 to 1440; 10 unless written
```

The resources hear the last break, then `ruleBroken` with the action `kick`, the count in `value` and
the minutes in `limit`, just before `playerLeft`. What is only told (`watch`, `trial`) never counts, nor
does anything for a role with `anticheat.exempt`. The suspicion score and the threshold of
`[world.validation.sanctions]` are apart, and unchanged.

## The players of a gateway

A player who comes in through the gateway from the other client is held to the same lines. Its game
does not take every order of the server: a teleport is followed after three orders that it left out,
and what it shows of a hit is judged more widely. `[protection.gateway]` gives such players lines of
their own, for `weapons`, `health`, `teleport` and `speed`; the others come from the table:

```toml
[protection]
preset = "protected"
speed = "block"

[protection.gateway]
teleport = "watch"
speed = "watch"
```

The server knows the players of its own gateway wherever they come from. Another program only says
that it is a gateway, so it is believed only on the computer of the server, or behind an address that
`[network] shared_addresses` lists: write there the address of a gateway that runs on another machine.
Any other is held to the lines of the native client.

## Forbidden models

A game shows the others the person its player plays, the vehicle, its trailer, the weapon in hand,
the clothes and the parts of the vehicle, each as the number that the game knows it by. A list
takes some of them off, whoever shows them and whatever the resources gave:

```toml
[protection]
forbidden_models = ["362c337e", "13bb5f7616899f6d"]
```

Each number is written in hexadecimal, 16 digits at most. The others then see the usual character
in place of a forbidden person, a player without vehicle or without weapon, a vehicle without its
trailer, and the rest of the clothes and of the parts. The built-in garage does not give a
forbidden vehicle back. The resources hear `ruleBroken(player, rule, "block", value)` with the rule
`ped`, `vehicle` or `weapon`: another model a second later at the earliest, the same one a minute
later. `value` is the number of the model, or `nil` when it is too long for a script; the log of
the server always has it. Clothes, parts and trailers are taken off without a word.

The list holds for what a game shows of its player. A vehicle of its streets that a resource wants to
take over (`car_adopt`) is refused when its model is on the list, and comes without the parts that
are. The entities of `entities.create` belong to the resources, and `entities` above decides those
that a game creates.

## The health that the server holds

The line `health = "block"` of the table turns it on, by a variable. A file that declares the variable
itself decides: `0` keeps the line without it. `[world.validation.rules] health = "correct"`, or a level
that blocks it, does not turn it on: a configuration written before the variable existed behaves as
it did, and writes the variable to have it.

```toml
[[convar]]
name = "anticheat.server_health"
value = "1"
```

With the variable, `health = "block"`, and a server that decides the hits (`game.hits` set to
`server` and sent to the clients), the server keeps its own count of the health of each player:
the last health it accepted from the game, less every hurt that a resource ordered (`staff:hurt`)
and that the game has not shown yet. The other players and the resources are shown that count, at
once. A hurt that leaves none kills at the next state of the game, which shows that it listened:
the others then see the character dead, whatever its game says, and the resources hear
`playerDied`. A game that paused or lost its line meanwhile is not killed.

A player who stands still, on foot or in a parked car, is held like one who moves as soon as its client
heard a first hurt: for ten seconds after each one it tells the same state again every 200 ms instead of
once a second, as long as its game draws one picture after the other and no arrival, travel or client
script shelters the character. An older client tells it once a second, and such a player is forgiven
every hurt.

A game that keeps more health than the server holds is told twice. After 1.5 s the server gives
it, as the highest health it may have, what it accepted less the hurts that waited that long: a
client that applies the ceiling of health lowers its game to it. After 4 s the resources hear
`ruleBroken(player, "health", "block", value, limit)`, with the health that the game tells and
the one that the server holds, once a second at most while it lasts. These reports stay out of
the score of the player, so `kick_at` never acts on them: the resources decide.

What is never taken for a break:

| What happens | Why it is none |
|---|---|
| The game loses health by itself: a fall, a fire, a crash. | Every loss is accepted. |
| The game gives health back by itself: a meal, a drink, or little by little. | `health_slack` at once and `health_gain_per_s` over time cover it: 50, and 20 a second, unless `[world.validation]` writes them. |
| A resource heals the player. | It says so: see below. |
| The game gives a new body its full life, up to 170: an arrival, another character. | It does so once in ten seconds at most, from a health of 100 or more. |
| A resource repairs a vehicle. | Its owner still tells the old health for a moment. |
| The character dies, and its game brings it back. | A revival starts a new count from what the game says, once the server takes it: see [the return of a dead player](#the-return-of-a-dead-player). |
| A resource moves the player, or waits for its landing (`players.expectMove`, `players.expectArrival`). | The game is believed meanwhile, and no hurt counts until 10 s after. |
| A resource protects the player (`staff:control` with `protect`). | No hurt counts until the protection ends. |
| The game is in its pause menu or its map, plays a scene, or loads. | It is heard once a second at most: the line below. |
| The line of the player is cut or late, either way. | A hurt sent to a game unheard for 0.4 s, or that acknowledged no new frame of the server for as long, does not count, and such a silence forgives the hurts that wait. |
| The client leaves the hurt out: it reads no hurt in it, or its `detail` is a mark too old or seen already. | The server reads the hurt the same way, with a narrower age (2 s) and a longer memory (10 s), and does not count it. |
| The server does not decide the hits (`game.hits`). | The clients take no hurt: none counts. |
| A hurt is sent to everybody at once. | It is not counted. A heal, a protection or a travel sent to everybody holds for each player. |
| A role exempts the player (`anticheat.exempt`). | Its health is what its game says. |

What the resources of such a server do:

- A resource heals a player with `players.heal(id, health)`, which says so and gives the health in one
  call. An older client does not take it (`false, "unsupported"`), and the server expects it all the same:
  a client script of the resource gives the health then. The event `staff:heal` with the health it heals
  to in `health`, sent the way it sends `staff:hurt` before that script, says it too. Either way the
  game has 10 s to rise to that health, more when it was paused meanwhile, and what it gives back by
  itself may come on top. A heal that no resource told is taken back.
- A resource orders no hurt for a player that its own client script makes invincible: the server
  cannot see that, and would count the hurt. It protects the player through `staff:control`, or
  does not answer the hit.

What still rests on the word of the game: its death and its return to life, unless the server
decides who gets up (below), the health it tells while the server moves it, and a silence of its
line or of its acknowledgements, which forgives the hurts on their way. It is a variable and not a
key of `[world.validation]` so that a server that does not know it yet still reads the file, and
ignores it.

`max_health` is apart. It is a ceiling, and `[world.validation] max_health = 0` sets none:
`max_health = "block"` blocks nothing until that key holds the highest health of your server.

## A health that no hit lowers

A game that leaves the hurts out never loses any health. Where the server decides the hits, it counts
the ones that a resource ordered and that the health of the player stood: after five of them, over
five seconds at least, the resources hear `ruleBroken(player, "unhurt", "watch", hits, limit)`, whether
the player walks or stands still. It is told again after as many more. It needs no variable, only
`game.hits = "server"` and a line `health` that is not `allow`, and it is always `watch`: there is
nothing to correct.

```toml
[world.validation.unhurt]
hits = 5      # up to 100; 0: not looked at
seconds = 5   # from 1 to 60
```

What is never taken for a break:

| What happens | Why it is none |
|---|---|
| The game takes the hits, however late. | A health that drops for 0.4 s, by one point, starts the count again. The last hit has 3 s to be shown. |
| The game is behind another window, or its line is cut, one way or both. | No hit counts meanwhile, and the count starts again after 2 s of silence. |
| The game stands still: its pause menu, its map, a scene or a long load. | Its client says so after 2 s. No hit counts meanwhile, and the count starts again. A character that moves is looked at all the same. |
| A resource heals, protects or moves the player. | The count starts again, and no hit counts until the protection ends. |
| The player wears armour (`players.setArmour`). | The points that it has left take the hits first. |
| The character is dead, lies on the ground (`down`), or has less than 50 of health. | Its resource may keep it alive. |
| A push, or a hit of less than 8 points. | The game may give that back at once. |
| The player comes through a gateway. | A hit counts when its author is a player within 150 m: the gateway drops the others. |

A resource that makes a player invincible by a client script protects it through `staff:control`, or
does not answer the hits: the server cannot see it.

## The return of a dead player

The game of a player decides when its dead character gets up. Some do it by themselves a few seconds
after the death, and a cheat does it at once. The variable `anticheat.server_revive` ends that:

```toml
[[convar]]
name = "anticheat.server_revive"
value = "1"
```

It works alone: it needs neither `game.hits` nor `health = "block"`. From the death that the
resources hear (`playerDied`), the player is dead and on the ground for everybody until something of
the server brings it back, whatever its game says. That game is told to keep it down, again with
each answer. The hits of the player count for nothing from one second after its death, and so does a
vehicle that it would drive. When its game has it stand for 1.5 s, the log says so and the resources
hear `playerReviveRefused(player)`, once for each death. Nothing is sanctioned and nothing is added
to the score of the player.

What is never refused:

| What happens | Why |
|---|---|
| A resource brings the player back. | It says so: `players.revive` does it all in one call, and is enough before a client script of the resource raises the player of an older client; `players.expectRevive`, `staff:heal`, or another character through `staff:control`, come before its client script. |
| The server expects a move or a landing of the player, and its game has it stand there. | Something of the server sent it there. A game that keeps its player on the ground does so there too: `players.expectRevive` lets it up. |
| The line of the player is cut while it is dead. | Its first state on the new line is believed. One that comes back dead is held as before, and what a resource allowed has as much time left. |
| The player comes in dead, or the server starts again. | Only a death that the resources heard since is held. |
| A role exempts the player (`anticheat.exempt`). | Its game decides. |
| Nothing ever brings the player back. | After 30 minutes its game decides again. |

Set it only on a server whose resources tell every return they ask for: the others are refused. The
guide of the resources (`mp-script/README.md`) lists how long each of them holds. A client too old to
know the order stands on its own screen only; where the server decides the hits, it is hurt again,
three times at most. What still rests on the word of the game: its death, and its life after a cut.

## A player that is put back

A game moves its player by itself now and then (a scene, a ride), so a server without the table
holds a teleport back and follows it after `teleport_follow_ms`: a cheat that waits is followed too.
The line `teleport = "block"` of the table ends that, by a variable. A file that declares the
variable itself decides: `0` keeps the line, and follows as before.

```toml
[[convar]]
name = "anticheat.teleport_put_back"
value = "1"
```

The server then no longer follows the character of a player far away, to a place it was not sent to.
It orders its game back where the server holds it (`staff:control` with `travel`), every two seconds
while the game stays away, three times, then every ten seconds. The break counts once, and once more
with each of the later orders.

A game also moves its player a few metres by itself now and then, and that is no cheat: a short jump
is followed after `teleport_follow_ms`, as without the variable, and ordered nowhere. Two more
variables say how long it may be, in metres. These are their values while nothing is written, or what
is written is no number or one under zero:

```toml
[[convar]]
name = "anticheat.teleport_put_back_m"           # on foot
value = "80"

[[convar]]
name = "anticheat.teleport_put_back_vehicle_m"   # at the wheel, or aboard
value = "250"
```

The length goes from where the server has the player to where its game tells it, so that short jumps
that follow each other soon make a long one. Each is told as `teleport`, and counts for `kick` and for
the score like any other. The console changes both while the server runs (`set`).

| Who | What becomes of it |
|---|---|
| A player on foot | Its game brings it back a moment later. |
| A player whose jump was short | It is followed after `teleport_follow_ms`, with its vehicle and its passengers. |
| A driver | It comes back with the vehicle that it drives. |
| The passengers of a driver | They come back with it, and go with it where a resource sends it: nobody has to name them. |
| A game that leaves the orders out | The others see it where the server holds it, with its vehicle, for as long as it does. The resources hear of it every ten seconds, and `kick` puts it out in half a minute. |
| A game that a script of its own moved | It is brought back like any other: the resource tells the move first. |
| A player of a gateway | It is followed after the third order: its game may not know them. |
| A player whose client takes no order | It is followed after `teleport_follow_ms`. |

What is still no teleport: a move or a landing that a resource told first, the way a game went on
while its line was cut, by itself or on what carried its player, the first state of a player, a travel
that a resource orders itself (`staff:control` with `travel`, for 5 s, or 9 s with `on_foot`), the return
of a character that its game had dead for a second at least, wherever it stands then, and the players that
a role exempts. None of them is one without the variable either. The receipts of these orders
(`staff:receipt`) carry tokens from 4294901760 up: a resource ignores them.

Set it only on a server whose resources tell every move they make: a game that moves its player far
by itself, outside a respawn, is brought back. It is a variable and not a key of `[world.validation]` so
that a server that does not know it yet still reads the file, and ignores it.

## A speed that nobody holds

One state says little: a shock, a slope or a bad line, and the game of an honest player tells for an
instant a speed that nobody has. So the server cuts the way of each player in slices of a second, and
only a speed held slice after slice counts:

| Rule | The speed over the ground | Told after |
|---|---|---|
| `run` | On foot, over 8 m/s (29 km/h): nobody runs over 7.2. | 4 s |
| `drive` | At the wheel of a land vehicle, over 64 m/s (230 km/h), or over what its model reaches. | 5 s |
| `speed` | Over what each state is held to: `foot_mps` 20, `land_vehicle_mps` 120, `boat_mps` 60, `air_mps` 250 in `[world.validation]`. On foot, straight up over `climb_mps` 15 as well. | 2 s |

The first two are yours to set, by what the player goes in:

```toml
[world.validation.pace]
foot_mps = 8.0
unseen_mps = 50.0         # on a truck of the street or a train, which no client tells of
land_vehicle_mps = 64.0   # 230 km/h, above what most models of the game reach
boat_mps = 0.0            # 0: not looked at
air_mps = 0.0
hold_s = 5                # in a vehicle, from 2 to 60
foot_hold_s = 4           # on foot, from 2 to 60
```

A server whose scripts make a player run faster, or give it the body of an animal, raises `foot_mps`.

A kind of land vehicle may have a limit of its own, and so may one model, which goes first:

```toml
[world.validation.pace.kinds]
cycle = 22.0
truck = 40.0
# car, motorcycle, and other for the models that the server does not know

[world.validation.pace.models]
"0123456789abcdef" = 70.0   # the number of the model, 16 hexadecimal digits
```

| The vehicle | Its limit without a line |
|---|---|
| `car`, `motorcycle`, `cycle`, `truck` (a bus or a tractor too) | `land_vehicle_mps` |
| One of the 53 models that the game makes faster than 64 m/s | Its top speed in the game and 5 percent more, 85 at most, and `land_vehicle_mps` at least |
| `other`: a model that the server does not know, as the one of a mod | `land_vehicle_mps`, and 75 at least |

The game of the driver names the model, and the server checks it where the vehicle is its own. A driver
who names none has the limit of `other`, and one who names a wrong one has the limit of that one: set
`other` and the models no higher than your vehicles need. The server knows the kinds, and the top speed
of these 53 models only: try a lower limit with `trial` before you block on it. `value` is the speed and
`limit` its limit, in metres a second. `land_vehicle_mps = 75.0` brings back the limit that servers had
before this table.

A vehicle that a resource made faster may go over these limits by as much, 44 percent at most, and for
fifteen seconds more once it runs as it was made: it still rolls on. The server knows by how much from
`car_tune`. Where a resource has a client script that uses `car.tune`, the game of the driver says it, and
the server takes its word: a game too old to say so may go the whole 44 percent over them. A player
behind a gateway runs no such script and has no such margin. `car_tune` leaves it to nobody.

With `speed = "block"`, the game is ordered to bring the player back where the stretch began, with what
it drives, and the server looks at it again three seconds later. The line does it by the variable
`anticheat.speed_put_back`, which a file may declare itself. A game that leaves the order out goes on
and is told again about every eight seconds: only `kick` ends that.

What is never taken for a break:

| What happens | Why it is none |
|---|---|
| States that come late. | A slice lasts the longer of the time that they say and the time that passed. |
| The line is silent, then up to fifteen seconds of the way come at once. | Each state is looked at, at the moment that its game says: a speed held meanwhile is told, and the way that catches up is none. |
| The line is silent and what the game told meanwhile is lost, or the session is cut and goes on. | The way counts for two seconds, and not at all on foot after a cut. It counts whole for a vehicle that was on its way before and after, and that even one second more leaves too fast. |
| A fall, a parachute, a slide down a slope, a jump out of a fast vehicle. | A character in the air, that comes down fast or that slows down does not run. |
| The player is a passenger. | The one at the wheel answers for the speed. |
| The player stands on what another player drives: the roof of a car, a truck, the deck of a boat. | The one at the wheel answers for the speed. `players.carrier(id)` tells the resources what carries it. |
| A script ties the player to another one. | That one answers for the speed while the two are side by side. Away from it, the player has the limit of `other`. |
| Something else carries the player: a truck of the street, a train, a vehicle that nobody drives. | It has a limit of its own, even when it runs on it: `unseen_mps` for the first two, the one of its model for a vehicle. |
| The server or a resource moves the player, or its character dies. | The count starts again where it ends. |

No client tells the server of the trucks of the street nor of the trains. It knows them by the way
they start: they gain speed slowly, while a character that runs does it at once and holds its speed.

## A clock that makes no sense

The game of a player says where it is and when it was there, and the others draw it by both. A client that
dates its states as it likes would be drawn metres away from its player, although every place that it tells
is a true one. So the server looks at the dates. How late a state comes proves nothing: a line that somebody
else in the house fills can hold everything back for seconds. But no state comes before it was made, and with
its states a client says what it last had of the server: a date that is much older than that is wrong.

The computer of an honest player may be wrong for a moment as well, when it slept for instance. Its client
asks the server for the time every two seconds, so the server bears wrong dates for three. Then the log says
it, once a minute for each player at most:

| The log | What it means |
|---|---|
| `the dates of a client make no sense: they count all the same` | The others see the player where its dates say. |
| `the dates of a client make no sense: the server gives its own` | They see it where it is. |
| `the dates of a client make sense again` | It is over: it lasted for `lasted_ms`, and the worst date was `worst_ms` off. |

`off_ms` is how far off a date was at least, under nothing when it was too old, and `trip_ms` how long the line
of the player takes there and back, all in milliseconds.

The server only says it unless you ask for more. With this variable it also gives its own date to each state
that needs one, and leaves the others alone:

```toml
[[convar]]
name = "anticheat.server_dates"
value = "1"
```

Read the log for a week before you do that: it should name nobody but players who cheat, or whose computer
sleeps or stands still now and then. With `0` the server looks at no date at all.

This is no break: no resource hears of it, and nobody is put out for it. A gateway dates the states of its
players itself, and the server looks at none of them.

## The hits that no game does

Where the server decides the hits, the game of a player asks for each one (`kiwi6:hit`) and a resource
answers. The server looks at it first, and tells what no game of a player does:

| Rule | What the hit says | `value` | `limit` |
|---|---|---|---|
| `hit_dead` | A shot or a blow of a player that has been dead for five seconds. | the seconds | |
| `hit_weapon` | A shot or a blow with a weapon that no resource gave, or a shot that names none, where the table has a line for the weapons. It is not judged for a player whom no resource spoke of with `players.setWeapons`, but for the hits on a character where that line says `block` or `kick`. | the weapon | |
| `hit_damage` | More than its weapon takes: twice the strength of the gun and 400 at least, 1 000 for anything else. | the damage | the most |
| `hit_far` | A victim out of reach: 12 m for a blow, 40 for a vehicle, 330 for the rest, and on top 10 m and what the two go in a second. | metres | the most |
| `hit_rate` | More than 30 hits a second, for several seconds. | | 30 |
| `hit_blast` | Explosions that hurt somebody, several in a minute and each elsewhere, and that the game of the player never told. Looked at only where [`[explosions]`](EXPLOSIONS.md) takes the four usual kinds. | how many | |

`hit_weapon` follows the line `weapons` and the others the line `damage`. On `block` and `kick` the hit
stops there and no resource hears it. Otherwise the resources hear `watch` and the hit goes on to the
one that answers, which decides as before; those beyond the 30 a second never go on. A rule is told
once a second at most. These limits are wide on purpose: a resource that knows its weapons sets
closer ones. `hit_damage` looks at what the game of the player counted, before the server makes
[a blow that puts down](../SCRIPT-API.md#the-blows-that-put-down) take less.

`hit_blast` is only told, as `watch`, whatever the line says, and its hits go on: a wreck, a pump or a bomb
left behind hurts as well, and no game tells the server of those. It says whom to look at, and proves nothing.

A hit on a character of the server (`peds.create`) goes by the same lines and counts among the same 30
a second, whoever decides the hits between players: on `block` and `kick` it takes nothing, on `watch`
and during a trial it counts and is told, and without a line nothing is told. Where `weapons` blocks, a
player to whom no resource gave a weapon hurts none of them with one.

What is never taken for a break:

| What happens | Why it is none |
|---|---|
| The line of the player, or of its victim, was silent a moment ago. | Hits and places come late, and not together. |
| One of the two was moved, or a resource gave or took a weapon, less than three seconds ago. | The shot crossed the order. |
| The player fires the gun of the vehicle it rides. | It is no weapon of its own. |
| What it threw or lit still burns after its death. | Only a shot and a blow need someone alive. |
| The game of the player counts otherwise: a gateway, a console, an older client. | Only what holds for all of them is a limit: 10 000 for the damage, and the reach of a blow and of a vehicle. |

The server cannot see everything. It has no map, so it knows nothing of a wall between two players. A
game that hides its own character changes nothing for the others: they draw it all the same.

## The detailed tables

`[protection]` decides through the tables that hold the same settings in detail:
`[admission.mods]` (`policy`, and `action` for `protected`), `[world.validation.rules]`
(`teleport`, `speed`, `health`, `max_health`), `[world.max_owned_per_kind]`, `[money.game]` and the
variables `game.hits`, `anticheat.server_health`, `anticheat.teleport_put_back` and
`anticheat.speed_put_back`. What one of them writes itself stays as written: the table only
fills what they leave unsaid. A server that wants everything protected but up to two vehicles per
player writes:

```toml
[protection]
preset = "protected"

[world.max_owned_per_kind]
vehicle = 2
```

## What the resources hear

The server never sanctions by itself, unless a subject says `kick`: it accepts, corrects or refuses,
and tells the resources in `ruleBroken(player, rule, action, value, limit, entity)`, described in the
scripts README: `entity` says whether the character broke it or its vehicle. A resource decides what to
do: a single report is no proof, since a bad connection or a slow game breaks a rule now and then. The
suspicion score and the kick threshold of `[world.validation.sanctions]` are unchanged.

The log says it as well, for a server without resources: `the game of a player broke a rule of the
server`, with the player, the rule, the action, the value, the limit and the entity. One line a minute
at most for each rule and player; `before` counts the breaks left out since the last one.

The table also sets two variables, which every client receives as it joins: `protection.mods`, the
policy on the mods (`any`, `listed` or `none`), and `protection`, which tells the clients and the
resources what the server does with each subject that the table decides, once the detailed tables have
had their say (`preset=protected mods=listed entities=block …`). With or without the table, the menu
says before a join whether a listed server accepts mods: see [MODS.md](MODS.md), which also says what
becomes of the players of the gateway, whose mods nobody sees.

During a trial, `protection` also says `trial=on`. The game of a player who comes in through the
gateway has no mods to declare.

## In the list of servers

A server that keeps to the preset `protected` says so in its listing, and the menu of the players
shows a shield beside its name. Nothing else is needed than a listed server and the preset. The
shield goes away when a line of the table, a detailed table or a `reload` makes the server accept
more than the preset does, for instance `mods = "any"` or `teleport = "allow"`. A stricter line
keeps it. The listing of a server with another preset holds its word, `modded` or `open`, which the
menu does not show, and an older server says nothing. The sign tells what the server declares: no
directory checks it.

## Reading it again

The console command `reload` applies at once what the table changes of the moves, the health,
the entities, the hits, the kicks and the trial. The mods, with their part of the trial, are asked
of the players who join from then on. The weapons, the forbidden models and the money wait for the
next start, with their part of the trial: the answer of `reload` names `protection` while they do.
