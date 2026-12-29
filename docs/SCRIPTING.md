# Scripting for kiwi6

A resource is a folder of Luau files that adds something to a server: a job, a shop, a race,
a menu. This guide is for the people who write them. It covers what runs on the computer of
the player, and says where the rest is explained.

| You want to | Read |
|---|---|
| Write the server side: events, commands, players, shared state, storage, money, HTTP requests | [The script API](SCRIPT-API.md) |
| Look up a function of a pack, with its bounds and every reason it may give | [The client API](CLIENT-API.md) |
| Dress characters, bring out and fit vehicles, give weapons from the server | [Customising](CUSTOMISING.md) |
| Lock doors, place objects and characters, furnish a house, name the players, let them choose by looking, take photos, carry somebody, repair a car | [Scripting the world](SCRIPTING-WORLD.md) |
| See complete resources | [The systems of kiwi6](SYSTEMS-GAMEPLAY.md#gameplay-systems), with [a page for each one](systems/README.md). Their scripts are in the folder `systems/` of the server archive |
| Add menus, displays, keys and actions in the game | This guide |

**On this page:** [A first pack](#a-first-pack) ·
[Packs and plain scripts](#packs-and-plain-scripts) ·
[What the server must allow](#what-the-server-must-allow) · [Events](#events) ·
[Functions of a pack](#functions-of-a-pack) · [Pages](#pages) ·
[Texts in the language of the player](#texts-in-the-language-of-the-player) ·
[Functions of a plain script](#functions-of-a-plain-script) ·
[More server functions](#more-server-functions) ·
[Functions on trial](#functions-on-trial) · [Limits](#limits) ·
[When something fails](#when-something-fails)

## A first pack

This resource is a notice board. The staff writes a text, and players read it with `/board`.
It has a server script, a client script and a page.

```text
resources/
  board/
    resource.toml
    server.luau
    kiwi6.play.json
    client.luau
    ui/
      index.html
```

`resource.toml` lists the files. `kiwi6.play.json` comes first among the client files: it
makes the resource a pack.

```toml
version = "1.0.0"
description = "A notice board that players open with /board"
api = 1
server_scripts = ["server.luau"]
client_scripts = ["kiwi6.play.json", "client.luau", "ui/index.html"]
```

`kiwi6.play.json` names the scripts, the page and the files of the page. The order is the
one of `client_scripts`.

```json
{
  "version": 1,
  "scripts": ["client.luau"],
  "page": "ui/index.html",
  "assets": ["ui/index.html"]
}
```

`server.luau` keeps the text and answers the players.

```lua
-- A pack reads its arguments in an envelope: n says how many there are.
local function tell(player, event, ...)
    return net.emit(player, event, {n = select("#", ...), args = {...}})
end

net.on("board:read", function(player)
    tell(player, "board:text", store.get("text", "Nothing on the board today."))
end, {per_s = 1, burst = 3})

registerCommand("setboard", function(source, args)
    store.set("text", table.concat(args, " "))
    if source ~= 0 then chat.send(source, "The board is updated.") end
end, true)
```

`client.luau` opens the page and passes the text on.

```lua
net.on("board:text", function(text)
    SendNUIMessage({type = "text", text = text})
end)

register_command("board", function()
    if ui.show() then net.emit("board:read") end
end)

RegisterNUICallback("close", function(_, reply)
    ui.hide()
    reply({ok = true})
end)
```

`ui/index.html` shows it.

```html
<!doctype html>
<meta charset="utf-8">
<style>
  body { margin: 0; color: #fff; font: 18px/1.5 system-ui, sans-serif; }
  main { position: absolute; left: 50%; top: 30%; width: 420px; margin-left: -210px;
         padding: 24px; border-radius: 14px; background: #10151cee; }
</style>
<main hidden>
  <p id="text"></p>
  <button id="close">Close</button>
</main>
<script>
  const panel = document.querySelector('main');
  const call = (route, data = {}) =>
    fetch('https://' + GetParentResourceName() + '/' + route,
      { method: 'POST', body: JSON.stringify(data) }).then(answer => answer.json());

  addEventListener('message', ({ data }) => {
    if (data?.type !== 'text') return;
    document.getElementById('text').textContent = data.text;
    panel.hidden = false;
  });

  async function close() {
    panel.hidden = true;
    await call('close');
  }
  document.getElementById('close').addEventListener('click', close);
  addEventListener('keydown', key => { if (key.key === 'Escape') close(); });
</script>
```

Type `resource ensure board` in the console of the server, then `/board` in the game. Edit a
file and type `resource restart board`: every player receives the new version without
leaving. `/setboard` is for the console and for the players whose role grants
`command.setboard`.

## Packs and plain scripts

A resource uses one of two kinds of client code.

| | Pack | Plain client script |
|---|---|---|
| What makes it | `kiwi6.play.json` is the first client file | There is no such file |
| What it adds | Pages, a page and an icon on the phone, keys, commands, markers, lights, map marks, sounds, choices on the screen and by looking, names over the heads, characters and animals, previews, the view of the player, the furniture of a house, the counters of the shops, stations on the radio, photos, weapons, vehicle, movements, character, protection | Texts and pictures on the screen, one page, map pins, objects, people, parked vehicles, doors, previews |
| Its functions | [Functions of a pack](#functions-of-a-pack) | [Functions of a plain script](#functions-of-a-plain-script) and [those of the script API](SCRIPT-API.md#client-scripts) |
| Pages in the game | Yes | One, the client file `ui/index.html` |
| For one player | 16 | 64 |

A system that needs both uses two resources that talk through the server.

Both run in a sandbox of their own, with no file, no network and no access to the computer.
Of the libraries of Luau they have `string`, `table`, `math`, `utf8`, `bit32`, `buffer` and
`coroutine`.
What they hold in the game ends when the resource stops. The server never trusts them: it
checks who asks, where the player stands and what they own, as
[Customising](CUSTOMISING.md#checks-that-belong-to-the-server) explains.

## What the server must allow

A pack may show pages, read keys, play sounds, offer choices and draw marks on any server. To
act on the character, the weapons or the vehicle, the server names the resource in
`server.toml`. Players receive these variables when they join.

```toml
[[convar]]
name = "game.mode"
value = "freeroam"
scope = "published"

[[convar]]
name = "game.arrival"
value = "town"
scope = "published"

[[convar]]
name = "game.staff"
value = "town"
scope = "published"
```

| Variable | What the named resource may do |
|---|---|
| `game.mode` | `freeroam` or `story`. The next two only count in `freeroam` |
| `game.arrival` | Choose where players arrive, heal and protect them, play movements, give, fill and take away weapons, act on the vehicle and its seats |
| `game.staff` | Give the orders of [Customising](CUSTOMISING.md), and read or change the character, the clothes and the carried weapons from its pack |

The same resource may hold both. The [game rules](HOSTING.md#game-rules) then say what each
player may use. In a plain client script, `kiwi.state().access` holds the same answer as a number,
the sum of these values:

| Value | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 |
|---|---|---|---|---|---|---|---|---|
| Feature | `characters` | `outfits` | `weapons` | `vehicles` | `parts` | `homes` | `garage` | `spawn` |

## Events

A plain client script sends and receives one value, as
[the script API](SCRIPT-API.md#events-of-players) describes. A pack sends
and receives a list of arguments. On the server that list is a table with two fields, `n`
and `args`.

```lua
-- From the server to a pack: the envelope goes out, the arguments come in.
net.emit(player, "shop:open", {n = 2, args = {"Corner shop", 120}})   -- server
net.on("shop:open", function(name, balance) end)                      -- pack

-- From a pack to the server: the arguments go out, the envelope comes in.
net.emit("shop:buy", "cola", 2)                                       -- pack
net.on("shop:buy", function(player, data)                             -- server
    local item, count = data.args[1], data.args[2]
    if type(item) ~= "string" or type(count) ~= "number" then return end
end, {per_s = 2, burst = 5})
```

* `n` counts the arguments, 64 at most. An event whose `n` does not match its list is not
  delivered to packs.
* A name that ends with `?` in a pack ends with `_request` on the server: `shop:list?`
  arrives as `shop:list_request`.
* `net.emit` gives `true`, or `false` and why the event does not leave: `name`,
  `too many values`, `too large` or `busy`. Names that begin with `kiwi6:`, `bridge:` or
  `staff:interior_` are for kiwi6 itself: a pack that sends one gets `name`.
* `on` and `emit` stay between the packs of the same player. They never reach the server.
* `resource_started` comes once, with the name of the pack. `tick` comes at every step: use
  a timer when a slower pace is enough.
* `resourceRestarted`, on the server, says that the packs of a player start again while they stay. [Show them
  again what they saw](SCRIPT-API.md#when-the-client-scripts-start-again).

## Functions of a pack

The tables below hold what most packs need. [The client API](CLIENT-API.md) has every function,
with its bounds and the reasons of a refusal.

A function whose name ends with `_async` answers later. Its last argument is a function that
receives `ok` and then either the result or a word that says why not, such as `denied`,
`unavailable`, `absent`, `not carried`, `unchanged`, `unsupported`, `timeout` or `expired`.
Only an answer with `ok` true means that it is done. A change of clothes that is asked while the player
has the menu of kiwi6 open can end as `expired`: ask again once it is closed.

The other functions answer at once: true when the request left for the game, or false. Many of
them then give the reason as a second value, such as `denied`, `busy` or `too often`.
`unsupported` means that the game of this player cannot do it.

### Time and tasks

| Function | What it does |
|---|---|
| `now()` | Seconds since the packs started |
| `set_timeout(ms, fn)`, `set_interval(ms, fn)` | A timer, from 1 ms to 1 hour. It returns a function that cancels the timer |
| `CreateThread(fn)`, `Wait(ms)` | A task that pauses. `Wait` only works inside such a task |
| `net.clock()` | The clock of the server in milliseconds, the same in every game and in the scripts of the server: for what several games begin together. It starts again from 0 after 49 days. `nil` on a server reached through the [bridge](BRIDGE.md) |
| `json.encode(value)`, `json.decode(text)` | JSON, up to 256 KiB |
| `print(...)`, `log.info(...)`, `log.warn(...)`, `log.error(...)` | A line for you in `scripts.log`, on the computer of the player: see [When something fails](#when-something-fails) |

### Players

| Function | What it does |
|---|---|
| `me()` | This player: `id`, `name`, `pos` with `x`, `y` and `z`, `heading`, `health`, `maxHealth`, `speed`, `model`, `weapon`, `vehicle`, `car`, the entity id of a vehicle of the server, `seat` (-1 for the driver), `interior`, the house of the game around the player, and `travel` while a move is under way |
| `players()`, `player(id)` | The players that this game knows, this one included: `id`, `name`, `pos`, `health` and `speed` |
| `voice.mutes()`, `voice.mute(id, on)` | The players silenced here, and the switch for one of them, when the server leaves `[voice] local_mute` on |
| `voice.volume(id, level)`, `voice.volume(id)` | How loud this player alone hears another one, near or far, on the radio and in a call too: `0` not at all, `1` as their voice comes, `2` twice as loud. `true`, or `false` and why: `no such player`, `unsupported` where there is no voice, `full` after 1,024 others. It lasts until this player leaves the server, and a player silenced by `voice.mute` stays silent. With the id alone, the level in force. An older client does not have this function |
| `voice.talking()`, `voice.talking(id)` | Whether this player speaks now, and whether another one is heard |
| `voice.radio_held()` | `true` and `"radio"` while what this player says goes out on their radio channel |
| `chat.set_tags(list)` | [Names](SCRIPTING-WORLD.md#names-over-the-heads) that the server gives, over the heads of the players and on their points of the map: a list of `{id, text, color, bold}`, 64 at most |
| `target.add({id, kind, label, distance})`, `target.remove(id)`, `target.clear()` | Something that the player [chooses by looking at it](SCRIPTING-WORLD.md#choosing-by-looking): another player, a vehicle or a model. The pack hears `target_selected` |
| `peds.place(list)`, `peds.ride`, `peds.chase`, `peds.scenario_at`, `peds.act`, `peds.states()`, `peds.clear()` | [Characters](SCRIPTING-WORLD.md#characters-for-one-player) for this player alone, who stand, ride with somebody or follow them |
| `peds.go`, `peds.look`, `peds.meet`, `peds.attack`, `peds.count_hits`, `peds.at` | The same functions place [animals](CLIENT-API.md#animals-for-one-player), 112 kinds of them: a dog that follows its master, sits, barks or guards a place |
| `peds.near(radius, place)`, `peds.ignore_player(on)` | The people of the game around, 16 at most, and whether its guards and its police leave this player alone |

Every pack may use these. The last five rows are not there on a client whose game cannot do them: test
`if chat and chat.set_tags then`, `if target then` and `if peds then`. Characters and animals that
everybody sees, and that can be hurt, belong to the server: see
[`peds.create`](SCRIPTING-WORLD.md#characters-that-everybody-sees).

Scripts written for other platforms find the names they know:

* To read: `PlayerPedId`, `GetPlayerPed`, `DoesEntityExist`, `GetEntityCoords`,
  `GetEntityModel`, `GetEntityHealth`, `GetEntityMaxHealth`, `GetEntitySpeed`,
  `IsEntityDead`, `GetGamePool`, `IsPedInAnyVehicle`, `GetVehiclePedIsIn`,
  `GetPedInVehicleSeat`, `IsVehicleSeatFree`, `GetVehicleDoorLockStatus`,
  `GetVehicleFuelLevel` and `IsEntityPlayingAnim`. They know this player and the vehicle they
  sit in. Of the other players that this game sees, they know the place, the health and the speed.
* To act: `TaskPlayAnim`, `StopAnimTask`, `ClearPedTasks`, `SetPedIntoVehicle`,
  `TaskEnterVehicle` and `TaskLeaveVehicle`. They move this player only, whatever character
  they are given.
* For events: `AddEventHandler`, `TriggerEvent`, `TriggerServerEvent`, `RegisterNetEvent` and
  `RegisterCommand`.

### Commands and chat

| Function | What it does |
|---|---|
| `register_command(name, fn)` | `fn(id, words, raw)` runs when the player types `/name`, or when another pack calls it. `false` when another resource has this name |
| `execute(line)` | Runs a command, of any pack or of the server |
| `commands_list()` | The commands of this pack |

A resource named `chat` draws the chat itself: the lines come to it and no longer to the box
of the client. Each one is the event `chat:add`, with a table of `kind` (`near`, `say` or
`server`), `author_id`, `author` and `text`. `net.emit("chat:message", text)` sends a line
to the players around, and to everyone with `"city"` as a third argument.

### Page and focus

| Function | What it does |
|---|---|
| `SendNUIMessage(data)` | Sends a value to the page. What is sent before the page is ready waits for it, 256 messages at most |
| `RegisterNUICallback(name, fn)` | `fn(data, reply)` runs when the page calls `name`. Call `reply(value)` once |
| `ui.show()`, `ui.hide()` | Gives the keyboard and the pointer to the page, and takes them back. `ui.show()` is false while the page of another resource has them |
| `SetNuiFocus(keys, pointer)`, `SetNuiFocusKeepInput(on)` | The same, one by one. With the second, the game keeps its keys too: [the player walks and drives](CLIENT-API.md#a-page-over-a-game-that-goes-on) while a page is open |
| `ui.notify(text)` | Shows a line to the player |
| `ui.kiwi6` | True in the game of a kiwi6 client, so that a pack that other clients run too knows where it is |
| `ui.game_notice(kind, heading, detail, seconds)` | A message without a page. `kind` is `big`, `tip`, `card`, `toast` or `banner`, `detail` a second line, and `seconds` 4 without it and 30 at most. False while a page has the keyboard or the kiwi6 menu is open |
| `camera.has_preview()`, `camera.preview(kind, object)` | For the resource named by `game.staff`: frames the character or the vehicle of the player while the page has the keyboard. See [In-game preview](CUSTOMISING.md#in-game-preview) |
| `camera.set(view)`, `camera.clear(ms)`, `camera.get()` | For every pack: [the view](SCRIPTING-WORLD.md#the-camera) that the player sees, while the pack says it again |
| `phone.page(path)`, `phone.send(data)`, `phone.open()`, `phone.close()` | For every pack: [a page on the phone](SCRIPTING-WORLD.md#a-page-on-the-phone) that the character holds, what it hears, and the phone taken out or put away |
| `phone.app(name, path, icon)`, `phone.app_open()` | For every pack: an icon of the resource beside those of the game on the phone, which opens a page of yours, and the name of the one that is open. 14 icons for all the resources together |
| `IsNuiReady()`, `IsNuiFocused()`, `IsTitleOverlayOpen()` | Whether the page is loaded, has the keyboard, and whether the kiwi6 menu is open |

### Keys, controller and typing

| Function | What it does |
|---|---|
| `input.pressed(key)`, `input.down(key)` | Whether a key was just pressed, or is held: a letter, `space`, `f6`, and since 0.1.2 `alt`, `ctrl`, `capslock`, `mouse3`, `mouse4` or `mouse5`. `input.has_key(key)` says whether the client knows it. [A key that shows something while it is held](CLIENT-API.md#a-key-that-shows-something-while-it-is-held) |
| `input.wheel()` | The notches that the player turned the wheel since the last step, above zero when it goes up |
| `input.pad_pressed("lb+right")` | The same for a button of the controller, alone or with a second one held |
| `input.pad()` | The controller now: whether the player used it last (`used`), its `kind`, the buttons that are `down`, the sticks `lx`, `ly`, `rx` and `ry`, the triggers `lt` and `rt`. [All of it](CLIENT-API.md#the-pad-of-the-player) |
| `input.action_pressed(action)` | The key of a common action: `chat`, `command_chat` (`/`), `players`, `spawn`, `voice`, `back`, `accept`. `input.action_key(action)` names that key |
| `input.text(on)`, `input.typed()` | Takes the typing, then reads what came since the last call, as UTF-8. Enter is `\r`, Escape `\27`, Backspace `\8` and Tab `\t` |
| `input.capture(on)` | Keeps the keyboard, the mouse buttons and the arrows of the controller from the game |
| `input.hide_pad(button, on)` | Keeps one button from the game, on any controller: `up`, `down`, `left`, `right`, `a`, `b`, `x`, `y`, `lb`, `rb`, `ls` or `rs` |
| `input.game_phone(on)` | `false` keeps the phone of the game closed while this pack runs, for a pack that draws its own. `true` gives it back |
| `input.game_switch(on)` | `false` keeps closed the menu of the game that changes the character, on the keyboard and on the controller, for a server where a player has one character. `true`, or the end of the pack, opens it again. A change that a script asks for still works |
| `input.game_hands(on)` | `false` keeps the hands of the character still behind an open page: nobody shoots, aims, strikes, reloads or changes weapon, on foot or in a vehicle, and the player still walks and drives. `true`, a death or the end of the pack gives them back. Write `if input.game_hands then` first |
| `camera.release()` | Gives back everything this pack holds of the input |

Keys are letters and digits, `f1` to `f12` without `f8`, `space`, `enter`, `escape`, `tab`,
`backspace`, `insert`, `delete`, `home`, `end`, `pageup`, `pagedown`, `up`, `down`, `left`,
`right`, `shift`, `numpad0` to `numpad9`, `numpadadd`, `numpadsubtract`, `numpadmultiply`,
`numpaddivide`, `numpaddecimal`, and `comma`, `period`, `slash`, `semicolon`, `apostrophe`,
`minus`, `equals`, `grave`, `lbracket`, `rbracket` and `backslash`. Buttons are `a`, `b`,
`x`, `y`, `lb`, `rb`, `lt`, `rt`, `ls`, `rs`, `up`, `down`, `left`, `right`, `menu` and
`view`.

### Marks in the world and on the map

| Function | What it does |
|---|---|
| `marker.set(id, {x, y, z, kind, scale, height, colour})`, `marker.clear(id)` | A shape on the ground. `kind` is `cylinder` or `ring`, `scale` goes from 0.2 to 20 and `height` from 0 to 50 |
| `label.set(id, {x, y, z, text, range, size, height, colour})`, `label.clear(id)` | A text of 127 bytes at most over a point. `range` is the distance at which it shows, from 1 to 100 m, 20 m without it |
| `light.set(id, {x, y, z, range, intensity, colour})`, `light.clear(id)` | A light. `range` goes from 0.5 to 12 m, 6 m without it, and `intensity` from 0.1 to 2. A refused one gives `false` and why, such as `too many lights` past the four of the pack |
| `map.marks(list)` | Up to 256 marks on the map: a list of `{x, y, z, kind}`, where `kind` is `start`, `next`, `after`, `grid`, `finish`, `organizer` or `place`. `map.marks()` clears them |
| `map.players(on)`, `map.icons(on)` | Shows or hides, on the map of this player, the other players nearby and the icons of the places of the game. Without a value, the server decides again |
| `waypoint()` | `x`, `y` and `z` of the point that the player set on their map, `nil` without one |
| `map.waypoint(x, y, z)`, `map.waypoint()` | Puts the point of the player there, in place of their own, and it stays when the resource ends. Without a place, takes the point away, whoever put it |
| `map.route(x, y, z)`, `map.route()` | The same point, which goes with the resource unless the player has set another one since |
| `map.waypoint_release(number)` | Takes away the point that this pack put, while the player still has it. `number` is the second answer of `map.waypoint` |

A mark of the kind `place` has an `icon` of the game: its name, such as `blip_garage`, or `0x` and
eight hexadecimal digits. One of `colour` and `icon_colour` may tint it: `white`, `blue`, `green`,
`pink`, `purple`, `red`, `teal` or `yellow`, with `black` for `colour` alone and `grey` for
`icon_colour` alone. The game names each mark by its look, in the language of the player: it shows no
text of yours.

The tables take named fields, for instance
`{x = 12, y = 40, z = 6, kind = "ring", colour = "green"}`. For a marker, a label or a light, a
colour is a name (`white`, `black`, `red`, `green`, `blue`, `yellow`, `orange`, `purple`,
`pink`) or a table of three numbers from 0 to 255, with a fourth for the opacity of a marker or a
label. Setting the same `id` again moves it. The markers, the labels and the names of the players wait while a
page has the mouse of the player: they are drawn over the pages too.

### Streets, water and the hour

Every pack may use these. The answers of the first four come from the game: `false` and `"asked"` first, then
what it found. Call again until then.

| Function | What it does |
|---|---|
| `map.location(x, y, z)` | The names of the street there and of the one it crosses: `{street, cross}`. Without a place, around the player |
| `world.road(x, y, z)` | A place on the nearest street where a car fits: `{x, y, z, heading}`. Without a place, around the player. The game looks within 24 m, in the part of the world that it has loaded |
| `world.water_height(x, y, z)` | How high the water stands there, without its waves |
| `world.safe_spot(x, y, z)` | A place where somebody can stand, on a pavement when there is one, 100 m away at most. Near a road, it may be a pedestrian crossing, which the game counts as a pavement |
| `world.clock()` | The hour and the date that the game shows |
| `world.interior()`, `world.interior_state(id)` | The house of the game around the player, and how [the furniture of one](SCRIPTING-WORLD.md#another-style-for-a-house) stands |

A player can send any place to your server: have it look at the place before it moves somebody or puts a
vehicle there.

### Arrival and protection

For the resource named by `game.arrival`. Every pack may read `teleport.arrival()`.

| Function | What it does |
|---|---|
| `teleport.to(x, y, z, land, heading)` | Brings the player to the place of arrival, once for each session. With `land` true the player lands on the ground under the point. `heading`, in degrees, is where the player faces once there. An arrival that ends as `failed` may be asked for once more, for the same place or for another |
| `teleport.busy()` | True while that move is under way |
| `teleport.status()` | `idle`, `pending`, then `confirmed` when the game has the player there, or `failed`. On a computer that loads slowly it can stay `pending` for more than a minute: wait for one of the last two |
| `teleport.shown()` | True once the player sees the place: no loading picture hides it any more. The moment to lift a loading page of the server |
| `teleport.arrival()` | How the player comes into the world: `saving`, `loading`, then `ready` for the rest of the session. The event `arrival_changed` tells each step, and `players.arrival(id)` tells the server |
| `health.set(n)`, `health.revive()` | Sets the health of the player, up to the most the character has, or gives all of it back to a player who has none left: a healer, the end of a coma |
| `health.set_async(n, fn)`, `health.revive_async(fn)` | The same. `fn(ok, health, why)` says within 3 s what the game shows. On a server that [decides who gets up](SCRIPT-API.md#a-server-that-decides-who-gets-up), its resource calls `players.expectRevive` first |
| `health.sample()` | The health of the player, and the most the character has |
| `stamina.get()` | The breath that the player has left, and the most the character can have, as the game counts them. Nothing without a character. For every pack. A game that cannot read it has no table `stamina`: write `if stamina then` first |
| `armour.get()` | What is left of [the vest](SCRIPTING-WORLD.md#a-vest) that the server gave, and the most that the clothes of the player can hold. For every pack: write `if armour then` first |
| `ped.set({invincible = true})` | The player takes no harm, until `false` or the end of the resource. Needs `characters` |
| `ped.speech(on, pain)` | `false` keeps the character of the player quiet: the lines that the game has it say, and its cries. `false, true` leaves the cries. `true`, or the end of the pack, gives its voice back. The voice chat is not concerned. For every pack: write `if ped.speech then` first |
| `health.hold(true)` | A player who falls stays down until `false`, or until the server calls `players.revive`, for a rescue or a round to wait for. Needs `characters` |
| `health.down(on, {ragdoll = false})`, `health.is_down()` | Keeps the player down until `false`, on their screen and on the others. With `ragdoll = false`, your script plays the pose. Needs `characters` |
| `ped.attach(id, {bone, offset, rotation})`, `ped.detach()` | Hangs the player on the body of another one, who carries or leads them. It is so on this screen, and the others see the player follow: [`attach_player`](SCRIPT-API.md#characters-the-server-holds) of the server shows it to everybody. `offset` goes up to 2 m on each axis, `rotation` is in degrees. Needs `characters` |

To move a player later, the server sends the order `travel` of
[Customising](CUSTOMISING.md#travel). With `on_foot = true` they leave their vehicle behind, for a prison or a
hospital, and the answer says whether they are there.

Once a player stands at the place of arrival, the server receives the event `kiwi6:arrival`.
Its first argument gives the times in milliseconds since the click on Join: `connected`,
`pages` for the pages of the server, `covered` for the loading picture of the game, and `world`. A
time that did not come is left out.

### Vehicle

For the resource named by `game.arrival`, with `vehicles`, while the player drives. Every pack may
read `car.model()`.

| Function | What it does |
|---|---|
| `car.health()` | `body` and `engine` from 0 to 1, `seat`, and an `id` that changes with the vehicle |
| `car.model()`, `car.engine()`, `car.doors()`, `car.lights()` | The model, whether the engine runs, the open doors by name, the hazard lights |
| `car.engine_async(on, fn)`, `car.repair_async(fn)` | Starts or stops the engine, repairs the vehicle |
| `car.door_async(nil, index, open, fn)` | A door: 0 front left, 1 rear left, 2 front right, 3 rear right, 4 hood, 5 boot |
| `car.lights_async({indicators = "left"}, fn)` | The lamps at the corners: `"left"`, `"right"`, `"hazard"` for both sides or `"off"`. The game never says that they took: `fn` receives `true` and `requested` once it has the order |
| `car.tune({power = 1.2, top = 10, grip = 1.1})` | Power from 1 to 1.5, top speed from 0 to 25 percent more and grip from 0.4 to 1.5, until the player leaves the wheel, through a travel, a pause and a long loading picture too. A number outside goes to the nearest bound, and the answer is then `true` and `limited`. The grip is for road cars: a second value says when it did not go on. `car.tune()` ends it. [`car_tune`](#more-server-functions) of the server says it for whoever drives |
| `car.controls()` | What the player does at the wheel: `throttle`, `brake`, `steer` and `handbrake`. For every pack |
| `car.spotlight(way)`, `car.spotlight_held()` | A searchlight on the roof, seen by everybody: `true` lights where the player looks, `{x, y, z}` by name one place, `false` puts it out. It reaches 100 m. [An example](CLIENT-API.md#the-searchlight-of-a-car) |
| `car.emergency(on)` | The traffic of the game makes way for this car, with no light and no sound |
| `car.horn(ms)` | Sounds the horn, for everybody around: 300 ms without a number, from 50 to 5,000, and `0` ends it. Ten times in ten seconds at most. Write `if car.horn then` first |
| `car.block_boot(on)` | The game opens the boot of no car for this player, for a server that keeps what a car carries |
| `car.contacts(false)` | The vehicles of the other players no longer knock into the one of this player, for a race. `true` brings the contact back |
| `car.clear_street(radius)` | Takes away the traffic of the game within 1 to 100 m, never the vehicle of a player |
| `car.lights({siren = n})`, `car.lights_held()` | Holds the siren for everybody: `0` off, `1` lights and sound, `2` lights alone. `car.lights({})` gives it back to the driver, and the second function says what this pack holds |
| `car.key_locked()`, `car.unlock_keys()` | Whether the vehicle waits for its key, as some stock cars of the game do, and has it start without one. A vehicle that the server brought out loses that lock by itself |

These are for a player on foot, beside a vehicle of the server: see [its
care](SCRIPTING-WORLD.md#the-care-of-a-vehicle). A client from before them has no `car.near`: test it before
you call any of the three.

| Function | What it does |
|---|---|
| `car.near()` | The vehicles of the server within 10 m, the nearest first and 16 at most: `{id, distance, driven, tipped}` for each. For every pack |
| `car.repair(vehicle)`, `car.repair_async(vehicle, fn)` | Repairs the one that the player stands by, 4 m from its body at most and with nobody at the wheel, whoever brought it out. The server decides: `denied` when it keeps the repairs for its own resources |
| `car.upright(vehicle)`, `car.upright_async(vehicle, fn)` | Puts it back on its wheels where it is, under the same conditions |

These work for a passenger too, and `seat.put` for a player on foot.

| Function | What it does |
|---|---|
| `seat.put(id, place, seconds)` | Seats the player in a vehicle of the server, named by its entity id. `place` is -1 for the driver, 0 and up for the passengers, `nil` for the first free passenger seat. The request waits 20 s, or the `seconds` you give, 60 at most. It takes a player who is kept down, or who hangs on another one, as they are |
| `seat.leave()` | The player gets out, as with the key |
| `car.seats(vehicle)` | The seats of a vehicle of the server within 10 m, or of the one the player sits in: a list of `{seat, free}`. For every pack |
| `car.props()` | What this vehicle is like: `id`, `model`, `plate`, `body`, `engine`, `seat`, `running`, `open`, `fuel` and `locked`. For every pack |
| `car.plate()` | The eight signs of the plate that the game draws. The server names a plate when it [creates the vehicle](CUSTOMISING.md#create) |
| `car.fuel()` | What is left in the tank, from 0 to 1, when a resource of the server keeps [tanks](SCRIPT-API.md#tanks). For every pack |
| `car.radio()`, `car.set_radio(station)` | The station of the vehicle, as eight hexadecimal digits, and another one. All who sit in a car hear [the station of its driver](SCRIPTING-WORLD.md#one-radio-in-a-car). For every pack |
| `car.radio_stations()`, `car.next_radio(step)`, `car.radio_on()` | The stations of the game in their order, the next one or `step` further, and whether the radio is heard: not while it is off, nor while the engine is. For every pack |
| `car.radio_track()` | The song that plays: `{title, at, lasts}`, its number, the second it is at and how long it is. The numbers are the same in every game. For every pack |
| `car.add_station(id, name)`, `car.remove_station(id)` | Puts [a station of the server](CLIENT-API.md#a-station-of-the-server) on the radio, which the page of the pack plays, and takes it off. Ask when the pack starts: the game takes one only while nobody plays. Four for a pack, eight for all. For every pack |

### Weapons

Keys have eight hexadecimal digits. They are in `sdk/weapons.csv` of the server package.

| Function | For | What it does |
|---|---|---|
| `weapon.current()` | Every pack | The weapon in hand |
| `ped.shooting()`, `ped.shots()` | Every pack | Whether the weapon of the player fired since the last step, and how often it did since the session began. Test `if ped.shots then` |
| `weapon.parts(key)`, `weapon.fit_async(key, part, on, fn)` | Every pack | The [parts](SCRIPTING-WORLD.md#parts-for-a-weapon) that the server has for a weapon, and asks it to put an open one on the weapon in hand, or to take it off |
| `wanted.get()` | Every pack | The level that the police of the game wants the player at, from 0 to 6 |
| `ammo.count(key)` | `game.arrival` | The rounds of the weapon in hand, `nil` for another one |
| `weapon.give_async(key, equip, fn)`, `weapon.equip_async(key, fn)` | `game.arrival` | Gives a weapon, takes one in hand. `true` and `not in hand` when the player carries it and the game did not draw it: some houses let nobody hold a weapon |
| `weapon.remove_async(key, fn)` | `game.arrival` | Takes a weapon away, in the hand or stowed. `not carried` when the player had none, `the game would not take it` when the game kept it |
| `weapon.inventory_only(on)` | `game.arrival` | A weapon that the server does not list for the player neither fires nor stays: it is put away, then it leaves the character |
| `ammo.fill_async(rounds, fn)` | `game.arrival` | The weapon in hand holds at least this many rounds, 1 to 30: `unchanged` when it had them. `ammo.fill_async(fn)` fills it |
| `weapon.carried_async(fn)` | `game.staff` | `{held, weapons = {{weapon, ammo}, ...}}` |
| `weapon.inspect_async(key, fn)` | `game.staff` | `weapon`, `ammo`, `clip`, `ammo_type` and `held` of one weapon |
| `ammo.stock_async(key, rounds, fn)` | `game.staff` | The weapon holds at least this many rounds, 1 to 9,999 |

When the rules say `inventory_weapons = true`, only the weapons that the server lists with
[`players.setWeapons`](#more-server-functions) go into the hands of the player.
`weapon.inventory_only` needs this rule: without a list, it holds nothing back.

A player gets thirty kinds of firearm at most for each visit of the server: the next new kind is refused with
`too many types`. [The client API](CLIENT-API.md#how-many-kinds-of-firearm) says why.

A character carries so many rounds of a weapon and no more, a hundred for a pistol or twelve for a
grenade launcher: a call that asks for more fills the weapon.
Raising the rounds of a weapon, with `ammo.fill_async(rounds, fn)` or `ammo.stock_async`, takes
functions that the script runtime has from version 0.29.1, such as the one of this release. With an
older one the game may keep the rounds that the weapon had, and `fn` then hears that the order failed.
`ammo.fill_async(fn)`, which fills the weapon in hand, does not need them.

### Character and clothes

For the resource named by `game.staff`.

| Function | What it does |
|---|---|
| `skin.outfit()` | What the character wears: `items`, and `body` (1 for a man, 2 for a woman). `nil` and `"pending"` until the game has answered |
| `skin.outfit({items = {...}, only = true})` | Puts up to 32 pieces on. With `only`, the pieces that earlier looks put on and this one does not name come off |
| `skin.outfit_done()` | How many are on, how many were asked, how many the game does not have for this body, then `waiting`, `ok` or why the look is not on |
| `skin.left_out()` | The pieces of the last look that the game does not have for this body, each with the reason: `{["41242bbf"] = "body"}`. Known as soon as the game takes the look or refuses it. `nil` when there is none. For an older client, write `if skin.left_out then` first |
| `skin.set(model, variant)` | Takes another character: 16 hexadecimal digits, and 8 for the variant, counted from 1 |
| `skin.current()`, `skin.preset()` | The character and the variant taken this way |
| `skin.variants(model)` | How many variants a character has, so that a menu offers those and no other: `skin.set` takes them from 1 to that number. `nil` and `"not_ready"` until the game has counted them: [call it again](CUSTOMISING.md#the-looks-of-a-model) a moment later. An older client does not have this function |
| `skin.body(values)` | The shape of the [body](CUSTOMISING.md#body): `{belly_fat = 0.3}` gives it these values and no other, `{}` the ones of the character. `skin.body()` tells the values asked for |
| `skin.keep(name)`, `skin.keep_done()`, `skin.restore(name)`, `skin.forget(name)` | Keeps the whole look of the moment under a name, eight at most, until the resource stops. Says what became of it. Puts it on again later, or forgets it |
| `skin.try(piece, packs)`, `skin.tried()`, `skin.untry()`, `skin.keep_tried()` | [Tries on](SCRIPTING-WORLD.md#clothes-tried-on-looks-kept) a piece, or a list of eight at most, over what the player wears. Says whether it is on, gives the look from before back, or lets the trial stay |

[Customising](CUSTOMISING.md#in-the-client-scripts-of-the-resource) has every detail of these
functions, with the uniform of a job as an example.

### Movements and gestures

For the resource named by `game.arrival`, with `characters`, while the player is on foot. The
players nearby see them too.

| Function | What it does |
|---|---|
| `anim.play(dict, clip, options)` | Plays a clip of the game with the whole body, by the names of its dictionary and of the clip. The options are `mode` (`loop`, or `once`), `duration` in milliseconds, up to 600,000, `cancel_on_move`, `prop = {model, bone}` for an object that the player holds, and `at`, the time of `net.clock()` it begins at, 5 seconds ahead at most |
| `anim.stop(blend)` | Ends it, from 0, at once, to 10. 1 without a number |
| `anim.playing()`, `anim.is(dict, clip)` | Whether this pack plays a clip, and `asked` or `playing` for one of them |
| `anim.scenario(hash, {enter = true})`, `anim.scenario_is(hash)` | A scenario of the game, by its hash, until `anim.scenario()` or until the player walks away. One that sits, such as the one of a chair, leaves the player standing: use `ped.sit` |
| `ped.sit({x, y, z, heading, seat})`, `ped.stand()`, `ped.seated()` | Has the player sit on a chair, a bench or a sofa within 3 metres, until they walk. `z` is the top of the seat, and `seat` one of 23 names, `chair` without it. It is not there on an older client: test `if ped.sit then`. [All of it](CLIENT-API.md#sitting-down) |
| `ped.home({gesture, x, y, z, heading, pick})`, `ped.home_stop()`, `ped.home_gesture()` | Has the player `sleep`, `shower`, watch `tv`, open a `fridge`, `wash` or `cook` at a place within 3 metres, until they walk. They keep their clothes on. Test `if ped.home then`. [All of it](CLIENT-API.md#at-home) |
| `pair.play(name, side, {with, at})` | The side of this player in [a gesture of two](SCRIPTING-WORLD.md#a-gesture-of-two-players). `give` is the only one so far, and does for a handshake. It is not there on an older client: test `if pair then` |

`ped.pose(name)` moves the arms only, over what the legs do: `hands_up`, `wave`, `point` or
`arms_crossed`, and nothing to let them go. Every pack may use it. A blow, a shot, a fall or getting in a
vehicle ends the gesture, and the sleeves follow the arms. In a vehicle, `hands_up` works since 0.1.2, and the
others answer `in a car`.

`ped.walk_style(name, seconds)` changes the walk while the player keeps the stick: `drunk`, which blurs their
picture too, `hurt`, `injured_left_leg` or `injured_right_leg`, for 1 to 600 seconds, or until `nil` without
a number. Every pack may use it. A death ends it, and it waits in a vehicle.

`ped.swimming()` says whether the player swims, then whether their head is under the water. Every pack may use it.

### Cash machines of the game

| Function | What it does |
|---|---|
| `atm.near(radius)` | The nearest one within `radius` metres, 2 without a value and 3 at most: `x`, `y`, `z`, `heading` and `model` by name, or `nil`. The game looks only while a script asks: ask at each step, the first answers may be `nil`. Every pack may use it |
| `atm.block(on)` | Keeps them from serving the player until `atm.block(false)`, for a server that has a bank of its own. The buttons that use a thing then do nothing near one, on foot and in a vehicle. For the resource named by `game.arrival`, with `characters` |

### Counters and what the player carries

Every pack may use these, on a client that has them: test `if shops then`.

| Function | What it does |
|---|---|
| `shops.place(list)` | The counters of this pack, 1,024 at most: a list of `{id, x, y, z, kind, radius}`. `shop_entered` and `shop_left` tell when the player reaches one and leaves it. `shops.near()` is the one where they stand |
| `shops.block(on)` | The shops of the game no longer serve the player at a counter of this pack. For the resource named by `game.arrival`, with `characters`, as the next one |
| `shops.sales(on)`, `shops.refund(id)` | Tells what the game sold there all the same, with the event `shop_sale`, and puts the price back into the wallet of the game |
| `inventory.watch(items)`, `inventory.list()`, `inventory.count(item)` | What the player carries, as the game counts it: the weapons, and up to 256 items that you name. `item_taken` and `item_left` tell each change |

They are what the game of one player says, never a proof: the server looks at `players.position`, uses its own
prices and never pays for a claim. The example [Counters](systems/counters.md) does it, ready to copy.
[The client API](CLIENT-API.md#counters-and-what-the-player-carries) has the rest.

### Choices, sounds and picture

Every pack may use these. They are not there on a client whose game cannot do them: test
`if sound then` before you call `sound.play`.

| Function | What it does |
|---|---|
| `hud.prompts(list)` | Up to three choices on the buttons of the game: a list of `{id, words, action}`, where `action` is `use`, `second` or `third`. `key = "E"` puts a choice on that key for a player at the keyboard. `hud.prompts()` takes them off. On foot, the game puts the third one away once the player has stood still for about twenty seconds: keep it for the choice that matters least |
| `hud.prompt_pressed(id)` | True once for each press |
| `hud.game_prompts()`, `hud.game_prompt(button)` | The prompts that the scripts of the game show now, and whether there is one on a button, so that yours does not take its place |
| `hud.objective(text)` | What to do next, on the line that the game keeps for it, 255 bytes at most. `hud.objective()` takes it off |
| `sound.play(file, options)` | Plays an `.mp3` or `.wav` file of the resource for this player, and returns its number. `at = {x, y, z}` or `follow`, the id of a player, places it in the world, heard up to `range` metres (30, and 200 at most): it fades with the distance, and has no left nor right. `volume` goes from 0 to 1. `loop` repeats it, without a gap when the file is a `.wav`. `start` begins so many seconds in, for whoever arrives late |
| `sound.move(number, place)`, `sound.stop(number)`, `sound.playing(number)` | Moves a sound, stops it, says whether it still plays |
| `sound.volume(number, volume)` | Brings a sound that plays to another volume, from 0 to 1, without a step. Write `if sound.volume then` first |
| `hud.hide(part, on)` | Puts one part of the game's own display away while the resource runs, for a server that draws its own: `cash`, `health`, `stamina`, `focus`, or `map` for the small map. `hud.hide(part, false)` brings it back. An older client answers `unsupported` for the map |
| `hud.map()` | Where the game draws its small map, to put yours around it: `{visible, x, y, w, h, size}`, in shares of the screen from 0 to 1. The event `hud_map` tells each change. Write `if hud and hud.map then` first. [An example](CLIENT-API.md#on-the-screen) |
| `screen.filter(name, {strength, ms})` | A look of the game over the picture: `hurt`, `drunk`, `drugged`, `night_vision`, or one of [four more](CLIENT-API.md#on-the-screen). `screen.filter()` takes it off. A player who asked for a calm picture gets none |
| `screen.fade(on, {ms = 400})` | `true` takes the picture of this player to black and `false` gives it back, for a shower, a night or a travel. The chat, the menu and the pages stay above. It comes back by itself 10 seconds after the last call, at a death and when the menu opens: [an example](CLIENT-API.md#on-the-screen). Write `if screen.fade then` first |

## Pages

The page of a pack runs over the game in a frame of its own.

* It loads only the files listed in `assets`. Scripts and styles may be inside the page.
  Nothing is fetched from the Internet: carry your fonts, pictures and libraries with the
  resource.
* `addEventListener("message", ...)` receives what the script sends with `SendNUIMessage`,
  in `event.data`.
* `fetch` calls the script, always with the method `POST` and a JSON text as its body. The
  address is `https://`, the name of the resource (`GetParentResourceName()` gives it), then
  the name of the callback.
* The page has the keyboard and the pointer only between `ui.show()` and `ui.hide()`. It
  stays on the screen after that, so hide what should disappear and keep what belongs to a
  display.
* Leave the background transparent where the game should show through.
* The pages are drawn over the loading picture of the game. While it is there, the client writes
  `data-kiwi6-loading` on the `<html>` of the page and sends it the event `kiwi6-loading`: a page that shows the
  health or the money hides itself with one line of style, `:root[data-kiwi6-loading] .hud { visibility: hidden }`.
* A page has a process of its own. One that gives no sign for about ten seconds is closed, and the player has
  the game back. The next message of its script opens it again, ten seconds later at the earliest. The third time,
  it stays closed until the player leaves or the resource restarts. Do long work in slices, and let the page ask
  for what it shows each time it loads.

### Pictures of the game

A page names a picture of the game on an element, and the client puts it there. The picture comes
from the game of the player: the resource carries no file.

```html
<div class="weapon" data-kiwi6-picture="item:362C337E">Pistol</div>
<style>
  .weapon { width: 144px; height: 72px; border-radius: 8px; }
</style>
```

* The kinds are `item`, `rim` and `property` with eight digits, `vehicle`, `prop` and `art` with
  sixteen. `sdk/images.csv` of the server package lists the 3,848 keys. `sdk/artwork.csv` says what
  each `art` shows and how large it is, and `sdk/properties.csv` which properties have a photo.
* The picture is a part of the page. It scrolls, fades and is cut with its element, in a page that
  only shows as well, and any number of elements may have one. Give each its size.
* What the element holds shows until the picture is there, and stays when the game has none for the
  key: a name, or a picture of your own. The client then writes `data-kiwi6-shown` or
  `data-kiwi6-missing` on the element, for your styles.
* An `<img>`, a `<canvas>` or an `<input>` holds nothing: put the name on an element around it.
* `data-kiwi6-fit="box"` gives a picture the whole box, not only its flat middle. The style
  `--kiwi6-picture-ground` is the colour behind it, `transparent` for none.

An older client draws the pictures over the page instead, 24 at a time and only while the page has the
keyboard. `document.documentElement.dataset.kiwi6Pictures === 'page'` tells a script that this one does
better.

## Texts in the language of the player

A player reads kiwi6 in one of seventeen languages, and a pack may follow. Its texts are files
`locales/<code>.json`, listed among the `assets` of the pack:

```json
{"shop": {"welcome": "Welcome, {name}!", "total": "One item", "total_plural": "{count} items"}}
```

```lua
-- Pack: it asks for a text by its key.
register_command("shop", function()
    ui.notify(t("shop.welcome", {name = me().name}))
    ui.notify(t("shop.total", {count = 3}))          -- the text of total_plural
end)
```

A key is looked for in the language of the player, such as `pt-BR`, in the one it comes from, `pt`, then
in English. The key itself shows when no file has it. `locale.get()` names the language, and
`SendNUIMessage(locale.strings())` gives every text to the page. A pack holds 64 languages of 256 KiB
at most.

## Functions of a plain script

These functions exist in plain client scripts of the game. They wait for the game and return
true when it did what was asked. Text, pictures, pins, objects, people, parked vehicles and
doors use numbered slots, from 0 to 31 for each resource, and setting a slot again replaces
what it held. The page of a plain script (`ui.send`, `ui.on`, `ui.focus`), its events, the shared
state and the switches of the HUD are in the [script API](SCRIPT-API.md#client-scripts).

### Reading

| Function | What it does |
|---|---|
| `kiwi.state()` | `mode`, `position`, `velocity`, `heading`, `health`, `ped`, `weapon`, `worn`, `variant`, `interior`, `room`, `aim`, `access`, `home`, and `vehicle` with `model`, `seat`, `doors`, `pitch`, `roll` and `parts` |
| `kiwi.catalog()` | The cards of the game rules: `label`, `description`, `image` and `command` |
| `kiwi.observed()` | What the game shows of the people and the vehicles that this script placed: `{available, actors, waiting}`. A line of `actors` has the `slot`, the `kind` (`npc` or `vehicle`), the `model`, `health`, `maxHealth`, `pos` and `ageMs`. A line of `waiting` is one that the game does not show yet, with its `reason`: `full` or `game_refused`. Ask every second or two: the readings stop four seconds after the last call |

### Screen and map

| Function | What it does |
|---|---|
| `kiwi.text(slot, text, x, y, height, rgba)` | A text. Places go from 0 to 1 across the screen, `height` from 0.008 to 0.075, and the colour is `0xRRGGBBAA` |
| `kiwi.image(slot, key, x, y, width, height)` | A picture of the game, with the keys of [Pages](#pages) |
| `kiwi.pin(slot, style, x, y, z)` | A pin on the map: `home`, `friend`, `objective` or `pin` |
| `kiwi.clear(slot)`, `kiwi.reset()` | Empties one slot, or all of them with the previews |

### Objects, people, vehicles and doors

| Function | What it does | Needs |
|---|---|---|
| `kiwi.prop(slot, model, x, y, z, heading, solid)` | An object. With `solid` true it blocks the way | |
| `kiwi.npc(slot, model, x, y, z, heading, radius)` | A person. A radius of 3 to 60 m lets them walk about | `characters` |
| `kiwi.parked(slot, model, x, y, z, heading, doors, ground)` | A vehicle on display. `doors` opens some of them: 1 front left, 2 rear left, 4 front right, 8 rear right, 16 hood, 32 boot, added together. Its middle is at `z`. With `true` for `ground`, a car, a motorcycle or a trailer stands on its wheels, on the ground within 1.5 m of that place: an older client answers false to a call that has it | `vehicles` |
| `kiwi.paint(slot, colour, paint)` | Another colour for the vehicle of that slot, such as `"C01F1F"`: the nearest one that the game has. `paint` is 1, the body, without it, and goes up to 5. Write `if kiwi.paint then` first | `vehicles` |
| `kiwi.door(slot, model, x, y, z, state, angle, heading)` | A door of the world within 2.5 m of the point: `lock`, `unlock`, `open` or `close`. The angle of an open door goes from 5 to 180 degrees, either way | `homes` |

Only this player sees them. They appear from 100 m. A solid object waits until the player is
1.5 m away before it blocks.

### Travel

| Function | What it does | Needs |
|---|---|---|
| `kiwi.arrive(x, y, z)` | Brings the player to the place of arrival, once, however long the game took to load | `game.arrival` |
| `kiwi.passage(name, x, y, z, heading)` | Takes the player through a door, within 5 seconds after they typed `/enter name` | `homes` |

### Previews that the player confirms

| Function | What it does | Needs |
|---|---|---|
| `kiwi.fit(model, angle)`, `kiwi.style(model, variant, angle)`, `kiwi.outfit(model, pieces, angle, variant)` | Shows a character, one of its 128 variants, or up to 32 pieces on it | `characters`, and `outfits` for the last two |
| `kiwi.select(model)` | Keeps the character that is shown | `characters` |
| `kiwi.offerwear(piece)` | Offers a piece of the preview. The player types `/wear` and its key within 60 seconds | `outfits` |
| `kiwi.part(part)` | Shows a part on a copy of the vehicle of the driver | `vehicles` and `parts` |
| `kiwi.offerpart(part)` | Offers that part. The driver types `/fitpart` and its key within 60 seconds | `vehicles` and `parts` |
| `kiwi.equip(weapon)` | Takes a weapon in hand after the player typed `/equip` and its key | `weapons` |

### A match

`kiwi.match(health, rounds)` holds the fire of a player at zero health or zero rounds and
shows both on the screen. Say it again at least every six seconds. It needs `weapons`.
[Arena](SYSTEMS-GAMEPLAY.md#arena) is built on it.

## More server functions

These belong to the server side. The [script API](SCRIPT-API.md#functions) has the
others, and [Scripting the world](SCRIPTING-WORLD.md) shows the ones for the doors, the objects, the
characters, the lights, the photos and the players who are down, carried or led.

| Function | What it does |
|---|---|
| `players.setWeapons(id, keys)` | With `inventory_weapons = true` in the game rules, the weapons that this player may hold: a list of up to 128 keys, empty for none. Send it again when the player returns |
| `voice.setRadio(id, channel, {listen = true})` | The player hears the channel and does not speak on it. With `{open = true}` they speak on it all the time |
| `voice.setGroup(id, channel)` | Puts the player in a group whose members hear each other at any distance. `nil` takes them out |
| `entities.create("vehicle", model, x, y, z, options)` | [A vehicle that stands there](SCRIPTING-WORLD.md#a-vehicle-of-the-server) for everybody. Call it from a task |
| `car_repair(id)`, `car_upright(id)` | Repairs a vehicle of the server, or puts it back on its wheels, whoever sits in it. `false` and `no such car` for another one |
| `car_break(id, parts)`, `car_mend(id, parts)` | [Breaks some parts](SCRIPT-API.md#parts-that-break) of a vehicle of the server, its tyres, its doors or its windows, and puts them right one at a time |
| `car_engine(id, false)` | [Keeps its engine off](SCRIPT-API.md#tuned-and-worn-vehicles), whoever sits at the wheel: a flat battery, a breakdown, a bill to pay. `true` lets go of it |
| `car_paint(id, "C01F1F", paint)` | [Another colour](SCRIPT-API.md#painting-a-vehicle) for everybody who sees the vehicle |
| `car_tune(id, {power, top, grip})`, `car_tuned(id)` | How it runs for whoever drives it, within the bounds of `car.tune`. The speed that the server accepts goes up by as much |
| `car_props(id)` | What it is like: health, lock, tank and tune as the server knows them, then the model, the plate, the parts and what is broken, as the game of its last driver said |
| `players.arrival(id)`, `players.interior(id)` | How the player comes into the world, and the house of the game that they are in |
| `players.heal(id, health)`, `players.revive(id, health)` | [Gives a life](SCRIPT-API.md#giving-a-life) in one call: the server and the game both hear it, and no protection takes it for a cheat |
| `players.setArmour(id, points)`, `players.armour(id)` | [A vest](SCRIPTING-WORLD.md#a-vest) for a player, and what is left of it |
| `players.giveAmmo(id, weapon, rounds)`, `players.readAmmo(id)`, `players.ammo(id, weapon)` | Adds [rounds](SCRIPT-API.md#ammunition) to a weapon that the player has, has its game count them, and reads the last count. The event `player_ammo` answers |
| `weapons.addPart(name, spec)`, `players.fitWeapon(id, weapon, part, on)`, `weapons.tints(weapon)` | [Parts for the weapons](SCRIPTING-WORLD.md#parts-for-a-weapon): what your server offers, what is on the weapon of a player, and the colours that a weapon takes |
| `wanted.get(id)`, `wanted.set(id, level)`, `wanted.clear(id)`, `world.set_cops(id, on)` | [The police of the game](SCRIPT-API.md#the-police-of-the-game): the level of one player, from 0 to 6, and whether it leaves them alone |
| `peds.create(options)` and the orders beside it | [Characters and animals](SCRIPTING-WORLD.md#characters-that-everybody-sees) that everybody sees |
| `light.set(id, options)`, `world.firework(options)` | [Lights and fireworks](SCRIPTING-WORLD.md#lights-and-fireworks) for everybody |
| `world.watchBroken(on)`, `world.broken()`, `world.mend(id)` | [What the players break](SCRIPT-API.md#what-breaks-in-the-town) in the town, and puts one thing back |
| `players.keepWaiting(ticket, text, seconds)` | [A question that takes longer](SCRIPT-API.md#a-question-that-takes-longer): a player who asks to come in waits, 30 seconds at most, and reads why |
| `players.fly(id, on)`, `players.flying(id)` | [The camera of a moderator](SCRIPT-API.md#flying-the-camera) flies by itself, for a role with `staff.fly`. With `{checked = true}` as a third value, your resource answers for that player and no role is asked |
| `players.weapon(id)`, `players.visible(id)`, `players.carOrigin(id)` | [What the game of a player says of it](SCRIPT-API.md#what-a-game-says-of-its-player): the weapon in its hand, whether something hides its character there, and who made the vehicle that it drives, `server`, `street` or `game`. The event `player_shared_car` tells of a vehicle that the server did not make, twice a second at most. A word of that game, never a proof |
| `players.hosted(id)` | Whether the player comes through a hosting provider, as most VPNs do, from a [file of addresses that you keep](server/CONNECTIONS.md#connections-of-hosting-providers). `nil` and a reason when nobody can tell |
| `players.network(id)` | The kinds of network that the player comes through, by the labels of [the lists that you keep](server/CONNECTIONS.md#lists-with-a-label): `{"vpn"}`, or `{}` when no list has the address. Never an address. The event `player_network` tells a change |
| `players.path(id)` | [The way to the player](server/CONNECTIONS.md#the-way-to-a-player): `{mtu, rtt_ms}`, the bytes that one packet takes at most and the milliseconds to the player and back. A VPN often leaves less room: a hint, never a proof |
| `net.clock()` | The clock that the packs read too, in milliseconds |
| `world.announce_restart(seconds, away)` | Tells every player in the menu that the server restarts in `seconds`, and how long it is away: their games ask for it again after that. It stops nothing by itself. `nil` takes it back. See [Announcing a restart](SCRIPT-API.md#announcing-a-restart) |
| `moments.ask(player, {by, why, death, seconds})`, `moments.of(player)`, `moments.url(moment, member)`, `moments.delete(moment)` | [The last seconds before a death](SCRIPT-API.md#moments-before-a-death), as small pictures that stay on the computer of the player. Your resource asks for one death, and the player looks at the pictures, then sends them or not: the event `momentAnswered` says which. It is off until the server turns [`[moments]`](server/MOMENTS.md) on and the player agrees |
| `players.mods(id)` | What the game of that player has loaded, as its client tells it, and what the server did with each file. The event `player_mods` tells a change. See [The mods of the players](SCRIPT-API.md#the-mods-of-the-players) |
| `players.expectArrival(id, east, north, up, seconds)` | The player is about to land within 8 m of this place, in metres: the server lets this one jump pass. It waits for 120 seconds, or as many as you say, 300 at most |
| `db.transactionExactlyOne(statements)` | Runs every statement when each of them changes exactly one row, or none of them. Made for payments and for stock |
| `db.NULL` | An empty value for a statement. A list of Luau cannot end with `nil`, so write `db.NULL` there |

```toml
# resource.toml of the resource "shop": its tables start with its name.
[[migration]]
id = 1
name = "notes"
sql = ["CREATE TABLE shop_notes(owner TEXT NOT NULL, note TEXT) STRICT"]
```

```lua
-- Server: the note may be empty. An empty column reads back as nil.
registerCommand("note", function(player, args)
    local note = table.concat(args, " ")
    db.execute("INSERT INTO shop_notes(owner, note) VALUES (?, ?)",
        {players.identifier(player), if note ~= "" then note else db.NULL})
end)
```

## Functions on trial

Some functions are not for everybody yet: the game does not do what they promise, or too few sessions
have tried them. They stay closed until the game starts with the environment variable `KIWI6_TRIALS`,
which holds their names with commas between them, such as `scale,notice`. Try them yourself, do not ask
your players to, and write your resource so that it stays useful without them.

| Name | What it opens | What the game does with it today |
|---|---|---|
| `notice` | The box and the line of the game itself for the kinds `tip` and `toast` of `ui.game_notice` | The first one darkens the whole screen and the second one goes after a second. Without it, kiwi6 draws both |
| `scale` | `scale` in a mark of `map.marks`, from 0.5 to 2, for its size | It takes the size, and draws every mark as before |
| `snow` | `world.set_snow(share)` on the server, which needs the variable too | It takes the level, and whitens nothing: kiwi6 draws flakes that fall around the player |
| `aimplain`, `aimlead`, `aimstate`, `aimarm`, `aimcarry`, `aimquick`, `aimbend`, `aimkeep` | The ways to show a player who walks while aiming, to compare them | Two sessions compared all but the last two. `aimcarry` has the player at their place, with the weapon up: it is the one that everybody has without a name |
| `crouchforce`, `crouchtask` | Two ways to show a player who walks crouched, to compare them | A session saw both go low. `crouchforce` does it first, half a second after they set off: it is the one that everybody has without a name |
| `goround` | A character that `peds.go` sends somewhere goes round what is in its way | No session has tried it yet. Without it, the character goes straight on |
| `downed` | The event `ped_killed` of the server also tells of a body that lies there for twenty seconds without the game calling it dead | No session has tried it yet |
| `bootlock` | With `car.block_boot`, the game itself also locks the boot of the car near the player | No session has tried it yet |
| `calm` | A player who tries one character after the other changes for the others once settled, and not at each try | No session has tried it yet |
| `leaving` | More time for another player to get out of a vehicle by its door | To be compared: some are taken out at once instead of opening their door |
| `trailer` | The trailer behind the vehicle of another driver | No session has tried it yet. Without it, the vehicle shows alone |
| `reach` | Hits on the other players up to 500 m, 300 m without it | No session has tried it yet |

This table is no promise: a later version may open one of them to everybody, change it or drop it.
[The client API](CLIENT-API.md#functions-on-trial) says what a script finds without each of them.

## Limits

| Limit | Value |
|---|---|
| Packs and plain resources of one player | 64 and 64. A client older than 0.1.2 runs 16 packs |
| Scripts of one pack | 64, and 32 KiB for `kiwi6.play.json` |
| Name of a pack | 48 characters |
| Memory of the scripts | 32 MiB for one pack, 256 MiB for a plain resource, 512 MiB for all of them together. Near that, the heaviest rests until there is room for it |
| Work of one step | 50 ms, 300 ms when it brings events, 1 s for the first run of the files |
| Timers, handlers of one event, arguments of one event | 512, 64, 64 |
| Requests to the game under way | 16 for the weapons and the vehicle, 4 for the look and 4 for the carried weapons |
| One call from a page | 28,500 characters, 32 calls under way, 12 s to answer |
| One event to the server | 3,968 bytes once written as JSON |
| Markers and labels | 16 of each for one pack: one more gives `false` |
| Marks on the map | 256 for one pack, 1,024 for all |
| Lights | 4 for one pack, and the 4 nearest to the player shine |
| Sounds | 8 at once for all the packs, 1 MiB each |
| Choices on the screen | 3 |
| Pictures of the game in a page | Any number, 24 with an older client |
| Previews of objects | 32 for one pack, 128 for all |
| Characters and animals of `peds.place` | 16 for one pack, 32 for all |
| Counters of the shops | 1,024 for one pack |
| Items that `inventory.watch` counts | 256 |
| Stations of a server on the radio | 4 for one pack, 8 for all |
| Lines of `print` and `log` | 256 at once for one pack, then 4 a second, of 512 characters each |
| Icons on the phone | 14 for all |
| Kinds of firearm that a player gets | 30 for each visit |
| Choices by looking | 16 for one pack, 32 for all |
| Names over the heads | 64 for one pack |
| Requests of plain scripts under way | 64 |

The size of client files and the number of events that a player may send are in the
[limits of the script API](SCRIPT-API.md#limits).

## When something fails

* The resource does not start: type `resources` in the console of the server. It gives the
  reason. A pack needs its files in the same order in both lists, and every file of the page
  in `assets`.
* An error in one call of a pack costs that call only, and so does a call that takes too long: the
  timers, the events and the keys behind it wait for the next step. After 5 such steps within a
  minute the pack rests for 1 s, then 5, 20 and 60 s if it goes on, and starts afresh with its page.
  Meanwhile, a `call` from another pack gives `nil` and `shop rests after too many errors`.
* A page disappears: it gave no sign for ten seconds, and its log says `its page stopped answering`. See
  [Pages](#pages).
* The server hears about each of these failures in the event `kiwi6:fault`: the name of the
  pack, what failed (`load`, `call`, `step` or `rest`) and the words of the error.

  ```lua
  net.on("kiwi6:fault", function(player, data)
      log.warn("pack of player " .. player .. ": " .. json.encode(data.args))
  end, {per_s = 2, burst = 10})
  ```

* To follow your scripts on the computer of a player, write lines of your own: `print(...)`,
  `log.info(...)`, `log.warn(...)` and `log.error(...)` go to `scripts.log`, in
  [the folder of the logs](INSTALL.md#files-on-your-computer), with the time and the name of the resource.
  What failed in a pack is there too, on every server. The player can open that file and hand it over: the
  server gets none of the lines that a pack writes. An older client has no `log`, and there the `print` of a
  pack writes nothing: write `if log then` first.
* A function returns false or answers `denied`: the resource is not the one named by
  `game.arrival` or `game.staff`, or the player does not have the feature in the
  [game rules](HOSTING.md#game-rules).
* A function is `nil`, or answers `unsupported`: the client of that player is older than the function. Test it
  first, `if car.seats then`, and keep something for the players who do not have it.
* Try a new version on a few players first with
  [`[audience]`](SYSTEMS-GAMEPLAY.md#tests-with-part-of-the-players).
