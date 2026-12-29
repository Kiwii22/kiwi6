# Scripting the world

Doors, furniture, houses, characters, animals, names, the camera, clothes, photos, vehicles, lights, counters, a
passenger on a shoulder: this page shows what a resource does with the world around the players, with one short
example for each.
[Scripting for kiwi6](SCRIPTING.md) comes first. It explains what a pack is, how events travel and what
the server must allow.

* **Server** marks the code of `server.luau`. Its functions, bounds and refusals are in
  [the script API](SCRIPT-API.md).
* **Pack** marks the client code of a resource whose client files begin with `kiwi6.play.json`. Its
  functions are in [the client API](CLIENT-API.md).
* A model is 16 hexadecimal digits, a line of `sdk/models.csv` in the server package. The ones of
  this page are only examples.
* A player may have an older client, or a game that lacks a function. A pack then finds no function, or
  hears `unsupported`. The examples test for it.

**On this page:** [Doors](#doors) · [Objects that everyone sees](#objects-that-everyone-sees) ·
[A place chosen by the player](#a-place-chosen-by-the-player) ·
[Scenery taken away](#scenery-taken-away) · [Another style for a house](#another-style-for-a-house) ·
[Furniture in a private room](#furniture-in-a-private-room) ·
[Characters for one player](#characters-for-one-player) ·
[Animals for one player](#animals-for-one-player) ·
[Characters that everybody sees](#characters-that-everybody-sees) ·
[Choosing by looking](#choosing-by-looking) ·
[Names over the heads](#names-over-the-heads) · [The camera](#the-camera) ·
[Clothes tried on, looks kept](#clothes-tried-on-looks-kept) · [Photos](#photos) ·
[A page on the phone](#a-page-on-the-phone) · [One radio in a car](#one-radio-in-a-car) ·
[A vehicle of the server](#a-vehicle-of-the-server) ·
[The care of a vehicle](#the-care-of-a-vehicle) · [Down, carried, led](#down-carried-led) ·
[A gesture of two players](#a-gesture-of-two-players) · [A gesture at home](#a-gesture-at-home) ·
[Something in the hand](#something-in-the-hand) · [Parts for a weapon](#parts-for-a-weapon) ·
[A vest](#a-vest) · [Counters of the shops](#counters-of-the-shops) ·
[Lights and fireworks](#lights-and-fireworks)

## Doors

Every door of the map has a number, the same for all the players. A pack finds it, and the server locks
the door, gives its keys or keeps it open.

```lua
-- Pack: /door tells the server which door the player stands at.
register_command("door", function()
    if not (world and world.doors) then return end   -- an older client
    CreateThread(function()
        local near, looked = world.doors(3)
        while not looked do                          -- the game takes a moment to look
            Wait(200)
            near, looked = world.doors(3)
        end
        if near[1] then net.emit("shop:door", near[1].id) end
    end)
end)
```

```lua
-- Server: the staff locks that door and has its key. It shuts five seconds after the last one through.
net.on("shop:door", function(player, data)
    local door = data.args[1]
    if type(door) ~= "string" or not players.allowed(player, "shop.keys") then return end
    local done, why = doors.lock(door, true, {close_after = 5})
    if done then done, why = doors.key(door, player, true) end
    chat.send(player, if done then "The door is locked. You have the key." else "Not done: " .. why)
end, {per_s = 1, burst = 3})
```

* A locked door lets out whoever is inside. Add `exit = false` for a cell.
* `doors.lock(door, false)` leaves it open to all, and `nil` gives it back to the game.
  `doors.open(door, 1)` keeps it wide open and `0` shut. `0.5` or `-0.5` holds it half open, one way or the other,
  the same for every player since 0.1.2.
* A key ends when its player leaves, and what a resource asked holds ten more seconds when it stops: time
  for a restart. Lock again as the resource starts, and give the keys again at `playerJoined`.
* `door_moved(player, door, open)` tells who opened or shut a door that a resource asked something of.
* A modified game walks through any door: the server checks what the door protects. [All of
  it](SCRIPT-API.md#doors).

## Objects that everyone sees

The server stands an object in the world. The players near it see it, and the action key beside it
tells the resource who pressed.

```lua
-- Server: /drop leaves a bag at the feet of the player. The first one who presses the key takes it.
local BAG = "0123456789ABCDEF"

registerCommand("drop", function(player)
    local x, y, z = players.position(player)
    if not x then return end
    local number, why = prop.place({
        model = BAG, x = x, y = y, z = z - 1,        -- the middle of a character is a metre up
        bucket = players.bucket(player),
        interact = "Take the bag",
        data = {from = players.name(player)},
    })
    if not number then chat.send(player, "Not now: " .. why) end
end)

on("prop_interact", function(player, number, data)
    if prop.remove(number) then                      -- false when somebody else was faster
        chat.send(player, "You took the bag of " .. data.from .. ".")
    end
end)
```

* `solid = true` blocks the way. `distance` says from how far the object shows, 80 m without it and
  200 at most. `data` stays on the server.
* `only = {12, 15}` shows the object to these players alone, 16 at most: the games of the others hear nothing of
  it. `prop.set(number, {only = false})` shows it to everybody.
* A resource places 4,096 objects and the server 8,192. A player sees the 128 nearest ones.
* The objects go with their resource. Write what must come back in [storage](SCRIPT-API.md#storage),
  and place it again at the start.
* A pack may show the words its own way, with `prop.near()`, `prop.prompt(false)` and `prop.use()`.
  [All of it](SCRIPT-API.md#objects-placed-in-the-world).

## A place chosen by the player

The player sees the object where they look, half transparent, before anybody else does.

```lua
-- Pack: /place shows a chair where the player looks. Enter places it, Backspace gives up.
local CHAIR = "0123456789ABCDEF"
local placing, shown = false, nil

local function stop()
    if shown then props.remove(shown) end
    placing, shown = false, nil
end

register_command("place", function()
    placing = props ~= nil and props.create ~= nil   -- not with an older client
end)

on("tick", function()
    if not placing then return end
    if input.pressed("backspace") then return stop() end
    local hit, box = props.aim(8), props.dimensions(CHAIR)
    if not hit or not box then return end            -- the game answers a picture later
    local at = {model = CHAIR, x = hit.x, y = hit.y, z = hit.z - box.min.z, rz = me().heading}
    if shown then props.update(shown, at) else shown = props.create(at) end
    if shown and input.pressed("enter") then
        net.emit("home:place", CHAIR, at.x, at.y, at.z, at.rz)
        stop()
    end
end)
```

```lua
-- Server: the chair stands there for everybody, once the server has checked the place.
local CHAIR = "0123456789ABCDEF"

net.on("home:place", function(player, data)
    local model, x, y, z, turn = table.unpack(data.args, 1, 5)
    if model ~= CHAIR or type(x) ~= "number" or type(y) ~= "number" or type(z) ~= "number" then return end
    local bucket = players.bucket(player)
    if not table.find(players.near(x, y, z, 10, bucket), player) then return end
    prop.place({model = CHAIR, x = x, y = y, z = z, heading = tonumber(turn) or 0, solid = true, bucket = bucket})
end, {per_s = 2, burst = 5})
```

* `props.aim(metres)` gives the point that the player looks at, up to 50 m away, and the object there.
  `props.ray` and `props.ground` look elsewhere.
* While a preview shows, the game leaves the wheel, the arrows, Shift, Enter and Backspace to the pack.
  `input.wheel()` reads the wheel: turn the object with it.
* A pack shows 32 previews at a time. [All of it](CLIENT-API.md#previews-objects-of-the-game-and-the-camera).

## Scenery taken away

A pack takes a piece of furniture of the game off the screen of its player. For everybody, the server keeps the
list and tells each game.

```lua
-- Pack: /clear asks for the thing that the player looks at, four metres away at most.
register_command("clear", function()
    if not (props and props.world_part) then return end
    CreateThread(function()
        local part, why = props.world_part(4)
        while why == "wait" do
            Wait(50)
            part, why = props.world_part(4)
        end
        if part then net.emit("home:clear", part.id, part.model, part.x, part.y, part.z) end
    end)
end)

-- The server checks whose house it is, keeps these values, and sends them to each player who comes near.
net.on("home:cleared", function(id, model, x, y, z)
    if world and world.hide then world.hide({id = id, model = model, x = x, y = y, z = z}) end
end)
net.on("home:back", function(id)
    if world and world.unhide then world.unhide(id) end
end)
```

Only furniture and small things go, 8 m at most: never a door, a wall, a floor, a vehicle or a person. The
number of a thing is the same for every player. All of them are back when the pack stops.

## Another style for a house

The game keeps what stands in a house in sets, each of them there or not. A pack asks for the ones it
wants.

```lua
-- Server: "style modern" in the console changes the house for everybody. "style" alone gives it back.
local OWN = {"5B21780B", "A9D5A0EC", "172BC75E"}     -- the sets that stand there in the game
local STYLES = {empty = {off = OWN}, modern = {on = {"BBD5C1CC"}, off = OWN}}
local style = nil

local function look()
    local sets = STYLES[style]
    -- A place in the middle of one of its rooms.
    local to = sets and {x = -777.2, y = 1471.9, z = 3.9, on = sets.on, off = sets.off}
    return {n = 1, args = {to or false}}
end

registerCommand("style", function(_, args)
    style = args[1]
    net.broadcast("home:style", look())
end, true)
net.on("home:ask", function(player) net.emit(player, "home:style", look()) end, {per_s = 1, burst = 3})
```

```lua
-- Pack: it asks when the player comes in, and hears of each change.
net.on("home:style", function(to)
    if world and world.interior then world.interior("home", to or nil) end
end)
on("resource_started", function() net.emit("home:ask") end)
```

**Some sets carry the walls, the floor and the ceiling, and kiwi6 cannot tell them from the furniture.** Name
one in `off` and they go. This release has no list of the sets of each house: try each one on a server of
your own, standing in the room, before your players see it.
[All of it](CLIENT-API.md#houses-furnished-otherwise).

## Furniture in a private room

A room of the server is an instance of its own: only the people inside see its furniture, and the server
remembers it. [Homes](systems/homes.md) does all of it, with the door, the visits and what is saved. A
resource of your own does it with four events, when `game.staff` names it, `game.mode` is `freeroam` and the
feature `homes` is open to the player.

```lua
-- Server: /room takes the player into a private room where they stand, and /sofa stands a sofa two metres away.
local SOFA = "A52ED91E43695916"                      -- one of the 64 pieces that a room takes
local rooms = {}

registerCommand("room", function(id)
    rooms[id] = nil
    players.setBucket(id, 4000 + id)                 -- an instance that no other resource uses
    for _ = 1, 10 do                                 -- until the game of the player is ready
        wait(1000)
        if rooms[id] or not net.emit(id, "staff:interior_offer_v1", resource.name) then return end
    end
end)

net.on("staff:interior_ready_v1", function(id, ready)
    if rooms[id] and rooms[id].round == ready.round then return end
    rooms[id] = {bucket = ready.bucket, round = ready.round, token = 0}
end, {per_s = 2, burst = 4})

registerCommand("sofa", function(id)
    local room = rooms[id]
    local x, y, z = players.position(id)
    if not room or not x then return end
    room.token += 1
    net.emit(id, "staff:interior_v1", {op = "set", bucket = room.bucket, round = room.round, token = room.token,
        slot = 1, model = SOFA, at = {x + 2, y, z, 90}, solid = false})
end)

net.on("staff:interior_receipt_v1", function(id, answer)
    if answer.status == "failed" then chat.send(id, "It cannot stand there.") end
end, {per_s = 12, burst = 36})
```

* An order goes to one person inside. Send the same ones to each of them, and to whoever comes in later.
* `token` goes up by one with each order to the same player. A new `round` ends the orders of the one before: send
  the room again. `display` comes with it: `native` for a player of kiwi6, another word for one of the
  [bridge](BRIDGE.md).
* `slot` goes from 1 to 16. `set` takes the place of what the slot had. `del`, with `bucket`, `round`, `token` and
  `slot` alone, takes one piece away. `clear`, without `slot`, takes them all, and its answer names the slot 0.
* `at` is a place of the world, 50 m from the player at most, and a heading from 0 to less than 360. A `solid` piece
  stops people: look at the space around it first.
* `model` is one of [the 64 pieces](#the-64-pieces) that a room takes.
* The answer is `placed`, `removed` or `failed`, within 8 seconds. An order that is badly written has none, and
  neither has a player of the bridge, who sees only the pieces that stop nobody.
* An answer says what the game shows, never that something was paid. The server takes the money first, by its own
  prices.

### The 64 pieces

| Kind | Keys |
|---|---|
| Sofas | for three `A2964834182D6419`, `A52ED91E43695916`, `A8D1B710CA87731C`, `AADEEE28528B2FEE`; another one `A7B64189D808A12A` |
| Chairs | armchairs `A02FF98C900F65E7`, `A29EB94F76612A44`; office `A1955522CD239128`, `AB4C9D044B9086C2`, `AF392975F3D852E5`; wooden `A2361EF7F2341488`, `AAB3E7984DE67492`; wicker `AC2A5F10E8DE2251`; ornate `A99782F37054729C`; modern `A0E3E37E8B6D8ECA`; canvas `ACF4F551840B057C`; camping `A604541FA89CA35B`; waiting room `AA152C8C2D7F9671` |
| Stools and benches | stools `A257FB11430CC973`, `A484059295670A71`, `A9A99C67C30D9AC7`, `AA2AA4CF67EDF162`; stool of a make-up table `AD45304FDB687CF6`; benches `A43416A077C5B0CB`, `A76DFAD311A4E481` |
| Tables | coffee `A663E6E98C4DF2C0`, `A680704198A42597`, `AC59919F3780B40A`, `ADF33FC45A4027E0`; dining `A6F01AF57BE98EC8`, `A81FAE09B61166E2`; console `AA7035FFCBC8862B`, `AF89D0B045319A79`; side `A56A25B0F0C266A1`; plastic `ACBC11B445EE49A5`; massage `AE7A7615736DEFFB`; mirror of a make-up table `AB6577C7B6AE546B` |
| Desks | office `A08E08BE3C00EA4C`, `AAC43A02DBE9BFBB`; plain `AFCAB434708F45DD` |
| Lamps | table, with liquid `A4447B8CAF641E7E`; table, as an urn `A4CE1CC90A026F9E`; floor `A591C5E459C4C93E` |
| Storage | shelves `A12FE2D1FA7440E8`, `A8485D4494529ADF`, `AECB64C41D38EE5A`; cupboard `A472C8D1295F0FB0`; filing cabinet `A419643796E7446F`; storage cabinet `AD99D089A754FB72` |
| Kitchen | fridge `AE3E9A3FFF82F498`; coffee machine `A1377DE878231F4E`; espresso cup `A869F0BB4FF30532` |
| Sound and picture | television `A19E723408A2E419`; turntables `A643A772D95BF920`, `A85A97B8642FC1D5`; desk phone `A8FDF57D9C40EC8C` |
| Small things | books `A1BC4C4CBEB67687`, `A53C52F71A5D9300`, `A68B0DA9C3BC7FB8`, `A73C475EEA042DFC`; cushion `A6559364D9C22689`; wall clock `A9C6098480FB826E`; cork board `AEA66C1B07F06009`; ceiling fan `AD260F34E303212A` |

## Characters for one player

The customer who waits on a pavement, the shopkeeper, the guard at your side: a pack stands them in the game of
its player alone. They walk around what is in the way, and ride with a player. Nothing hurts them, and they go
with the pack.

```lua
-- Pack: /guard brings a guard who goes with the player, on foot and in a vehicle. The same command sends him away.
local GUARD = "0123456789ABCDEF"                     -- a line people of sdk/models.csv
local hired = false

register_command("guard", function()
    if not peds then return end                      -- an older client
    hired = not hired
    if not hired then return peds.clear() end
    local self = me()
    local place = {x = self.pos.x + 1, y = self.pos.y, z = self.pos.z, heading = self.heading}
    place.model, place.friend = GUARD, true
    local done, why = peds.place({place})
    if not done then
        hired = false
        return ui.notify("Nobody comes: " .. why)
    end
    peds.ride(1, self.id)                            -- a seat in the same vehicle, each time there is one
    peds.chase(1, self.id)                           -- and the same way on foot
end)
```

* A pack has 16 characters, and all the packs 32 together. The list of `peds.place` takes the place of the one
  before: the same list again changes nothing, and what each of them was told since stays.
* The first number is the rank in that list. `peds.ride` takes any player, and a seat: never the wheel, and a real
  player always comes first. `peds.chase` has a speed and a distance.
* `peds.scenario_at(rank, scenario, place)` has one of them do a scenario of the game there, and
  `peds.act(rank, "stand")` ends what it does. `peds.states()` says who is in sight.
* Nobody else sees them, and the server knows nothing of them. One that everybody sees belongs to the server:
  [see below](#characters-that-everybody-sees).
* `peds.near(radius)` lists the people of the game around, and `peds.ignore_player(true)` has its guards and its
  police leave this player alone. [All of it](CLIENT-API.md#characters-for-one-player).

## Animals for one player

The same functions take the animals of the game: 112 lines of `sdk/models.csv`. A dog follows its master at their
pace, sits, lies down, eats or barks. Nobody else sees it, and nothing hurts it.

```lua
-- Pack: /dog brings a dog that goes with the player. Then /dog sit, /dog lie, /dog bark, /dog come and /dog home.
local DOG = "1CFE14F55D98CE23"                       -- a line animals of sdk/models.csv
local here = false

register_command("dog", function(_, words)
    if not peds or not peds.act then return end      -- an older client
    local self, order = me(), words[1] or "come"
    if order == "home" then
        here = false
        return peds.clear()
    end
    if not here then
        local at = self.pos
        here = peds.place({{x = at.x + 1, y = at.y, z = at.z, heading = self.heading, model = DOG}})
        if not here then return ui.notify("The dog cannot come.") end
    end
    if order == "come" then peds.chase(1, self.id) else peds.act(1, order) end
end)
```

* `peds.go` sends it to a place, `peds.look` has it watch somebody, `peds.meet` has it walk up to them and
  `peds.attack` has it threaten them. It hurts nobody: your server says what that costs.
* `peds.ride` takes it in a vehicle: in a seat for the kinds that the game seats, else standing on the bed of a truck.
* `peds.count_hits(1, true)` tells the hits of this player on it, with the event `ped_hit`. They are a claim: the
  server keeps the life of the dog.
* Not every kind has every gesture: `false` and `act` for one that has not. The game has no meow, and nobody rides
  a horse. [All of it](CLIENT-API.md#animals-for-one-player).

## Characters that everybody sees

The server puts guards, a fugitive, a client or an animal in the world. Every player around sees the same one at the
same place, and it can be hurt and killed: the server keeps its health.

```lua
-- Server: /guard puts a guard beside whoever types it, who keeps the others 15 m away. For a role with "command.guard".
local GUARD = "0123456789ABCDEF"                     -- a line people of sdk/models.csv
local RIFLE = 0x12345678                             -- a line of sdk/weapons.csv

registerCommand("guard", function(player)
    local x, y, z = players.position(player)
    if not x then return end
    local id, why = peds.create({
        model = GUARD, x = x + 2, y = y, z = z, bucket = players.bucket(player), weapon = RIFLE, health = 250,
    })
    if not id then return log.info("no guard: " .. why) end
    peds.guard(id, {radius = 15, except = {player}})
end, true)

on("pedKilled", function(id, killer)                 -- every resource hears of every character
    if killer then log.info(players.name(killer) .. " killed the character " .. id) end
end)
```

* The orders are `peds.stay`, `peds.go`, `peds.follow`, `peds.guard`, `peds.attack`, `peds.flee` and `peds.drive`.
  A new one takes the place of the one before, and `pedDone` tells that it came to its end.
* The server holds 256 of them, a resource 128. The game of a player near one moves it, 16 at most for each
  game: spread a crowd out, or several of them stand still. So do those that a paused game moves.
* With `harmless = true`, what it does takes nothing from the player: your resource counts the blows itself.
* With `falls = true`, a fall hurts it too: nothing up to about 4 metres, all of its health from about 12 metres on, a
  share in between. The event `pedFell` says how high it was and what is left.
* They go with the resource. [All of it](SCRIPT-API.md#guards-fugitives-and-other-characters).

## Choosing by looking

The player looks at another player, a vehicle or a thing from near enough. A label stands by it with the key, E, or
the right arrow of a controller, and the press reaches the pack as `target_selected`. With three people at a counter,
the label is on the one that is chosen and on no other. **The client only says what its player chose**: the server
looks again at who stands near whom, and decides.

```lua
-- server.luau
net.on("police:search", function(officer, said)
    local suspect = type(said) == "table" and type(said.args) == "table" and said.args[1]
    if type(suspect) ~= "number" then return end
    local metres = players.distance(officer, suspect)
    if not metres or metres > 4 then return end
    chat.send(suspect, players.name(officer) .. " searches you.")
end, {per_s = 2, burst = 4})
```

```lua
-- client.luau
if target then      -- not with an older client: keep a command for it
    target.add({id = "search", kind = "player", label = "Search", distance = 3, can_see = true})
    target.add({id = "trunk", kind = "car", label = "Open the trunk"})
end
on("target_selected", function(it)
    if it.id == "search" then net.emit("police:search", it.player) end
    if it.id == "trunk" and it.car then net.emit("police:trunk", it.car) end      -- none for a car of the game itself
end)
```

* `kind` is `player`, `car` or `model`, whatever has that `model`. `distance` goes from 1 to 10 m, 3 without it.
  `can_see` wants nothing between the two, and `aboard` serves a player who sits in a vehicle too.
* `it.car` is the entity id of the vehicle on the server. Several choices on one thing take turns with the
  wheel of the mouse, or with the left arrow of a controller.
* A pack has 16 of them, and all the packs 32 together. [All of it](CLIENT-API.md#choosing-by-looking).

## Names over the heads

`chat.set_tags(list)` writes the name that a player goes by on your server over its head, in place of the name of its
launcher. The voice and the health stay beside it. Each game shows what its own pack asked: the server says the names
to all of them.

```lua
-- server.luau: the operator, or a role with `command.rename`, says "rename 7 Eva Moreau". "rename 7" hides the name.
local names = {}

local function tell(player)
    local list = {}
    for id, name in names do table.insert(list, {id = id, text = name}) end
    net.emit(player, "names:all", {n = 1, args = {list}})
end
local function rename(id, name)
    names[id] = name
    for _, player in players.list() do tell(player) end
end

registerCommand("rename", function(_, args)
    local id = tonumber(args[1])
    if not id or not players.exists(id) then return end
    rename(id, table.concat(args, " ", 2))
end, true)
net.on("names:ask", tell, {per_s = 1, burst = 3})
on("playerLeft", function(id) rename(id, nil) end)      -- else the name would be back with this player
```

```lua
-- client.luau: it asks for the names when the player comes in, and hears of them again when one changes.
net.on("names:all", function(list)
    if chat and chat.set_tags then chat.set_tags(list) end      -- not with an older client
end)
on("resource_started", function() net.emit("names:ask") end)
```

* A list has 64 names at most: with more players than that, name those around each of them, as `players.near` tells
  them. A player who is not in the list keeps the name of its launcher.
* A name has 24 letters at most, of any alphabet, with `color = {r, g, b}` and `bold = true` if you like. An empty
  text hides the name, the number and the health.
* One name that is refused leaves the whole list out: when the players choose theirs, check it before you keep it.
  [All of it](CLIENT-API.md#names-over-the-heads).

## The camera

```lua
-- Pack: /window shows a shop window from the street for five seconds.
local WINDOW = {x = 120.5, y = -36, z = 5}

register_command("window", function()
    if not camera.set then return end                -- an older client
    CreateThread(function()
        for _ = 1, 10 do
            local ok = camera.set({x = WINDOW.x, y = WINDOW.y - 4, z = WINDOW.z + 1, look = WINDOW, fov = 45, ease = 800})
            if not ok then break end                 -- the game took the view back, or another pack has it
            Wait(500)
        end
        camera.clear(500)
    end)
end)
```

Say the view again while you want it: after three seconds of silence the player has theirs back. It stands 60 m from
the player at most. The game takes it back when the player dies, gets in a vehicle or opens the map.

## Clothes tried on, looks kept

For the pack of the resource that `game.staff` names. A piece is eight hexadecimal digits, a line of
`sdk/wearables.csv`.

```lua
-- Pack: /hat puts a hat on for ten seconds, over what the player wears, then gives the look back.
register_command("hat", function()
    if not skin.try then return end                  -- an older client
    local ok, why = skin.try("01234567")
    if not ok then return ui.notify("Not now: " .. why) end
    set_timeout(10000, function() skin.untry() end)
end)

-- A job: the clothes of the moment are kept under a name, and go on again at the end.
net.on("job:start", function(uniform)
    if skin.keep then skin.keep("own") end
    skin.outfit({items = uniform, only = true})
end)
net.on("job:stop", function()
    if skin.restore then skin.restore("own") end
end)
```

* `skin.tried()` says whether the piece is on, and why not. The other players see the look from before until
  `skin.keep_tried()`: call it once the server has taken the money.
* Eight looks are kept at most, until the resource stops or the player leaves. The server has the last word: it
  sends the look that must last. [Customising](CUSTOMISING.md#trying-clothes-on) has a whole shop.
* To show a whole body before the player wears it, stand it in front of them:
  [a fitting room](CLIENT-API.md#a-fitting-room) is ready to copy.

## Photos

A player takes a photo, keeps it on the server, and the resource says who else sees it. Both the photo and its
sending need a click of the player in the page of the resource, less than five seconds before.

```lua
-- Pack: the page has a button "take", then a button "keep" under the photo.
local function wait_for_photo()
    local stop
    stop = set_interval(100, function()
        local photo, why = phone.photo_poll()
        if photo == nil then return end              -- not yet
        stop()
        SendNUIMessage({photo = photo or nil, why = why})   -- the page shows <img src="...">
    end)
end

if phone and phone.photo then                        -- not with an older client
    RegisterNUICallback("take", function(_, reply)
        local ok, why = phone.photo()
        if ok then wait_for_photo() end
        reply({ok = ok, why = why})
    end)
    RegisterNUICallback("keep", function(id, reply)
        local ok, why = phone.photo_save(id)
        reply({ok = ok, why = why})
    end)
end
net.on("album:photo", function(src) SendNUIMessage({received = src}) end)
```

```lua
-- Server: everybody near the player who keeps a photo sees it too.
on("photo_saved", function(player, photo)
    local x, y, z = players.position(player)
    if not x then return end
    for _, other in players.near(x, y, z, 10, players.bucket(player)) do
        if photos.share(photo.id, other) then
            net.emit(other, "album:photo", {n = 1, args = {photos.src(photo.id)}})
        end
    end
end)
```

The photos of the camera of the phone come to `phone.photo_poll` too, while a script asks. The address of a
photo serves the players it is shared with and nobody else. [The
functions](SCRIPT-API.md#photos-of-the-phone), and [what your server
keeps](server/PHOTOS.md).

## A page on the phone

`phone.page("ui/phone.html")` shows a page of the resource on the whole screen of the phone that the character holds.
The up arrow of the keyboard or of a controller takes the phone out, as usual, and the others see it in the hand.

```lua
-- Pack: the page hears the messages, in the hand or away.
if phone and phone.page and phone.page("ui/phone.html") then
    net.on("mail:new", function(from, text) phone.send({from = from, text = text}) end)
end
```

The page measures 512 by 1024. The arrows, Enter and Escape reach it as keys, the mouse moves a pointer on it, and a
text field with the focus has the whole keyboard. Where the game cannot show it, `phone.page` answers `false` and
`unsupported`, and the phone stays the one of the game: keep a way to the same things in the ordinary page.
[The phone in the hand](CLIENT-API.md#the-phone-in-the-hand) has the functions, and the example
[phone](systems/phone.md) is a whole resource.

`phone.app("taxi", "ui/taxi.html", "taxi")` puts an icon beside those of the game instead, which opens that page.
[Phone home](systems/phone-home.md) is a home screen of your own, ready to copy.

## One radio in a car

All who sit in a vehicle hear the station of its driver, or of the passenger in the lowest seat while nobody
drives. No resource and no setting is needed. A pack that plays a station only tunes the driver:

```lua
-- Pack: the server chose a station for the taxi.
net.on("taxi:station", function(station)             -- eight hexadecimal digits, as car.radio() gives them
    if car.set_radio and me().seat == -1 then car.set_radio(station) end
end)
```

A passenger who turns the dial is back on the station of the driver within two seconds. The driver switches the radio
off and on for everybody; a passenger can switch it off for themselves alone, until they switch it on again or get
out. It follows the engine: a vehicle at rest is silent. [All of it](CLIENT-API.md#the-vehicle).

A server may have a station of its own: `car.add_station("neon", "Neon FM")` puts it on the radio, and the page of the
pack plays the files, at the same moment for all who sit in the vehicle. Add it when the pack starts: the game
takes one only behind the picture of an arrival or while the screen is black. The example
[Radio](systems/radio.md) does it: put your music in its folder, and its names in three files.

## A vehicle of the server

A resource puts a vehicle in the world and gives it to nobody: it stands there for every player around, and the first
one who gets in drives it.

```lua
-- Server: a taxi waits at the station. entities.create waits for the server, so call it from a task.
local taxi
spawn(function()
    local id, why = entities.create("vehicle", 0x2349C98F, -1205.4, 310.2, 14.6, {heading = 90})
    if not id then return log.warn("no taxi: " .. why) end
    taxi = id
    car_set_fuel(taxi, 0.8)                          -- a tank that empties as it is driven
    car_tune(taxi, {power = 1.1, top = 10})          -- for whoever takes the wheel
end)
on("resourceStop", function() if taxi then entities.remove(taxi) end end)
```

* The model is the number made of the last eight digits of its key in `sdk/models.csv`. Each game sets the
  vehicle down on the ground there, a motorcycle or a bicycle on its stand.
* The first game that draws it chooses its paint, its rims and its plate, and every player sees that one. A player with
  an older client may see another, until somebody drives it.
* `health` in the options says how worn it is, from 1,000, like new, down to 2, a wreck. A damaged vehicle looks
  damaged, and a wreck does not start until somebody repairs it. `entities.get(id).health` reads it.
* The players need the feature `vehicles` of the game rules to get in, and `car_lock(id, true)` keeps them
  out. The game of a player who comes by the [bridge](GATEWAY.md#what-crosses-between-the-games)
  is not told of the lock.
* Left behind, it stands there for three more minutes, the time that `abandoned_s` gives under `[cars]` in
  `server.toml`. One that nobody ever took stays until the resource removes it.
* `car_paint`, `car_props` and `car_fuel` work on it as on any vehicle of the server.
  [All of it](SCRIPT-API.md#vehicles-that-nobody-holds).

A vehicle that the order [`create`](CUSTOMISING.md) brings out for one player is another matter: the others see it
once it is driven. Until then, the resource that `game.staff` names may show it to them where it stands, closed and
still. The game of each player asks for it.

```lua
-- Server: brought[entity] = {player = 12, model = "0123456789ABCDEF", plate = "KIWI 6"}, until its first ride.
local brought = {}

local function offer(id) net.emit(id, "staff:parked_offer_v1", resource.name) end
on("playerJoined", offer)
on("playerBack", offer)
for _, id in players.list() do offer(id) end

net.on("staff:parked_query_v1", function(id, ask)
    local x, y, z = players.position(id)
    if not x then return end
    local told = 0
    for _, entity in entities.near(x, y, z, 75, "vehicle", ask.bucket) do
        local it = brought[entity]
        local car, owner = entities.get(entity), it and entities.get(players.entity(it.player) or 0)
        if car and owner and it.player ~= id and told < 4 then
            told += 1
            net.emit(id, "staff:parked_pose_v1", {bucket = ask.bucket, round = ask.round, handle = entity,
                net = car.net, owner = owner.net, model = it.model, at = {car.x, car.y, car.z, car.heading},
                solid = true, plate = it.plate})
        end
    end
end, {per_s = 1, burst = 3})
```

* A game asks every second and a half while a vehicle and a player are around it, and takes four answers at a time,
  512 bytes each. Without another answer, it shows the vehicle for three and a half seconds more.
* It shows it 75 m away at most, while the player it was brought out for is on foot, outside, and within 75 m of it.
* `model` is the whole key, and `plate` and `version` are those of the order `create`. Both may be left out.

## The care of a vehicle

A player on foot repairs the vehicle of the server beside them, or puts it back on its wheels, whoever brought it out.
The server checks that the player stands near enough and that nobody is at the wheel. For the pack of the resource
that `game.arrival` names.

```lua
-- Pack: /fix puts the nearest vehicle back on its wheels, then repairs it.
register_command("fix", function()
    local it = car.near and car.near()[1]            -- not with an older client
    if not it then return end
    if it.tipped then car.upright(it.id) end
    car.repair_async(it.id, function(done, why)
        ui.notify(if done then "Repaired." else "Not now: " .. why)
    end)
end)
```

```lua
-- Server: "repair 12" repairs the vehicle that player 12 sits in. A role with "command.repair" may type it.
registerCommand("repair", function(_, args)
    local id = tonumber(args[1]) or 0
    local car = players.car(id)
    if car and car_repair(car.object) then chat.send(id, "Your vehicle is like new.") end
end, true)
```

* The place of a vehicle is the last one that a driver gave it. One that was pushed since can answer `too far` to a
  player who stands beside it.
* A server that sells its repairs writes `player_repairs = false` under `[cars]` in `server.toml`. The packs then hear
  `denied`, and its resources call `car_repair(id)` and `car_upright(id)` once the player has paid.
* `car.lights({siren = 2})` holds the lights of an emergency vehicle without its sound, for everybody, while
  the player drives it. `1` adds the sound, `0` keeps both off, and `car.lights({})` gives the siren back to
  the driver.
* Some vehicles of the game, those of the police among them, wait for a key that nobody has. One that the server
  brought out loses that lock by itself, and `car.unlock_keys()` takes it off for the driver of any other.
  [All of it](CLIENT-API.md#the-vehicle).

## Down, carried, led

The server keeps a player on the ground and hangs one character on another. Every game shows it.

```lua
-- Server: /carry 12 takes a player who is down across the shoulders. The same command puts them down.
registerCommand("carry", function(medic, args)
    local patient = tonumber(args[1]) or 0
    if attached_to(patient) == medic then return detach_player(patient) end
    if not is_down(patient) or (players.distance(medic, patient) or 99) > 3 then return end
    local done, why = attach_player(patient, medic, {mode = "carry"})
    if not done then chat.send(medic, "Not now: " .. why) end
end)

-- /knock 12 keeps a player on the ground for ten seconds. A role with "command.knock" may type it.
registerCommand("knock", function(_, args)
    local id = tonumber(args[1]) or 0
    if down(id, true) then setTimeout(10000, function() down(id, false) end) end
end, true)
```

* `mode` is `escort`, at the side of the holder, `carry`, across the shoulders, or `custom` with a `bone`, an
  `offset` of 2 m at most and a `rotation`.
* With `{ragdoll = false}`, `down` leaves the pose to a pack, which plays it with `anim.play`.
* `player_attached(id, to, mode)` and `player_detached(id, to, reason)` tell the start and the end: `died`,
  `left`, `vehicle`, `zone`, `apart`, `stopped` or `detached`.
* All of it ends with the resource. [All of it](SCRIPT-API.md#characters-the-server-holds).

## A gesture of two players

One player hands something over and the other one takes it, at the same moment and in front of each other.
The server names the moment by its own clock: `net.clock()` reads the same milliseconds in every game. Each
game then plays the side of its own player with `pair.play`. Say it a second and a half ahead: the word has
to reach both games, and each of them first turns its player to the other one and stands them at the
distance of the gesture. It moves them by 1.5 metres at most, and never through a wall.

The character belongs to the resource that the server names: `sets game.arrival hands` for one that is called `hands`.

```lua
-- server.luau: "/give 2" hands something to player 2. The server looks where they both are.
registerCommand("give", function(from, args)
    local to = tonumber(args[1])
    local metres = to and to ~= from and players.distance(from, to)
    if not metres or metres > 3 then return chat.send(from, "Nobody is close enough.") end
    local at = net.clock() + 1500
    net.emit(from, "hands:meet", {n = 3, args = {1, to, at}})
    net.emit(to, "hands:meet", {n = 3, args = {2, from, at}})
end)
```

```lua
-- client.luau: its player gives, side 1, or takes, side 2.
net.on("hands:meet", function(side, other, at)
    if pair then pair.play("give", side, {with = other, at = at}) end      -- not with an older client
end)
```

* `give` is the only gesture so far: both hold out the right hand, and it does for a handshake as well.
  `anim.play` takes the same `at`, for any movement that several games begin together.
* What is given changes hands on the server, whatever the two games show.
  [All of it](CLIENT-API.md#two-players-in-one-gesture).

## A gesture at home

The player sleeps, takes a shower, watches television, opens a fridge, washes their hands or cooks, at the place that
the pack names. The players nearby see it, until the player walks.

```lua
-- Pack: /sleep has the player lie on the bed of the house, from 3 metres at most.
register_command("sleep", function()
    if not ped.home then return end                  -- an older client
    -- The top of the mattress, and where the player looks.
    local done, why = ped.home({gesture = "sleep", x = 12.4, y = -3.1, z = 40.75, heading = 90})
    if not done then ui.notify("Not here: " .. why) end
end)
```

* The gestures are `sleep`, `tv`, `shower`, `fridge`, `wash` and `cook`, each in three ways with `pick`.
* The player keeps their clothes on, and only the character moves: the door of the fridge, the water and the sound are
  for your pack.
* Your server says who sleeps in which bed, and what a night or a meal is worth. It belongs to the resource that
  `game.arrival` names. [All of it](CLIENT-API.md#at-home).

## Something in the hand

```lua
-- Server: /umbrella puts one in the right hand, for everybody to see, or takes it away.
local UMBRELLA = "0123456789ABCDEF"                  -- a line held or objects of sdk/models.csv
local held = {}

registerCommand("umbrella", function(player)
    if held[player] then
        props.detach(held[player])
        held[player] = nil
    else
        held[player] = props.attach(player, UMBRELLA, "right_hand", {0.05, 0, 0})
    end
end)
on("playerLeft", function(player) held[player] = nil end)
```

The bones have names: `head`, `neck`, `chest`, `pelvis`, `right_hand`, `left_hand`, `right_foot` and
`left_foot`. The place goes up to 0.5 m from the bone. `sdk/models.csv` has 1,532 lines `held`, the things that a hand
can take: phones, tools, food, glasses, bags, instruments. A player holds eight objects, a resource 1,024, and a game
shows the 16 nearest ones. When one does not show, `adapter.log` of the player says why.

## Parts for a weapon

A server has parts of its own for the weapons: an object that hangs on the weapon in the hand, a colour, or both.
Everybody sees them. They change the look, not the shots.

```lua
-- Server: a lamp that the players put on by themselves, and a gold finish that the staff gives with "/gold 12".
weapons.addPart("lamp", {
    label = "Lamp", slot = "rail", open = true,
    weapons = {"298d4e30"},                          -- lines of sdk/weapons.csv. Left out: any weapon
    model = "0123456789ABCDEF",                      -- a line objects or held of sdk/models.csv
    position = {x = 0.12, y = 0, z = -0.03},         -- in metres, half a metre at most along each axis
    rotation = {x = 0, y = 0, z = 90},
})
weapons.addPart("gold", {label = "Gold", slot = "finish", tint = "gold"})

registerCommand("gold", function(_, args)
    local done, why = players.fitWeapon(tonumber(args[1]) or 0, "298d4e30", "gold", true)
    if not done then log.info(why) end
end, true)
```

```lua
-- Pack: /lamp puts the lamp on the weapon in the hand, or takes it off.
register_command("lamp", function()
    for _, part in ipairs(weapon.parts and weapon.parts() or {}) do
        if part.name == "lamp" then
            return weapon.fit_async(weapon.current(), "lamp", not part.on, function(done, why)
                if not done then ui.notify("Not now: " .. why) end
            end)
        end
    end
end)
```

* One part stands in each `slot`: a new one takes the place of the other. A server offers 64, a weapon takes six.
* `weapons.tints(weapon)` names the colours that a weapon takes, such as `gold`, `wasabi-gloss` or `camo-12`: 62 of
  the 117 weapons take one. The colour comes with kiwi6 0.1.2 in the game of the player: an older client shows the
  weapon without it.
* A part can be a real one of the game: `weapons.addPart("zoom", {piece = "zoom-3x", open = true})` puts that scope on the
  weapon. `weapons.pieces(weapon)` names those that it takes: scopes, magazines and ends of the barrel. One takes the
  place of the part of the weapon, which comes back when it goes. An older client shows the weapon without it.
* The event `player_weapon_part` tells what a player put on or took off. Keep it with the weapon in your storage, and
  put it back at `playerJoined`: the parts end with the session.
* A weapon on the back or at the belt shows none. [All of it](SCRIPT-API.md#parts-of-the-weapons).

## A vest

The character puts a vest on, which the others see, and its points take the hurts before the health.

```lua
-- Server: /vest puts 100 points on whoever types it, with "command.vest" in their role. The usual vest holds 150.
registerCommand("vest", function(player)
    local worn, why = players.setArmour(player, 100)
    chat.send(player, if worn then "Your vest is on." else "No vest: " .. why)
end, true)
```

`players.armour(id)` and `armour.get()` of a pack read what is left. `nil` in place of the points takes the
vest off, and a vest without points goes by itself. The head is not protected.
[All of it](SCRIPT-API.md#armour).

## Counters of the shops

A pack says where the counters of the game are, hears when the player stands at one, and puts the shop of the game to
sleep there: your server sells instead, at its own price and from its own accounts.

```lua
-- Pack: two counters sell the water of the server.
if shops then                                        -- not with an older client
    shops.place({
        {id = "north", kind = "food", x = 12.5, y = -40.2, z = 5.1},
        {id = "south", kind = "food", x = 90.1, y = -310.4, z = 4.8},
    })
    on("shop_entered", function() ui.notify("Type /water for a bottle.") end)
    register_command("water", function()
        local counter = shops.near()
        if counter then net.emit("water:buy", counter.id) end
    end)
end
```

```lua
-- Server: it looks where the player stands, and takes its own price.
local COUNTERS, PRICE = {north = {12.5, -40.2}, south = {90.1, -310.4}}, 3

net.on("water:buy", function(player, said)
    local name = type(said) == "table" and type(said.args) == "table" and said.args[1]
    local counter = type(name) == "string" and COUNTERS[name]
    local x, y = players.position(player)
    if not counter or not x or (x - counter[1]) ^ 2 + (y - counter[2]) ^ 2 > 25 then return end
    local left = money.remove(player, "cash", PRICE, "water")
    chat.send(player, if left then "A bottle of water." else "Not enough cash.")
end, {per_s = 1, burst = 3})
```

* `shops.block(true)` keeps the shops of the game from serving a player at these counters. It belongs to the resource
  that `game.arrival` names, and answers `not_ready` until the server said its rights: ask again a moment later.
* `shops.sales(true)` tells what the game sold there all the same, and `inventory.watch` what the player carries.
  These are the word of one game, never a proof.
* The example [Counters](systems/counters.md) is the whole of it, with the goods in one file that both sides
  read. [All of it](CLIENT-API.md#counters-and-what-the-player-carries).

## Lights and fireworks

```lua
-- Server: a sign that everybody sees over the door of the club, and /show for the new year, for a role that may type it.
light.set("sign", {x = 120.5, y = -340, z = 28, colour = "#ff3060", intensity = 2, range = 12})

registerCommand("show", function()
    for shot = 1, 20 do
        world.firework({x = 100 + shot * 3, y = -300, z = 26, height = math.random(50, 120), colour = "#ffd040",
            fade = "#ffffff", shape = if shot % 2 == 0 then "willow" else "ball"})
        wait(700)
    end
end, true)
```

A light may be turned to a place, with `towards` and a `width`: it lights what it meets there. The 16 nearest ones are
drawn, without a shadow, up to 150 m. A firework is seen from a kilometre, and hurts nobody.
`light.set` of a pack is another thing: a lamp on the screen of one player. Both say why they refuse.
[All of it](SCRIPT-API.md#lights-and-fireworks).
