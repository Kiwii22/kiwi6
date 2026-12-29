# The hour, the weather and the streets of your server

Left alone, the game of each player keeps its own clock and its own sky: one player drives at
noon while the player beside it drives at night. A server that sets the hour and the weather
gives every player the same world, and decides how full the game fills its streets by itself.

## Settings

```toml
[environment]
time = "21:30"
minute_ms = 2000
weather = "rain"
traffic = 0.5
people = 1.0
```

| Setting | Meaning |
|---|---|
| `time` | The hour the world has when the server starts, from `"00:00"` to `"23:59"`. |
| `minute_ms` | How many real milliseconds a minute of the world lasts, from `100` to `3600000`. `2000`, the value when the line is left out: a day of the world lasts 48 minutes. `60000`: the world runs at the pace of a real day. `0`: the clock is stopped at its hour. It needs `time`. |
| `weather` | The weather every player sees: `sunny`, `clear`, `clouds`, `overcast`, `fog`, `drizzle`, `rain`, `thunder` or `hurricane`. |
| `traffic` | The vehicles the game puts in the streets by itself, from `0`, none, to `1`, as many as it does alone. |
| `people` | The same for the people on foot. |
| `shared_people` | Players who are near each other share a part of the people on foot, unless it is `false`. See [below](#the-same-people-for-everybody). |
| `shared_traffic` | The same for the vehicles that drive by. See [below](#the-same-traffic-for-everybody). |

Every line is optional. A line left out says nothing, and that part of the game stays as each
player has it. An hour, a pace, a weather or a share that does not exist is refused when the
file is read, so that a typing mistake never passes for a setting.

| A server where | Lines |
|---|---|
| it is always night | `time = "23:00"`, `minute_ms = 0` |
| the day runs at the pace of a real day | `time = "08:00"`, `minute_ms = 60000` |
| the streets are empty for a race | `traffic = 0`, `people = 0` |
| the game stays as it is | every line left out |

`reload` applies the lines that changed to the players who are there, without a restart, and
the reply says `environment applied`. A clock whose two lines did not change keeps running:
reading the file again never sets the hour back.

## Calm zones

A calm zone is a circle of the world with fewer vehicles and people than the rest of it: the
square where the players meet, the forecourt of a dealer, the street of a market.

```toml
[environment]
traffic = 1.0
people = 1.0

[[environment.calm]]
x = 120
y = -340
radius = 120
traffic = 0
people = 0.3

[[environment.calm]]
x = 900
y = 210
radius = 80
traffic = 0.3
```

| Line | Meaning |
|---|---|
| `x`, `y` | The middle of the circle, in metres. |
| `radius` | How far it goes around, from `10` to `3000` metres. |
| `traffic` | The vehicles of the game that stay in it, from `0`, none, to `1`, as many as elsewhere. |
| `people` | The same for its people on foot. One of the two may be left out: the zone does not change it. |

The file has room for 32 zones, and the resources for 32 more. A zone that does not exist is
refused when the file is read, with its number. `reload` applies the zones that changed.

- **At `0`, everybody sees the same street**: it holds what the server and the players put in
  it, and nothing else. **Between `0` and `1` there are fewer vehicles and people, but each
  player still has their own**: two players who stand side by side do not see the same ones.
- **The change is gradual.** The streets fill again over the 25 metres after the edge of the
  circle, and a game gets ready for the zone its player drives to, 8 seconds ahead.
- **Where two zones meet, the calmest one counts**, for the vehicles and for the people apart.
  A zone never has more than the shares of the whole world.
- **Nobody vanishes in front of a player.** What the street already holds, parked vehicles and
  people on foot included, goes away once the player does not see it, or is too far to make it
  out. A game that watches the whole square keeps it as it is until the player turns around.
- **Only the streets of the game change.** The vehicles and the characters of the server, of its
  resources and of the players stay, and so do the vehicle a player uses, the last ones they
  drove, the people inside buildings, those who hold a shop and the animals.
- **The shares of the whole world take away at `0` only.** Above it, `traffic` and `people` are
  what each game is told to add, as before calm zones, and nothing is taken away: the parked
  vehicles stay. At `0`, what the streets around a player already hold goes too, parked vehicles
  included. For fewer parked vehicles in one place, make a calm zone.

A resource makes calm zones too, for the time of a party or of a robbery, with
`calm.set(id, options)` and `calm.clear(id)`: see the [guide of the scripts](../SCRIPT-API.md#calm-streets).
They are apart from those of the file: `reload` never takes away the one of a resource, and no
resource changes one of the file.

## The same people for everybody

Each game fills its streets by itself: two players side by side would not see the same people go by. The
server has them share a part of the ones on foot. The others still differ. To leave each player his own:

```toml
[environment]
shared_people = false
```

The game of the player who was there first gives the people who walk around the others, and the games of
these show them in the place of their own: the same ones, at the same place, who run from the same shot.

- **When.** From the moment two players are within 80 metres of each other, until they are 110 metres
  apart. The game of a player who is alone is asked nothing and does nothing more.
- **Which ones.** The people on foot within 60 metres of another player, 12 at most for each player who
  gives, 512 for the whole server. A player sees the ones within 110 metres of him. The animals stay those of
  each game, and so do the vehicles that drive by, but with [`shared_traffic`](#the-same-traffic-for-everybody).
- **Nobody vanishes under the eyes of a player.** When the one who gave them leaves, the game of another
  one goes on with them. When nobody is left to share them with, the ones that a player sees stay there as
  people of his own streets.
- **The same model, not always the same clothes.** The game of each player picks these by itself.
- **The players come first**: on a line that is too narrow to tell of everything at once, a player hears
  of the others and of what the resources made before the people of the streets.
- **The characters that the resources make come first** too: a game that has many of these to walk gives
  fewer people of its streets. No resource hears of these people, and no event names them, but for one: when a
  player kills one, the server tells it once with `ped_killed`, as the game of a player does for its own people.
- A player whose client is from before this setting keeps the people of their own game.

Left out or `true`, they are shared. `reload` applies the line without a restart, and the reply says
`shared people applied`.

It needs the resources: see `enabled` in `[scripts]`. On a server without them, each player keeps the
people of their own game. With `true` in the file, the log says so at the start, and `reload` answers
`shared people refused`.

## The same traffic for everybody

The same goes for a part of the vehicles that drive through the streets, each with its driver. To leave each player
his own:

```toml
[environment]
shared_traffic = false
```

Each of the two settings works without the other one, and both work in the same way: the game of one
player gives what drives around the others, and the games of these show it in the place of their own
traffic. What is different for those who drive:

- **When.** From the moment two players are within 200 metres of each other, until they are 225 metres
  apart.
- **Which ones.** The vehicles that drive within 200 metres of another player and 150 metres of the one
  who gives them, 15 at most for each player who gives. They count among the 512 of the whole server. A
  player sees the ones within 225 metres of him. The parked vehicles, the boats and the aircraft are no
  part of it.
- **The same vehicle**: its model, its parts and what is broken on it when the game gives it. Its driver
  has the same model everywhere. Whoever sits beside him is only seen by the player who gives them.
- **When the one who gives them leaves**, the game of another player goes on with the same vehicles, as
  fast as they went. When nobody is left to share them with, the ones that a player sees go their way as
  vehicles of his own streets.
- **The characters of the resources lose no place to them**, and the vehicles of the players are shown
  before them.
- **A player on foot takes one from its driver as in the streets of his own game**: one that stops within
  8 metres of him goes on in his game from there. One whose driver gets out stays where he left it, for
  everybody, as the cars that stand [parked](../SCRIPT-API.md#cars-that-stand-parked).

Left out or `true`, it is shared. `reload` applies the line without a restart, and the
reply says `shared traffic applied`, or `shared traffic refused` on a server without the resources. A
player whose client is from before this setting keeps the traffic of their own game.

## From a resource

A server script reads and changes all of it while the server runs. What it sets reaches every
player at once, and the players who join later.

| Function | What it does |
|---|---|
| `world.time()` | The hour of the world now: `{ hour, minute, second, minuteMs }`. `nil` when the server tells no hour. |
| `world.setTime(hour, minute)` | Sets the hour. The pace stays; a clock that was never set runs at 2000 ms a minute. `minute` may be left out. `world.setTime(nil)`: the server no longer tells an hour. |
| `world.setMinuteMs(ms)` | Sets the pace from the hour the world has now: `100` to `3600000`, or `0` to stop the clock. On a clock that was never set, the world starts at noon. |
| `world.weather()`, `world.setWeather(name)` | The weather, by one of the names above. `nil`: the server does not say, or no longer says. |
| `world.traffic()`, `world.setTraffic(share)` | The vehicles the game adds by itself, from `0` to `1`. `nil`: the server does not say. |
| `world.people()`, `world.setPeople(share)` | The same for the people on foot. |

A value that does not exist raises an error, and nothing changes.

```lua
-- A day of two hours, and a sky that turns every twenty minutes.
world.setTime(8, 0)
world.setMinuteMs(5000)
local sky = { "clear", "clouds", "overcast", "rain", "clouds" }
local turn = 0
setInterval(20 * 60 * 1000, function()
    turn = turn % #sky + 1
    world.setWeather(sky[turn])
end)
```

What a resource set stays until it sets it again, until an operator changes the same line of
the file and types `reload`, or until the server restarts.

## Players who come through the compatibility gateway

The gateway gives their games the hour, the pace and the weather of the server, and gives
them again as soon as one changes. It gives the two shares of the streets to the games that
understand them. These games are always told an hour: while the server tells none, they share
a clock that started at noon with the server, at 2000 ms a minute. They know no calm zones, and
have the shares of the whole world everywhere.

## On the wire

The clients read these replicated variables, in the Welcome and in the updates of variables.

| Variable | Value |
|---|---|
| `world_clock` | `<minute> <minute_ms> <at_ms>`: the minute of the day, from 0 to 1439, that the world had when the clock of the server read `at_ms`, and its pace since. |
| `world_weather` | One of the names above. |
| `world_traffic`, `world_people` | Hundredths, from `0` to `100`. |
| `world_calm` | The calm zones of the file: `1`, the number of this format, then `;<x> <y> <radius> <traffic> <people>` for each one, in metres and in hundredths. Always said, as `1` without any zone. |
| `world_calm_live` | Those of the resources, written the same way. Absent until a resource sets one. |

A client reads `world_calm_live` only on a server that says `world_calm`. On one that does not,
from before the calm zones, it only changes how many vehicles and people the game adds, and
takes nothing away. A client from before them reads neither, and has the shares of the whole
world everywhere.

They are set by the server: a `[[convar]]` of the same name is replaced. An empty value, or a
value that is not one of theirs, counts as unsaid. A client that does not know the variables
leaves the game as it is; so does a server that does not send them. The clock of the server
wraps around after 49 days: the server tells a running clock again every six hours, with the
same hour at every moment.
