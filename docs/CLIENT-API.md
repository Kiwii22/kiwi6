# The client API

The functions that a pack finds in the game client, with their bounds and their refusals.
[Scripting](SCRIPTING.md) is the guide to read first: it builds a pack step by step. The functions of
the look (`skin`) and of the preview (`camera`) are in [Customising](CUSTOMISING.md).

A resource whose `client_scripts` begin with `kiwi6.play.json` is a pack: see
[A first pack](SCRIPTING.md#a-first-pack). Its scripts run in the sandbox of the game client, with
the functions of this page. They have none of the `kiwi.*` functions of a
[plain script](SCRIPTING.md#functions-of-a-plain-script), nor `hud.show`. Their `hud.hide` is for the
bars of the game, not for the display of kiwi6. What the server side offers is in the
[script API](SCRIPT-API.md).

**On this page:** [How they answer](#how-they-answer) · [Rights](#rights) · [Limits](#limits) ·
[Events, timers, commands and other packs](#events-timers-commands-and-other-packs) ·
[The player and the others](#the-player-and-the-others) · [On the screen](#on-the-screen) ·
[Names over the heads](#names-over-the-heads) · [Sounds](#sounds) ·
[The character](#the-character) · [Weapons](#weapons) · [The vehicle](#the-vehicle) ·
[The map and the world](#the-map-and-the-world) ·
[Counters and what the player carries](#counters-and-what-the-player-carries) ·
[Objects of the server](#objects-of-the-server) ·
[Choosing by looking](#choosing-by-looking) ·
[Previews, objects of the game and the camera](#previews-objects-of-the-game-and-the-camera) ·
[Houses furnished otherwise](#houses-furnished-otherwise) ·
[Characters for one player](#characters-for-one-player) ·
[Animals for one player](#animals-for-one-player) ·
[Pages, keys and voice](#pages-keys-and-voice) · [The phone in the hand](#the-phone-in-the-hand) ·
[The first arrival](#the-first-arrival) · [Functions on trial](#functions-on-trial) ·
[How many kinds of firearm](#how-many-kinds-of-firearm) ·
[The pad of the player](#the-pad-of-the-player) ·
[The searchlight of a car](#the-searchlight-of-a-car)

## How they answer

* A function that can be refused gives `true`, or the value asked for. Otherwise it gives `false`
  and a short reason in English for your log: show the player words of your own. These give `false`
  alone: `register_command`, `ui.show`, `ui.hide`, `ui.game_notice`, `marker.*`, `label.*`,
  `light.*`, `map.players`, `map.icons`, `map.marks` (but for a `scale` and an `edge`), `map.route()` without a
  place, `map.waypoint_release`, `input.*` (but for `input.game_switch` and `input.game_hands`), `ped.set`,
  `health.hold`, `skin.set`, `skin.outfit`, `skin.reset`, `anim.stop`, `weapon.inventory_only`, `car.door`,
  `car.contacts` and `car.clear_street`. `ped.set`, `health.hold`, `car.contacts` and `car.clear_street` say `"denied"`
  with it when they lack the right.
* `true` says that the request left. The game does it in the next frames, and may still fail:
  where that matters, another function or an event tells the end.
* `"busy"`: ask again at the next step. `"unsupported"`: the game of this player cannot do it.
  `"denied"`: the server does not give this right to this resource.
* `"not_ready"`: the call came too early, and nothing is refused yet. The files of a pack run before its first step:
  `me()` is empty then, and the server says its rights a moment later. Call from `resource_started` on, and again
  when the answer is still `"not_ready"`. An older client writes it `"not ready"`, with a space, for `phone.open`,
  `phone.camera` and `inventory.remove`: a pack that compares the word there takes both.

  ```lua
  local function protect()
      local done, why = atm.block(true)
      if not done and why == "not_ready" then set_timeout(500, protect) end
  end
  on("resource_started", protect)
  ```
* Some functions are not there at all when the game lacks them: `hud.prompts`,
  `hud.prompt_pressed`, `hud.objective`, `hud.hide`, `screen.filter`, `screen.fade`, `screen.capture` and the three
  beside it, `phone.photo` and the three beside it, `car.radio`, `car.set_radio`, `ped.pose`, `ped.walk_style`,
  `world.doors`,
  `hud.game_prompts`, `hud.game_prompt`, `hud.map`,
  and the whole tables `sound`, `stamina`, `armour`, `wanted`, `prop` and `pair`. Test before you call:
  `if hud and hud.prompts then`. The others are always there, and answer
  `"unsupported"`, or `false` for those that give no reason.
* The tables `props` and `peds`, `world.hide` and the two beside it, `input.wheel`, and `set`, `clear` and `get` of
  `camera` are not there either when the game lacks them: `if props and props.create then`, `if camera.set then`.
* Nor are `chat.set_tags`, `ped.shooting`, `ped.shots` and the table `target`: `if chat and chat.set_tags then`,
  `if target then`.
* A client from before them has no `car.near`, `car.upright` and `car.lights_held`, and its `car.repair` does not look
  at the vehicle you name: `if car.near then` before any of the four.
* Nor has it `ped.sit`, `ped.stand` and `ped.seated`: `if ped.sit then`. Nor `car.radio_stations` and `car.next_radio`:
  `if car.next_radio then`.
* Nor has it the tables `shops` and `inventory`: `if shops then`, `if inventory then`. A game that cannot count what
  the player carries has no `inventory` either, and there `shops.block` and `shops.sales` give `false, "unsupported"`.
* Nor has it `car.seats`, `car.emergency`, `car.props`, `car.block_boot`, `world.water_height`, `world.safe_spot` and
  `ped.swimming`: `if car.seats then`.
* Nor has it `input.game_switch` and `ped.speech`: `if ped.speech then`. With an older adapter they are there, and give
  `false, "unsupported"`.
* Nor has it `input.game_hands`: `if input.game_hands then`. With an older adapter it gives `false, "unsupported"`. On
  the server, the capability `game-hands-v1` of `players.client(id)` says that the game of that player has it.
* Nor has it `sound.volume`: `if sound and sound.volume then`. With an older adapter it gives `false, "unsupported"`.
  A client without it leaves the option `start` of `sound.play` out, and plays the file from its beginning. On the
  server, the capability `sound-volume-v1` of `players.client(id)` says that the game of that player has both.
* Nor has it `voice.volume`: `if voice.volume then`.
* Nor has it `car.radio_track`: `if car.radio_track then`. With an older adapter it gives `nil`.
* `car.add_station`, `car.remove_station`, `car.radio_on` and `car.controls` come together, with a game that has all
  they need: `if car.add_station then`.
* `health.down`, `ped.attach`, `seat.put`, `anim.*`, `atm.*`, `map.waypoint`, `map.route` and
  `voice.volume` raise an error for a value that is badly written, and change nothing. The error
  ends the function that called, not the pack.
* The prompts, the objective, the filter, the black and the gesture have one place for all the packs. The
  last one that asks has it. When it lets go, the one before has it again. A pack that changes what it
  asked keeps its turn.
* What a pack asked ends when the pack stops, and with the session. Only the waypoint of
  `map.waypoint` stays on the map.

## Rights

One resource changes the character, the weapons and the vehicle of the player: the one that the
published variable `game.arrival` names, while `game.mode` is `freeroam`. The licences of the
server say how far. The wardrobe belongs to the resource that `game.staff` names. One resource
may be both.

| Functions | Who may |
| --- | --- |
| Pages, events, commands, `hud`, `ui`, `screen`, `sound`, `map`, `marker`, `label`, `light`, `input`, `voice`, `car.radio`, `car.radio_track`, `car.set_radio`, `car.radio_stations`, `car.next_radio`, `car.radio_on`, `car.add_station`, `car.remove_station`, `car.controls`, `car.fuel`, `car.model`, `car.near`, `car.seats`, `car.key_locked`, `car.lights_held`, `weapon.current`, `ped.pose`, `ped.walk_style`, `ped.swimming`, `atm.near`, `world.doors`, `world.road`, `world.water_height`, `world.safe_spot`, `health.sample`, `health.is_down`, `stamina.get`, `prop.*`, `world.clock`, and the readings of the players | Every pack |
| `props.*`, `world.hide`, `world.unhide`, `world.hidden`, `camera.set`, `camera.clear`, `camera.get` | Every pack |
| `world.interior`, `world.interior_state`, `world.interiors_clear` | Every pack |
| `peds.*` | Every pack |
| `chat.set_tags`, `target.*`, `ped.shooting`, `ped.shots`, `weapon.parts`, `weapon.fit`, `weapon.fit_async` | Every pack |
| `wanted.get` | Every pack |
| `teleport.to` once, for the arrival; `health.set`, `health.revive` | `game.arrival` |
| `health.down`, `health.hold`, `ped.attach`, `ped.set`, `anim.*`, `pair.play`, `ped.sit`, `ped.home`, `atm.block` | `game.arrival`, with the licence `characters` |
| `shops.place`, `shops.near`, `inventory.watch`, `inventory.list`, `inventory.count` | Every pack |
| `shops.block`, `shops.sales`, `shops.refund` | `game.arrival`, with the licence `characters`; every resource on a server reached through the bridge |
| `inventory.remove` | As `weapon.remove_async` |
| `weapon.*` and `ammo.*`, less the four below and the parts | `game.arrival`, with `weapons` |
| `seat.*` and the rest of `car.*` | `game.arrival`, with `vehicles` |
| `skin.*`, `weapon.carried_async`, `weapon.inspect_async`, `weapon.kit_async`, `ammo.stock_async` | `game.staff` |

On a server that the game reaches through the [bridge](BRIDGE.md), every resource may also use `teleport.to`, `health.set`,
`health.revive`, `health.down`, `ped.attach`, `ped.set`, `anim.*`, `ped.sit`, `ped.home`, `atm.block`, `car.engine(on)`,
`car.repair()`, `car.unlock_keys()`, `car.emergency`, `car.block_boot`, `car.horn`, `car.lights({siren = n})`,
`skin.set`, `skin.outfit`, `skin.outfit_done`, `skin.variants`, `skin.current` and `skin.preset`. None
may use `health.hold`, `seat.*`, `car.tune`, `car.contacts` or `car.clear_street` there, nor repair the vehicle of
another player.

## Limits

| What | Limit |
| --- | --- |
| Packs that run at the same time | 64, and 16 with an older version of KIWI6 |
| Memory of the scripts | 32 MiB for one pack, 512 MiB for all of them together with the other resources of the server. Near that the heaviest one rests until there is room for it |
| Work of one step | 50 ms of the processor, 300 ms when it brings events, 1 s for the first run of the files. 1 000 000 loops and calls |
| What one step may ask | 192 requests, 1 MiB together |
| One event to the server | 3 968 bytes once written as JSON, its envelope included; 64 KiB to a server reached through the bridge. A longer one does not leave: `net.emit` gives `false, "too large"` |
| Values of one event | 64 |
| Handlers of one name, timers of one pack | 64, 512 |
| Places one pack asks `map.location` about, and as many for `world.road` | 5 in a second, and 8 that wait. 16 wait for all the packs |
| Places one pack asks `world.water_height` and `world.safe_spot` about | 5 in five seconds, and 8 that wait. 16 wait for all the packs |
| Lines of `print` and `log` | 256 at once for one pack, then 4 a second |
| `json.encode`, `json.decode` | 262 144 bytes: eight for each value and its text to write, the text itself to read. Nested 20 deep to write, 24 to read |
| `call` of another pack | 524 288 bytes each way, all its values together, counted the same way. 20 deep |
| An event of this pack (`emit`), a message for its page | 524 288 bytes, counted the same way. 20 deep |
| Previews (`props.create`) | 32 for one pack, 128 for all of them |
| Models at hand (`props.preload`) | 16 for one pack, 128 for all of them |
| Questions of `props.ray` and `props.ground` that wait | 8 for one pack. The game casts one ray in a picture for it |
| Objects of the game taken away (`world.hide`) | 256 for one pack, 1 024 for all of them |
| Houses furnished otherwise (`world.interior`) | 64 for one pack, 128 for all of them, 32 sets in each |
| Characters (`peds.place`) | 16 for one pack, 32 for all of them |
| Packs that hold the view (`camera.set`) | 1 |
| Names over the heads (`chat.set_tags`) | 64 for one pack |
| Things to choose by looking (`target.add`) | 16 for one pack, 32 for all of them. One ray in a picture finds the one the player looks at |

A value over a limit is an error that names the limit: `a value of more than 262144 bytes (8 for each value, and its
text)`, `a value nested more than 20 deep`, `json.decode takes 262144 bytes of text at most, and this one has 300000`,
`a function cannot be copied`. So a list of 30 000 numbers passes through `json.encode`, and one of 60 000 from a pack
to another. No number of values is a limit by itself here: the server has one, 50 000: see
[the size of a value](SCRIPT-API.md#the-size-of-a-value). The first limit that a list from the
server meets is that of an event: send it in pages.

Luau is there with `table`, `string`, `math`, `utf8`, `bit32`, `buffer` and `coroutine`, and `json`. There is no
`require`, no file of the computer, no network and no clock of the day.

`print(...)`, `log.info(...)`, `log.warn(...)` and `log.error(...)` write a line for you in `scripts.log`, beside
`host.log` in the folder of the logs: the time, the weight, the name of the pack, then the values as `tostring` gives
them. The player can open that file and hand it over: the server gets none of these lines. The file says too what failed
in the pack, and a server of KIWI6 hears that by itself, as told below. A line stays one line, an address in it is
hidden, and it is cut after 512 characters. A pack that writes too fast is not in error: the file says how many of its
lines are missing. An older client has no `log`, and its `print` writes nothing: test `if log then`, or write with
`print`.

An error in a handler costs that call only. A step that goes over a limit ends there. It costs the call that
was running and nothing else: the timers behind it, the events and the keys wait for the next step. A task
and the `fn` of `set_timeout` even go on from where they stood; one that fills two steps in a row is over.
After five such steps in a minute the pack rests for 1 second, then 5, 20 and 60 when it goes on, and
starts again each time from its first line. While it rests, the `call` of another pack gets `nil` and
`shop rests after too many errors`. A server of KIWI6 hears of these failures with the event
`kiwi6:fault`: see
[what a client with packs tells by itself](SCRIPT-API.md#what-a-client-with-packs-tells-by-itself).

## Events, timers, commands and other packs

| Function | Effect |
| --- | --- |
| `net.on(event, fn)`, `net.emit(event, ...)` | Hears the server, and tells it. `fn` gets the values of the list `args`. `net.emit` gives `true`, or `false` and why the event does not leave: `name`, `too many values`, `too large`, or `busy` when this step has asked for too much. A server of KIWI6 takes names of 64 letters, digits, `_`, `:`, `.`, `-` or `/` at most. To such a server, an event `name?` travels as `name_request`, and names that begin with `kiwi6:`, `bridge:` or `staff:interior_` do not leave: the answer is `false` and `name`. They do leave to a server reached through the bridge. `TriggerServerEvent` is `net.emit`. |
| `RegisterNetEvent(event[, fn])` | `net.on`. Without `fn`, the event of the server runs the handlers of `on`. |
| `on(event, fn)`, `emit(event, ...)` | Events between the packs of this player, at the next step. `AddEventHandler` and `TriggerEvent` are the same. |
| `set_timeout(ms, fn)`, `set_interval(ms, fn)` | Runs `fn` later, once or again and again. A delay goes from 1 ms to an hour: one outside is brought back to the nearest. Returns a function that cancels it, `false` when 512 wait already. |
| `CreateThread(fn)`, `Wait(ms)` | A task, and its pause. `Wait` only works inside a task, or in the `fn` of `set_timeout`. |
| `now()` | Seconds since the first step of the session. |
| `net.clock()` | The clock of the server, in milliseconds: every game reads about the same number at the same moment, and so does `net.clock()` on the server. It is for what several games do together: see `at` in `anim.play`, and `pair.play`. It starts again from 0 after 49 days. `nil` on a server reached through the bridge. |
| `register_command(name, fn)` | `fn(player, words, line)` runs when the player types `/name`. A name has 96 letters, digits, `_`, `:`, `-` or `.` at most, and its case does not matter. The first pack that takes a name keeps it until it stops: `false` for another one that asks, and for a wrong name. `RegisterCommand(name, fn)` is the same, with 0 for the player. |
| `execute(line)` | Runs that command as if the player typed it: at once when it is one of this pack, otherwise the one of another pack or of the server. |
| `commands_list()` | The commands of this pack, `{{name = "..."}, ...}`. `get_commands` is the same. |
| `provide(name, fn)`, `call(resource, name, ...)` | Lets the other packs of this player call `fn`. `call` runs it at once and gives what it returns, or `nil` and why: `shop is not running`, `shop rests after too many errors`, `shop provides no price`, `8 calls already wait on each other`, `a value can't be passed: ` and the limit it is over, or the first 200 characters of the error of `fn`. Values pass as copies, 512 KiB each way. A name has 1 to 64 characters without spaces, and a pack 256 of them: anything else is an error of `provide`. |
| `files.read(path)` | A file of the resource as text, base64 for one that is no text. `nil` when there is none. |
| `t(key[, values])`, `locale.t` | The text of `key` in the language of the player. See below. |
| `locale.get()`, `locale.default()`, `locale.languages()`, `locale.strings([code])` | The language of the player, the one of last resort, the languages of the resource, and every text of one language by its key, for a page. |

These events come by themselves, for `on`:

| Event | When |
| --- | --- |
| `resource_started(name)` | At the first step of the pack. |
| `tick` | At each step. A pack that hears it never sleeps: prefer a timer. |
| `arrival_changed(state)` | At the first step of the pack, then each time the player is one step further into the world: see `teleport.arrival()`. |
| `own_down(down)` | The character of the player is now kept down, or no longer. |
| `look_changed(off, worn)` | The player took something off without any order, in the clothes menu of the game for one: the pieces that are gone, and the ones the character still wears. Only for the pack that `game.staff` names, about two seconds later. [CUSTOMISING.md](CUSTOMISING.md) has an example. |
| `captureSent(number, sent, reason)` | The end of `screen.capture_send`. |
| `photo_saved(id, saved, reason)` | The end of `phone.photo_save`. |
| `hud_map(map)` | The small map of the game appears, goes away, moves or changes its size: `map` is what `hud.map()` gives. It never comes without `hud.map`. |

On a server of KIWI6, the pack named `chat` draws the chat. Each line comes to it with
`net.on("chat:add", fn)`, as `{kind, author_id, author, text}` by name: `kind` is `near`, `say` for a line to
everyone, or `server`, which has no author. `net.emit("chat:message", text)` says a line to the players
nearby, as with `"near"` after the text, and `net.emit("chat:message", text, "city")` to everyone. The
words `"proche"` and `"ville"` of older scripts mean the same. A line that begins with `/` is not said:
`execute(line)` runs it as a command.

The texts of a resource are files `locales/<code>.json`, with flat or nested keys, listed among its
assets: `locales/en.json`, `locales/fr.json`. A key is looked for in the language of the player
(`pt-BR`), in the one it comes from (`pt`), then in English. The key itself shows when no file has
it. `t("shop.total", {count = 3})` puts 3 in the place of `{count}`, and takes `shop.total_plural`,
if there is one, for a `count` other than 1. A resource has 64 languages of 256 KiB at most. A
pack without a page may hold sounds alone beside its scripts, so its texts need a page.

## The player and the others

| Function | Effect |
| --- | --- |
| `me()` | The player: `id`, `name`, `zone` (its bucket, `nil` on a server reached through the bridge), `pos` as `{x, y, z}` by name, `heading`, `speed` in metres a second, `health`, `maxHealth`, `model` and `vehicle` (16 hexadecimal digits, `vehicle` is `nil` on foot), `car`, the entity id of that vehicle when the server knows it, for the driver and for the passengers (`nil` for a car of the street), `seat`, `interior`, what [`world.interior()`](#houses-furnished-otherwise) gives, `weapon` (8 digits), `travel` while the client moves it, `hidden` while a loading picture covers the game. |
| `players()`, `player(id)` | Everybody this client knows, the player included, or one of them. Another player has `id` and `name` and, near enough to be shown, `pos`, `health` and `speed`. `roster_session()` is `players()`. |

Scripts written for other platforms find these names: `PlayerPedId`, `GetPlayerPed`,
`DoesEntityExist`, `GetEntityCoords`, `GetEntityModel`, `GetEntityHealth`, `GetEntityMaxHealth`,
`GetEntitySpeed`, `IsEntityDead`, `IsPedInAnyVehicle`, `GetVehiclePedIsIn`, `GetGamePool`,
`GetPedInVehicleSeat` and `IsVehicleSeatFree`. An entity is the id of a player, or the number that
`GetVehiclePedIsIn` gives for the vehicle this player sits in. `NetworkGetEntityFromNetworkId` also
gives a number for any other vehicle of the server: only the names under [the vehicle](#the-vehicle)
take it.

* `IsEntityDead(id)` is `true` when the health of that character is known and is 0. It is `false` for
  a player out of sight and for a vehicle.
* `IsPedInAnyVehicle(id)` is `nil` for another player in sight and `false` for one out of sight.
  `IsVehicleSeatFree` is `nil` until the game has said: not known is not `false`.
* `GetGamePool("CPed")` holds the players within 424 m, and `GetGamePool("CVehicle")` the vehicle of
  the player alone.

## On the screen

| Function | Effect |
| --- | --- |
| `hud.prompts(list)` | The choices of the game itself, on the buttons of the player: three at most, each `{id = "buy", words = "Buy", action = "use"}`. `id` has 64 bytes at most, `words` 127. `action` is `"use"`, the button that uses a thing, `"second"` (X or square on a pad) or `"third"` (B or circle); left out, they come in that order. `key = "E"` puts the choice on that key of the keyboard: see below. The list takes the place of the one before, and `nil` takes it away. Reasons: `not a list`, `three choices at most`, `not a choice`, `id`, `words`, `action`, `key`, `unsupported`, `busy`. |
| `hud.prompt_pressed(id)` | `true` once for each press of that choice. |
| `hud.game_prompts()`, `hud.game_prompt(button)` | The prompts that the scripts of the game itself show now, so that you do not put your own on the same button: a list of `{control, button, action}`, and whether there is one on that button, `true` or `false`. See below. `nil` and why without an answer: `button`, `not_ready`, `unsupported`. |
| `hud.map()` | Where the game draws its small map, to put what you draw around it: `{visible, x, y, w, h, size}`. See below. An older client has none: test `if hud and hud.map then`, for the call is an error without it. `nil` and why without an answer: `not_ready`, `unsupported`. |
| `hud.objective(words)` | The line of the game that says what to do next, 255 bytes at most, until the next one or `nil`. One of the game itself is never replaced. Reasons: `words`, `unsupported`, `busy`. |
| `hud.hide(part[, on])` | Puts away a bar that the game draws, for a pack that draws its own: `"cash"`, the money at the top right, or `"health"`, `"stamina"` and `"focus"`, the bars at the top left. `"map"` is the small map, where there is `hud.map`, and `unsupported` for an older client: the button of the game then shows none either. `on` is `true` when left out, and `false` gives the bar back. `true` once asked. It may be said at every step: only a change goes to the game. A bar stays away while any pack wants it so, and the game draws it again when that pack stops. Nothing else of the game leaves the screen. Reasons: `no such part`, `true or false`, `unsupported`, `busy`. |
| `ui.kiwi6` | `true` in a KIWI6 client. A pack that also runs in the client of another network reads it to know where it is. |
| `ui.notify(text)` | A short line in the notifications of KIWI6, 200 characters at most. What only the author of the pack should read goes to `log`. |
| `ui.game_notice(kind, heading[, detail[, seconds]])` | A message that KIWI6 draws: `kind` is `big`, `tip`, `card`, `toast` or `banner`. 200 bytes for each text, 4 seconds unless told otherwise, 30 at most. One of each kind shows at a time: the next one takes its place. `false` for a wrong value, while the menu or a page has the keys, and at the very start, before KIWI6 can draw. |
| `ui.show(surface, columns, rows)`, `ui.hide(surface)` | A panel of text at the `"left"` (or `"menu"`) or at the `"right"` (or `"hud"`), 4 to 120 columns wide (a number outside is brought back to the nearest), with 1 to 40 rows `{band = "head", spans = {{0, "Garage", "heading"}}}`. A band is `plain`, `title`, `head`, `selected` or `rule`. A span is its column, from 0 to 200, its text, 200 bytes at most, and its colour: `text`, `heading`, `dim`, `value`, `good`, `warn`, `accent`, `red` or `{r, g, b}`. 32 spans in a row, 128 spans and 4 096 bytes in all. Each side has one panel for all the packs: the last one shown has it. It stays until it is hidden or its pack stops. Both give `false` for a wrong value and before KIWI6 can draw, and `ui.show` while the menu or a page has the keys. |
| `screen.filter(name, {strength = 1, ms = 0})` | A look of the game over the picture of this player: `hurt`, `drunk`, `drugged`, `night_vision`, `POSTFX_DRUG_cokeGOOD`, `MKU_drugtrip_intro`, `Drug_Mandy_Spangled` or `timelapse_sleep`. `strength` goes from 0 to 1, and `ms`, the time the change takes, to 10 000. `nil` lets it go, and a death ends it. Reasons: `no such filter`, `options`, `strength`, `ms`, `unsupported`, `calm picture`, `busy`. |
| `screen.fade(on, {ms = 400})` | `true` takes the picture of this player to black and `false` gives it back, for a shower, a night or a travel. `ms`, the time the change takes, goes to 5 000. The black ends by itself 10 seconds after the last call: see below. Reasons: `true or false`, `options`, `ms`, `menu open`, `not_ready`, `unsupported`, `busy`. |
| `screen.capture()` and the functions beside it | The picture that a player joins to a request for help: see [Customising](CUSTOMISING.md#a-picture-with-a-request-for-help). Their reasons are in the [script API](SCRIPT-API.md#pictures-of-the-game). |
| `phone.photo([side])`, `phone.photo_poll()`, `phone.photo_save(id)`, `phone.photo_drop(id)` | The photos of the player, with the camera of the phone of the game or with a button of your page, and keeping them on the server: see [Customising](CUSTOMISING.md#the-photos-of-the-phone). Their reasons are in the [script API](SCRIPT-API.md#photos-of-the-phone). |

* The game puts the prompt of the third button away once the character has stood still for about
  twenty seconds on foot, until it moves. Keep that button for the choice that matters least, never
  for the only one. Next to a vehicle, the game may also put away the prompt of the button that uses a
  thing, which gets in there.
* No prompt shows while a menu, a page with the keys or a loading picture covers the game: a press
  there is never one for a script.
* Without a `key`, the game writes the key it has itself for that button, such as the space bar for `"use"`. With one,
  a player at the keyboard reads `key` in the same place, and `hud.prompt_pressed` answers to it; a player with a pad
  has the button as before. What he used last tells which: a key or the mouse, or a button or a stick of his pad. `key`
  is a name of `input.pressed`, but no button of the mouse: a letter, a digit, `"F1"`, `"space"`, `"enter"`. Two choices
  never have the same one. A script may still read the key with `input.pressed`, and the game hears it too.
  An older client shows the key of the game, and a keyboard that has not that key does as well.
* `hud.game_prompts` tells the prompts that a script of the game made: at a counter, a door of a house, a machine.
  `button` is `up`, `down`, `left`, `right`, `a`, `b`, `x`, `y`, `lb`, `rb`, `ls` or `rs`, and `action` the one of
  `hud.prompts` on it, `"use"`, `"second"` or `"third"`. Both are `nil` for a prompt on none of them, which has its
  `control` alone, 8 hexadecimal digits. `hud.game_prompt` takes the name of a button or of an action. The prompts
  that the engine of the game makes by itself are not in the list, such as the one to get in a car, nor those that
  belong to an area: `false` is no proof that nothing shows.
* `hud.map` counts in shares of the screen, 0 to 1, the border of the map with it: `x` and `y` for its top left corner,
  `w` and `h` for its size. `size` is `"small"` or `"large"`. While `visible` is `false`, the rest says where it comes
  back. On foot the game shows it after a short press of its button and puts it away by itself some seconds later.
  The marks on its edge reach 14 points further out, at a height of 1080: leave that much. The event `hud_map` comes
  with each change, so nothing has to be read at every step. The game says whether it draws the map; where it does was
  measured on pictures of it, with the interface as the game comes.
* A player may ask for a calm picture, with `calm=1` under `[screen]` in `hud.ini` or by turning the
  animations of the system off. `screen.filter` then answers `"calm picture"`, and `nil` still lets a
  filter go. Never let the filter alone say something the player must know.
* `screen.fade` hides the world, with the names and the marks. The chat, the menu, the pages of the packs and the lines
  of `hud.prompts` stay above: a page may say something on the black. The game goes on behind it, a travel or a change
  of clothes included.
* No player is left in the dark. The picture comes back softly 10 seconds after the last `true`, so ask again to keep
  it black for longer, and when the pack stops. It is back at once when the player dies, and a script may ask again
  then, and when he opens the menu. A `true` on the way to black keeps the pace of the first.

```lua
-- The page of the pack puts its panel over the map: it hears each change, and asks where the map is as it loads.
if hud and hud.map then
    on("hud_map", function(map) SendNUIMessage({kind = "map", map = map}) end)
    RegisterNUICallback("map", function(_, reply) reply(hud.map() or {visible = false}) end)
end
```

```lua
-- A counter with two choices, and an objective until the player reaches it.
local COUNTER = {x = -1694.5, y = -3971.2}
local near = nil

on("tick", function()
    if not (hud and hud.prompts) then return end
    local at = me().pos
    local here = math.abs(at.x - COUNTER.x) < 2 and math.abs(at.y - COUNTER.y) < 2
    if here ~= near then
        local shown = hud.prompts(if here then {
            {id = "buy", words = t("shop.buy")},
            {id = "talk", words = t("shop.talk")},
        } else nil)
        if shown then near = here end
        if hud.objective then hud.objective(if here then nil else t("shop.go")) end
    end
    if hud.prompt_pressed("buy") then net.emit("shop:buy", "water") end
    if hud.prompt_pressed("talk") then net.emit("shop:talk") end
end)
```

```lua
-- A shower: the player sees neither his character walk in nor the water start. A game without `screen.fade` shows both.
net.on("house:shower", function(spot)
    local black = screen and screen.fade and screen.fade(true, {ms = 500})
    set_timeout(if black then 600 else 1, function()
        ped.home({gesture = "shower", x = spot.x, y = spot.y, z = spot.z, heading = spot.heading})
        if black then set_timeout(1500, function() screen.fade(false, {ms = 800}) end) end
    end)
end)
```

```lua
-- The page of this resource shows the money and the health of the player: those of the game go.
-- `/bars` gives them back, and puts them away again.
local ours = false

local function show_ours(on)
    ours = on
    if not (hud and hud.hide) then return end
    hud.hide("cash", on)
    hud.hide("health", on)
end

show_ours(true)
register_command("bars", function() show_ours(not ours) end)
```

## Names over the heads

`chat.set_tags(list)` writes the name that a player goes by on this server over its head, in the place of the name of
its launcher. The plate keeps its frame, the voice and the health. It is on the screen of this player alone: the server
says the names to the pack of each player. The function is not there when the game cannot do it.

```lua
chat.set_tags({
    {id = 7, text = "Eva Moreau", color = {r = 255, g = 221, b = 150}, bold = true},
    {id = 9, text = ""},                                    -- no name over that one
})
```

* `id` is the number of a player, as in `players()`. `text` has 24 letters at most, of any alphabet, and no sign that
  nobody sees. `color` is three whole numbers from 0 to 255, `{r, g, b}` by name or in order: left out, the name has
  the colour of the others, and one too dark to read is lit up. `bold` is `true` or `false`.
* The list takes the place of the one before, for the whole pack, and `{}` takes all of them off. A player who is not
  in it keeps the name of its launcher.
* An empty `text` hides the name, its number and the health. A small disc still shows while that player speaks.
* The point of a player on the map has the same name. Without one, or with an empty `text`, it is the word of the game
  for a player, in the language of this player: never the name of the launcher.
* A name is for one player: another one who has the number afterwards gets nothing of it. Say the list again when a
  player leaves, else the name is back with that player. One that you give a little early waits for its player.
* When two packs name one player, the last one that began to give names has it. The names end with their pack.
* The names of the players in a vehicle are one over the other, and they fade while it goes faster than the server says:
  40 km/h without its variable `names.aboard_kmh`. The disc of who speaks stays. A moderator who observes reads them all.
* No name is drawn over a page that has the pointer of the player, nor over the menu: they are back afterwards.
* A list that is refused changes nothing, whatever else it holds: check a name when the player chooses it. Reasons:
  `not a list`, `too many` (64 at most), `not a tag`, `id` (also one player twice), `text`, `color`, `bold`,
  `unsupported`.

[Scripting the world](SCRIPTING-WORLD.md#names-over-the-heads) has a server that keeps the names and the pack
that shows them.

## Sounds

| Function | Effect |
| --- | --- |
| `sound.play(path, options)` | Plays a file of the resource for this player alone: its number, or `false` and why. |
| `sound.move(number, at)` | Puts a sound that has a place at another one. It no longer follows anybody. |
| `sound.volume(number, volume)` | Brings a sound that plays to another volume, 0 to 1, in some 150 ms and without a step. Ten times a second at most for one pack. |
| `sound.stop(number)`, `sound.playing(number)` | Ends it, and says whether it still plays. |

| Option | Meaning |
| --- | --- |
| `at` | A place of the world, `{x, y, z}` by name or in order, 16 000 m at most from the centre each way, -500 to 2 500 m high. |
| `follow` | The id of a player instead: the sound stays on that body, and where it was last once it is out of sight. |
| `range` | From how far it is heard, 1 to 200 m, 30 left out. |
| `volume` | 0 to 1, 1 left out. |
| `loop` | `true` to play it again and again. |
| `start` | Where to begin, in seconds, 0 left out: whoever arrives late hears what the others hear. With `loop` it may be longer than the file. Without, a sound that is over by then gives its number and ends at once. |

Without `at` and `follow` the sound has no place. With one, it fades with the distance, and that is
all: it has no left nor right. The file is an `.mp3`, or a `.wav` of 1 to 8 channels and 8 to
192 kHz, 1 MiB at most, listed among the assets. All the packs share eight sounds at a time, and
one pack starts ten in five seconds at most. The player sets the volume of all of them, with
`volume` under `[sound]` in `hud.ini`. Nothing is heard under a loading picture: a sound that plays
once is then over, and a loop starts again, where it was asked to.

For music that loops, take a `.wav`: it goes round without a gap, and `start` is exact. An `.mp3` has a
short silence between two turns, about 25 ms, and begins at the nearest of its frames, 26 ms apart. When it
began late, each turn has a second silence where it began, 20 to 50 ms for a file of 128 kbit/s, and longer for
one of a lower or variable rate. 1 MiB is 23 s of a `.wav` of one channel, 16 bits and 22.05 kHz, and a minute of
an `.mp3` of 128 kbit/s.

Reasons of `sound.play`: `unsupported`, `only .mp3 and .wav`, `no such file`, `1 MiB at most`,
`not a sound`, `options`, `range`, `volume`, `loop`, `start`, `at`, `follow` (nobody of that id is in
sight), `too many sounds`, `too often`, `busy`. `sound.move` says `not placed`, `at` or `busy`,
`sound.volume` `unsupported`, `not playing`, `volume`, `too often` or `busy`, and `sound.stop`
`not playing` or `busy`.

```lua
local alarm
net.on("bank:alarm", function(x, y, z)
    if not sound then return end
    local why
    alarm, why = sound.play("sounds/alarm.mp3", {at = {x, y, z}, range = 80, loop = true})
end)
net.on("bank:quiet", function()
    if alarm then sound.stop(alarm) end
    alarm = nil
end)

-- The music of a club: the server says for how many seconds it has played, and when somebody speaks on the stage.
local music
net.on("club:music", function(seconds)
    if sound then music = sound.play("sounds/night.wav", {at = {120, -40, 30}, loop = true, start = seconds}) end
end)
net.on("club:speech", function(speaks)
    if music and sound.volume then sound.volume(music, if speaks then 0.3 else 1) end
end)
```

## The character

| Function | Effect |
| --- | --- |
| `health.sample()` | The health of the player and its most. |
| `stamina.get()` | What the player has left of its breath and the most it can have, as the game counts them, ten times a second. Nothing without a character. |
| `health.set(n)`, `health.set_async(n, fn)` | Gives the character this health, from 1 to its most: a higher number gives its most. It never kills. A dead character stands again only with its whole health, as with `health.revive`: a smaller number answers `dead`. `true, "requested"` once asked. `fn(ok, health, reason)` hears `true` and `"observed"` when the game shows it, or more, within 3 seconds of the moment the game took the request, and `true` and `"given"` when a blow, or the body that heals by itself, changed at once what was given. A pause menu, a move of the server or a change of body holds the request back, for 30 seconds at most. `false` is a refusal: that life is not given after it. |
| `health.revive([x, y, z])`, `health.revive_async([x, y, z,] fn)` | Brings a dead character back to its whole health, where it lies. A place more than 5 m away asks for the first arrival (`teleport.to`) and is refused once that one was used: the server moves the player then. On a server that decides who gets up (`anticheat.server_revive`), nothing happens until the server allows it. Ask in the first five seconds after the fall, or hold it down: see below. |
| `health.hold(on)` | A character that falls stays down until `false`. `true` once asked. Say it again after a new body. |
| `health.down(on[, {ragdoll = true}])` | Keeps the character down where it stands, here and for the others, until `false`. A death meanwhile is taken back where it lies. It then gets up by the movement of the game, within two to four seconds. With `{ragdoll = false}` it does not fall: your script plays its pose. `true` too when it was already so. Reasons: `denied`, `unsupported`, `busy`. |
| `health.is_down()` | Whether a pack or the server keeps it down. |
| `ped.set({invincible = true})` | The character takes no damage while the pack runs, or until `false`. `true` once asked. |
| `ped.attach(id[, options])`, `ped.detach()` | Hangs the character on the body of another player, on this screen alone: `attach_player` of the server shows it to everybody. `bone` is [a name or a number](#bones-and-objects-in-hand); `offset` in metres, 2 at most on each axis; `rotation` in degrees, 180 at most; both `{x, y, z}`. One at a time for each pack; the one of the server comes first. Reasons: `that is you`, `denied`, `unsupported`, `busy`. |
| `ped.pose(name)` | A gesture of the arms over what the legs do, which the players nearby see: `hands_up`, `wave`, `point` or `arms_crossed`. `nil` lets the arms go. While `anim.play` moves the character, the gesture waits, and comes back after. It comes before the arms of a character that carries something in both hands for the server. A blow, a shot, aiming, a fall, a death and getting in a vehicle end it. In a vehicle, `hands_up` alone: the others answer `in a car`. Five in five seconds at most. Reasons: `no such pose`, `unsupported`, `in a car`, `too often`, `busy`. |
| `ped.walk_style(name[, seconds])` | Has the player walk another way, seen by the players nearby, while he keeps the stick: `drunk`, `hurt`, `injured_left_leg` or `injured_right_leg`. `nil` ends what this pack asked. `seconds` goes from 1 to 600; left out, it lasts until the next call. A death ends it, and so does the end of the pack; it waits in a vehicle. The last pack that asks has it, and the one before gets it back after. With `drunk` the picture of that player blurs and sways too, for him alone. Five in five seconds at most. Reasons: `no such style`, `seconds`, `unsupported`, `too often`, `busy`. |
| `ped.sit(place)`, `ped.stand()`, `ped.seated()` | Has the player sit on a chair, a bench or a sofa, seen by the players nearby, until he walks: see [sitting down](#sitting-down). |
| `ped.home(place)`, `ped.home_stop()`, `ped.home_gesture()` | Has the player sleep, shower, watch television, open a fridge, wash his hands or cook there: see [at home](#at-home). |
| `ped.speech(on[, pain])` | `false` keeps the character of the player from saying the lines of the game: its greetings, its remarks, its insults, and what a script of the game has it say. It does not cry out when it is hurt either, unless `pain` is `true`. `true` gives it its voice back as it was, and so does the end of the pack. The strictest of two packs counts. What the player says in the voice chat is not concerned, nor are the characters of the others. Reasons: `true or false`, `unsupported`, `busy`. |
| `ped.swimming()` | Whether the player swims, then whether his head is under the water: `true, false` at the surface. `nil` and `unsupported` while the game does not say. |

Some seconds after a death, the game takes the character elsewhere by itself. `health.set` and
`health.revive` raise it where it fell in the first five seconds. After six, on a server of kiwi6, they
answer `too late`, and the player gets up where the game puts it. Say `health.hold(true)` at the
death, or before it: the character then stays where it fell until your script raises it.

The server knows the health of a player, and not the most of it: that depends on the game of each one. A resource
that draws a gauge from the server sends it, when it changes:

```lua
-- client.luau
local told
set_interval(1000, function()
    local _, most = health.sample()
    if most and most ~= told and net.emit("vitals:most", most) then told = most end
end)

-- server.luau. A client can say anything: use it to draw, never to decide.
local most = {}
net.on("vitals:most", function(player, said)
    local value = type(said) == "table" and type(said.args) == "table" and said.args[1]
    if type(value) == "number" and value >= 1 and value <= 1000 then most[player] = math.floor(value) end
end)
on("playerLeft", function(player) most[player] = nil end)
```

Reasons of `health.set` and `health.revive`: `denied`, `health unavailable`, `alive`, `dead`, `too late`, `invalid health`,
`zero unsupported`, `health out of range` (more than 1 000, for a character that may have more),
`destination`, `server move required` (a place too far, once the arrival was used), `busy`,
`queue full`. The `_async` forms add `callback` (there is no function),
`superseded`, `character changed` and `timeout`.

| Function | Effect |
| --- | --- |
| `anim.play(dict, clip[, options])` | Plays a movement of the game with the whole body, by the names of its dictionary and of its clip, 200 characters each at most. The players nearby see it. `mode` is `"once"`, or `"loop"` as when it is left out, `duration` a whole number of milliseconds up to 600 000, `cancel_on_move = true` ends it when the player walks, and `prop = {model = "16 digits", bone = "right_hand"}` puts [an object in the hand](#bones-and-objects-in-hand) meanwhile. `at` is the time of `net.clock()` it begins at, in this game and in those of the players nearby: 5 seconds ahead at most, and at once when that time went by less than half a second ago. Any other option is an error. |
| `anim.stop([blend[, dict, clip]])` | Ends what this pack plays, or that clip alone. `blend` goes from 0 to 10, 1 left out. `false` when there was nothing to end. |
| `anim.playing()`, `anim.is(dict, clip)` | Whether this pack has a clip on its way, and where that one is: `"asked"`, `"playing"` or `nil`. |
| `anim.scenario(hash[, {enter = false}])`, `anim.scenario_is(hash)` | The same for a scenario of the game, by its hash: 1 to 8 hexadecimal digits, or the number. `enter = false` leaves out the movement that begins it. The game puts what it takes in his hand, and draws a can or a tool among several: the players nearby see the one that he has. `anim.scenario()` ends it. One that sits, such as the one of a chair, leaves the player standing: use `ped.sit`. |

Reasons: `denied`, `unsupported`, `in a vehicle`, `dead`, `busy`, and with `at` also `late` and `too early`. A
movement that has not begun five seconds after its time is dropped: read `anim.is`. The others see two new
movements a second at most. There is one
movement for all the packs: the last one asked takes the place of the one before, which does not come
back.

The names `TaskPlayAnim`, `StopAnimTask`, `ClearPedTasks`, `ClearPedSecondaryTask`,
`ClearPedTasksImmediately`, `IsEntityPlayingAnim`, `RequestAnimDict`, `HasAnimDictLoaded`,
`RemoveAnimDict` and `DoesAnimDictExist` do the same for the character of this player, whatever entity
they are given: a dictionary loads by itself. `TaskPlayAnim` loops when its flag is odd and keeps to
its duration. It leaves its other numbers out, and says nothing of a refusal.

### Two players in one gesture

Two players make a gesture together: one gives something, the other takes it. Each game plays the side of its own
player, so a resource has both of them ask for it, with the same name and the same time.

| Function | Effect |
| --- | --- |
| `pair.play(name, side, options)` | Turns the player to the other one, stands him at the distance of the gesture, and begins his side at its time. `side` is `1` for the player who begins the gesture and `2` for the one who answers. `true` once asked. It is a movement of the character as those of `anim.play`: `anim.stop`, `anim.playing` and `anim.is` are for it too. |

| Option | Meaning |
| --- | --- |
| `with` | The id of the other player. |
| `at` | The time of `net.clock()` it begins at, 5 seconds ahead at most. Left out, 1.2 seconds from now: the two sides then begin apart by what the messages took. |
| `shift` | `{x, y}` by name or in order, 1.5 metres at most each: another place than face to face, to his right and ahead of it. Left out, the one that the gesture has: 21 centimetres to his left for `give`. |
| `turn` | Degrees to his left, from -180 to 180, for a gesture that is not made face to face. |
| `loop` | `true` to go on until `anim.stop()`. |
| `speed` | 0.1 to 3, 1 left out. |

There is one gesture so far, `give`: each of the two holds out the right hand to the other one, 0.87 metres apart and
21 centimetres to his left, and their hands meet: it does for a handshake as well. The hands are empty: `props.attach` of the
server puts the thing in one, then in the other.

* Each game moves its own player by half of the way, 1.5 metres at most in all. It checks the way first: with a wall, an
  object, a vehicle or a step higher than a kerb there, he turns and stays where he is.
* The player does not walk between the call and the gesture. Give the word at least 1.2 seconds ahead: both games then
  have the time to put their player in place.
* The players nearby see the two sides begin at that same time. An older client shows each of them as it begins.
* Each game has its player at his place up to half a second before the gesture begins, at 3 metres a second at most: the
  other games hear of it in the meantime. The body of the other player is brought there before it begins, without a
  leap, and stays there until it is over: what was left of its walk took it on for a step.

Reasons: `no such gesture`, `side`, `options`, `with`, `at`, `shift`, `turn`, `loop`, `speed`, `no such player`,
`too far` (for `give`, more than 3.87 metres, or a metre above or below), then those of `anim.play`. A whole example, with
its server, is in [Scripting the world](SCRIPTING-WORLD.md#a-gesture-of-two-players).

### Sitting down

A pack has the player sit where it says: on a chair it stood there, or on one that the place has. He is on the seat a
quarter of a second later, the players nearby see him sit there, and he stays until he walks.

| Function | Effect |
| --- | --- |
| `ped.sit({x, y, z, heading[, seat][, scenario]})` | Has the player sit down there, each value by its name. `true` once asked. It is a movement of the character as those of `anim.play`: `anim.stop` is for it too, and it ends with the pack. |
| `ped.stand()` | Has him up again. `false, "not sitting"` when this pack has him on no seat. |
| `ped.seated()` | Whether this pack has him on a seat, or on his way to one: `false` once he walked away. |

| Value | Meaning |
| --- | --- |
| `x`, `y` | The middle of the seat. On a small chair, take 8 centimetres more towards its front: his back is then not in the back of it. |
| `z` | The top of the seat, where he sits: the floor and the height of the seat. His feet are on the floor when that height is 0.46 metres for the chairs, the benches, the offices and `bleachers`, 0.41 for the sofas, 0.38 for `booth`, 0.35 for `lounger`, 0.48 for `wall`, 0.34 for `steps` and 0.05 for `kerb`; those of `stool` rest on its bar, 0.46 below him. On a lower seat, a few centimetres more keep them out of the floor. The ground itself for `ground` and `ground_wall`. |
| `heading` | Where he looks, in degrees, from -360 to 360. A model may have its front at the opposite of its own heading: add 180 then. |
| `seat` | What he sits on, by a name of the list below. `chair` when left out. |
| `scenario` | Another pose of the game in its place, by its hash: 1 to 8 hexadecimal digits, or the number. `z` is then where the middle of his body goes. |

* On a chair: `chair`, `chair_table` for one at a table, `chair_backless`, `armchair`, `recliner`, `office`,
  `office_desk` for one at a desk, `stool` for the high one of a bar.
* For several: `bench`, `bench_backless`, `booth` for the one of a table, `sofa` for the middle of a sofa, `sofa_left`,
  `sofa_right`, `sofa_tv`.
* Elsewhere: `bed`, `lounger`, `kerb`, `steps`, `wall` for a low one, `bleachers`, `ground`, `ground_wall` with his back
  to a wall.

The name says how he sits, and not where: a seat of another height wants another `z`.

* He may be 3 metres from the seat, and the seat 1.5 metres above or below his feet. What he did ends there and then.
* Nothing pushes him off the seat, so the seat keeps its collisions. The server takes the place for a step of his.
* When he walks, or at `ped.stand()`, the game has him stand in front of the seat. Where he cannot stand, with a table
  or a hole there, he goes back to where he sat down from. That takes a second or two: `ped.seated()` is `false` from
  the beginning of it, and another movement waits for the end.
* A blow that throws him, a death, a vehicle and a teleport let him go at once, where he is.
* Two players may take the same seat: your server says who has it.
* An older client shows him at the same place, on his feet.

Reasons: `place`, `heading`, `seat` and `scenario` for a value that is badly written, and `unsupported`, `denied`,
`in a vehicle`, `dead`, `down`, `held` (he hangs on another player, or is to), `another gesture` (any movement of any
pack has him: end yours with `anim.stop`, or `ped.stand` before another seat), `too far`, `busy`.

```lua
-- "/sit" takes the first chair of the café within reach. Its server stood them there.
local chairs = {{x = 12.4, y = -3.1, floor = 40.2, heading = 90}, {x = 13.9, y = -3.1, floor = 40.2, heading = -90}}

register_command("sit", function()
    if not ped.sit then return end                                      -- an older client
    for _, chair in chairs do
        local seat = {x = chair.x, y = chair.y, z = chair.floor + 0.45, heading = chair.heading, seat = "chair"}
        if ped.sit(seat) then return end
    end
end)
```

### At home

A pack has the player sleep, take a shower, watch television, look in a fridge, wash his hands or cook, at the place it
names. It goes as [sitting down](#sitting-down) does: he is there a quarter of a second later, held in place, the
players nearby see him do it, and he goes on until he walks.

| Function | Effect |
| --- | --- |
| `ped.home({gesture, x, y, z, heading[, pick]})` | Has the player do it there, each value by its name. `true` once asked. It is a movement of the character as those of `anim.play`: `anim.stop` is for it too, and it ends with the pack. |
| `ped.home_stop()` | Ends it. `false, "no gesture"` when this pack has him do none. |
| `ped.home_gesture()` | The name of the one this pack has him do, or is about to: `nil` once he walked away. |

| `gesture` | `x`, `y` | `z` | `pick` 1, 2 and 3 |
| --- | --- | --- | --- |
| `sleep` | The middle of the bed. | The top of the mattress, or the ground. | On a pillow; on his back as on a bench; face down. |
| `tv` | The middle of the seat. | The top of it, as for `ped.sit`. | On a sofa; on the edge of a bed; on the right side of a sofa. |
| `shower` | Where he stands. | The floor. | Calm; with larger movements; as a woman. |
| `fridge` | Half a metre in front of it. | The floor. | Looks over a shelf; takes a drink out of a cooler; looks over a low shelf. |
| `wash` | Half a metre in front of the sink. | The floor. | At a sink; the same without its small movements; wipes the counter. |
| `cook` | Half a metre in front of the cooker. | The floor. | Meat on a hot plate; vegetables; at a barbecue. |

`heading` is where he looks, in degrees, from -360 to 360: towards the sink, the fridge or the screen. For one who lies,
try the opposite when his head is at the wrong end. `pick` is another way to do the same, 1 when left out: take it when
the first one does not suit your furniture.

* He may be 3 metres from the place, and the place 1.5 metres above or below his feet.
* He keeps his clothes on: nothing here undresses a character. Have him shower as he is, or let a page of your pack put
  black over the picture for that time.
* Only the character moves. The door of the fridge, the water and the screen are for your pack: an object it stands
  there, a sound, a page.
* When he walks, one who stands is let go where he is. One who lies or sits gets up as from a seat. Where he cannot
  stand, he goes back to where he came from.
* Your server says who sleeps in which bed, and what a night or a meal is worth. It checks where the player is before it
  gives anything: the game of a player only asks.
* The showers, and the second pick of `fridge` and `wash` and the third of `cook`, are clips. They need a client of this
  version: one that only sits him down answers `unsupported` to these, and does the others.
* An older client shows those who do a scenario on their feet, and the clips as any other.

Reasons: `gesture` and `pick` for a name or a number that is not in the table, and those of `ped.sit`.

```lua
-- "/home shower", "/home sleep"... goes to the thing of the house within reach. "/home" alone ends it.
local things = {
    sleep = {x = 12.4, y = -3.1, z = 40.75, heading = 90},      -- the top of the mattress
    shower = {x = 16.2, y = -4.4, z = 40.2, heading = 180},     -- the floor
}

register_command("home", function(_, args)
    if not ped.home then return end                             -- an older client
    local at = things[args[1] or ""]
    if not at then return ped.home_stop() end
    local ok, why = ped.home({gesture = args[1], x = at.x, y = at.y, z = at.z, heading = at.heading})
    if not ok then ui.notify(why) end
end)
```

### Bones and objects in hand

A bone is a name or a number from 0 to 65535, for `ped.attach` and `anim.play` here and for
`attach_player` and `props.attach` of the server. A hit tells the number. Without a bone, `ped.attach`
and `attach_player` take the body itself.

| Bone | Name | Number |
| --- | --- | --- |
| Right hand, left hand | `right_hand`, `left_hand` | 22798, 34606 |
| The points of the hands where an object hangs | `PH_R_Hand`, `PH_L_Hand` | 7966, 37709 |
| Right foot, left foot | `right_foot`, `left_foot` | 33646, 45454 |
| The same points of the feet | `PH_R_Foot`, `PH_L_Foot` | 38142, 2718 |
| Head, neck, chest, pelvis | `head`, `neck`, `chest`, `pelvis` | 21030, 14283, 14413, 56200 |

At `PH_R_Hand` an object is in the palm: x goes to the tips of the fingers, y to the side of the thumb and z out through
the back of the hand.

Any other name is taken as the one of the skeleton, such as `SKEL_R_Forearm`, in either case. It has
64 characters at most and no space: `"right hand"` is an error. Only the game can tell that a name or a
number is no bone of the character. The numbers that scripts written for other platforms carry, such as
28422, 57005, 60309 and 18905, name no bone here: write the name of the hand instead.

The object of `anim.play` and of `props.attach` is one of the lines `held`, `objects` or `furniture` of
`sdk/models.csv`, 4 m at most on its longest side. The 1 532 `held` ones are the things a hand can take:
phones, glasses, food, tools, bags, papers, instruments. A game shows the 16 nearest objects of
`props.attach` at a time, those of its own player first: the number is a choice of KIWI6, to spare the
game. What a server lays on the ground with `prop.place` is a line `held`, `objects` or `furniture`, of
any size: see [objects of the server](#objects-of-the-server).

An object that the game refuses shows nowhere, and the script is not told: the movement plays without
it. `adapter.log`, beside the client, says why in a line `held object: ...` with the model or the bone: a
model of none of these lists, one that the game does not have or that is too large, a bone that the character
does not have. It has 32 of these lines at most for one run of the game.

| Function | Effect |
| --- | --- |
| `atm.near([radius])` | The nearest cash machine of the game within `radius` metres, 2 left out and 3 at most: `{x, y, z, heading, model}` by name, or `nil`. The game looks where the player stands and just ahead, while a script asks: the first answers may be `nil`, so ask at each step. |
| `atm.block([on])` | Keeps the machines of the game from serving the player, until `atm.block(false)`: within 2 m on foot and 4 m in a vehicle, the buttons that use a thing do nothing. The prompt of the game may still show. `true`, or `false` and why: `denied`, `unsupported`, `busy`. |
| `world.doors(radius[, position])` | The doors of the map within `radius` metres of the player, or of `position`, a table with `x`, `y` and `z`: the nearest first, 32 at most, 20 metres at most. Each is `{id, x, y, z, distance, locked, closed, key, model}`: its number, the middle of the door, the metres to it, whether the server locks it (`nil` when it asks nothing), whether it is shut, whether the player has a key, and its model. The game looks within 20 metres of the player while a script asks: the first answers are empty and come with `false` as a second value, the ones after with `true`. A leaf that the game keeps still is a piece of the wall, and is not among them. |

`world.doors` only reads. Its numbers are the ones that `doors.lock`, `doors.open` and `doors.key` take on
the server (see [doors](SCRIPT-API.md#doors) in the script API):

```lua
register_command("door", function()
  if not (world and world.doors) then return end
  CreateThread(function()
    local doors, looked = world.doors(5)
    while not looked do
      Wait(200)
      doors, looked = world.doors(5)
    end
    if doors[1] then net.emit("door:near", doors[1].id) end
  end)
end)
```

The look of the character, `skin.*`, has its page: [CUSTOMISING.md](CUSTOMISING.md). `skin.keep`,
`skin.restore`, `skin.forget` and `skin.keep_done` keep a whole look under a name and put it on
again; `skin.try`, `skin.tried`, `skin.untry` and `skin.keep_tried` try clothes on, piece by piece;
`skin.body` gives the body its shape.

## Weapons

A weapon is always a text of eight hexadecimal digits, a key of `sdk/weapons.csv`: `"362c337e"`, never
a number. The functions that end with `_async` answer to their last argument, `fn(ok, what)`. With
`false`, `what` is the reason. Only `true` says that the game did it: `what` is then `"ok"`, another word
where the list gives one, or a table for the four of `game.staff` at the end of the list. The function
itself returns `true` once it has asked and `false` otherwise: the reason goes to `fn` alone.

| Function | Effect |
| --- | --- |
| `weapon.current()` | The weapon in the hand, in lower case. |
| `weapon.give_async(key, equip, fn)` | Gives a weapon, in the hand when `equip` is `true`. It answers within 7 seconds, `true` once the player has it: with `"not in hand"` when the game did not put it in the hand as asked. |
| `weapon.equip_async(key, fn)` | Puts a weapon the player has in its hand. `"5595784f"`, the bare hands, empties it. |
| `weapon.remove_async(key, fn)`, `weapon.remove(key)` | Takes it off, in the hand or stowed. `weapon.remove` never knows at once: `false` and `requested`, `bare hands`, `denied` or `unavailable`. |
| `weapon.permitted(key)` | Whether `players.setWeapons` of the server leaves this weapon to the player, `nil` while that is not known or the server keeps no list. |
| `weapon.parts([key])` | The parts that the server has for a weapon, the one in the hand when `key` is left out: `{name, label, slot, open, on, tint, piece}` each. See [parts of the weapons](#parts-of-the-weapons). |
| `weapon.fit(key, part, on)`, `weapon.fit_async(key, part, on, fn)` | Asks the server to put an open part on the weapon in the hand, or to take it off with `false`. |
| `weapon.inventory_only(on)` | No weapon outside that list fires or stays. See [CUSTOMISING.md](CUSTOMISING.md). |
| `weapon.refused()`, `weapon.removal_context()` | The last weapon outside that list that the game was kept from drawing, for two seconds, and a number for the character of this moment. Both are `nil` in a vehicle, for a dead character, and while the game is not in a steady free roam session. |
| `weapon.remove_ungranted_async(key, context, fn)` | Takes that weapon off, with the number of `weapon.removal_context()`, only while the character is the same and the list still leaves the weapon out: `denied` otherwise. |
| `weapon.remove_revoked_async(key, fn)` | Takes off a weapon that the list leaves out, while `weapon.inventory_only(true)` holds: `denied` without it. `unavailable` for a weapon that the list allows, or while that is not known. |
| `ped.shooting()`, `ped.shots()` | Whether the weapon of the player fired since the last step, and how often it did since the session began. A step may hold several shots: the count misses none. Every pack may read them; not there when the game cannot tell. |
| `wanted.get()` | The level that the police of the game wants the player at, from 0 to 6. The resources of the server change it, with `wanted.set`. |
| `ammo.count(key)` | The rounds of the weapon in the hand, `nil` for another one. |
| `ammo.fill_async([n,] fn)`, `ammo.fill([n])` | Fills the weapon in the hand. With `n`, 1 to 30, it has at least `n` rounds after, or all that the player can carry: `unchanged` when it had them already. |
| `weapon.carried_async(fn)`, `weapon.inspect_async(key, fn)`, `weapon.kit_async(key, {ammo = n}, fn)`, `ammo.stock_async(key, n, fn)` | What the player carries, one weapon of it, and the least stock it holds, 1 to 9 999. For `game.staff`: see [CUSTOMISING.md](CUSTOMISING.md). |

The words of a refusal: `denied`, `unavailable`, `unsupported`, `full` (no room for it), `too many types` (see
[How many kinds of firearm](#how-many-kinds-of-firearm)), `not carried`, `bare hands`,
`the game would not take it`, `selection changed`, `unchanged`, `failed`, and `timeout` when the game did not
say in time. The four of `game.staff` also say `absent` (the player does not have it),
`refused`, `busy` and `expired` (no answer within 50 seconds). Sixteen requests of `weapon`, `ammo` and
`car` may wait together, and four of those of `game.staff`.

There is no `ammo.set`, as nothing here takes rounds away: `ammo.fill` and `ammo.stock_async` raise what a weapon holds
to the number you give. On the server, `players.giveAmmo(id, weapon, rounds)` adds some and `players.readAmmo(id)`
counts them.

In some houses the game refuses any weapon in the hand. `weapon.give_async(key, true, fn)` then
answers `true` and `"not in hand"`: the player carries the weapon, and draws it elsewhere. The first
value alone tells a shop whether the weapon was given.

### Parts of the weapons

The resources of the server offer parts for the weapons with `weapons.addPart`: a lamp, a scope, a colour. They are
objects and colours that every game draws on the weapon in the hand: the shots, the sound and the rounds stay as they
are. The server says what is on each weapon of the player; the game only asks.

* `weapon.parts(key)` lists what the weapon takes, in the order of the server. `open` is `true` for a part that the
  player may put on by itself, and `on` for one that is on that weapon. `tint` is the name of the colour of a part that
  is nothing else, and `nil` for the others. `nil` and why otherwise.
* `weapon.fit(key, part, on)` answers `true` once the server is asked, or `false` and why. With `_async`, `fn` hears
  what became of it: `true`, or `false` and the reason. The resources of the server hear `player_weapon_part`.
* With `_async`, a colour is `true` once the game has it on the weapon. `true` and `"not yet"`: the weapon was put away
  before, and has its colour once it is drawn. `false` and `"not shown"`: the game did not take it. The server has the
  part on the weapon all the same, until somebody takes it off.
* `piece` is the name of a real part of the weapon, a sight, a magazine or the end of the barrel, that goes in place of
  the one it has. A game that cannot put them on leaves them out of `weapon.parts`, and `weapon.fit` answers
  `unsupported`.
* Not every weapon takes a colour, and `weapon.parts` leaves out the colours that this one does not take. The weapon has
  its own colour again without the part, on the back or at the belt, and at the end of the session.
* Every pack may ask. The part has to be `open`, and the weapon in the hand: four at once, then two a second.
* In one slot there is one part: a new one takes the place of the other.
* A weapon on the back or at the belt shows none. A part comes back with the weapon in the hand.

Reasons: `unsupported` (an older server, or a game that cannot show them), `weapon` (not eight digits, or nothing in the
hand), `options`, `no such part`, `other weapon` (it goes on another one), `denied` (not open), `not in hand`,
`too often`, `busy`, `refused` (the weapon or the player has all the parts it may), `not shown` and `no answer`.

```lua
-- "/part light" puts the lamp on the weapon in the hand, or takes it off. "/part" alone names what it takes.
register_command("part", function(_, args)
    local parts = weapon.parts and weapon.parts()                -- nil with an older client or server
    if not parts then return ui.notify("No parts here.") end
    for _, part in ipairs(parts) do
        if part.name == args[1] then
            return weapon.fit_async(weapon.current(), part.name, not part.on, function(ok, why)
                ui.notify(if ok then part.label else why)
            end)
        end
        if not args[1] then ui.notify(part.label .. (if part.on then " (on)" else "")) end
    end
end)
```

## The vehicle

| Function | Effect |
| --- | --- |
| `car.model()` | The model of the vehicle the player sits in, 16 digits, `nil` on foot. |
| `car.health()` | `{body, engine, seat, id}` by name, `nil` on foot. `body` and `engine` go from 0, a wreck, to 1, like new. A passenger reads what the game of the driver says, a moment later; with a driver on an older client or behind the bridge, what its own copy of the car has. |
| `car.props()` | What the vehicle the player sits in is like: `{id, model, plate, body, engine, seat, running, open, fuel, locked}`. `nil` on foot, and for any pack but the one of `game.arrival` with the licence `vehicles`. `running` is what `car.engine()` gives, `open` what `car.doors()` gives, and `locked` says that the server keeps the car closed. What the game does not say is left out, and so is `id` for a car that the server does not know. The server has `car_props(id)` for any of its own. |
| `car.engine()`, `car.engine_async(on, fn)` | Whether the engine runs, and turns it on or off. |
| `car.repair_async(fn)` | Repairs it. `The car is not damaged.` when there was nothing to do. |
| `car.engine(on)`, `car.repair()` | The same without an answer, for the vehicle the player drives, on a server reached through the bridge alone: `true` once asked, or `false` and why: `value` (`on` is neither `true` nor `false`), `not driving`, `busy`. On a server of KIWI6 it is `unsupported`: call the two above. |
| `car.near()` | The vehicles of the server within 10 metres of a player on foot, the nearest first: a list of `{id, distance, driven, tipped}`. `id` is the entity id, `distance` in metres to the body of the vehicle, `driven` says that somebody is at the wheel, and `tipped` that it lies on its roof, its side or its nose. 16 at most, a few times a second. Empty for a player who rides or lies dead, and where the server or the game does none of it. |
| `car.seats([vehicle])` | The seats of a vehicle of the server within 10 metres, named as for `car.repair`, or of the one the player sits in: a list of `{seat, free}`, the driver first as `-1`, then the passengers from `0`, as `seat.put` takes them. A seat that the game does not say is free counts as taken. The places on the roof or on the side are left out. `nil` and why: `unsupported`, `car`, `too far`. The server reads who sits where in `occupants` of `entities.get(id)`. |
| `car.repair(vehicle)`, `car.upright(vehicle)` | Repairs a vehicle of the server that the player stands by, or puts it back on its wheels where it is, whoever brought it out. `vehicle` is its entity id, a row of `car.near()`, or what `NetToVeh` gives. On foot, 4 metres from its body at most, with nobody at the wheel. `true` once the server is asked, or `false` and why: `car` (not the name of a vehicle), `not on foot`, `too far` (so is one that `car.near()` does not list), `driven`, `too often` (three in three seconds), `denied`, `unsupported`, `busy`. |
| `car.repair_async(vehicle, fn)`, `car.upright_async(vehicle, fn)` | The same. `fn` hears what became of it: `true`, or `false` and why, with `no such car`, `refused` and `no answer` (five seconds) besides. |
| `car.doors()`, `car.door_async(nil, index, open, fn)`, `car.door(nil, index, open)` | The names of the open ones, and opens or shuts one: 0 `front_left`, 1 `rear_left`, 2 `front_right`, 3 `rear_right`, 4 `hood`, 5 `boot`. |
| `car.block_boot(on)` | `true`: the game opens the boot of no car for this player, for a server that keeps by itself what a car carries. On foot, within 1.5 m of either end of a car, the keys that open it do nothing; he can still get in. `false` and the end of the pack give it back. `true`, or `false` and why: `value`, `unsupported`, `denied`, `busy`. |
| `car.lights()`, `car.lights_async({indicators = way}, fn)` | The lamps at the corners of the vehicle the player drives: `way` is `"left"`, `"right"`, `"hazard"` for both sides or `"off"`. `car.lights()` gives `{indicators, requested}` with the last way asked, and `nil` on foot. `fn` hears `true, "requested"` once the game has the order, not that the lamps took, or `false` and why: `unsupported` (for `left` and `right` in a game that has no lamp of one side), `denied`, `unavailable`. One side goes out by itself when the player leaves the wheel and when the pack stops; the hazard lights stay. The other players see them, as they see those the driver lights. |
| `car.lights({siren = n})`, `car.lights_held()` | Holds the siren of the vehicle the player drives, for everybody: `0` keeps it off, `1` is the lights with the sound, `2` the lights without it. `car.lights({})` gives it back to the driver, and so do the end of the pack and a player who leaves the wheel. The second gives what this pack holds, `{siren = 2}`, or `nil`. `true`, or `false` and why: `siren`, `options` (something else in the same table), `unsupported` (for 3 to 5 too: the game shows no difference), `denied`, `not driving`, `too often` (ten in ten seconds, `car.unlock_keys` included; it can always be silenced or given back), `busy`. A vehicle without emergency lights answers `true` and shows nothing. |
| `car.emergency([on])` | `true`: the traffic of the game makes way for the car the player drives as for a siren, whether it has one or not. It shows no light and plays no sound, which is what `car.lights` is for, and only the game of the driver does it. It ends when he leaves the wheel, with `false` and with the pack. Without a value, whether this pack asks it now. `true`, or `false` and why: `value`, `unsupported`, `denied`, `not driving`, `too often` (ten in ten seconds; it can always be given back), `busy`. |
| `car.spotlight(way)`, `car.spotlight_held()` | Turns a searchlight on, on the roof of the car the player drives, seen by everybody: `true` lights where the player looks, `{x=…, y=…, z=…}` one place, `false` puts it out. It reaches 100 m, and goes out when the player leaves the wheel or the pack ends. The second gives what this pack holds: `true`, the place, or `nil`. `true`, or `false` and why: `point`, `unsupported`, `denied`, `not driving`, `too often` (20 in ten seconds; it can always be put out), `busy`. Any car has one: the resource says which may, a patrol car for instance. An older client has no `car.spotlight`. See [The searchlight](#the-searchlight-of-a-car). |
| `car.horn([ms])` | Sounds the horn of the vehicle the player drives, for everybody around. `ms` goes from 50 to 5 000 and is 300 when left out; `0` ends it before its time, and so do the end of the pack and a player who leaves the wheel. `true`, or `false` and why: `ms`, `unsupported`, `denied`, `not_ready`, `not driving`, `too often` (ten in ten seconds; it can always be ended), `busy`. An older client has no `car.horn`: `if car.horn then`. |
| `car.key_locked()`, `car.unlock_keys()` | Whether the vehicle the player drives waits for its key: the game shows how to clone it, and the engine does not start. `nil` and why without an answer: `not driving`, `unsupported`. The second has it start without its key: `true`, or `false` and `not locked`, `not driving`, `denied`, `unsupported`, `too often` or `busy`. See below. |
| `car.plate()`, `car.set_plate(text)` | The eight signs of the plate, and `false`: see above. |
| `car.tune({power, top, grip})` | See [Scripting](SCRIPTING.md#vehicle). `car.tune(nil)` gives the car its own again; `false` in its place is refused. What `car_tune` of the server says of that car goes first. |
| `car.fuel([id])` | What is left in the tank that the server keeps for the vehicle the player sits in, 0 to 1. `nil` without a tank, and for the entity id of any other vehicle. The gauge of the game follows it, for the driver and for the passengers. |
| `car.radio()`, `car.set_radio(station)` | The station, 8 hexadecimal digits, `nil` when there is none; and tunes the vehicle the player sits in. All who sit there hear the station of the driver: see below. `077e9145` is a radio that is switched off, by hand or by a pack; a station switches it on. `nil` gives the vehicle its own choice back, and so does the end of the pack, unless the player chose something else since. While no radio plays, the station waits, until the player gets out. Five in five seconds at most. Reasons: `station`, `unsupported`, `no car`, `too often`, `busy`. |
| `car.radio_track()` | The title that plays on the radio of the vehicle: `{title, at, lasts}`, its number in 8 hexadecimal digits, the second it is at and how long it is. The numbers are the same in every game: two players who read the same `title` and the same `at` hear the same thing. `nil` without a title: on foot, while the radio is off, between two titles, and where the game does not tell. |
| `car.next_radio([step])` | Tunes the vehicle to the next station of the game, or `step` further, back when it is below zero: for a key of yours. From a radio that is off, the first one, or the last. The station it goes to, 8 hexadecimal digits, or `false` and why: `step` (a whole number, 64 at most, never 0), `not_ready`, and those of `car.set_radio`. |
| `car.radio_stations()` | The stations of the game in the order of its radio, each as `car.radio()` gives it. `nil` and `not_ready` until a radio played in a vehicle of this player: the game names them then, once for the session. One that names none leaves it so. |
| `car.add_station(id, name)`, `car.remove_station(id)` | Puts a station of the server on the radio of the vehicles, for this player, and takes it off. `id` has 1 to 16 small letters, digits or `_`, and `name` 39 bytes at most. The first gives the number of the station, the same in every game, for `car.set_radio` and `car.radio`. The game plays nothing on it: see [A station of the server](#a-station-of-the-server). Four for a pack and eight for all of them, eight calls in ten seconds; the end of the pack takes its own off, once nobody plays. Reasons: `station`, `name`, `too many stations`, `another resource has it`, `unsupported`, `too often`, `busy`; and `no such station`. |
| `car.radio_on()` | Whether the radio of the vehicle is heard: `false` once it is off, and while the engine does not run. `nil` on foot, and while the game does not tell. |
| `car.controls()` | What the player does at the wheel: `{throttle, brake, steer, handbrake}`. `throttle` and `brake` go from 0 to 1, `steer` from -1 for the left to 1 for the right, a key of the keyboard gives the ends, and `handbrake` is `true` or `false`. The brake of a car at rest is also what drives it back. `nil` and why: `not driving` on foot and in another seat, `unsupported`. Read twenty times a second. A page or a menu that has the keys leaves them all at 0. |
| `car.contacts(on)` | `false`: the car of the player goes through the cars of the others, for a race. `true` gives the default back: they meet. |
| `car.clear_street(radius)` | Takes the traffic of the game away around the player, 1 to 100 metres. Never the car of a player. |
| `seat.put(vehicle[, seat[, seconds]])` | Sits the player in a vehicle of the server, named by its entity id. `seat` is -1 for the driver, 0 to 14 for a passenger, and the first free passenger seat left out. The request holds until the player sits there, 20 seconds left out, 1 to 60. The vehicle has a driver at its wheel, or is the one this game holds: the request waits for one. The wheel is never taken from another player, and a seat that the vehicle does not have ends the request. The game itself moves whoever sits in seat 0 over to a wheel that nobody has: ask for a seat behind, 1 or 2, for one who must not drive. The places on the roof or on the side of a car, which the game counts as well, are no seats here. `seat.put()` forgets it. Reasons: `denied`, `unsupported`, `another resource is seating the player`, `just ended`, `busy`. A player who is kept down or hangs on another one is taken as he is: see below. |
| `seat.leave()` | The player gets out, as with the key. Reasons: `not in a vehicle`, `moving`, `dead`, `denied`, `unsupported`, `busy`. |

`car.tune` and the `_async` functions about the vehicle the player sits in want its driver, and
`car.repair_async(fn)` a vehicle that stands still.

**The key of a vehicle.** The stock cars of the police, among others, wait for a key that nobody has once a server
ordered them. The client takes that lock off by itself: when the vehicle comes out, one second and four seconds
later, and for a driver whose engine has not started within half a second. It does not start an engine that is to stay
off: that of a vehicle that `car_lock` keeps closed, one without fuel, and one that `car.engine_async(false)` stopped.
The cars of the street keep their lock as well. `car.unlock_keys()` takes it off for the driver of any of them, and the
engine then runs, unless a script had stopped it. Two are left: a vehicle that `car_lock` keeps closed is `denied`, and
nothing starts on an empty tank. This is not the lock of the doors, which belongs to the server, with `car_lock`.

**A vehicle that somebody else brought out.** The server decides, once a second for each player and three at once: it
checks that the player is on foot, near enough and in the same bucket, and that nobody is at the wheel. The game that
holds the vehicle then puts it in order, and so do the games of the others with what they show of it. A server that
sells its repairs does it itself, with `car_repair(id)` and `car_upright(id)` in its own script, and closes this way
in with `player_repairs = false` under `[cars]` in its `server.toml`: the two functions then answer `denied`.

**Another colour** is for the server alone: its script calls `car_paint(id, "C01F1F")`, and every game around paints
what it shows, a delivered vehicle that waits for its first driver included. See the guide of its scripts. A vehicle
that a client script put on show with `kiwi.parked` is none of the server's and has no number: the same script paints
it, with `kiwi.paint(slot, "C01F1F")`.

**How a car runs** is better said by the server: `car_tune(id, {power = 1.2, top = 10})` holds for whoever takes the
wheel, and the limits of speed of that car go up by as much. With the `car.tune` of a client script, the game of the
driver tells the server how much faster its car may go, and the limits follow.

**Other names.** There is no `car.take`, `car.flip` nor `car.handling`: `seat.put(vehicle, seat)` takes a seat,
`car.upright(vehicle)` puts a car back on its wheels, and `car.tune`, or `car_tune` of the server, says how it runs.
There is no `car.set_fuel`, `car.looks` nor `car.set_props` either. What a car holds and what it looks like is for the
server to say, or each player would see another car: `car_set_fuel(id, share)` fills it, `car_paint(id, colour)` paints
it and [its parts](CUSTOMISING.md#vehicle-slotscsv-and-vehicle-partscsv) are offered by the server. A client reads: `car.fuel()` and `car.props()`.

```lua
-- A mechanic puts the nearest vehicle back on its wheels, then repairs it.
local function fix()
    local it = car.near and car.near()[1]
    if not it then return end
    if it.tipped then car.upright(it.id) end
    car.repair_async(it.id, function(done, why)
        net.emit(done and "garage:repaired" or "garage:refused", done and it.id or why)
    end)
end
-- The lights of an ambulance without the sound, then the siren of its driver again.
local function lights()
    if car.lights_held then car.lights(car.lights_held() and {} or {siren = 2}) end
end
-- The first free seat of the nearest vehicle, beside its driver or behind.
local function ride()
    local it = car.seats and car.near()[1]
    for _, place in ipairs(it and car.seats(it.id) or {}) do
        if place.free and place.seat >= 0 then return seat.put(it.id, place.seat) end
    end
    return false, "no free seat"
end
```

**A player who cannot walk.** `seat.put` takes a player that `health.down` or `down` keeps on the ground, or on its
feet with `{ragdoll = false}`, and one that hangs on another: no need to let it up first. It stays down for everybody,
sits meanwhile, cannot get out by itself, and lies again if it is taken out. `attach_player` ends there with
`player_detached`, and a movement of `anim.play` or `ped.pose` as well. `ped.attach` does not: call `ped.detach()`, or
the player hangs again once out. One who is dead, or whom a blow just threw down, is not taken: the request waits.
Name a back seat: in the front of a vehicle without a driver, the game slides the player to the wheel.

**One radio in a car.** All who sit in a vehicle hear the station of its driver, or of the passenger in the
lowest seat while nobody drives. The client does it by itself, with no pack and no setting of the server.

* `car.set_radio` in the game of the driver changes the station of everyone in the car, and
  `car.set_radio("077e9145")` there switches the radio off for all. In the game of a passenger it changes
  nothing while somebody else decides: a pack has no station to send from one to the other.
* A passenger who turns the dial is back on the station of the driver within two seconds, and later each time
  while that goes on without a pause.
* When the driver switches the radio off, by hand or through a pack, the passengers fall silent with it, and
  `car.radio()` is `077e9145` in every game of the car. Switched on again, it comes back for all.
* A passenger can switch the radio off for themselves alone: it stays off until they switch it on again or get
  out. Beside a driver who has it off, a passenger who switches it on is back to silence within two seconds.
* Whoever gets out leaves nothing behind: the car has its own choice again in the game of that player.
* A driver with an older client, or a server behind the bridge, tells no station: everyone then
  hears a radio of their own. The players outside hear the one of their own copy of the car.
* The radio follows the engine: a car at rest is silent for everyone, and its station is told all the same.

**The same song, at the same second.** Every game runs the program of a station by itself, so two players on one
station hear two songs. Whoever gets in beside another player has the song of that player looked for:

* It begins on the way to the door, while nobody hears that station. Once seated, the player waits for it in silence,
  for two seconds at most, then hears the station. When the driver changes the station, the last one goes on meanwhile.
* Nothing changes in the game of the driver, ever: it only says what it plays.
* Not every song is found. A game passes the songs of a station one by one, so one far down a long station takes too
  long. Adverts, news and voices, and the stations whose order each game makes for itself, cannot be put on at all.
  That game then plays titles of its own on the right station, and `adapter.log` says so once for each station:
  `car radio: title 61329FB5 of 5869FB39 does not come, this game plays its own`.
* The two games part again when the song ends, until the next station or the next ride: looking for a song would be
  heard. A station that plays one long title stays together.
* It needs a recent client on both sides and a recent server. The others share the station alone, and so does a server
  behind the bridge.
* A server can leave every game its own titles. The station stays shared:

```toml
# server.toml
[[convar]]
name = "game.radio_titles"
value = "off"
scope = "replicated"
```

```lua
-- F6 and F7 turn the radio, for the driver alone: in the game of a passenger it would change nothing.
on("tick", function()
    local step = input.pressed("f7") and 1 or input.pressed("f6") and -1
    if step and car.next_radio and me().seat == -1 then car.next_radio(step) end
end)
```

```lua
-- The server plays a station in a taxi: only its driver is tuned.
net.on("taxi:music", function(station)
    local here = car.health()
    if car.set_radio and here and here.seat == -1 then car.set_radio(station) end
end)
```

### A station of the server

A pack puts a station of its own on the radio, next to those of the game, and its page plays the files.
The example [radio](systems/radio.md) is one to copy: put your files in its `music` folder, and their
names in `client.luau`, `resource.toml` and `kiwi6.play.json`, in the same order in the last two.

```lua
if not car.add_station then return end          -- an older client
local number, why = car.add_station("neon", "Neon FM")
if not number then return ui.notify(why) end
set_interval(250, function()
    local on = car.radio() == number and car.radio_on() ~= false
    SendNUIMessage({on = on, clock = net.clock()})
end)
```

* The passengers follow the driver to it by themselves, as to any station, when their game has the pack too.
* Every game reads the same `net.clock()`: a page that plays from there has all who sit in a vehicle hear the
  same moment, and one who gets in later too. The page of the example does it, comes back when it strays,
  and gives the music the sound of a cabin.
* The player chooses it on the radio of the game, or a pack does with `car.set_radio(number)`.
* The game can stand still for seconds when it takes a station, so one comes and goes only while nobody plays:
  behind the page or the picture of an arrival, in the first ten seconds in the world, and while `screen.fade`
  keeps the screen all black. Add yours when your pack starts. One that is asked later waits for the next of these
  moments, so join again to try a pack you have just started. A pack that starts again finds its own still there.
* A file has 1 MiB and a pack 12 MiB at most: about three minutes a file at 48 kbit/s. Cut a longer one in two.
  Above 8 MiB, a client without `resource-large-v1` cannot take the pack.
* A page of a server is heard once the player clicked in the menu, as any page of a browser.
* The volume of the music in the settings of the game does not change it, so give the player one of your own.
* On foot, and in the vehicles of the others, nobody hears it.

These names of other platforms work too: `SetPedIntoVehicle`, `TaskWarpPedIntoVehicle`,
`TaskEnterVehicle`, `TaskLeaveVehicle`, `TaskLeaveAnyVehicle`, `NetworkGetNetworkIdFromEntity`,
`NetworkGetEntityFromNetworkId`, `VehToNet`, `NetToVeh`, `GetVehicleDoorLockStatus` (2 locked, 1 open)
and `GetVehicleFuelLevel` (0 to 100, and 100 for a vehicle without a tank). The last two know the vehicle
the player sits in alone: they give 1 and 0 for any other.

```lua
-- The server gave a car and sends its entity id: the player gets in, and hears of its tank.
net.on("rental:ready", function(car)
    local asked, why = seat.put(car, -1, 30)
    if not asked then net.emit("rental:refused", why) end
end)
set_interval(1000, function()
    local left = car.fuel()
    if left and left < 0.1 then ui.notify(t("rental.low")) end
end)
```

## The map and the world

| Function | Effect |
| --- | --- |
| `map.marks(list)` | The marks of this pack on the map, in place of the ones before, `nil` for none. 256 at most (`map.maxMarks`), and the client draws 384 for all the packs. See below. |
| `waypoint()` | Where the player has its own waypoint: `x, y, z`, or `nil`. |
| `map.waypoint(x, y, z)` | Puts the waypoint of the player there, as a click on the map does: `true` and its number. It stays after the pack. |
| `map.route(x, y, z)` | The same waypoint, which goes with the pack when the player still has it there. `map.route()` ends it: `true` when it was still there. It takes no other waypoint away. |
| `map.waypoint_release([number])` | Takes away the one this pack put, while the player still has it there. |
| `map.waypoint()` | Takes the waypoint away, whoever put it. |
| `map.players(on)`, `map.icons(on)` | Shows or hides the other players near this one, and the shops, banks and other places of the game. `nil` leaves it to the server again. `playerblips.enable(on)` is `map.players(on)`. |
| `map.location([x, y, z])` | The names of the street there and of the one it crosses, in the language of the game: `{street, cross}`. Without a place, around the player. A name the game does not have is `nil`. See below. |
| `world.road([x, y, z])` | A place on the street nearest to that one, for what a pack puts down there: `{x, y, z, heading, sure}`. Without a place, around the player. See below. |
| `world.water_height(x, y, z)` | How high the water stands there, in metres and without its waves. See below. |
| `world.safe_spot(x, y, z)` | A place near that one where somebody can stand: `{x, y, z}`. See below. |
| `world.clock()` | The hour and the date the game shows: `{hour, minute, second, weekday, day, month, year}`, whole numbers. `weekday` is 0 for Sunday, `month` 0 for January. `nil` until the world is there, and for a game that cannot say it. Read it at each step if you like: the game is not asked. |
| `marker.set(id, {...})`, `marker.clear(id)` | A shape on the ground: `x, y, z`, `kind` `"cylinder"` or `"ring"`, `scale` 0.2 to 20 (1), `height` 0 to 50 (the scale, 1 at most), `colour` (yellow). |
| `label.set(id, {...})`, `label.clear(id)` | A text of 127 bytes at most over a place: `x, y, z`, `text`, `range` 1 to 100 m (20), `size` 0.2 to 3 (1), `height` -10 to 10 (0), `colour` (white). |
| `light.set(id, {...})`, `light.clear(id)`, `light.zone()` | A lamp on the screen of this player alone, where `light.set` of a script of the server lights the world of everybody: `x, y, z`, `range` 0.5 to 12 m (6), `intensity` 0.1 to 2 (1), `colour` (white), and `zone`, the bucket it is for: the one of the player when it is left out, and any other is refused. A change of bucket puts every lamp out. |
| `prop.near()` | The object of the server that the player can use now: `{id, model, x, y, z, interact, distance}`, or `nil`. See [objects of the server](#objects-of-the-server). |
| `prop.prompt(on)` | `false`: KIWI6 no longer shows the words of these objects, for a pack that shows them its own way. They are back with `true`, and when the pack stops. Reasons: `true or false`, `busy`. |
| `prop.use()` | Uses that object, as the key of the prompt does. Reasons: `nothing near`, `too often` (twice in half a second), `busy`. |

* No `marker` and no `label` is drawn over a page that has the pointer of the player: they are back afterwards.
* A place for `map.waypoint` and `map.route` is three numbers under 100 000, anything else is an error.
  Reasons: `unsupported`, `off the map` (more than 16 000 m from its centre), `busy`.
* A place is 16 000 m at most from the centre each way, and -500 to 2 500 m high. An `id` is a text of
  1 to 64 bytes. A colour is `white`, `black`, `red`, `green`, `blue`, `yellow`,
  `orange`, `purple`, `pink` or `{r, g, b}`, with a fourth number for how solid a marker or a label is. A
  lamp refuses `{0, 0, 0}` and a fourth number below 255.
* A pack keeps 16 markers, 16 labels and 4 lamps. The screen shows the 16 nearest markers, the 16 nearest
  labels and the 4 nearest lamps of all packs. `false` for a wrong value, and for one more than the pack
  may keep: take one away first.
* A refused lamp says why, `false` and one word: `too many lights` past the four of the pack, `range` or `intensity` out
  of its limits, `x`, `y` or `z`, `colour`, `zone`, `id`, `options` when there is no table, `car` or `offset` for what
  only a light of the server does, and `busy` when the script asked too much in one step: ask again in the next.
  `light.clear` says `id` or `busy`. A client from before says `false` alone, and so do `marker` and `label`.
* The markers and the labels are drawn over the game, so over its pages too. None shows while a page has the
  mouse, whichever pack drew it: they come back with the mouse. A page that has the keys alone, such as a chat,
  leaves them.

`map.location` does not wait for the game: it answers `false, "asked"` first, and the names once the game gave
them, a few steps later. Call it again until then.

* Around the player, call it at each step or once a second, as you like: the game is asked twice a second at
  most, for all the packs together, and no more ten seconds after the last call. `"asked"` comes back when the
  game has not answered for three seconds, as behind a loading picture.
* A place is three numbers, 100 000 m at most each way. The names of a place are kept for a minute, those of 64
  places for a pack, and two places in the same metre are one. A place the game did not answer for within three
  seconds may be asked again.
* Reasons: `unsupported`, `at` (these are not three such numbers), `asked`, `too often`, `busy`.
* The game gives no name for a district or a town.

```lua
set_interval(500, function()
    local c, place = world.clock(), map.location()
    SendNUIMessage({
        time = c and string.format("%02d:%02d", c.hour, c.minute),
        street = place and place.street,
        cross = place and place.cross,
        radio = voice.radio_held(),
    })
end)
```

`world.road` answers in the same way: `false, "asked"` first, and the place a few steps later. It is a point where a car
fits: on the street, at the height of the ground, with `heading` in degrees along the street, and `sure`, whether the
street clearly runs that way.

```lua
local function park(x, y)                     -- a garage that is not on the street
    local at, why = world.road(x, y)
    if at then return net.emit("garage:out", at.x, at.y, at.z, at.heading) end
    if why == "asked" or why == "busy" or why == "too often" then
        return set_timeout(200, function() park(x, y) end)
    end
    net.emit("garage:nowhere", why)           -- "none", "not loaded", "too far"
end
```

* The game looks within 24 m of the place, and only where its world is loaded: a place more than 150 m from the player
  is refused. Without `z` the height of the player is taken, and the ground is looked for from there.
* A street runs both ways, and the game does not say which side a car drives on: `heading` is from 0 to 180. Add 180 to
  face the other way.
* `sure` is `false` where `heading` is a guess: on a wide crossing, in a square, in a lane of a few metres. A car could
  stand across the street there. The game looks for a place where the way is sure first, up to 24 m away, so it is rare.
  A pack that must have the car in line asks about another place: `if at.sure == false then`. A client from before the
  word gives none, and its `heading` was wrong now and then: beside a ramp, on a bridge.
* Nothing keeps the place free, and nothing says that nobody is on it. Let the server look at its own vehicles there
  first, and have the last word: a player can send any place.
* A client from before it has no such function: `if world and world.road then`.
* A street that was found is kept for a minute, and the one around the player until he is more than 25 m away, or 5 m
  higher or lower: a street passes under a bridge. `"none"` is kept for 10 seconds, `"not loaded"` for 2.
* A pack asks about 5 places in a second, and 8 of them wait at most. 16 wait for all the packs.
* Reasons: `unsupported`, `at` (these are not numbers of the world), `too far`, `asked`, `too often`, `busy`, `none` (no
  street within 24 m), `not loaded`.

`world.water_height` and `world.safe_spot` answer in that way too: `false, "asked"` first, then what the game found.

```lua
local function wake(x, y, z)                  -- where a player can stand near this place
    local at, why = world.safe_spot(x, y, z)
    if why == "asked" or why == "busy" or why == "too often" then
        return set_timeout(200, function() wake(x, y, z) end)
    end
    at = at or {x = x, y = y, z = z}          -- nothing better: the place itself
    net.emit("hospital:spot", at.x, at.y, at.z)
end
```

* A safe spot is on a pavement when the game has one there, and 100 m from the place you name at most. The game counts a
  pedestrian crossing as a pavement: near a road the spot may be on one, where cars pass. For somebody who is to stay
  there, name a place away from the road, such as the door of a building.
* `"nothing"` says that there is no water, or nowhere to stand, in the part of the world that this game loaded: the one
  around the player. Ask for a place near him.
* An answer is kept for 10 seconds, those of 64 places for a pack, and two places in the same metre are one. A place the
  game did not answer for within three seconds may be asked again.
* Reasons: `unsupported`, `at` (these are not three numbers of the world), `asked`, `nothing`, `too often` (five new
  places in five seconds), `busy`.
* A player can send any place: have the server look at it before it moves somebody there.

A mark is `{x, y, z, kind}` by name, and `z` may be left out. `kind` is `next`, `grid`, `finish`,
`organizer`, `start`, `after` or `place`. A `place` has an `icon` of the game: a name such as
`blip_garage`, 48 characters at most, or `0x` and eight digits. It may have one of `colour`, behind
the icon, or `icon_colour`, of the icon itself: `white`, `blue`, `green`, `pink`, `purple`, `red`, `teal`,
`yellow`, and `black` for the first or `grey` for the second. The game names each mark by its icon, in
the language of the player. `grid`, `organizer`, `start` and `after` may have an icon too, and are then
drawn as a `place`; `next` and `finish` keep their own. `fallback = "free-profile"` is for a client
whose `map.profileFallback` is `true`: it suits the marks that the game shows by itself in free mode, and
the client may leave them out when the profile of the game is loaded. `scale` goes from 0.5 to 2: it is
accepted, and the present game draws every mark in the same size (`map.markScale` is then `false`).
`edge = false` is for a mark that is of no use from afar: the small map keeps a mark at its edge when it is
far, and drops that one until the player is near. A `grid` with it is a small dot in place of a pin: the game
keeps its pins at the edge whatever they are told. A `place` is never at the edge, with it or without. It is
accepted everywhere, and `map.markEdge` says whether the game of this player does it: see
[Functions on trial](#functions-on-trial). A list with one wrong mark is refused as a whole, and the marks
before it stay: `false`, and `"scale"` or `"edge"` when it is that one that is wrong.

## Counters and what the player carries

A server keeps its own shops at the counters of the game: the pack says where they are, hears when the player
stands at one, and puts the shop of the game to sleep there. Its server decides who buys what, and takes the money
from its own accounts. The guide has no list of the shops of the map: walk to each counter once and note where it
is, as the command `/counter` of [counters](systems/counters.md) does.

| Function | Effect |
| --- | --- |
| `shops.place(list)` | The counters of this pack, 1 024 at most, in the place of the ones it had. Each is `{id, x, y, z}`, with `kind` (`"shop"` left out) and `radius`, the metres from which the player reaches it (0.5 to 50, 2.5 left out). `nil` takes them all away. `true`, or `false` and why, and then nothing changed: `list`, `place`, `id` (none, longer than 64 bytes, or twice), `kind`, `radius`, `busy`. |
| `shops.near()` | The counter where the player stands: `{id, kind, x, y, z, radius, distance}`, or `nil`. |
| `shops.block([on])` | The shops of the game do not serve a player at a counter of this pack, until `shops.block(false)`: the buttons that use a thing or pick a person do nothing there, robbing the keeper by the menu of the game included. The prompt may still show. `true`, or `false` and why: `value`, `denied`, `unsupported`, `busy`. |
| `shops.sales([on])` | Tells what the game sold at a counter of this pack all the same, with `shop_sale`, until `shops.sales(false)`. The same reasons. |
| `shops.refund(id)` | Puts the price of such a sale back into the wallet of the game, once, within 60 seconds and for the 16 newest. `true`, or `false` and `unknown` or `busy`. |
| `inventory.watch(items)` | The items to count besides the weapons and what the gun counter sells, 256 at most, in the place of the ones named before: each its 8 hexadecimal digits or its name in the game. `true`, or `false` and `items` or `busy`. |
| `inventory.list()` | What the player carries: `{item, count, weapon, name}` each, `item` in 8 digits and `name` as `inventory.watch` was given it. `nil` until the game has counted everything once: ask again a moment later. |
| `inventory.count(item)` | How many of one item, or `nil` for one that is not counted. |
| `inventory.remove(item[, count][, cb])` | Takes a weapon away, then `cb(true)` or `cb(false, why)`. `true` once it is asked, or `false` and why: `item`, `count`, `not_ready`, `not counted`, `not carried`, `unavailable` (this pack may not take a weapon now), and `unsupported` for anything but a weapon: the game gives no way to take it, and it stays. |

| Event | When |
| --- | --- |
| `shop_entered(counter)`, `shop_left(counter)` | The player reaches a counter, and is one metre past its radius. |
| `shop_sale(sale)` | `{id, shop, kind, price, items}`: the wallet of the game lost `price` at the counter `shop`. It comes two seconds after the money left, with the items that came meanwhile, `{item, count, weapon}` each: `item` is a code, not a name. The list is empty when the game sold something that is not counted. |
| `item_taken(what)`, `item_left(what)` | `{item, name, count, total, weapon}`: so many came or went, and so many are left. Not for the first count, nor when more than 32 items or all of them change at once. Only for a pack that called a function of `inventory`. |

* The game does not say what the player is about to buy, nor lets a pack refuse it: `shop_sale` comes after the
  purchase. A server that must say no first puts the shop to sleep and sells at the counter itself.
* These are what one game says, never a proof. A server that gives or takes money on `shop_sale` or `item_taken`
  alone gives it to whoever lies: check `players.position` there, use your own prices, and never pay for a claim.
* The money of the game and the one of the server stay apart. The game sells only what its own wallet can pay.
* The game makes a character again with another wallet and another bag: after a death, for another character, with its
  look put back, while the world loads. None of these events comes for that. The wallet and the bag are read again
  once the character has been the same one for three seconds, and `inventory.list()` then gives all of it. A wallet
  that empties at once is taken for another one too, so a purchase that costs the last cent is not told.
* `item` is a code of the game, never a name: eight hexadecimal digits in small letters, such as `99aeeb3b`. KIWI6 has
  no list of the names that go with them. Keep the words in your pack, in the languages of your players: buy each
  thing once at its counter and note the code that `shop_sale` gives. A weapon has the code of `weapon.give_async`, and
  `name` is there only where your pack named the item itself with `inventory.watch`.
* Kinds are yours to name. `food`, `clothes`, `weapons`, `fuel`, `liquor` and `convenience` read well.

```lua
if shops then
  shops.place({{id = "north.1", kind = "food", x = 12.5, y = -40.2, z = 5.1}})
  shops.block(true)                 -- false, "not_ready" until the server said its rights: ask again
  on("shop_entered", function(at) ui.notify("Press 1 to buy water") end)
end
```

The example [counters](systems/counters.md) is a ready resource: the counters and the goods in one file
that both sides read, the choice of the player by number, and a server that looks where he stands, takes its own
price from `[money]` and says no.

## Objects of the server

A server stands objects around its players with `prop.place`: see
[objects placed in the world](SCRIPT-API.md#objects-placed-in-the-world) in the script
API. Nothing is needed in a pack: the client shows the objects, and
KIWI6 puts the words of the nearest one on the prompt of the game while the player stands within 2.5 m
of it, on foot, with no page or menu open. What a pack asks with `hud.prompts` comes before them.
Where the game has no prompt, the words float over the object after `[E]`, and the key is E or the
right arrow of a pad. On such a game, the pad only counts on a server that gives its players a pack.

The three functions of `prop` are for a pack that says the words itself. The server checks each use
as it does for the prompt, and the resource that placed the object hears `prop_interact`.

```lua
if prop then
    prop.prompt(false)  -- the page of this pack says the words
    local shown = ""
    on("tick", function()
        local near = prop.near()
        local words = near and near.interact or ""
        if words ~= shown and SendNUIMessage({ words = words }) then shown = words end
        if near and input.pressed("e") then prop.use() end
    end)
end
```

An object of the server that shows nowhere has a line `placed object: ...` in `adapter.log`, with its
model and the reason: a model of none of the three lists, one that the game does not have, does not
load or does not make. There is one line for each model, and 32 at most for one run of the game.

## Choosing by looking

`target.add({...})` makes something this player can choose by looking at it. While the player looks at it from near
enough, its label stands by it with the key, E, or the right arrow of a pad. A press chooses it, and this pack hears
`target_selected`. With three people at a counter, the label is on the one that is chosen, and on no other. The table
`target` is not there when the game cannot do it.

| Function | Effect |
| --- | --- |
| `target.add({...})` | `true`, or `false` and why. The same `id` again changes it, and may be said at each step. |
| `target.remove(id)` | Takes it away. `false, "no such target"` when there was none. |
| `target.clear()` | Takes away all those of this pack. The end of the pack does it too. |

| Field | Meaning |
| --- | --- |
| `id` | Your name for it, 1 to 64 bytes. |
| `kind` | `"player"`, any other player; `"car"`, any vehicle; `"model"`, whatever has that `model` but a player: an object, a vehicle or a person, of the game or put there by the server. |
| `model` | For `"model"` alone: 16 hexadecimal digits, as everywhere. |
| `label` | What the player reads, 127 bytes at most, in the language of the player. |
| `distance` | How near the player has to be, 1 to 10 metres, 3 left out. |
| `can_see` | `true`: not when something stands between the two. |
| `aboard` | `true`: also for a player who sits in a vehicle. |

`target_selected` brings one table: `id`, `kind`, the place `x, y, z` and the `distance` from the player. `player` is
the number of the other player. `car` is the entity id of the vehicle on the server, absent for a vehicle of the game
itself. A vehicle, and whatever `"model"` found, comes with its `model`, written as `props.aim` does: `0x` and 16 digits
in capitals. **Nothing is decided there.** The server looks again at who stands near what, with `players.distance` or
`players.position`, before it gives or takes anything.

* When several are on the same thing, its card has a line for each, and the one that has its turn is lit. The wheel of
  the mouse, or the left arrow of a pad, goes on to the next one. The game does not hear them meanwhile, nor do the
  scripts hear that arrow.
* The press goes to the target and to nothing else: no pack hears E, and neither a choice of `hud.prompts` on the same
  key nor an object of the server under it answers.
* No label shows in a menu or a page that has the keys, while the player types, is down, looks at the phone, places a
  preview or waits for the world to load, nor at the wheel or on another seat without `aboard`.
* The look decides, not who is nearest. It goes through the windows of a vehicle: looking at the driver offers the
  driver, and looking beside offers the car. The one next to somebody who is in the middle of the screen but too far
  for the target has no label either.
* Reasons of `target.add`: `not a target`, `id`, `kind`, `model`, `label`, `distance`, `can_see`, `aboard`,
  `too many` (16 for one pack, 32 for all of them), `unsupported`.

[Scripting the world](SCRIPTING-WORLD.md#choosing-by-looking) has a pack that uses it, with the check of its
server.

## Previews, objects of the game and the camera

With these a script lets the player choose where a piece of furniture goes, takes an object of the
game away, or shows a place from outside. All of it is on the screen of this player alone: send what
the player chose to your server, which checks it and tells the others.

| Function | Effect |
| --- | --- |
| `props.create({...})` | Shows an object, see-through: its number, or `nil` and why. `model` is a `furniture`, `objects` or `held` line of `sdk/models.csv`, and `x, y, z` its place. The rest is up to you: `rx, ry, rz` in degrees (`heading` stands for `rz`), `alpha` 0 to 255 (160), `tint` 0 to 255, one of the colours that the model has, `solid = true` when the player bumps into it, and `keys = false`, see below. |
| `props.update(number, {...})` | Changes what you name and keeps the rest. `tint = false` takes the tint off. Say it at each step if you like: only a change goes to the game. |
| `props.remove(number)`, `props.clear()` | Takes one away, or all of this pack. |
| `props.model_valid(model)` | Whether `props.create` can show it. |
| `props.dimensions(model)` | Its size in metres, `{x, y, z, min, max}`. `min` and `max` are the corners of its box, from the point it is placed by. |
| `props.preload(model)` | `true` once the game has the model at hand, so that it shows at once: say it until then. It stays a minute after the last time. |
| `props.aim([metres])` | What the player looks at, 10 m away at most, or up to 50: `{x, y, z, nx, ny, nz, distance, part}`. `nx, ny, nz` is the way that surface faces: `nz` is close to 1 for a floor. An object is told in `thing`: `{model, x, y, z, heading, size, min, max}`, with an `id` when the game itself put it there. `part` is `true` when `world.hide` can take that object away. |
| `props.world_part([metres])` | That object, when `world.hide` can take it away. |
| `props.ray(from, to[, fn])` | What a line of 100 m at most meets first, as `props.aim` says it. |
| `props.ground(x, y, z[, fn])` | How high the ground is under that point. |
| `props.outline(object[, colour])` | A ring around an object that `props.aim` or `props.world_part` told, of its size. `props.outline()` takes it off. It is one of the 16 markers of the pack. |
| `world.hide(object)` | Takes an object of the game away: `{id, model, x, y, z}`, as `props.world_part` tells it. |
| `world.unhide(object)`, `world.hidden()` | Puts it back, from the same table or its `id` alone; and the list of what this pack took away, in its order. |
| `props.world_hide([metres])` | Takes away what the player looks at: that object, to send to the server, or `nil` and why. |
| `camera.set({...})` | Shows the game from `x, y, z`, 60 m at most from the player. `rx, ry, rz` turn the view, in degrees, or `look = {x, y, z}` is the point it looks at. `fov` is its angle, 10 to 110, and `ease` what the way there takes, 0 to 10 000 ms. Say it at each step: after three seconds without it, the view goes back to the game. |
| `camera.clear([ms])` | Gives the view back, in that time. |
| `camera.preview(kind, object)`, `camera.has_preview()`, `camera.release()` | The view of a workshop or of a wardrobe, for the resource of `game.staff`: see [CUSTOMISING.md](CUSTOMISING.md#in-game-preview). |
| `camera.get()` | The view on the screen, the one of the game or of a pack: `{x, y, z, pitch, heading, fov, rx, ry, rz}`. `heading` goes from 0 to 360, 0 to the north and 90 to the west as in `me()`, and `pitch` is above zero upwards. `rx, ry, rz` is the same turn, as `camera.set` takes it. The game tells it at each picture while a script asks, so that a compass may read it in every frame. `nil, "wait"` before the first one. |

* The game answers a picture later. A function that reads says `nil` and `"wait"` until then: ask again
  at each step. With `fn`, `props.ray` and `props.ground` give `true` instead, and tell `fn(answer, why)` once.
* **The keys of a preview.** While one shows, the player places it: the game gets neither the wheel and the
  buttons of the mouse, nor the arrows, Shift, Enter and Backspace, nor the cross, A and B of a pad. The
  scripts hear them, except the buttons of the mouse; a page that has the mouse keeps its clicks. The game has
  them again when the last preview goes, or the pack stops. What is still held then waits until it is let go: the
  A that places a chair does not make the player jump. A preview that cannot be seen, 100 m away or with
  `alpha = 0`, keeps nothing, and `keys = false` leaves them all to the game. On a pad, the first and third
  choices of `hud.prompts` are on these buttons, and do not answer meanwhile: read `input.pad_pressed`.
* **What goes away.** Furniture and small things, 8 m at most, never a door, a wall, a floor, a vehicle or a
  person: `fixed`. The `id` of an object is the same for every player, so that the server can keep it and send
  it. An object goes away once the player is within 100 m, and stays away when the game brings that part of the
  town back. Two of one model less than 30 cm apart go together; what a script put there stays, also a copy in the
  very same place. A refusal may come after `true`: the object then leaves `world.hidden()`, and `world.hide` says
  `fixed` the next time. All of them come back when the pack stops, and with the session.
* **The view** belongs to one pack at a time. The game takes it back when the player dies (`dead`), gets in a
  vehicle (`car`), opens the map (`map`), watches another player as staff (`watched`) or goes more than 60 m away
  from it (`far`), while the world loads (`world`), and when a scene of the game wants the screen (`game`).
  `camera.set` then goes on telling why, until `camera.clear()` or three seconds without a word.

| Functions | Reasons |
| --- | --- |
| All of them | `unsupported`, `busy`; `wait` for those that read |
| `props.create`, `props.update` | `options`, `model`, `place`, `rotation`, `alpha`, `tint`, `solid`, `keys`, `full`. For a number that is gone, `props.update` says why it went, `model` or `full`, otherwise `no such prop` |
| `props.model_valid`, `props.dimensions`, `props.preload` | `model`: the game does not have it, or it is no line of the three. `full` for `props.preload` |
| `props.aim`, `props.world_part`, `props.world_hide` | `distance`, `nothing`; `fixed` for the last two |
| `props.ray`, `props.ground` | `place`, `distance`, `callback`, `nothing`, and `late` for an `fn` that the game left without an answer |
| `props.outline` | `thing`, `marker` |
| `world.hide`, `world.unhide` | `options`, `id`, `model`, `place`, `fixed`, `full`, `not hidden` |
| `camera.set`, `camera.clear` | `options`, `place`, `rotation`, `look`, `fov`, `ease`, and the seven words above; `busy` also while another pack has the view |

```lua
-- The player picked a model in the page of this resource, and says where it goes: it follows the look. The wheel
-- or left and right turn it, up and down raise it, Shift slows both. Enter or A places it, Backspace or B gives up.
local picked, shown, turn, up

local function stop()
    if shown then props.remove(shown) end
    label.clear("place")
    picked, shown = nil, nil
end

RegisterNUICallback("pick", function(data, reply)
    local can = props ~= nil and props.create ~= nil   -- not with an older client
    reply({ok = can})
    if not can then return end
    stop()
    SetNuiFocus(false, false)
    picked, turn, up = data.model, 0, 0
end)

local function pushed(key, button)
    return if input.pressed(key) or input.pad_pressed(button or key) then 1 else 0
end

on("tick", function()
    if not picked then return end
    if pushed("backspace", "b") == 1 then return stop() end
    local slow = if input.down("shift") then 0.2 else 1
    local wheel = if input.wheel then input.wheel() else 0
    turn = (turn + (wheel + pushed("left") - pushed("right")) * 15 * slow) % 360
    up = math.clamp(up + (pushed("up") - pushed("down")) * 0.05 * slow, 0, 2)
    local hit, box = props.aim(8), props.dimensions(picked)
    if not hit or not box then return end
    -- The bottom of the model goes on the floor, wherever its own middle is.
    local at = {model = picked, x = hit.x, y = hit.y, z = hit.z - box.min.z + up, rz = turn}
    if not shown then shown = props.create(at) else props.update(shown, at) end
    local flat = hit.nz > 0.9
    local words = t(if flat then "home.ready" else "home.slope")
    label.set("place", {x = at.x, y = at.y, z = at.z + box.max.z, text = words})
    if flat and pushed("enter", "a") == 1 then
        net.emit("home:place", picked, at.x, at.y, at.z, turn)   -- the server checks the house and the distance
        stop()
    end
end)
```

```lua
-- At home, E takes away the object the player looks at, for everybody: the server keeps the list of the house, and
-- sends it to each player who comes near.
local home = false
net.on("home:inside", function(on)
    home = on == true
    if props and props.outline and not home then props.outline() end
end)
on("tick", function()
    if not home or not (props and props.world_part) then return end
    local part = props.world_part(4)
    props.outline(part, "orange")
    if part and input.pressed("e") then net.emit("home:clear", part.id, part.model, part.x, part.y, part.z) end
end)
net.on("home:cleared", function(id, model, x, y, z)
    if world and world.hide then world.hide({id = id, model = model, x = x, y = y, z = z}) end
end)
net.on("home:back", function(id)
    if world and world.unhide then world.unhide(id) end
end)
```

Each mark has its own colour, whatever its icon. The houses of a server, the free ones in green:

```lua
net.on("houses", function(houses)          -- {{x =, y =, z =, free =}, ...}, 256 at most
    local list = {}
    for i, house in ipairs(houses) do
        list[i] = {x = house.x, y = house.y, z = house.z, kind = "place", icon = "blip_house",
                   icon_colour = if house.free then "green" else "grey"}
    end
    map.marks(list)
end)
```

Send the whole list again when a house changes: the marks that did not change stay where they are.

## Houses furnished otherwise

The game keeps what stands in a house in sets, each of them there or not. With these a script shows a house of the
game empty, or in another of its styles, to this player alone: the server says how each house is to be, and the pack
of each player does it. They are not there when the game cannot do it: `if world and world.interior then`.

| Function | Effect |
| --- | --- |
| `world.interior(id, {...})` | Has a house so until you say otherwise. `id` is your name for it: 1 to 32 letters, digits, `_`, `.`, `:` or `-`. `x, y, z` is a place in the middle of one of its rooms: the street in front of a house may count as the house. `on` lists the sets that are to be there, and `off` those that are not, by their 8 hexadecimal digits: 1 to 32 together, each of them once. Another request for the same `id` takes the place of the one before. |
| `world.interior(id, nil)` | Gives the house back as the game has it. |
| `world.interior()` | The house of the game that the player is in, `nil` in the street: `{id, room, name, x, y, z}`. `id` is the number this game gives it, which is another one in each game and at each start. `room` is the key of the room and `name` the one the game files the house under, 8 hexadecimal digits each and the same in every game; `x, y, z` is the place of the house. All but `id` are missing while the game does not say them. `nil` and `not_ready` before the first step. The server reads it with `players.interior(id)`. |
| `world.interior_state(id)` | `"waiting"` until the house is as you asked, then `"done"`. `"no interior"` while the game has no house at that place, `nil` for an `id` you did not ask for. `nil`, `"unknown set"` and its 8 digits once the game has the house and no such set in it. |
| `world.interiors_clear()` | Gives all the houses of this pack back. |

* **Some sets carry the walls, the floor and the ceiling of a house. `world.interior` cannot tell them from the
  furniture: name one in `off`, and they go. Before you name a set for your players, try it alone, standing in the
  house on a test server: `world.interior(id, nil)` brings everything back.**
* Ask once, from anywhere. The house changes when the game has it loaded, a few seconds after the request when the
  player is in it. The game unloads it 1.4 km away and forgets the change, which is made again when the player comes
  back. The same request again costs nothing.
* What each set was before is kept, and the set is so again when no pack names it any more: after `nil`, after a
  request for the same `id` without it, when the pack stops, and with the session.
* The first pack that names a set of a house has it, and another one that names it gets `busy`. When the two of them
  name one house by two places, only the game can tell: `world.interior_state` is then `nil, "busy"` for the one that
  asked last, and that request is over. Make it again once the other pack has let go. A request that takes the place of
  another one counts from the moment it is made.
* A set that the house does not have is known once the game has the house loaded: the others are as you asked,
  `world.interior_state` names it, and the same request is refused from then on with `false, "unknown set"` and its
  digits. Ask without it. An `id` with another list is another request.

`world.interior` changes nothing when it is refused: `unsupported`, `busy`, `id`, `place`, `sets`, `too many`, or
`unknown set`.

The server keeps the style of each house in the shared state. A pack does not read that state: the server tells it,
for all the houses when the pack starts, then for each one that changes. The `resource.toml` of this example has
`server_scripts = ["server.luau"]` and `client_scripts = ["kiwi6.play.json", "client.luau"]`, and its
`kiwi6.play.json` is `{"version": 1, "scripts": ["client.luau"]}`.

```lua
-- server.luau: the operator, or a role with `command.style`, says "style house-12 empty". Without a style, the house
-- is as the game has it. The shared state keeps the choice: a resource that sells houses may set it as well.
local OWN = {"5B21780B", "A9D5A0EC", "172BC75E"}      -- what stands there in the game
local HOUSES = {
    ["house-12"] = {
        x = -777.2, y = 1471.9, z = 3.9,
        styles = {empty = {off = OWN}, modern = {on = {"BBD5C1CC"}, off = OWN}},
    },
}

-- What the players hear of a house: its name, then how it is to be, or false for as the game has it.
local function look(id)
    local house = HOUSES[id]
    local style = house.styles[state.global("styles:" .. id)]
    local to = style and {x = house.x, y = house.y, z = house.z, on = style.on, off = style.off}
    return {n = 2, args = {id, to or false}}
end

net.on("styles:all", function(player)
    for id in HOUSES do net.emit(player, "styles:house", look(id)) end
end, {per_s = 1, burst = 3})

on("stateChanged", function(scope, _, key)
    local id = scope == "global" and string.match(key, "^styles:(.+)")
    if id and HOUSES[id] then net.broadcast("styles:house", look(id)) end
end)

registerCommand("style", function(_, args)
    local house, style = HOUSES[args[1]], args[2]
    if house and (not style or house.styles[style]) then state.setGlobal("styles:" .. args[1], style) end
end, true)
```

```lua
-- client.luau: it asks for all the houses when the player comes in, and hears of each one that changes.
net.on("styles:house", function(id, to)
    if world and world.interior then world.interior(id, to or nil) end      -- not with an older client
end)
on("resource_started", function() net.emit("styles:all") end)
```

A resource with more than 64 houses names those around each player: `players.position` says where it is. The shared
state ends with the server: keep the styles in `store` as well when they have to last.

## Characters for one player

The customer who waits on a pavement and then sits in the car, the guard at a door, the shopkeeper, the companion who
follows. A script stands them in the game of this player alone: no server hears of them and nobody else sees them, so a
resource that wants everybody to see one tells each player. They are never hurt, they never run away, and they go with
the pack. They are not there when the game cannot do it: `if peds then`.

| Function | Effect |
| --- | --- |
| `peds.place(list)` | Stands these characters there, 16 at most: `{x, y, z, heading, model}` each, `heading` in degrees and `model` a `people` key of `sdk/models.csv`. `preset`, 8 hexadecimal digits, is one of the variants of the model, `"00000001"` the first. With `friend = true` the player neither aims at him nor knocks him over. The list takes the place of the one before. |
| `peds.ride(rank, player[, {seat = 1}])` | The character of that rank, from 1 on in the list, sits in the vehicle where that player is, by his number: this player or another. `seat` is from 0 to 15: 0 is beside the driver, 1 and 2 are behind, the left one first, and the others are those of a long vehicle. |
| `peds.chase(rank, player[, {speed, distance}])` | He follows that player around what is in the way. `speed` is `"walk"`, `"run"` (unless you say otherwise) or `"sprint"`, and he stops at `distance`, from 1 to 2 m (1.5). More than 50 m behind, he is put beside him. While that player is in a vehicle he stays where he is, unless he rides with him. |
| `peds.scenario_at(rank, scenario, {x, y, z})` | He goes there at once and does that scenario of the game, named by its 1 to 8 hexadecimal digits. He stands there when the game does not know it. |
| `peds.act(rank, "stand")` | He stops what he does, gets out when he rides, and stays there. |
| `peds.states()` | For each, in the order of the list: `"here"` while he is in sight, on foot or in a seat, `"going"` while he is in sight and on his way on foot, `"waiting"` while he is far away, not there yet or out of sight, `"failed"` when the game cannot make him. |
| `peds.presets()` | The variant that each of them wears, `false` for none, or not yet. |
| `peds.clear()` | Takes them all away. Always `true`. |
| `peds.ignore_player(on)` | The guards and the police of the game leave this player alone, and he has no wanted level, until you say `false` or the pack stops. |
| `peds.near(radius[, {x, y, z}])` | The people of the game around, or around that place, within 100 m: `{{model, x, y, z, heading, dead}, ...}`, the nearest first and 16 at most. The players and the characters of `peds.place` are left out. |

* **The same list again changes nothing.** A character whose entry did not change stays as he is, with what he was
  told since; one whose entry changed is another one. So call `peds.place` when something changes, and tell the
  others apart by what they are.
* **On foot** he is there from 100 m on, and goes at 125 m. He may be pushed, falls when a car hits him, and is back
  on his place soon after; a friend holds his. `z` is the height that `me()` gives, or the one of the ground.
* **In a vehicle** he sits each time that player is in one, and gets out by the door when that player does, once the
  car stands still. When it still drives after five seconds, he is put beside that player, or beside the car if you
  told him to stand. The first free seat is his when the one you say is taken, and never the wheel.
* **A player always comes first**: when one wants his seat, he has another one, or waits out of sight until there is
  room. He waits so too while the vehicle of the other player is not there, and is never left alone in the street. One
  who has not been aboard yet waits where he stands.
* `peds.ride` and `peds.chase` go together: a companion gets in with his player, and follows him again when they are
  out. `peds.scenario_at` and `peds.act` end both.
* `peds.near` answers a moment later: an empty list and `"asked"` at first, and then what the game found last. Ask it
  at each step, or now and then, with the same radius and place each time: leave the place out to look around the
  player as he goes. The people that `kiwi.npc` places are in it.
* Only grown people and [animals](#animals-for-one-player) can be asked for. Another model is refused, `model`, alone:
  the rest of the list stands, and `peds.place` answers `true` and a table with `"model"` at each rank that it left
  out. It is `false` and `model` when nobody of the list can be shown.

| Functions | Reasons |
| --- | --- |
| All of them, but `clear`, `states` and `presets` | `unsupported` |
| `peds.place` | `list`, `full` (16 for one pack, 32 for all of them), `place`, `heading`, `model`, `preset`, `friend`. The list before it stays |
| `ride`, `chase`, `scenario_at`, `act` | `rank`, and `player`, `seat`, `speed`, `distance`, `scenario`, `place`, `act` |
| `peds.ignore_player` | `on` |
| `peds.near` | `radius`, `place`; beside an empty list `asked`, or `busy` with four other questions on their way |

```lua
-- client.luau: the customer of one fare. The server chose who he is, where he waits and who drives, and tells the end.
local stays = false                                     -- ends the wait before the last one goes
net.on("fare:called", function(fare)
    if not peds then return end                         -- an older client drives without seeing him
    if stays then stays() end
    peds.clear()
    peds.place({{x = fare.x, y = fare.y, z = fare.z, heading = fare.heading, model = fare.model}})
end)
net.on("fare:aboard", function(driver)
    if peds then peds.ride(1, driver, {seat = 2}) end   -- behind, on the right
end)
net.on("fare:over", function()
    if not peds then return end
    peds.act(1, "stand")                                -- he gets out and stays there
    stays = set_timeout(20000, peds.clear)
end)
```

### A fitting room

A script can show this player a body before he wears it: `peds.place` stands it in front of him, and `camera.set` goes
around it. Nobody else sees it, and nothing changes on him. With `/fitting`, Page Up and Page Down change the body, Home
and End its variant, and the left and right arrows turn the view.

```lua
-- client.luau
local BODIES = {"0EDDAC5BDE4EDD1E", "903978ED51A7B94A"}   -- `people` keys of sdk/models.csv
local AHEAD, AWAY = 3, 2.2                                -- metres to the body, and back to the view: he is behind it
local trial                                               -- who stands there and from where he is seen, nil for nobody

local function close()
    trial = nil
    peds.clear()
    camera.clear(300)
end
local function stand()                                    -- another body or another variant is another character
    local model = BODIES[trial.body]
    skin.variants(model)                                  -- asked early: the game answers a moment later
    local done, why = peds.place({{x = trial.x, y = trial.y, z = trial.z, heading = trial.heading, friend = true,
        model = model, preset = string.format("%08X", trial.variant)}})
    if not done then close() ui.notify(why) end
    return done
end
register_command("fitting", function()
    if trial then return close() end
    local player = me()
    if not peds or not camera.set or not player.pos or player.vehicle then return end   -- an older client, or a seat
    local way = math.rad(player.heading)
    trial = {x = player.pos.x - math.sin(way) * AHEAD, y = player.pos.y + math.cos(way) * AHEAD, z = player.pos.z,
        heading = (player.heading + 180) % 360, view = player.heading, at = now(), body = 1, variant = 1}
    stand()
end)

local function keys(read, less, more) return (read(more) and 1 or 0) - (read(less) and 1 or 0) end
on("tick", function()
    if not trial then return end
    local body, variant = keys(input.pressed, "pageup", "pagedown"), keys(input.pressed, "home", "end")
    if body ~= 0 then
        trial.body, trial.variant = (trial.body - 1 + body) % #BODIES + 1, 1
    elseif variant ~= 0 then
        trial.variant = (trial.variant - 1 + variant) % (skin.variants(BODIES[trial.body]) or 1) + 1
    end
    if (body ~= 0 or variant ~= 0) and not stand() then return end
    trial.view += keys(input.down, "left", "right") * 90 * (now() - trial.at)   -- a quarter of a turn in a second
    trial.at = now()
    local way = math.rad(trial.view)
    local seen = camera.set({x = trial.x + math.sin(way) * AWAY, y = trial.y - math.cos(way) * AWAY, z = trial.z + 0.4,
        look = {x = trial.x, y = trial.y, z = trial.z}, fov = 50})
    if not seen then close() end                          -- he died, got in a vehicle, opened the map
end)
```

* **What it wears** is a variant of its model, clothes and all. `skin.variants` counts them for the resource of
  `game.staff` alone: with another one, the body stays in its first variant. A script cannot give this body one piece
  of clothing, nor another shape. The player tries a piece on himself, in front of the same `camera.set`, and the others
  see him as he was until he keeps it: see [Trying clothes on](CUSTOMISING.md#trying-clothes-on).
* **The view turns, not the body.** With another `heading` it would be another character, that the game makes again. On
  a game that has the [animals](#animals-for-one-player), `peds.look(1, me().id)` turns this one to the player.
* The body stands three metres in front of the player, even in a wall. In a shop, give the place yourself.

## Animals for one player

A dog that follows its master, a cat on a wall, a hen in a yard. `peds.place` takes the `animals` keys of
`sdk/models.csv` like those of the people, with a place, a heading, a `preset` for the coat and the same limits. That
list is closed: it has the animals that the game was seen to show, and nothing else. They are never hurt, attack nobody
and do not run away. `players.client(id).capabilities["peds-animals-v1"]` tells the server whose game has them, and
a script that asks a game without them hears `unsupported`.

| Function | Effect |
| --- | --- |
| `peds.act(rank, what)` | `"sit"`, `"lie"`, `"eat"`, `"bark"`, `"hurt"` (it lies on its side) where it is, until it hears something else, and `"stand"`. `false, "act"` for one that has no such gesture: see the table below. |
| `peds.chase(rank, player[, {speed, distance}])` | It follows him and stops 2 m away, 1 to 2. `speed` is `"auto"` unless you say otherwise: it walks, trots and runs as he does. `"walk"`, `"trot"` and `"run"` hold one pace. It does not push him: he goes through it while it follows. |
| `peds.go(rank, {x, y, z}[, {speed, act}])` | It goes to that place, straight on, does `act` there, and comes back when something takes it away: a guard dog. After 10 seconds without a step, or out of sight, it is put there. |
| `peds.look(rank, who)` | It stays where it is and turns to `who`, wherever he goes. |
| `peds.meet(rank, who[, {speed, distance, act}])` | It goes to `who`, stops `distance` away, 1 to 5 m (1.5), turns to him and does `act`. It goes after him when he leaves, and stops at the door of his vehicle. |
| `peds.attack(rank, who)` | It runs to `who` and threatens him from 1.5 m. He is not hurt: the server says what it costs him. |
| `peds.ride(rank, player, {seat = 1})` | It sits in the vehicle of that player, for an animal that the game takes in a seat: `false, "animal"` for the others. |
| `peds.ride(rank, player, {bed = {x, y, z}})` | It stands on that vehicle, its feet so many metres to the right of its middle, to the front and up, 8 at most. With `peds.chase`, said before or after, it keeps that place while he drives, follows him on foot once he is out, and is back there when he drives again. |
| `peds.count_hits(rank, on)` | The hits of this player on it count: `on("ped_hit", function(rank, weapon, damage) end)`, the weapon in 8 hexadecimal digits and 1 to 200 of damage. It dies of none. |
| `peds.at(rank)` | Where it is now: `{x, y, z, heading}`, `nil` while it is not in sight. |

`who` is the number of a player, or `{rank = 2}` for another one of the list. `peds.go`, `peds.look`, `peds.meet`,
`peds.attack`, `peds.count_hits` and `bed` take the persons of the list too, but for the gestures: a person has
`"stand"` alone, and `peds.attack` is for an animal that threatens. `peds.states` says `"going"` while one is on its
way.

| Gesture | Who has it |
| --- | --- |
| `sit`, `lie`, `eat` | Most of them: the last column of `sdk/models.csv` says it for each animal |
| `bark` | The dogs, the roosters, and the coyotes, which howl. The game has none for a cat: play a sound of your own with `sound.play` |
| `threaten` (`peds.attack`) | The dogs, the bobcats, the panthers and the tigers |
| `hurt` | It lies on its side, as asleep. The game has no gesture of a wound |

That column reads like `sit=yes lie=? eat=? bark=no hurt=? car=?`. `yes` was seen in the game. `no` is a gesture that the
animal has not, or that failed: `peds.act` answers `false, "act"`. `?` is one that nobody has looked at yet: try it
before you count on it. `car` is the seat of `peds.ride`, which answers `false, "animal"` until the column says `yes`.

| Functions | Reasons |
| --- | --- |
| All of them | `rank`, `unsupported` |
| `act`, `go`, `meet`, `attack` | `act`, `place`, `speed`, `distance`, `player` |
| `ride` | `animal`, `bed` |
| `count_hits` | `on`, and `friend` for one with `friend = true`: he cannot hit it |

```lua
-- client.luau: a dog and its master. The server keeps its life, and tells everybody what becomes of it.
local DOG, dog = "1CFE14F55D98CE23", nil
net.on("dog:out", function(master, at, life)
    if not peds then return end
    if not peds.place({{x = at.x, y = at.y, z = at.z, heading = 0, model = DOG}}) then return end
    dog = {master = master, life = life}
    peds.chase(1, master)                              -- at his pace, two metres away
    peds.count_hits(1, true)
end)
net.on("dog:order", function(what, who, place)
    if not dog then return end
    if what == "come" then peds.chase(1, dog.master)
    elseif what == "search" then peds.meet(1, who, {act = "sit"})        -- it sits before whoever has something
    elseif what == "car" then peds.go(1, place, {speed = "run", act = "sit"})
    elseif what == "attack" then peds.attack(1, who)
    elseif what == "truck" then peds.ride(1, dog.master, {bed = {x = 0, y = -1.6, z = 0.6}})
    else peds.act(1, what) end                         -- "sit", "lie", "stand", "eat", "bark", "hurt"
end)
on("ped_hit", function(rank, weapon, damage) net.emit("dog:hit", weapon, damage) end)
net.on("dog:life", function(life)
    if not dog then return end
    dog.life = life
    if life <= 0 then peds.act(1, "hurt") end
end)
set_interval(100, function()                           -- its life over its head
    local at = dog and peds.at(1)
    if at then label.set("dog", {x = at.x, y = at.y, z = at.z + 0.6, text = dog.life .. " %"})
    elseif dog then label.clear("dog") end
end)
```

What a client says of a hit is a claim. The server checks that the player is near the dog, bounds how often he hits, and
keeps the life. To pet a dog, the player plays one of the movements of the game with `anim.play`
(`gameplay@gestures@animal_interaction@...@patting`) while the dog sits. Nobody can ride a horse: the game has no
function that puts a person on one.

## Pages, keys and voice

| Function | Effect |
| --- | --- |
| `SendNUIMessage(data)` | A message for the page, 512 KiB at most. |
| `RegisterNUICallback(name, fn)` | `fn(data, reply)` runs when the page calls `fetch("https://<resource>/" + name)`. Call `reply` once. |
| `SetNuiFocus(keys, cursor)` | Gives the page the keys and the mouse. One value stands for both. Reasons: `no page`, `another page has focus`, `host input unavailable`, `input queue full`, `expected keyboard and cursor`. Giving both back is never refused because a step asked for too much. `ui.show()` and `ui.hide()`, without anything, give both and take them back. |
| `SetNuiFocusKeepInput(keep)` | The game keeps the keys too. |
| `IsNuiReady()`, `IsNuiFocused()`, `IsTitleOverlayOpen()` | Whether the page has loaded, whether it has the keys, and whether the menu of KIWI6 is open. |
| `SetNuiPersistent(keep)` | Changes nothing: a page always stays loaded. `true` when `keep` is `true` and the pack has a page. |
| `input.down(key)`, `input.pressed(key)` | A key held, and a key that went down since the last step: `"e"`, `"f6"`, `"space"`, `"alt"`, `"mouse4"`. `input.has_key(key)` says whether that name is one. See "A key that shows something while it is held". |
| `input.wheel()` | How many notches the player turned the wheel of the mouse since the last step: above zero when it goes up, below when it goes down, 0 otherwise. Those turned over a page or the menu do not count. `"shift"` is a key for `input.down`. |
| `input.pad_pressed(button)` | The same for a pad: `"a"`, or `"lb+right"` for two together. `input.down("pad:a")` says whether one is held. |
| `input.pad()` | The pad now, a table: `there`, `used`, `kind`, `down`, `lx`, `ly`, `rx`, `ry`, `lt`, `rt`. See [the pad of the player](#the-pad-of-the-player). `nil, "unsupported"` on an older game. |
| `input.action_key(name[, key])`, `input.action_pressed(name[, key])` | The usual key of `chat`, `command_chat` (`/`), `roster`, `players`, `spawn`, `voice`, `talk`, `back`, `accept`, `page_up` or `page_down`, otherwise the one you name; and whether it was pressed, or the usual buttons of that action on the pad that the player uses. |
| `input.action_pad_pressed(name[, buttons])` | Whether the buttons you name were pressed, otherwise the usual ones: two together for `chat`, `roster`, `ride`, `menu` or `spawn`, one for `up`, `down`, `left`, `right`, `accept`, `back`, `secondary`, `tertiary`, `page_up` or `page_down`. |
| `input.action_types_nothing(name[, pad])` | Whether the usual key of that action writes no character. With `true`: whether its usual buttons on a pad are two together. |
| `input.capture(on)`, `input.text(on)`, `input.typed()` | Keeps the keyboard from the game; takes what the player types; reads it since the last call, as UTF-8. |
| `input.hide_pad(button, on)` | Keeps one button of the pad from the game: `up`, `down`, `left`, `right`, `a`, `b`, `x`, `y`, `lb`, `rb`, `ls` or `rs`. |
| `input.game_phone(on)`, `input.game_hud_key(on)` | `false` keeps the phone of the game closed, or its key that shows the HUD, for a script that has its own. |
| `input.game_switch(on)` | `false` keeps closed the menu of the game that changes the character, on the keyboard as on a pad, for a server where a player has one character. `true` opens it again, and so does the end of the pack. The strictest of two packs counts. Reasons: `true or false`, `unsupported`, `busy`. |
| `input.game_hands(on)` | `false` keeps the hands of the character still while a page is open: the game no longer reads what shoots, aims, throws, strikes, reloads, draws or changes weapon, on foot as in a vehicle, nor the key of the radio, from the keys, the mouse, its wheel or a pad. The player still walks, runs, looks, drives and sounds the horn. `true` gives them back, and so do the end of the pack, the death of the player and his departure. The strictest of two packs counts. Reasons: `true or false`, `unsupported`, `dead`, `busy`. See [A page over a game that goes on](#a-page-over-a-game-that-goes-on). |
| `input.overlay_busy()` | Whether a menu or the page of another pack has the keys. |
| `voice.talking([id])` | Whether the player speaks now, or whether that one is heard. |
| `voice.radio_held()` | `true, "radio"` while what the player says goes out on its radio channel, otherwise `false`: while it holds its radio key (Caps Lock, unless the player chose another key or a button of its pad in Settings, Voice), or while it speaks from an open seat, `voice.setRadio(id, channel, {open = true})` on the server. The radio key does nothing without a channel, nor on one the player only listens to. `false` too while the client gets a cut link back, and always on a server reached through the bridge. |
| `voice.mutes()`, `voice.mute(id, on)` | The players this one silenced, `nil` where there is no voice; and silences one, while it is near enough to be heard. That one then stays silent wherever it goes, until the player leaves the server. |
| `voice.volume(id[, level])` | How loud this player alone hears another one, near or far, on the radio and in a call too: `0` not at all, `1` as its voice comes, `2` twice as loud. Without a level, the one it has, `nil` where there is no voice. With a level, `true`, or `false` and the reason: `no such player`, `unsupported` (no voice), `full` (1 024 others have their own). It lasts until the player leaves the server. One that `voice.mute` silenced stays silent. The same on a server reached through the bridge. |

In the page, `fetch` reaches the callbacks of its own resource and nothing else: `POST`, a body of
28 500 characters at most, 32 calls at a time, an answer within 12 seconds. The name of a callback
has 96 letters, digits, `_`, `.`, `:` or `-` at most. `GetParentResourceName()` gives the name of the
resource. A callback that is not there answers `{"ok":false}`.

The pad steers the page that has the keys, unless the game keeps them too. The page hears each press as a `message`
whose data is `{type, action}`. The action is `up`, `down`, `left` or `right`, by the buttons or the
left stick, and comes again while it is held; or `accept` (A), `back` (B), `secondary` (X), `tertiary` (Y),
`page_up` (LB) or `page_down` (RB).

The pages of the servers of today know the type of that message, an object of the window and an attribute of
`<html>` by their names, and find them there. A page of your own needs no name: it reads `action`, and finds
the object by its functions.

```js
// The object of the client for the pad. There is none in an ordinary browser.
const pad = Object.values(window).find((it) =>
    it && Object.getPrototypeOf(it) === Object.prototype && it.bind && it.openKeyboard);
const leave = () => fetch("https://" + GetParentResourceName() + "/leave", {method: "POST", body: "{}"});
pad?.bind(document.querySelector("#shop"), {back: leave});
```

* `bind(root, {preferred, handle, back})` of the object leaves the rest to the client while `root` is shown. `preferred()`
  says where the focus starts. `handle(action, element, "pad")` hears each press first, and returns `true` for one that
  it dealt with. Of the others, B calls `back()`, A clicks, a direction moves the focus to the nearest button or field,
  LB and RB scroll.
* `<html>` has the attribute, with the value `pad`, from a press of the pad to the next key or click: show the buttons then.
* A pad alone writes no text: `openKeyboard()` of the object answers `false`.

##### A key that shows something while it is held

`"alt"`, `"ctrl"`, `"capslock"`, `"mouse3"` (the wheel pressed), `"mouse4"` and `"mouse5"` (the buttons at its side) are keys
of `input.down` and `input.pressed` as well. Alt and Ctrl have one name each for both sides, as `"shift"` has.

```lua
-- client.luau
local eye = input.has_key("alt") and "alt" or "f6"   -- an older client knows none of these names
local shown = false
on("tick", function()
  local held = input.down(eye)
  if held ~= shown then
    shown = held
    SendNUIMessage({ type = "eye", on = held })       -- a page that only displays: it asks for no input
  end
  if held and input.pressed("e") then net.emit("rp:look") end
end)
```

* A script hears E while Alt or Ctrl is held once a script of the server reads that one: `input.down("alt")` in each
  step is enough. From then on, Alt alone does not open the menu of the window any more, which stopped the game.
  Alt+F4, Alt+Tab and F8 do what they always did.
* A key counts as let go as soon as the player goes to another window, opens the menu of KIWI6, or a page has the mouse
  or the keys: `input.down` is `false` then, for every key. Where the player points at something in your page while he
  holds the key, give it the keys too (`SetNuiFocusKeepInput(true)`, `SetNuiFocus(true, true)`): it hears the key go up
  itself, as the `keyup` of any page, and says so to your script.
* The game and the program that runs it hear these keys too, and the player may have something there: tell him which key
  you use, and let him choose another one. Caps Lock is also the usual key of the radio (`voice.radio_held`).
* On a keyboard with AltGr, that key is Ctrl and Alt at once. Neither is told while a script takes what the player
  types (`input.text`).

##### A page over a game that goes on

A phone, a map or a list that the player consults while he walks or drives needs two calls:
`SetNuiFocusKeepInput(true)` leaves the game all its keys, its mouse and its pad, and `input.game_hands(false)` takes
from it what the hands of the character do with them.

```lua
-- client.luau
local function open()
  SetNuiFocusKeepInput(true)                             -- the game keeps its keys: the player walks and drives
  if not SetNuiFocus(true, true) then return end         -- the page has the pointer and hears the keys too
  if input.game_hands then input.game_hands(false) end   -- nobody shoots, strikes or changes weapon behind it
end
local function close()
  SetNuiFocus(false, false)
  if input.game_hands then input.game_hands(true) end
end
```

* While the hands are still, the game does not read: shooting, aiming and throwing, the blows, the guard and the
  grapple, reloading, the scope and the mode of the weapon, drawing, swapping, holstering and dropping it, the wheel of
  the weapons, the wheel of the mouse and the keys 1 to 9. The same holds for the driver and the passengers of a
  vehicle, and nobody there turns the radio on or off with its key.
* A list that opens over the game while its key is held, as the one of the players on Tab, needs the second call only:
  the same key opens the wheel of the weapons.
* The click that closes the page strikes nobody: the hands come back once the mouse, the keys 1 to 9 and the buttons of
  the pad that would act are let go, five seconds later at most.
* The rule hides nothing from the scripts: `input.pad` and the events of the pad still tell the triggers and the
  buttons.
* A player who dies has his hands back for good, and `input.game_hands(false)` gives `false, "dead"` until he lives
  again: ask for it again then if the page is still open.
* While the menu of KIWI6 is open, it has the whole input. The rule comes back when the menu closes, if the page still
  wants it.
* The letters that the player writes in a field of the page still move the character. Call
  `SetNuiFocusKeepInput(false)` when the field takes the keys, and `SetNuiFocusKeepInput(true)` when it leaves them.

Each page has a process of its own, so a loop that never ends in one of them holds neither the other pages
nor the menu of KIWI6. More than eight pages share these processes.

* A page that works on without a sign for about ten seconds is closed. The player has the game back and reads
  which page it was, and `scripts.log` says it too: `shop: its page stopped answering and was closed, 1 of 3`.
  A page that comes in has twenty seconds.
* The next message or focus of its script opens it again, ten seconds after that at the earliest. What the
  script sent before is lost.
* The third time, it stays closed until the player leaves, or until the server starts the resource again.

A page that opens again is a new one: let it ask for what it shows. Do long work in slices, so that it still
answers meanwhile.

```lua
-- client.luau
local stock = {}
net.on("shop:stock", function(rows) stock = rows end)
RegisterNUICallback("stock", function(_, reply) reply({rows = stock}) end)  -- the page asks each time it loads
```

```js
// ui/main.js, listed in the assets of kiwi6.play.json
async function show() {
  const answer = await fetch("https://" + GetParentResourceName() + "/stock", {method: "POST", body: "{}"});
  const {rows} = await answer.json();
  for (let at = 0; at < rows.length; at += 200) {
    for (const row of rows.slice(at, at + 200)) document.body.append(row.name, document.createElement("br"));
    await new Promise(done => setTimeout(done));  // the page answers here
  }
}
show();
```

## The phone in the hand

The page of a resource takes the whole screen of the phone that the character holds. `phone` is `nil`
for an older client: write `if phone then`.

| Function | Effect |
| --- | --- |
| `phone.page(path)` | Shows this page of the resource each time the phone is out: a `.html` file among its `assets`. `true`, or `false` and `unsupported`, `no such page` or `busy` when another resource has the phone. `phone.page(nil)` gives the phone back to the game. |
| `phone.open()`, `phone.close()` | Takes the phone out, or puts it away, with the gestures of the game. `true`, or `false` and the reason: `unsupported`, `busy`, `down`, `swimming`, `falling`, `hands taken`, `menu open`, `watching`, `scene`, `kept closed`, `the game refused` or `not_ready`. The key of the game opens it too: the up arrow, on the keyboard or on the pad. |
| `phone.is_open()`, `phone.ready()` | Whether the phone is out, and whether the page has loaded. |
| `phone.send(data)` | A message for this page, as `SendNUIMessage`: 512 KiB at most. Those sent before the page has loaded wait for it in their order, 64 of them and 1 MiB at most: then `false` and `queue full`. Also `no page`, `too large` and `expected JSON data`. |
| `phone.camera()`, `phone.camera_open()` | Opens the camera of the game in the place of the page, and whether it is open. The page comes back when the player leaves the camera, and has heard no `phoneclose`. `true`, or `false` and the reasons of `phone.open`, or `in a vehicle`: the game locks its camera for whoever sits in one, at the wheel or not. `phone.photo` of your page takes what the player sees instead, in a vehicle too. |
| `phone.app(name, path[, icon])` | An icon of this resource on the home screen of the game, beside those of the game: chosen, it opens this page on the phone. `name` is for your scripts alone: 1 to 32 letters, digits, `_` or `-`. The game writes no word under it. `icon` is one of `ai`, `camera`, `contacts`, `crypto`, `dating`, `default`, `fitness`, `gallery`, `group`, `map`, `news`, `notifications`, `payment`, `hangup`, `property`, `settings`, `taxi`, `weather`, or the 16 digits of a picture of `sdk/artwork.csv`. 14 icons at most for all the resources together. `phone.app(name, nil)` takes it back, as the end of the resource does. `true`, or `false` and `unsupported`, `bad name`, `no such page`, `no such icon` or `too many`. |
| `phone.app_open()` | The name of the icon of this resource whose page is on the phone, `nil` for none. The page goes with the phone, or when the player goes back to the home screen: Backspace, Escape or B, unless the page calls `preventDefault()`. |

```lua
-- client.luau
RegisterNUICallback("call", function(data, reply) reply({ok = net.emit("taxi:call", data.place)}) end)
net.on("taxi:comes", function(minutes)
    phone.send({minutes = minutes})     -- the page hears it, in the hand or away
end)
if phone then
    phone.page("ui/phone.html")
    -- Not at the top of the file: the game has said nothing of its phone yet, and the answer is "not_ready".
    register_command("taxi", function() phone.open() end)
end
```

```html
<!-- ui/phone.html, listed in the assets of kiwi6.play.json beside the ordinary page -->
<button id="call">Call a taxi</button>
<p id="told"></p>
<script>
  document.getElementById("call").onclick = () =>
    fetch("https://" + GetParentResourceName() + "/call", {method: "POST", body: JSON.stringify({place: "here"})});
  addEventListener("message", ({data}) => {
    document.getElementById("told").textContent = data.minutes + " minutes";
  });
</script>
```

The page is a document of its own, beside the ordinary page of the resource, which goes on living.

* It measures 512 by 1024 CSS pixels, seen at about two thirds of that size: write large. What it leaves
  transparent shows the screen of the game under it. It is one document, without frames. Cut a decoration
  that runs off the screen with `overflow: clip`: behind `hidden`, the arrows would still scroll to it.
* `fetch` and `GetParentResourceName()` are those of the ordinary page, and reach the same callbacks. An
  answer has 512 KiB at most too: a longer one comes as `null`.
* `phoneopen` and `phoneclose` come on `window`. The page stays loaded while the phone is away: it hears
  `phone.send` and may play its sounds, but nobody sees it. Tell the player from the ordinary page.
* The arrows of the keyboard and of the pad come as `ArrowUp` and the like, Enter and A as `Enter`, X as
  `ContextMenu`, the shoulder buttons as `PageUp` and `PageDown`. An arrow that the page does not
  answer moves the focus to the nearest element that way, and scrolls: ordinary buttons need nothing.
* Backspace, Escape and B come as `Escape`. Unless the page calls `preventDefault()`, the phone is put away.
* The mouse moves a pointer on the phone, and clicks and scrolls there. The right button held gives the
  mouse back to the view of the game. The right stick of the pad moves the same pointer, and A then clicks.
* A text field with the focus has the whole keyboard, and the character stops. Enter confirms, Escape
  leaves the field. A pad alone writes no text.
* No window of the browser opens over the game: a `select` goes to its next choice, a date is typed, and
  there is no picker for a colour or a file, and no title beside an element.
* Outside a field the player walks and drives with the phone in the hand. Fire, aim, the weapon wheel and
  jumps wait until the phone is away.

The phone goes away by itself when the player falls, dies, is held or cuffed, opens the menu or the map,
watches somebody or leaves the game for another window, and when the resource stops. A page that falls is
started once more; when it falls again within a minute the phone is the one of the game, and the log says
so. A page that works on without a sign for about ten seconds is ended, in the pocket too, and counts as one
that fell; the third time, the phone is the one of the game however long that took. The players nearby see
the phone in the hand: a server turns that off with `shown = false` in its `[phone]` table.

A script that uses the up arrow for something else, with `input.hide_pad("up", true)`, keeps it from the
player alone: `phone.open()` still takes the phone out, and it goes away as usual.

`phone.page` needs the page view of the game client on Windows. Elsewhere, and without it, the answer is
`false` and `unsupported`: keep a way to the same things in the ordinary page. The example
[phone](systems/phone.md) is a whole resource: messages between players, the camera, and the ordinary
page that tells of a message.

A phone asked for right after the character changed comes out by itself, within six seconds: `phone.open()`
and `phone.camera()` answer `true` as soon as the game takes the new body, instead of a reason that passes.

The wallpaper of the game cannot be changed by a server: the game keeps the picture it has made, and takes
another one only from a file that a mod loads as the game starts, never from what a server sends. A page has
the whole screen instead. The example [phone-home](systems/phone-home.md) is ready to copy: a home
screen with a wallpaper that each player chooses and the server keeps, icons, their screens, and an icon that
lends the phone back to the game
until it is put away. Your own pictures go in `ui/`, their names in `WALLPAPERS` of `server.luau`, and the files
in `resource.toml` and `kiwi6.play.json`. `WHOLE = false` in `client.luau` makes it one icon of the phone of the game.

## The first arrival

| Function | Effect |
| --- | --- |
| `teleport.to(x, y, z[, land[, heading]])` | Places the player, once. `land` puts it on the ground under that place, and `heading`, -360 to 360 degrees, turns it. `true, "requested"`, or `false` and `server move required`, `destination`, `heading` or `queue full`. An arrival that failed may be asked for once more: see below. |
| `teleport.player(id)` | The same to the place of another player in sight, by its id or by `"#12"`. `unknown player` when it is not in sight. |
| `teleport.status()` | `idle`, `pending`, `confirmed`, `failed`, or `legacy` when an older client cannot confirm it. `nil` for every other resource. |
| `teleport.busy()`, `teleport.shown()` | Whether the client moves the player now, and whether the world is on the screen again. |
| `teleport.arrival()` | How the player comes into the world, in every resource: `saving` while the game writes its save, `loading` until the player plays at the place of its arrival, then `ready` for the rest of the session. `arrival_changed` comes at each change. The server reads the same with `players.arrival(id)`. |

The game has nine seconds to make an arrival. The time that it stands still does not count: a picture that lasts more
than two seconds, on a PC that loads slowly, gives its time back, up to a minute in all, and the loading picture stays
as long. An arrival that ends all the same is `failed`. When the player stands where he stood before it, because he was
not moved yet or because the game found no ground at the place and brought him back, the resource may ask once more in
the session: for the same place, whose ground may have come since, or for another. An older client says `failed` at once
to that second one when he had been moved. One that made it is never made twice.

The pages of a resource are drawn over the loading picture of the game, so that a server can show a loading page
of its own. A page that only shows the state of the world, such as the health or the money, hides itself with one line
of style: while that picture is there the client writes `data-kiwi6-loading` on its `<html>`. It also sends the
event `kiwi6-loading`, with `detail.shown`. A client that does not do it writes nothing, and the page stays as it was.

```html
<style>:root[data-kiwi6-loading] .hud { visibility: hidden }</style>
```

The next moves belong to the server: see `players.expectArrival` and the orders of
[Customising](CUSTOMISING.md#orders).

## Functions on trial

Some functions are not ready for everybody: the game does not do yet what they promise, or too few
sessions have tried them. This version offers them only when the game starts with the environment
variable `KIWI6_TRIALS`, a list of names separated by commas, such as `KIWI6_TRIALS=scale,notice`.
Everywhere else a script finds what the last column says: write your resource so that it stays useful
without them.

| Name | What it opens | What the game does with it today | Without it |
| --- | --- | --- | --- |
| `scale` | The `scale` of a mark | It takes the size, and draws the mark as before | `map.markScale` is `false`, and the size stays the one of the game |
| `edge` | The `edge = false` of a mark | One session tried it on a `grid`: the game keeps its pin at the edge whatever it is told, so it is a dot now. No session has tried the dot yet | `map.markEdge` is `false`, and the mark stays at the edge of the small map as every other |
| `notice` | The tip and the toast of `ui.game_notice` in the box of the game | The tip darkens the whole screen and hides the map. The toast goes after a second, whatever time is asked | KIWI6 draws them |
| `snow` | `world.set_snow` of the server, which needs the variable too | It holds the level, and whitens nothing: its files have no snow. KIWI6 draws flakes that fall around the player, none under a roof | The function is not there |
| `aimplain`, `aimlead`, `aimstate`, `aimarm`, `aimbend`, `aimkeep`, `aimturn`, `aimcarry`, `aimquick` | The ways to show a player who walks as he aims, to compare them | Three sessions compared all but `aimbend` and `aimkeep`: the figures are there | His copy is where he is, and its weapon turns with his, as with `aimturn` |
| `place-before`, `place-now`, `place-calm` | The ways to place the other players, to compare them | No session has compared them yet | They are where they are now, as with `place-now` |
| `crouchforce`, `crouchtask` | Two ways to have the copy of a player who goes crouched go crouched too, to compare them | One session showed that both have it low: the first half a second after it sets off, the second a second and a half later after a stop | It goes crouched, as with `crouchforce` |
| `crouch-off` | The other players as they were shown before, to compare: the copy of a player who goes crouched goes upright, after him | It worked, a metre behind | It goes crouched, where he is |
| `sight-off` | Where the others see the bullets of this player go, as before, to compare: to a point far along the way of his camera | It worked, a hand or two beside what he hits near him | They go to what is under the cross of his screen |
| `falls-off`, `climbs-off`, `legs-off` | The other players as they were shown before, to compare: the copy does not fall or climb, or the game walks it after its player | It worked, less well | The copy falls and climbs with its player, and is where he is as he walks, runs and jumps |
| `ladder-off` | The other players as they were shown before, to compare: the copy of a player who is on a ladder is not on it | It stayed at the foot of the ladder, then was put on top at once, and fell | The copy is on the ladder with him, as high as he is |
| `blows-off` | The blows hand to hand as they were shown before, to compare: the body of a player who strikes stays still, and nobody is told of a blow | It shows nothing, as before | The blows of a player are seen by the others, and a body starts under the ones it takes |
| `blows-stay` | The blows hand to hand as they were shown before, to compare: the body of a player who strikes stays where its movement leaves it | It worked, less well: the body of one who strikes as he runs stayed behind him, then came back at once | The body is where he is during the whole blow |
| `start-whole`, `start-beside`, `start-none` | One way for every start of one who is struck, to compare them: with all of his body, over what it does, or not at all. Several take turns, one for each blow that the player takes | One session compared them: the first two hold the body as the game does, and the second shows little of it | One who stands makes it with all of his body, and anybody else over what he does |
| `raises-off` | The other players as they were shown before, to compare: the copy of a player that a hit of this game finishes, by chance or in the head, is made again | It worked, less well: another body takes its place, and is not there for a moment | It is raised where it is in the same picture, with its weapon in its hand |
| `passes` | A door or an empty vehicle that stops the copy of a player here, and does not stop him, lets the copy through for that moment | No session has tried it yet | The copy waits before it, then is put past it at once |
| `swims-off` | The other players as they were shown before, to compare: the game swims the copy of a player who swims after him | It worked, half a metre behind | The copy is where he is at each picture, as when he walks |
| `hands-off` | The other players as they were shown before, to compare: the legs of the copy of a player go by his speed alone, and not by what his hands say | It worked, a moment later | The legs of the copy set off, turn and stop when his hands say so. One that aims as it walks stands as soon as they are at rest |
| `still-off` | The copies as they were before, to compare: one that stands scratches its neck, stretches and looks around by itself | It worked, and showed what no player did | It does not |
| `still-base`, `still-gestures` | Also the pose under the small movements of a copy, or what its hands do by themselves | No session has compared them yet | Only the small movements are taken away |
| `gaze` | The head of a copy turns to where its player looks by its bone, as before, to compare | It works, but each order that turns a head holds the picture for about ten milliseconds | The game turns the head |
| `gaze-off` | The head of a copy as it was before, to compare: it keeps the pose of the game | It worked, and nobody saw where the others look | It turns to where its player looks |
| `lowaim-off` | The other players as they were shown before, to compare: the copy of a player who aims crouched stands to aim | It worked, its head half a metre over where he has his | The copy stays low, with its weapon up |
| `aimsure-off` | The other players as they were shown before, to compare: nobody looks whether the weapon of a copy that aims is up | It worked, less well: a weapon that the game let down could hang for seconds | The copy is told to aim again once its weapon is down |
| `doors-off` | The other players as they were shown before, to compare: a copy does not get into a vehicle by its door, nor out of it when its player does | It worked, seconds late | The copy opens the door and gets in when its player does, and gets out with him |
| `every-frame-off` | The other players as they were shown before, to compare: the mod has no turn of its own in the pictures where the game gives none | It worked, less well: they stand still for one picture in seven, then jump | The mod has a turn in each picture |
| `streets-off` | The streets as they were before, to compare: nobody and nothing is taken out of the streets that a server has calm | It worked, less well: what was there already stays until the game takes it away | The streets are as calm as the server says, what nobody sees first |
| `shared-streets-off` | The streets as they were before, to compare: this game has parked cars, people and traffic of its own | It worked: two players side by side see other people | A part of them is the same for players who are near each other |
| `goround` | A character of `peds.place` that `peds.go` sends somewhere goes round what is in its way, along the paths of the game | No session has tried it yet | It goes straight on |
| `knees-off` | One who is on his knees with a tool of the game in his hand, as he was shown before, to compare: `anim.scenario()` ends what he does at once | It worked, less well: his hips go up half a metre in one picture, his own and those of his copy | He gets up from there by the quick way out of the game, and so does his copy. The tool is out of sight at once. One who is not up within two seconds is cut short as before |
| `downed` | `ped_killed` of the server also tells a body that the game keeps on the ground without calling it dead, once it has lain there for twenty seconds | No session has tried it yet | It is told when the game calls that body dead, if it ever does |
| `draws` | An armed character of the server takes its weapon in its hand by itself, once it fights | No session has tried it yet. One with its weapon put in its hand was in the fight, and never came nor fired | Its weapon is in its hand as soon as it is there |
| `bootlock` | With `car.block_boot`, the game itself keeps the boot of the car near the player locked too | No session has tried it yet | The keys that open a boot do nothing there, and that is all |
| `leaving` | The body of another player has five seconds to get out of a vehicle by its door, and its player may be ten metres away meanwhile | To be compared: some bodies are taken out at once instead of opening their door | It has two and a half seconds, and its player six metres |
| `trailer` | The trailer behind the vehicle of a driver is seen by the others | No session has tried it yet | They see the vehicle alone |
| `tow` | A vehicle of the server that `car_tow` hangs on another one is seen there. With the variable, the game says `vehicle-tow-v1` | No session has tried it yet | `car_tow` answers `unsupported` |
| `wear` | A vehicle of the server that `car_tune` makes worse than its own: less power, less speed, other brakes. With the variable, the game says `vehicle-wear-v1` | No session has tried it yet | `car_tune` answers `true, "unsupported"`, and the vehicle runs as it was made |
| `pull` | The steering of such a vehicle pulls to one side. With the variable, the game says `vehicle-pull-v1` | No session has tried it yet | The same, and it runs straight |
| `tyre` | A tyre that `car_mend` puts right is mended alone | No session has tried it yet | The game repairs the whole vehicle, and the rest breaks again at once |
| `adopt` | A vehicle of the streets by the player becomes one of the server with `car_adopt`. With the variable, the game says `vehicle-adopt-v1` | No session has tried it yet | `car_adopt` answers `unsupported` |
| `stamina` | The breath of the player goes and comes back as `players.setStamina` of the server says. With the variable, the game says `player-stamina-v1` | No session has tried it yet | `players.setStamina` answers `false, "unsupported"`, and the player tires as before |
| `load` | The objects that `props.load` of the server puts on a vehicle are seen there. With the variable, the game says `vehicle-load-v1` | No session has tried it yet | `props.load` answers `unsupported` |
| `parts-off` | The weapons without their [real parts](#parts-of-the-weapons), as before. It is for a server too: `weapons.addPart` takes no `piece` there | It worked: every weapon has its own parts alone | A sight, a magazine or the end of the barrel that the server puts on a weapon goes on it, for its player and in the games of the others, where no session has shown it yet |
| `carry` | Both arms of a character come up for what `props.attach` of the server puts in `"both_hands"`. With the variable, the game says `props-both-hands-v1` | No session has tried it yet: neither the gesture nor the place of the hands was seen | `props.attach` answers `unsupported` for `"both_hands"`, and the object that another player carries is before his chest with his arms down |
| `areas` | The areas that `area.set` of the server colours are on the maps of the game, each a disc with a point at its middle that has its name. With the variable, the game says `map-areas-v1`. `KIWI6_AREA_STYLE` names another style of the game for the disc | No session has tried it yet: the game may draw nothing in the style of the disc | None is drawn |
| `far` | `players.observe` of the server shows a moderator a player who is anywhere in the city: the camera goes there under a black picture, and the world is loaded around that player. The client then says that its game goes far, and the server leaves it longer | No session has tried it yet. The camera that flies already loads the city around itself | Such a player is refused with `distant` |
| `calm` | The copy of a player who tries one body after the other keeps the one it has until he has settled: one second, then two, four and eight, and twenty at most when he does not stop. The first change is seen at once, and so is the next one after half a minute | No session has tried it yet | Each body he tries is made in the game of everybody around him, at once |
| `reach` | Hits on the other players up to 500 m, instead of 300 m, on a server of KIWI6 | No session has tried it yet: the game may have no ground there for the character of the other player, and then no hit. A server that blocks `damage` in its `[protection]` stops them past 340 m (`hit_far`) | A shot from further than 300 m takes nothing |

The variable is for tests: do not ask your players to set it. The table is no promise either: a later
version may offer one of them to everybody, change it or drop it.


## How many kinds of firearm

A player gets thirty kinds of firearm at most, from the moment the world is loaded on the way into a server until
it is loaded again on the way out. The next new kind is refused, and the game is not asked for it: `too many types`
for `weapon.give_async`, and a `refused` receipt with the `reason` `too_many_types` for `arm`. The game keeps
something of every kind its player was given in a reserve of 1,600 places, and lets go of none while the world
stands. 1,343 of them are taken before the first weapon, a kind takes up to 8 and the first one up to 17: thirty
fit whatever they take, and a full reserve stops the game.

- A kind counts once, when it is given or when the player is found to carry it, as one picked up in the street. The
  same one again is never refused, not even after it was taken away.
- Blades, tools, grenades and balls do not count, nor does any weapon in the hands of somebody else.
- What the player carried before a change of body comes with it, whatever the count.
- A connection that comes back to a world that still stands goes on with its count.
- A resource with more kinds to offer, such as a shooting range, keeps to thirty for each visit of a player.


## The pad of the player

`input.pad()` tells a script what the player holds, without a guess from the way the character moves:

| Field | What it says |
| --- | --- |
| `there` | The game has a pad. The launcher makes one of the keys and the mouse, so this alone says little. |
| `used` | The player used a pad last, not the keyboard nor the mouse: a button, or a stick half its way, a second at least after the last key or move of the mouse. |
| `kind` | `"xbox"`, `"playstation"`, `"other"`, or `"unknown"` for one that the launcher alone reads. |
| `down` | The buttons that are held: `pad.down.a` is `true` or `nil`. `up`, `down`, `left`, `right`, `a`, `b`, `x`, `y`, `lb`, `rb`, `ls`, `rs`, `lt`, `rt`, `menu`, `view`. |
| `lx`, `ly`, `rx`, `ry` | The sticks from -1 to 1, right and up above zero, 0 near the middle. |
| `lt`, `rt` | The triggers from 0 to 1. |

```lua
local pad = input.pad()
local shown = if pad and pad.used then "A" else "E"
```

While the player uses the keyboard, and while a page or a menu has the input, `down` is empty and the numbers are 0.
A page reads a pad with the functions of the browser only while it has the focus and once a button was pressed: a pad
that a page sees and that `input.pad()` does not call used is most often the one the launcher makes. Somebody who
walks with the stick presses no button: ask `used`, not `input.pad_pressed`, whether the pad works.


## The searchlight of a car

The searchlight is a round light on the place it is turned to: the one of this car, and those of the eight nearest.
The server takes a point from a driver alone, 150 m from the car at most. The light slides from one point to the
next. The beam is not seen in the air, and the light has no shadow.

```lua
-- A key of the patrol cars: the searchlight follows the eyes of the driver, then goes out.
local PATROL = { ["bf0a70c52349c98f"] = true }   -- the models of car.model()
register_command("searchlight", function()
    if not car.spotlight then return end
    if not PATROL[string.lower(car.model() or "")] then return ui.notify("This car has no searchlight.") end
    local done, why = car.spotlight(car.spotlight_held() == nil)
    if not done then ui.notify("No searchlight: " .. why) end
end)
```
