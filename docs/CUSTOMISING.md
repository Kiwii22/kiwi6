# Customising characters, vehicles and weapons from a server resource

A server dresses the characters of its players and gives, tunes and stores
their vehicles from one resource of its own. The resource decides everything:
what is on sale, the prices, where the shops are, what a player owns. The
game of each player carries out the orders and says what it did. This page
lists the orders, their limits and their answers, the catalogues of the server
package, and two complete shops: one for clothes and one for tuning.

![The order cycle: a server resource sends an order to the game of a player, the game carries it out and sends back a receipt that the resource checks](assets/customise-flow.png)

## In-game preview

The selected resource may request framing while its page holds exclusive input in
freeroam. Test `camera.has_preview()` on the client. A true result describes the
API. The adapter can decline or interrupt the view at any time.

Call `camera.preview("vehicle", objectId)` for the vehicle delivered to this
player, or `camera.preview("character", 0)` for the player's own character. Refresh
the request while the workshop stays open, for example every 280 ms. End it with
`camera.preview("off")` as soon as the user leaves. The request expires after
850 ms. Close the page and return its input normally. Do not send coordinates,
camera handles or local entity handles.

`camera.release()` does it all at once: it ends the view, takes the keys and the
cursor back from the page, and gives the game the keys, the typing and the pad
buttons that this resource held. True once asked.

The player must stand still outdoors with the workshop rights in force. A vehicle
must be unoccupied, stationary, in sight and 7 to 22 metres away. Travel, loss
of focus or an obstruction can end the view. Keep the ordinary menu usable
when that happens. A camera request is independent of payment and equipment
receipts. Check the actual parts with a new read before charging the player.

A player who sets `KIWI6_ADAPTER_PREVIEW=0` before starting the game keeps the
ordinary camera. A server may leave the calls out of its resource.

## Before you start

**One resource gives the orders.** Publish two variables in `server.toml`:

```toml
[[convar]]
name = "game.mode"
value = "freeroam"
scope = "published"

[[convar]]
name = "game.staff"
value = "shop"          # the folder name of your resource
scope = "published"
```

The game takes orders only in free roam, from the resource that `game.staff`
names. That resource needs client files that reach the players (one
`client_scripts` entry is enough): a player whose game does not hold the
files of the resource takes no order from it.

**The licences of the server.** The [rules file](HOSTING.md#game-rules) of the
server, the one that the variable `KIWI6_GAME_RULES` names, sets what each
player may use. Each feature is free
(`0`), turned off (`-1`) or a one-off licence for that many server credits,
bought with `/buy <feature> <price>`. A feature left out is free, except
`spawn`. Without a rules file, every feature but `spawn` is free.

| Feature | Bit | What it opens |
|---|---|---|
| `characters` | 1 | The look of the character: `dress`, and reading what the character wears. |
| `outfits` | 2 | Clothes and pieces: `dress` needs both `characters` and `outfits`. |
| `weapons` | 4 | Equipment. |
| `vehicles` | 8 | `create`: a vehicle for the player. |
| `parts` | 16 | The parts of `create` and `fit`. Without it a vehicle comes out as the game makes it. |
| `homes` | 32 | Home markers. |
| `garage` | 64 | The five garage places that each player has without any resource. |
| `spawn` | 128 | Bringing a stored vehicle back. |

The game of the player receives the bits of the features the player may use.
A shop that sells clothes needs `characters` and `outfits` left to the
players; a tuning shop needs `vehicles` and `parts`. Your resource still
checks who pays for what.

## Orders

The resource sends the event `staff:control` to one player, with one JSON
value that has an `op`, and hears the answer on `staff:receipt`.

| `op` | Fields | What the game does |
|---|---|---|
| `dress` | `token`, optional `model`, `variant`, `pieces`, `packs` and `only` | Gives the character of the player the look of that variant, then puts the pieces on. Without `model`, only the pieces go on the character as it is. With `only`, the pieces earlier looks put on and this one does not name come off. |
| `body` | `token`, `shape` | Gives the body of the player its shape: the fat and the muscle of its parts. |
| `create` | `token`, `entity`, `model`, `pos`, `heading`, optional `exact`, `parts`, `only`, `plate` and `version` | Brings a vehicle out for the player, fits the parts, reads the vehicle back. |
| `fit` | `token`, `entity`, `parts`, optional `only` | Fits parts on that vehicle and reads it back. |
| `read` | `token`, `entity` | Reads the parts of that vehicle. |
| `slots` | `token`, `parts` | Says the slot of each part named. No vehicle is needed. |
| `variants` | `token`, `model` | Says how many looks that model has: see [variants](#variants). |
| `look` | `token` | Reads what the character of the player wears now. |
| `remove` | `token`, `entity` | Takes the vehicle away when nobody sits in it. |
| `travel` | `token`, `pos`, `ground`, optional `heading` and `on_foot` | Brings the player to a place. With `ground` true the player lands on the ground under it. `heading`, in degrees, is where the player faces once there. `on_foot` says what becomes of the vehicle of the player: see [travel](#travel). |
| `protect` | `token`, `seconds` | The player takes no harm for that long, 300 seconds at most. 0 ends it. |
| `arm` | `token`, `weapon`, optional `equip` and `ammo` | Gives the player a weapon, or keeps the one the player has, and reads it back. |
| `kit` | `token`, `weapon`, `ammo` | Raises the stock of a weapon the player has, and reads it back. |
| `arms` | `token` | Reads the weapons the player carries. |
| `inspect` | `token`, `weapon` | Reads one weapon the player carries. |

### Fields

| Field | Value |
|---|---|
| `token` | A whole number from 1 to 4 294 967 295. The receipt repeats it. |
| `model` | 16 hexadecimal digits, in either case, not all zero. For `dress` and `variants`, a `people` key of `models.csv`, which a `dress` of pieces alone may leave out; for `create`, a `vehicles` key or a `trailers` key; a boat, an aircraft and a `trailers` key only with `exact`. |
| `variant` | 0 to 127: one of the looks of the model, which [variants](#variants) counts. Left out, the character keeps the look it has. |
| `pieces` | Up to 32 piece identifiers, 8 hexadecimal digits each, each named once: pieces of `wearables.csv`, or pieces of the work kits of the game (see `packs`). |
| `packs` | For `dress`: an object that gives the pack of a piece of `pieces`, `{"8980ee81": "88b2d58c"}`, 8 hexadecimal digits each. The client knows the packs of the work clothes it lists, and the ones of the pieces of `wearables.csv` that show holes in the default one: name one only to have a piece in yet another pack. A piece that is on already changes to the pack its order names, and keeps the one it has when none is named: `44e21c90` is the default one. An older client leaves it as it is. |
| `shape` | For `body`: an object of values from -1 to 1, `{"belly_fat": 0.3, "neck_muscle": -1}`. See [body](#body). |
| `entity` | The id the server gave the vehicle with `entities.create`, not 0. Later orders name the vehicle by it. |
| `pos` | Three numbers in metres: east and north within 16 000, height from -500 to 2 500. |
| `heading` | Degrees, from -360 to 360. |
| `on_foot` | For `travel`. `true`: the player gets out of the vehicle first, and it stays where it is. `false`: a driver takes the vehicle along, as without the field, and the receipt comes at the end of the travel. |
| `exact` | `true`: the vehicle comes out at `pos`, turned to `heading`. Left out: the game finds room near the player. |
| `parts` | Up to 320 part identifiers, 8 hexadecimal digits each, each named once. Not empty for `fit` and `slots`. |
| `only` | `true`: for `create` and `fit`, the vehicle keeps the parts named and no other. For `dress`, see below. |
| `plate` | 1 to 8 of `A` to `Z`, `0` to `9` and spaces, not spaces only. For `create` without `version`. |
| `version` | 8 hexadecimal digits, in either case, not all zero: a version of the model, such as a patrol car. For `create`. |
| `weapon` | 8 hexadecimal digits, in either case, not all zero: an `id` of `weapons.csv`. |
| `equip` | `true`: the weapon ends in the hand of the player. |
| `ammo` | 1 to 9 999: the least number of rounds the weapon holds after the order, as far as the player can carry them. |

An order is 4 096 bytes at most. The client refuses an order with a field this
page does not list, a value out of these bounds, or a flag written as anything
but `true` or `false`: its receipt says `refused` with the reason `invalid`.
An order without a token gets no receipt, so check the shape before you send.
Leave out a list that would be empty.

### Receipts

A receipt holds `token` and `status`, and when the status is `ok`:

| Order | List | What it holds |
|---|---|---|
| `dress`, `look` | `worn` | Every piece the game says the character wears now. |
| `create`, `fit`, `read` | `parts` | Every part the game says the vehicle has, factory equipment included, and `"cut": true` when there are more than 320. |
| `slots` | `slots` | The slot of each part named, in the same order: `00000000` for an identifier the game does not know as a part. |
| `variants` | `variants` | How many looks the model has, a number: a `variant` goes from 0 to one less. |
| `arm`, `kit`, `inspect` | `weapon`, `ammo`, `held` | The weapon, its rounds as the game reads them, and `true` when it is in the hand. `inspect` adds `clip`, what a magazine holds, and `ammo_type`. |
| `arms` | `weapons`, `ammo`, `held` | The weapons the player carries; the rounds of each, in the same order; the weapon in the hand (`5595784f` for none). |

`dress` adds `"missing"` when pieces it names are not on, with the reason of
each, as in `{"5a25a67e": "late"}`:

| Reason | Meaning |
|---|---|
| `body` | A garment cut for the other body. |
| `unknown` | The game has no such piece. |
| `room` | More pieces than a look holds. |
| `late` | Its files did not come in time. |
| `refused` | The game did not put it on. |

A look that is `refused` names the pieces it left out as well: all of them when its
reason is `pieces`. An older client names none then.

`dress` adds `"sure": false`, and gives no `worn`, when the game did not let the
client read what the character wears in the end. The look is on as far as the
game could, and the other players see it as it is. Read it again with `look`.

`dress` and `look` add `"body": 1` for a man's body and `"body": 2` for a
woman's, when the game says it. They add `"model"`, the model the look comes
from, and `"variant"`, its look from 0 to 127: save both with `worn` and the
same character comes back. `variant` is left out as long as no order named one:
the game does not say which look it gave the player by itself. `ammo` is left out, or `-1` in the list of
`arms`, for a weapon the game keeps no count of, such as a knife.

Identifiers in receipts are written in lower case: compare them without case.

| `status` | Meaning |
|---|---|
| `ok` | The game answered. It does not say that every piece or part took: compare the list with what you asked. |
| `absent` | The game has no vehicle for this `entity`, or the player no such weapon (`kit`, `inspect`). |
| `occupied` | The place of an `exact` vehicle is taken, or somebody sits in the vehicle to remove. |
| `refused` | Not now, or not allowed: see each order below. A client of this version adds a `reason`: `invalid`, `busy`, `late`, `player`, `indoors`, `held`, `model`, `out_of_reach`, `no_room`, `not_loaded`, `licence`, `game_refused`, `replaced`, `pieces`, `version`, `too_many_types`, `no_wardrobe`, `passenger`, `vehicle`, `stuck`, `no_ground` or `moved` (see [travel](#travel)). |
| `expired` | The game did not take the order within 40 s, or did not answer within 40 s of taking it. A `dress` waits longer for a player who has the menu of the game open (see `dress`). |
| `unsupported` | What no game of a player can do: weapon parts, a finish or an ammunition type (see Weapons). `body`, for a game that cannot give a body a shape. And a player whom a compatibility gateway let in: `dress`, `look`, `body`, `fit`, `read`, `slots`, `variants` and the weapon orders do not reach that game. |
| `observed`, `sent`, `busy` | The same player: `create` says `observed` once that game shows the vehicle, or `busy` for a second vehicle; `remove` says `sent`. That game takes the parts of a vehicle from its own data. |

The game works on one order at a time for each player, and the client keeps
eight waiting at most. Send the next order when the receipt of the previous
one came. Give up on an order after 85 s: a game that loads or is paused takes it
late, and then has its own time to answer. Only a `dress` can be answered later than that.

A `create` for a player on a travel waits until the player is there, 12 s at most: then its receipt says `refused`
with the reason `busy`. A client from before 0.1.2 says so at once: send the order again a few seconds later.

### travel

The driver of a vehicle takes it along, and a passenger is refused. To bring either one somewhere without
the vehicle, to a prison or to a hospital, say `on_foot = true`:

```lua
net.emit(player, "staff:control", {
    op = "travel", token = token, pos = { 1200, -340, 52 }, ground = true, heading = 90, on_foot = true,
})
```

The player gets out by the door, as with the key. One who is still in the seat after 2.5 s is taken out at
once. The vehicle stays there: one that was driven fast rolls on a little without its driver, and an aircraft
in flight falls. Then the player goes to the place. One who gets in again before that gets out again.

| `on_foot` | Who goes there | When the receipt comes |
|---|---|---|
| Left out | A player on foot, or a driver with the vehicle. | As the game takes the order: `ok` says that the travel began. |
| `false` | The same. | At the end of the travel: `ok` says that the player is there. |
| `true` | The player, alone and on foot. | At the end of the travel: `ok` says that the player is there, on foot. |

A receipt `refused` says why the player is not there:

| `reason` | Why |
|---|---|
| `passenger` | The player sits in a vehicle that somebody else drives, and the order does not say `on_foot = true`. |
| `vehicle` | The player got in or out of a vehicle on the way. |
| `stuck` | The game kept the player in the seat. Nobody was moved. |
| `player` | The player has no character, or a dead one: it may have died on the way. |
| `busy` | Another move of the player went on for 12 s. |
| `no_ground` | The ground there did not come in, or lies at another level than the place. The player is where the travel began. |
| `moved` | Something else moved the player before the end. |
| `late` | The place was not ready in time. Nobody was moved. |
| `game_refused` | The game takes no travel now, or called it off. |

With `on_foot`, the receipt comes a few seconds later, or up to 30 s when another move of the player goes on: the
other orders of that player wait for it. A client from before this field refuses the order with the reason
`invalid`, and moves nobody. There, a client script of the resource calls `seat.leave()`, and the order goes
again without `on_foot` once the player is on foot.

Every release of the client has `heading` and `on_foot`, 0.1.0 included: there is no capability to look for before you
send them. The relay of a console takes a `heading` as well, and its player keeps looking the same way.

### dress

The order goes straight onto the character of the player and becomes the
look the other players see. With `variant`, the character first takes the
look of that variant of `model`, then the pieces go on. A look goes on a body of
its own sex: when the player has the other one, the client changes it first,
where the player stands, which takes about a second. Without `variant`, the
character keeps its look and only the pieces go on: name at least one piece.
`model` may then be left out; given, it is the model the pieces come from, which
the game loads when it does not know one of them yet. An order of pieces alone does not touch the
model: it changes the clothes it names and leaves the face, the skin and the
body of the character as they are. This is the way to put a work uniform on
the character of a player and to give the own clothes back afterwards.

A piece the character cannot wear stays off and is absent from `worn`: the
pieces asked and absent from `worn` are the ones that did not take. A new
piece usually takes the place of the one of the same kind: a hat replaces a
hat. Without `only`, nothing comes off: a piece of another kind stays on.

The pieces of a look are asked for together, have 4 s to load, and go on in the
same frame: nobody sees half a look. A piece that has not come by then stays off,
is absent from `worn` and is `late` in `missing`; the order is answered with what
the character wears, and is not refused for it.

A piece outside `wearables.csv` (a piece of the work kits of the game: police,
rescue, fire, flight suit, high visibility vest) goes on when the game has it.
The game knows such a piece only while a character who wears it exists: the
client makes one, out of sight under the player, for the few seconds the look
takes, and takes it away again. One such character often brings a whole uniform:
name the pieces of one model together. A garment that covers the body and is
known to be cut for the other one is left out, as is a piece the game does not
have, and the rest of the order goes on. The game takes a few pieces and does
not keep them on: the piece that was in their place goes on again, and the
receipt says `refused` for them.

With `only`, once every piece named is on, the pieces that earlier looks of
the server or of a script put on the character and that this order does not
name come off: the vest, the helmet, the badge of a uniform. When the pieces
that are on dress the body (a top and a bottom, or one garment for both), the
everyday clothes the game had put on by itself come off too: a shirt or a hat
would show through a uniform. The shoes come off for other shoes alone. Hair,
beards, the head, the body and anything the client cannot name stay, and so does
a piece that covers the body of a character without a body under its clothes.
While a piece named is not on and the others do not dress the body, nothing comes
off, and nobody is ever left without a top or a bottom: what the player wore
before the uniform goes on again first, or the last piece stays. `only` with no
piece and no variant takes off what earlier looks put on, and the clothes from
before them go on again; `only` with a variant does it once the look of that
variant is on.

`packs` and `only` are new. A client from before them refuses an order that
carries one, with the reason `invalid`, and keeps the look it had: send them
only when the look needs them, and send the order again without them on
`invalid`.

`refused`, and the character keeps the look it had, for: a variant the game
does not take; a model that is not a `people` key; a variant without its model; an order without
variant whose pieces the game has none of (`pieces`); a pack
for a piece the order does not name; a player in a vehicle or dead (`player`);
another look in hand (`busy`), or taken meanwhile by the player or a script
(`replaced`); `characters` or `outfits` not left to the player (`licence`); a
look the game did not finish within 37 s (`late`); a wardrobe that is off in that
game (`no_wardrobe`).

The time a player spends in the menu of the game does not count against a `dress`: it
goes on when they come back, up to 10 minutes later. Send it again if you like: the newer
order takes the place of one that the game did not take yet when it says all that one
says, and the older one is `refused` (`replaced`).

A look cut short because the player got into a vehicle or died is `refused` (`player`),
and the pieces that were missing go on by themselves once the player is on foot again,
within 10 minutes, unless another look was asked first.
A model and variant that were not on yet are not tried again: send that look once more.
A look that the menu or the map of the game cuts short goes on after it, model and variant
included, also within 10 minutes: do not send it again. Its receipt comes then: the game has
40 s again from there.

A player who was brought back to life and is still held on the ground is not dead: `dress`
works. The look from before needs no order: it goes on again by itself, at once.

A resource that needs to know reads the character again, here with the
[order helper](#a-small-order-helper):

```lua
order(player, {op = "dress", pieces = uniform, only = true}, function(receipt)
    if receipt.status ~= "refused" or receipt.reason ~= "player" then return end
    wait(60000) -- cut short by a vehicle or a death: the rest goes on by itself
    order(player, {op = "look"}, function(now)
        if now.status == "ok" then print("still missing: " .. #lacking(uniform, now.worn)) end
    end)
end)
```

### body

`shape` names what to change on the body of the player: a part, then `_fat` or
`_muscle`. The parts are `belly`, `waist`, `chest`, `hips`, `glutes`, `thighs`,
`calves`, `shoulders`, `upper_arms`, `forearms`, `back` and `neck`.

A value goes from -1 to 1 and counts in hundredths. 0 is the body of the character,
whatever it is, and so is a name left out. 1 is as fat or as strong as the
clothes still follow, -1 as thin or as slight. Between the two, a value is a share
of the way: 0.5 goes half of the way from the body of the character to that
end. An order replaces the whole shape: `{}` gives the body of the character
back.

The answer comes at once, without a list: `ok` says that the client keeps this
shape on the player from now on. The body has it about a second later, and again
after a look, a change of body, a death, or whenever the game makes the
character again. It waits while the player sits in a vehicle or is dead. The
clothes do not change. The players nearby see the shape, on a client that knows
this order.

A shape lasts until the next one, until the resource stops or until the player
leaves. The character then has its own body back. A resource whose scripts
start afresh after a fault keeps it. Send the shape at each
arrival, as a saved look: `worn` does not hold it.

Only grown-up bodies change: the ones of the `people` lines of `models.csv` and
of the two leads of the story. Any other model keeps the body it has.

`refused` for: a name that is no part or a value out of the range (`invalid`);
`characters` or `outfits` not left to the player (`licence`). A client from
before this order says `refused` with the reason `invalid` too.

### variants

A model has from one look to about a hundred, and the game refuses a `dress` that names one more
(`game_refused`). This order says how many there are, so that a menu offers those and no other:

```lua
order(player, {op = "variants", model = "13BB5F7616899F6D"}, function(receipt)
    if receipt.status == "ok" then
        print("dress takes the variants 0 to " .. receipt.variants - 1)
    end
end)
```

The answer comes at once, nothing is loaded and nobody changes. Every player who runs the same game
gets the same number: ask one player once for each model, and keep the answers.

`refused` for: a model that is not a `people` key, or one the game has no look of (`model`); a list
the game cannot read now (`not_loaded`) and a client that is busy (`busy`), where a later order can
succeed; a wardrobe that is off in that game (`no_wardrobe`). A client from before this order says
`refused` with the reason `invalid`. No licence is needed.

### create

Without `exact`, the game finds room near the player: in front first, then to
the sides and behind, then a street within 24 m. With
`exact`, `pos` is within 80 m of the player and the vehicle stands on the
ground under it; a vehicle or a person within 2.5 m of that place gives
`occupied`. A trailer of the `trailers` lines comes out only with `exact`. So do a boat and an
aircraft, for a client with the capability `vehicle-marina-v1` or `vehicle-airport-v1`: a boat needs
water deeper than its keel under all of it, and an aircraft level ground.
A player holds one vehicle of this kind at a time.

The receipt says in `vehicle` where it stands once it is there: `{entity, x, y, z, heading}`, with the
heading in degrees. Without `exact`, that is the place the game found: show it to the player on the map. A
client from before this field leaves it out.

The game draws a plate once, on a new vehicle: `plate` names it here, and no
later order changes it. The emblem of the state covers the fourth and the fifth
of its eight places. Two groups of three signs at most go one on each side of
it, any other text shorter than eight signs goes to the right end. A client
without the capability `vehicle-plate-v1` gets the order without `plate`, and the
vehicle has a plate of the game. The receipts of `create`, `fit` and `read` say
the eight signs the game shows in `plate`, from a game that says them.

A model can have versions: a patrol car, a taxi. `version` names one here, and no
later order changes it. The livery, the light bar and the siren come with it, and
the `parts` of the order go on over it. `refused` with the reason `version`, 5 s
later, when the model does not have it: the plain vehicle that stood there meanwhile
goes away, unless somebody got in it. Six versions would leave the vehicle without its
body, and are `refused` at once with the same reason: `526bc3a0`, `6459677b`,
`691e2c3b`, `56c55834`, `9b0d3072` and `6a501e37`. The receipts of `create`, `fit` and
`read` say the version in `version`: keep it with the parts to bring the same vehicle
back. A client without the capability `vehicle-version-v1` gets the order without
`version`, and the plain vehicle comes out.

Do not name a `plate` with a `version`: the game gives such a vehicle a plate of its
own, another one each time and in the game of each player, and takes no other. The
receipt says in `plate` the one its driver sees. When the order names another one, the
receipt is `ok` with the `reason` `game_plate`.

`refused` for: `vehicles` not left to the player; a player who is dead, in a
vehicle, or inside a building without `exact`; no room; a model that is neither
a `vehicles` key nor a `trailers` key; a trailer, a boat or an aircraft without
`exact`; a model the game did not load within 30 s; a player who already
holds a vehicle of this kind.

### fit and only

The parts named go on. With `only`, the parts the vehicle has that the order
does not name come off: give the whole list of a receipt that is not cut to
bring a vehicle back as it was put away, or that list without a part to take
the part off. A list that names less than half of what the vehicle has is not
the whole vehicle: nothing goes on or comes off then, and the receipt gives
the parts it had. To add a few parts, leave `only` out.

The game is given up to 2.2 s to show the parts asked, then the vehicle is
read. The game decides what a part replaces; the receipt says what the
vehicle has. `refused` when `parts` is not left to the player.

### slots and remove

`slots` answers at once. The slot of a part never changes: ask once and keep
the answers. `refused` comes from a game that cannot say.

`remove` answers `ok` once the vehicle is gone, and `occupied` while somebody
sits in it. When the game still has it after a second, most often a wreck, the
answer is `ok` with the `reason` `left_to_game`: the player no longer sees it nor
holds it, and the client goes on asking the game to take it away. Remove the
entity on the server too, with `entities.remove`.

### Weapons

The licences of the server must leave `weapons` to the player. `arm` gives
the weapon when the player has none of it, and keeps the one the player has.
With `equip`, the weapon ends in the hand; without it, the hand the player had
comes back once the game has drawn the weapon it gave. With `ammo`, the stock
is raised to that number when it is lower: the game does not lower a stock,
and `kit` does the same on a weapon the player has. A character carries so many
rounds of a weapon and no more, a hundred for a pistol or twelve for a grenade
launcher: an order for more fills the weapon, and the receipt gives the number.
The game is given 8 s, as a weapon asked for during an arrival comes once the
player shows; the receipt says `ok` only when it reads the weapon as asked, and
gives what it read. Raising a stock takes functions that the script runtime has
from version 0.29.1, such as the one of this release. With an older one the game
may keep the rounds that the weapon had, and the receipt is then not `ok`.

`refused` for: `weapons` not left to the player; a player who is dead; a
weapon that is not in `weapons.csv` or that the game does not know; for a
weapon to give, a player in a vehicle; a weapon the character has no room for:
two long guns, two side arms and one bat or blade at most; one kind of firearm
too many, with the `reason` `too_many_types`: a player gets thirty kinds at
most while the world stands (see [how many kinds](CLIENT-API.md#how-many-kinds-of-firearm)); a weapon the game did
not give, put in the hand or stock within 8 s. `kit` and `inspect` answer
`absent` for a weapon the player does not have. `arms` and `inspect` answer at once.

The adapter reads the current ammunition type when the game reports it.
The optional `clip` field holds a positive magazine capacity. A missing hand
sample leaves `held` out of the receipt. Zero available rounds remain zero.
A stock-only `kit` needs a confirmed count. A grant can deliver an uncounted
weapon such as a club.

The staff orders cannot confirm installation of parts, a finish or a
change of ammunition type. A weapon is taken away by `weapon.remove_async`, in
the client scripts below. `arm` and `kit`
accept `parts` (up to 32), `only`, `finish` and `ammo_type`, so that a
resource can be written for them, and answer `unsupported` at once: the game
of the player is not asked and nothing changes, `ammo` included. `ammo_type`
in a receipt is read only.

## In the client scripts of the resource

The client scripts of the resource that `game.staff` names can try a look on
their own player, for a menu. The answer goes to the script alone. Each
function returns at once; a script holds four of these requests at a time.
They are functions of a pack: the `client_scripts` of the resource begin with
`kiwi6.play.json`, and its events carry their values in a list,
`{n = 1, args = {value}}` on the side of the server.
[The script API](SCRIPT-API.md#client-scripts) explains this.

| Function | What it does |
|---|---|
| `skin.set(model, preset)` | The look of a variant: `preset` is 8 hexadecimal digits, the variant counted from 1 (`"00000001"` is variant 0). True once asked. |
| `skin.set(model, preset, {only = true})` | The same, then the pieces earlier looks put on come off, as `only` of `dress`. |
| `skin.variants(model)` | How many looks a model has: `preset` goes from 1 to that number. `nil` and why until it is known: `"not_ready"` while the game has not read them, `"model"` for a model it has no look of, `"unsupported"` when the game of this player cannot say, `"unavailable"` when the server leaves no wardrobe to this resource, `"invalid"`. See [below](#the-looks-of-a-model). `nil` itself on an older client: test it before. |
| `skin.outfit({items = {...}})` | Up to 32 pieces go on. True once asked. |
| `skin.outfit({items = {...}, packs = {[item] = pack}, only = true})` | The same, as `packs` and `only` of `dress`: the pack of a piece of the work kits, and the pieces earlier looks put on that `items` does not name come off once `items` are on. `{items = {}, only = true}` takes them off and puts the clothes from before them on again. `variants` is not read and may be left out or empty. |
| `skin.outfit()` | What the character wears, `{items = {...}, variants = {}, body = 1 or 2}` (`body` is `nil` when the game does not say), or `nil` and why: `"pending"` until the game has said, `"unavailable"` when the server leaves no wardrobe to this resource. Needs `characters`. |
| `skin.outfit_done()` | What became of the last `skin.outfit`: `done, want, dropped, status, last`, described below. |
| `skin.left_out()` | The pieces of the last `skin.outfit` that the game does not have for the body of the character, each with the reason, as in the receipts: `{["41242bbf"] = "body"}`. Known as soon as the game takes the look, before the other pieces are on. `nil` when there is none. `skin.left_out` is `nil` on an older client. |
| `skin.only` | `true` on a client whose `skin.outfit` and `skin.set` take `only` and `packs` and whose `skin.outfit_done` gives `dropped`. `nil` on an older client. |
| `skin.polling()` | A hint: `true` while the game takes the orders of the wardrobe, `false` after a gap. `nil` at first, during an order, and for a resource without a wardrobe. It refuses nothing. |
| `skin.preset()`, `skin.current()` | The variant and the model taken with `skin.set`, in lower case. `nil` while the player plays the character the server gave. |
| `skin.reset()` | False: the game has no way back to an earlier look. The server dresses the character again. |
| `skin.body(values)` | The shape of the body, with the names and values of the order [body](#body): `skin.body({belly_fat = 0.3})`. The body gets these values and no other, `{}` for the one of the character. True, or `false` and why: `"invalid"` for a value out of the range, `"unknown"` for a name that is no part, `"unsupported"` when the game of this player cannot, `"unavailable"` when the server leaves no wardrobe to this resource or to this player, `"busy"` to ask again. A wrong value changes nothing. `skin.body` is `nil` on an older client. |
| `skin.body()` | The values asked for, `{belly_fat = 0.3}`: one that is not there is 0. Then `"unsupported"` or `"unavailable"` when none can be asked, `nil` otherwise. |
| `skin.keep(name)` | Keeps everything the character wears now under a name of 1 to 32 bytes, eight names at most, until the resource stops or the player leaves. A name used again keeps the new look. True once asked, or `false` and why: `"invalid"`, `"unsupported"` when the game of this player cannot keep a whole look, `"unavailable"`, `"busy"`, or `"full"` for a ninth name. `skin.keep` is `nil` on an older client. |
| `skin.keep_done()` | What became of the last `skin.keep`: `"waiting"` for the game, `"ok"`, or why it kept nothing new, as `"busy"` to ask again; an older look of that name is still there. `nil` before the first one. |
| `skin.restore(name)` | Puts that look on again, whole: what went on since comes off, and the pieces of a work kit are back. `skin.outfit_done()` says what became of it. The look of a model takes the right to the models, as `skin.set` does. It changes the clothes alone, never the shape of the body. `false` and why, as `skin.keep`, or `"unknown"` when nothing is kept under this name. |
| `skin.forget(name)` | Forgets that look. The answers of `skin.restore`. |
| `skin.try(piece)`, `skin.try({piece, ...}, packs)` | Tries on one piece, or a few, eight at most, over what the character wears: see [Trying clothes on](#trying-clothes-on). True once asked, or `false` and why: `"invalid"`, `"unsupported"` when the game of this player cannot keep a look, `"unavailable"` when the server leaves no wardrobe to this resource, `"full"` when eight looks are kept already. `skin.try` is `nil` on an older client. |
| `skin.tried()` | `nil` while the game is at it, then `true`, or `false` and why. |
| `skin.untry()` | Puts the look from before the first try on again, whole. True once asked, or `false` and `"nothing tried"`. |
| `skin.keep_tried()` | What is tried stays on. True, or `false` and why: `"nothing tried"`, or `"pending"` while the game is at it. |
| `weapon.carried_async(cb)` | `cb(true, {held = id, weapons = {{weapon = id, ammo = n}, ...}})`: what the player carries, as `arms` reads it. Needs `weapons`. |
| `weapon.give_async(id, equip, cb)` | Gives a weapon, in the hand when `equip` is `true`. `cb(true, "ok")` once the character carries it, `cb(true, "not in hand")` when it carries it and the game did not put it in the hand as asked: in some houses the game lets nobody hold a weapon. Or `cb(false, why)`: `"full"` when there is no room for it, `"too many types"` for a new kind of firearm once the player got thirty of them since the world was loaded (see [how many kinds](CLIENT-API.md#how-many-kinds-of-firearm)), `"denied"` when the server holds the weapons of its players (`inventory_weapons`) and `players.setWeapons` leaves this one out, `"unavailable"` in a vehicle for a weapon the character does not carry, and while the game or the server is late to answer, `"timeout"` after 7 s. `id` is a text of eight hexadecimal digits. An older client answers `false` and `"timeout"` in those houses, although the character may carry the weapon: `weapon.carried_async` says it. |
| `weapon.remove_async(id, cb)` | Takes a weapon off the character, in the hand or stowed. `cb(true, "ok")` once it is gone, `cb(false, why)` otherwise: `"not carried"`, `"the game would not take it"`, or `"unavailable"` in a vehicle. |
| `weapon.inventory_only(on)` | The resource holds the weapons of its players. While it is on, a weapon that `players.setWeapons` does not list neither fires nor stays: picked up from the ground, taken from a car or left by the story, it is put away at once and leaves the character about 3 s later. It needs `inventory_weapons` on the server: without a list it holds nothing back. Once is enough, asking again changes nothing. Off at the start of a session. No weapon fires while the server leaves no `weapons` to this resource, or is late to answer. |
| `weapon.inspect_async(id, cb)` | `cb(true, {weapon, ammo, clip, ammo_type, held})`, as `inspect` reads it. |
| `weapon.kit_async(id, {ammo = n}, cb)`, `ammo.stock_async(id, n, cb)` | The stock of a weapon the player has, raised to `n`, as `kit`. `parts`, `only`, `finish` and `ammo_type` answer `cb(false, "unsupported")`. |
| `car.model()` | The model of the vehicle the player sits in, `nil` on foot. |
| `car.doors()` | The open doors of that vehicle: `front_left`, `rear_left`, `front_right`, `rear_right`, `hood`, `boot`. |
| `car.door(nil, index, open)` | Opens or closes one of them, `index` from 0 to 5 in that order. `car.door_async` takes a callback `cb(ok, why)`. |
| `car.fuel()` | What is left in the tank the server keeps for that vehicle, from 0 to 1. `nil` when it keeps none. The gauge of the game follows it with the capability `vehicle-tank-v1`; without it the gauge keeps a level of its own. |
| `car.lights({siren = n})`, `car.lights_held()` | Holds the siren of that vehicle while the player drives it: `0` keeps it off, `1` is the lights with the sound, `2` the lights alone. `car.lights({})` gives it back to the driver. `car.lights_held()` says what the resource holds, `{siren = 2}` or `nil`. It is not there on an older client. |
| `car.key_locked()`, `car.unlock_keys()` | Whether that vehicle waits for its key, as the stock cars of the police do, and has it start without one. A vehicle that a server orders loses that lock by itself. |
| `car.near()`, `car.repair(vehicle)`, `car.upright(vehicle)` | The vehicles of the server around the player on foot, and puts one of them in order from outside, whoever brought it out. An older client has no `car.near`: test it before the three. |
| `armour.get()` | The points left of the armour the server gave, then the most that the clothes of the player can hold. `armour` is `nil` when the game does not have the capability `player-armour-v1`. |
| `wanted.get()` | The level that the police of the game wants the player at, from 0 to 6. `wanted` is `nil` when the game cannot say it. |

`skin.outfit_done()` gives five values. The look is all on when `status` is
`"ok"` and `done == want`:

| Value | What it says |
|---|---|
| `done` | How many pieces of the last `skin.outfit` the character wears. Counted again at each reading of the game (`skin.outfit()`): a reading also names the pieces outside `wearables.csv` that looks put on and the character still wears. |
| `want` | How many pieces it asked, less the ones left out. |
| `dropped` | How many were left out: the game does not have them for the body of the character. Counted as soon as the game takes the look, and `skin.left_out()` names them. |
| `status` | `nil` when no look was asked, `"waiting"` until the answer, then `"ok"`, `"refused"`, or `"expired"` when the game did not answer within 50 s. Ask again after `"expired"`. |
| `last` | `nil` until the answer, then the table below. It tells of the last look, one of `skin.set` included. |

| In `last` | What it holds |
|---|---|
| `worn` | Every piece the character wears, `nil` when the look was refused or the game did not let them be read. `done` is then 0 until the next reading. |
| `missing` | The pieces of the look that are not on, with the reason of each, as in the receipts. Of a look that was refused, the ones left out. An empty table when there is none. |
| `sure` | `true` when `worn` is what the game says, `false` otherwise. |
| `reason` | `nil` once the look was taken. Otherwise the `reason` of the receipt, or its `status` when it has none. |

The first three are 0 when no look was asked. A client from before `skin.only`
gives `done` and `want` only.

The pieces that fit the body go on without the others. When none of them does, the
look is `"refused"` at once: `want` is 0, `dropped` counts them all, and the reason is
`pieces`. The same list is refused again as long as the character has that body. An
older client leaves `dropped` at 0 for a look it refuses. So wait until `status` is no
longer `"waiting"`, not until `done` reaches `want`:

```lua
local _, _, _, status, last = skin.outfit_done()
if not status or status == "waiting" then return end   -- nothing was asked, or the game is at it
if status ~= "ok" then print("not on:", last and last.reason) end   -- "pieces": nothing of the list is for this body
for piece, why in pairs(last and last.missing or {}) do print(piece, why) end   -- 41242bbf body
```

What a script puts on its player with `skin.set` and `skin.outfit` is seen by
the other players too, `skin.try` apart. The
server has the last word: send `dress` from the server for what the player
bought, and for the saved look when the player leaves the menu without
buying.

A resource that gives its players a figure and a uniform for the time of a job:

```lua
-- client.luau. The server sends "job:figure" at each arrival, with the values it saved:
-- net.emit(player, "job:figure", {n = 1, args = {values}})
net.on("job:figure", function(values)
    if not skin.body then return end   -- an older client
    local ok, why = skin.body(values)
    if not ok then net.emit("job:no_figure", why) end
end)

net.on("job:start", function(uniform)
    -- The clothes of the moment are kept first, to go on again after the job.
    if skin.keep then skin.keep("own") end
    skin.outfit({items = uniform, only = true})
end)

net.on("job:stop", function()
    local ok, why = false, "unsupported"
    if skin.restore then ok, why = skin.restore("own") end
    if not ok then net.emit("job:no_clothes", why) end   -- the server sends `dress` then
end)
```

### The looks of a model

The first call of `skin.variants` for a model asks the game, and a later one has the answer. The number is
then kept until the resource stops: the call costs nothing. The game is asked about one model at a
time, so a long list fills up little by little while the script goes through it again. This one gives
a menu the presets of a model, or nothing yet:

```lua
local function presets(model)
    if not skin.variants then return nil, "unsupported" end
    local count, why = skin.variants(model)
    if not count then return nil, why end  -- "not_ready": call again a moment later
    local list = {}
    for number = 1, count do list[number] = string.format("%08x", number) end
    return list
end
```

`skin.set(model, list[number])` puts one on. The order `dress` counts from 0: there, the same look is
the `variant` `number - 1`.

### What the player takes off in the game

The game has a clothes wheel of its own, where a player may take a hat, glasses or a mask off. The
character keeps its look without that piece, and the other players see it so. The scripts of
the resource hear of it about two seconds later. Have the server leave the piece out of
the saved look, or the next `dress` puts it on again:

```lua
-- client.luau: `off` is the list of the pieces that are gone, `worn` the one of the others.
on("look_changed", function(off, worn) net.emit("clothes:off", off) end)
```

It tells of pieces that went off while no order was at work, whatever the cause. An older
client never says it: `look` from the server, or `skin.outfit()` here, reads what the
character wears.

- What the player puts on in that wheel, a piece or a whole outfit, does not stay: the look of
  the server comes back. Give them the piece with `dress`.
- In a vehicle the piece goes once the player is on foot.
- A hat that comes with the variant of a model, and not as a piece of the order, is gone for the
  player alone: the others still see it, and no script hears of it. Name in the order the
  pieces that may come off.

### Trying clothes on

A shop shows one piece after the other. `skin.try` keeps the look of the
character first, then puts the piece on over it: a second or two, as only the
piece has to load. Each try goes over the one before, and the last one asked
takes the place of one that still waits. The other players go on seeing the
look from before until `skin.keep_tried()`, on a client whose game part knows
`skin.try` too.

```lua
-- client.luau of a shop. Its page sends "try" with a piece of wearables.csv, "buy" and "leave".
local asked, last = false, nil
RegisterNUICallback("try", function(piece, reply)
    local ok, why = skin.try(piece)
    asked, last = ok, piece
    reply({ok = ok, why = why})
end)
RegisterNUICallback("leave", function(_, reply) skin.untry() reply({}) end)
RegisterNUICallback("buy", function(_, reply)
    -- The server takes the money, saves the piece, and sends "shop:sold".
    net.emit("shop:buy", last)
    reply({})
end)
net.on("shop:sold", function() skin.keep_tried() end)

set_interval(100, function()
    if not asked then return end
    local on, why = skin.tried()
    if on == nil then return end                -- the game is at it
    asked = false
    SendNUIMessage({type = "tried", on = on, why = why})
end)
```

What `skin.tried()` says after `false`, for a piece:

| Word | What it means |
|---|---|
| `body`, `unknown`, `room`, `late`, `refused` | The reasons of `missing`, as in the receipts. The other pieces of the same try are on. |
| `unsure` | The game did not show the piece on, and gave no reason. |
| `player`, `busy` | The character is dead or in a vehicle, or the game is at another look. Ask again. |
| `pieces` | No piece of this try is made for the body of the character. |
| `unavailable` | The server leaves no wardrobe to this resource any more. |
| `model` | After `skin.untry`: the character has another body by now. The server dresses it. |
| `expired` | The game did not answer. |
| `replaced` | Another look went on meanwhile: `dress` from the server, or `skin.outfit`, `skin.set` or `skin.restore` here. The trial is over as with `skin.keep_tried()`, and nothing takes that look off. |

So a server may also end a purchase with `dress`. When the player tried other
pieces on besides, call `skin.untry()` and wait for it first: they would stay
on.

After `skin.untry()`, `skin.tried()` is `true` once the look from before is
back. In a vehicle or during another look this goes on by itself for a
minute, then says why it did not: the look is still kept, and `skin.untry()`
may be asked again. A trial takes one of the eight places of `skin.keep`. It
ends with the resource, which leaves the last piece on: `dress` from the
server gives the character its saved look.

## Catalogues

The server package carries catalogues of identifiers in `sdk`. Keep every identifier as
text, with its leading zeroes. An entry is a candidate: the game decides what
fits a given character or vehicle, and the receipt says what it did.

| File | Columns | What it lists |
|---|---|---|
| `models.csv` | `kind,id,group,acts` | `people` (models for `dress`), `animals` (for `peds.place` in a client script alone: no order takes one), `vehicles`, `air`, `cycles` and `trailers` (64-bit keys; `cycles` are the motorbikes, the bicycles and the small vehicles one person rides; `trailers` are the fuel trailers that only a resource brings out), `objects`, `held` and `furniture` (see below), `sliding` (the doors that open along their own width), `weapons`, and a short selection of `part` lines. `acts` is for the `animals` alone: `yes`, `no`, or `?` while nobody looked, for each gesture of `peds.act` and for `car`, a seat with `peds.ride`, which is refused until it is `yes`. |
| `wearables.csv` | `id,category,body,flags` | 6 311 pieces a character can wear. |
| `vehicle-slots.csv` | `slot,group,label` | 198 identified slots of vehicle parts in 9 groups. |
| `vehicle-parts.csv` | `model,parts` | For each of 325 models, every part it accepts, separated by spaces. |
| `weapons.csv` | `id,category,name,image` | The 117 weapons and tools an `arm` order can name. It lists no weapon parts: no order can fit them. |
| `images.csv` | `key` | Picture keys a resource page can show: `vehicle:<model>`, `rim:<part>`, `item:<id>`, `prop:<id>`, `property:<id>`, `art:<key>`. |
| `properties.csv` | `id,image,name` | The 27 properties of the game. An empty `image` means that the game has no picture of it. |
| `artwork.csv` | `key,kind,name,width,height` | 2 948 pictures the game ties to a name, by kind, among them: cards, weapons, vehicle parts, looks, fish, animals, characters, brands, radio stations, missions, places, photos of the properties. |

The two kinds of objects of `models.csv` are not for the same use. The 4 340 `objects` are furniture
and small things that a resource places in the world, and that a character may hold when they are
small enough. The 1 532 `held` ones are the things a hand can take: phones, glasses, food, tools,
bags, papers, instruments. `prop.place` on the server stands both in the world, for every player near
them. `props.attach` on the server and the `prop` of `anim.play` in a client script hang them on a
character: an object in the hand is 4 m at most on its longest side.
[The client API](CLIENT-API.md#bones-and-objects-in-hand) lists the bones that can hold it.

The 7 476 `furniture` lines are what a client script shows as a preview with `props.create`, what `prop.place`
of the server then stands in the world for every player, and what a script takes out of the game with
`world.hide`: seats, beds, tables, lamps, kitchens, plants, small things. Many are `objects` too. None is a door, a wall, a fence, a piece of a building or something that shoots or burns.

### wearables.csv

`body` is 0 for any character, 1 for men's pieces and 2 for women's. `flags`
adds up: 1 locked behind an award, 2 given by an award, 4 sold in no shop of
the game, 8 part of a set outfit, 16 never unlocked. `category`:

| Categories | Pieces |
|---|---|
| 0 to 9 | 0 T-shirts and tops, 1 shirts, 2 sweatshirts, 3 hoodies, 4 jackets and coats, 5 vests and gilets, 6 bras and bikini tops, 7 bodysuits and swimsuits, 8 dresses and jumpsuits, 9 coveralls and unitards |
| 10 to 16 | 10 pants, 11 shorts, 12 skirts, 13 bikini bottoms and swim briefs, 14 leggings, 15 shoes, 16 socks |
| 17 to 30 | 17 hats and caps, 18 helmets, 19 masks, 20 glasses, 21 headphones, 22 necklaces and chains, 23 watches, 24 bracelets, 25 rings, 26 gloves, 27 bags, 28 body armour, 29 outfits and uniforms, 30 other |
| 31 to 42 | 31 hairstyles, 32 hair colours, 33 facial hair, 34 facial hair and brow colours, 35 eyebrows, 36 make-up, 37 nails, 38 tattoos, 39 piercings and earrings, 40 grills, 41 chest hair, 42 other |

Hair, beards, colours, make-up and tattoos are pieces like the clothes: a
barber or a tattoo parlour is a shop that sells pieces of categories 31 to 42.

### vehicle-slots.csv and vehicle-parts.csv

Every look and every mechanical option of a vehicle is a part: engine,
brakes, transmission, suspension, turbo and the other performance parts, rims
and tyres, paint and wraps, liveries, body parts, lights, windows, interior,
emergency equipment and plates. The groups are Performance, Wheels & Tires,
Paint & Wraps, Body, Lights, Windows & Interior, Police & Emergency, Plates
and Advanced. The labels are plain English words that a menu can show or
translate.

Use the slot ID as the key. The pictured rim designs use `5FBD8E4D`
and the image key `rim:<part>`. The original `975AC445` row carries
the historical label `Rims` and refers to wheel sets. Keep these separate
from factory rims (`9377C44B`). The neon slot is `E709E2D2`.
Filter by model, check the actual slot and wait for the fitting receipt
before charging. The game can also report slots outside the labelled list.

`create` takes the models of the `vehicles` lines of `models.csv`. A boat or an
aircraft comes out only with `exact`. Without the `air` lines, that makes 273 lines of
`vehicle-parts.csv`; trailers, trains and aircraft are listed there too. `create` also takes the
two fuel trailers of the `trailers` lines, which only a resource brings out. A model accepts from a handful of parts
to more than a thousand.

A resource cannot read a file of the package. Copy the lines you need into a
script of the resource, as the examples below do. A client file is 1 MiB at
most, and `vehicle-parts.csv` as a whole is larger: keep the models you sell.

## A small order helper

Both examples send their orders with this server file. List it first in
`server_scripts`.

```lua
-- orders.luau: sends an order to the game of one player and hears its receipt.
local serial = math.random(1000, 1000000)
local waiting = {}

function order(player, fields, done)
    serial = serial % 2000000000 + 1
    fields.token = serial
    if net.emit(player, "staff:control", fields) == false then return false end
    waiting[serial] = {player = player, done = done, deadline = time.ms() + 85000}
    return true
end

net.on("staff:receipt", function(player, data)
    if type(data) ~= "table" then return end
    local entry = waiting[data.token]
    if not entry or entry.player ~= player then return end
    waiting[data.token] = nil
    if entry.done then entry.done(data) end
end)

setInterval(1000, function()
    local now = time.ms()
    for token, entry in waiting do
        if now >= entry.deadline then
            waiting[token] = nil
            if entry.done then entry.done({token = token, status = "timeout"}) end
        end
    end
end)

on("playerLeft", function(player)
    for token, entry in waiting do
        if entry.player == player then waiting[token] = nil end
    end
end)

-- The identifiers of asked that listed does not hold, without case.
function lacking(asked, listed)
    local seen, out = {}, {}
    for _, id in listed or {} do seen[string.lower(id)] = true end
    for _, id in asked do
        if not seen[string.lower(id)] then table.insert(out, id) end
    end
    return out
end
```

## Example: a clothes shop

The shop sells a few pieces at a counter. The player tries a piece, buys it
or walks away. What the player bought is saved and put back at each arrival.

```toml
# resources/shop/resource.toml
version = "1.0.0"
description = "Clothes shop"
api = 1
server_scripts = ["orders.luau", "clothes.luau"]
client_scripts = ["kiwi6.play.json", "client.luau"]
```

The client script uses the commands and the notifications of a pack, so the
resource has a descriptor, `resources/shop/kiwi6.play.json`:

```json
{"version": 1, "scripts": ["client.luau"]}
```

```lua
-- clothes.luau
local COUNTER = {x = 0, y = 0, z = 0, radius = 6}            -- the place of the shop
local FIRST_LOOK = {model = "13BB5F7616899F6D", variant = 0}  -- a people key of models.csv
local STOCK = {                                               -- piece = price
    ["D8EC3A1D"] = 2500,
    ["5A25A67E"] = 4000,
}

local function atCounter(player)
    local x, y, z = players.position(player)
    if not x then return false end
    local dx, dy, dz = x - COUNTER.x, y - COUNTER.y, z - COUNTER.z
    return dx * dx + dy * dy + dz * dz <= COUNTER.radius * COUNTER.radius
end

local function lookKey(player) return "look:" .. players.identifier(player) end

local function saved(player)
    return store.get(lookKey(player), {model = FIRST_LOOK.model, variant = FIRST_LOOK.variant, pieces = {}})
end

local function dress(player, look, done)
    return order(player, {op = "dress", model = look.model, variant = look.variant,
        pieces = #look.pieces > 0 and look.pieces or nil}, done)
end

-- At each arrival, once the player holds the files of this resource.
on("resourceReceived", function(player, name)
    if name == resource.name then dress(player, saved(player)) end
end)

-- The events of a pack carry their values in the list `args`.
local function wanted(player, data)
    local asked = type(data) == "table" and type(data.args) == "table" and data.args[1]
    local piece = type(asked) == "string" and string.upper(asked)
    if piece and STOCK[piece] and atCounter(player) then return piece end
end

local function answer(player, event, piece, ok)
    net.emit(player, event, {n = 2, args = {piece, ok}})
end

net.on("shop:try", function(player, data)
    local piece = wanted(player, data)
    if not piece then return end
    -- No variant: the piece goes over what the character wears.
    order(player, {op = "dress", model = saved(player).model, pieces = {piece}}, function(receipt)
        local took = receipt.status == "ok" and #lacking({piece}, receipt.worn) == 0
        answer(player, "shop:tried", piece, took)
    end)
end)

net.on("shop:buy", function(player, data)
    local piece = wanted(player, data)
    if not piece then return end
    local look, price = saved(player), STOCK[piece]
    local asked = table.clone(look.pieces)
    if #lacking({piece}, asked) == 1 then table.insert(asked, piece) end
    if #asked > 32 or not money.remove(player, "cash", price, "clothes") then
        return answer(player, "shop:bought", piece, false)
    end
    dress(player, {model = look.model, variant = look.variant, pieces = asked}, function(receipt)
        local took = receipt.status == "ok" and #lacking({piece}, receipt.worn) == 0
        if took then
            -- Keep what the character wears of the pieces asked: a new hat replaces the old one.
            local kept = {}
            for _, id in asked do
                if #lacking({id}, receipt.worn) == 0 then table.insert(kept, id) end
            end
            look.pieces = kept
            store.set(lookKey(player), look)
        else
            money.add(player, "cash", price, "clothes refund")
        end
        answer(player, "shop:bought", piece, took)
    end)
end)

-- Leaving without buying: the saved look comes back.
net.on("shop:leave", function(player)
    dress(player, saved(player))
end)
```

```lua
-- client.luau: three commands. A real shop draws its own page and sends the same events.
register_command("try", function(_, args) net.emit("shop:try", args[1]) end)
register_command("buy", function(_, args) net.emit("shop:buy", args[1]) end)
register_command("leave", function() net.emit("shop:leave") end)
net.on("shop:tried", function(_, took) ui.notify(took and "Looks good." or "This does not fit.") end)
net.on("shop:bought", function(_, done) ui.notify(done and "Bought." or "Not bought.") end)
```

Set `game.staff` to `shop`. The shop needs `characters` and `outfits` left to
the players, and a server with `[money]` for `money.remove`: use your own
balance otherwise. A barber is the same shop with pieces of categories 31 to
35. To change the base look, send `dress` with another `variant` and the
saved pieces, and save the variant when the receipt is `ok`.

## Example: a tuning shop

The garage gives the player the car the player owns, with its saved parts.
In the shop the player browses the parts of the model by slot, sees each one
on the car, and buys it or leaves with the car as it was.

```toml
# resources/tuning/resource.toml
version = "1.0.0"
description = "Garage and tuning shop"
api = 1
server_scripts = ["orders.luau", "catalogue.luau", "tuning.luau"]
client_scripts = ["client.luau"]
```

```lua
-- catalogue.luau: lines copied from sdk/vehicle-slots.csv and sdk/vehicle-parts.csv.
SLOTS = {
    ["1324C9DA"] = {group = "Performance", label = "Engine"},
    ["3A25339A"] = {group = "Performance", label = "Brakes"},
    -- ... the other lines of vehicle-slots.csv
}
PARTS = {
    -- model = the parts of its line of vehicle-parts.csv, as they are
    ["00408EADCA42BEF4"] = "0106FF1E 0354398B 0428811B",
}
PRICE = {Performance = 5000, ["Paint & Wraps"] = 1500}  -- by group, 2000 otherwise
```

```lua
-- tuning.luau
local cars = {}  -- player = {entity, model, parts = what the car had when the menu opened}

local function carKey(player) return "car:" .. players.identifier(player) end

-- The car the player owns, as it was put away.
net.on("garage:out", function(player)
    if cars[player] then return end
    local car = store.get(carKey(player))
    local x, y, z = players.position(player)
    if not car or not x then return end
    local heading = (players.heading(player) or 0) % 360
    -- The server knows a model by the last 8 digits of its key.
    local entity = entities.create("vehicle", tonumber(car.model:sub(9), 16), x, y, z,
        {bucket = players.bucket(player), heading = heading})
    if not entity then return end
    cars[player] = {entity = entity, model = car.model}
    local saved = #car.parts > 0 and car.parts or nil
    order(player, {op = "create", entity = entity, model = car.model, pos = {x, y, z},
        heading = heading, parts = saved, only = saved and true or nil}, function(receipt)
        if receipt.status ~= "ok" then
            cars[player] = nil
            entities.remove(entity)
        end
    end)
end)

-- The slot of each part of a model, asked 320 at a time once, then kept.
local function slotsOf(player, model, parts, done)
    local kept = store.get("slots:" .. model)
    if kept then return done(kept) end
    local known = {}
    local function ask(from)
        if from > #parts then
            store.set("slots:" .. model, known)
            return done(known)
        end
        local chunk = table.move(parts, from, math.min(from + 319, #parts), 1, {})
        order(player, {op = "slots", parts = chunk}, function(receipt)
            if receipt.status ~= "ok" then return done(nil) end
            for i, part in chunk do
                known[part] = string.upper(receipt.slots[i] or "00000000")
            end
            ask(from + 320)
        end)
    end
    ask(1)
end

-- Opening the menu: read the car, then sort the parts of its model by slot.
net.on("tune:open", function(player)
    local car = cars[player]
    if not car or not PARTS[car.model] then return end
    order(player, {op = "read", entity = car.entity}, function(receipt)
        if receipt.status ~= "ok" or receipt.cut then return end
        car.parts = receipt.parts
        local parts = string.split(PARTS[car.model], " ")
        slotsOf(player, car.model, parts, function(known)
            if not known then return end
            local menu = {}
            for _, part in parts do
                local slot = SLOTS[known[part]]
                if slot then
                    menu[slot.group] = menu[slot.group] or {}
                    menu[slot.group][slot.label] = menu[slot.group][slot.label] or {}
                    table.insert(menu[slot.group][slot.label], part)
                end
            end
            -- One event per group: an event of the server holds 16 KiB.
            for group, entries in menu do
                net.emit(player, "tune:group", {group = group, slots = entries})
            end
        end)
    end)
end)

local function offered(car, data)
    local part = type(data) == "table" and type(data.part) == "string" and string.upper(data.part)
    if not part or not car or not PARTS[car.model] then return nil end
    if string.find(" " .. PARTS[car.model] .. " ", " " .. part .. " ", 1, true) then return part end
end

-- Browsing: the part goes on, and the player sees it.
net.on("tune:try", function(player, data)
    local car = cars[player]
    local part = offered(car, data)
    if not part then return end
    order(player, {op = "fit", entity = car.entity, parts = {part}}, function(receipt)
        local took = receipt.status == "ok" and #lacking({part}, receipt.parts) == 0
        net.emit(player, "tune:tried", {part = part, took = took})
    end)
end)

-- Buying: pay, fit, read back, keep.
net.on("tune:buy", function(player, data)
    local car = cars[player]
    local part = offered(car, data)
    if not part then return end
    local known = store.get("slots:" .. car.model) or {}
    local slot = SLOTS[known[part] or ""]
    local price = slot and PRICE[slot.group] or 2000
    if not money.remove(player, "cash", price, "tuning") then return end
    order(player, {op = "fit", entity = car.entity, parts = {part}}, function(receipt)
        if receipt.status ~= "ok" or receipt.cut or #lacking({part}, receipt.parts) > 0 then
            money.add(player, "cash", price, "tuning refund")
            return net.emit(player, "tune:bought", {part = part, ok = false})
        end
        car.parts = receipt.parts
        store.set(carKey(player), {model = car.model, parts = receipt.parts})
        net.emit(player, "tune:bought", {part = part, ok = true})
    end)
end)

-- Leaving the menu: the car goes back to what it had when the menu opened or at the last purchase.
net.on("tune:close", function(player)
    local car = cars[player]
    if car and car.parts and #car.parts > 0 then
        order(player, {op = "fit", entity = car.entity, parts = car.parts, only = true})
    end
end)

-- Putting the car away: read it, save it, take it.
net.on("garage:in", function(player)
    local car = cars[player]
    if not car then return end
    order(player, {op = "read", entity = car.entity}, function(receipt)
        if receipt.status == "ok" and not receipt.cut then
            store.set(carKey(player), {model = car.model, parts = receipt.parts})
        end
        order(player, {op = "remove", entity = car.entity}, function(gone)
            if gone.status == "ok" or gone.status == "absent" then
                entities.remove(car.entity)
                cars[player] = nil
            end
        end)
    end)
end)

on("playerLeft", function(player)
    local car = cars[player]
    if car then entities.remove(car.entity) end
    cars[player] = nil
end)
```

The client script draws the menu from the `tune:group` events, on a page that
it reaches with `ui.send` and `ui.on`. It sends
`tune:try` with `{part = ...}` as the player moves over a part, `tune:buy` when
the player buys it, and `tune:close` when the menu closes. As a pack, it would
send and hear these values in `args`, as the clothes shop does. The garage and the
shop check where the player stands, as the clothes shop does: left out here
for length. A first car is given by saving `{model = "...", parts = {}}`
under the key of the player, for instance when the player buys it.

Notes:

- Send one order at a time to a player and wait for its receipt. Keep only
  the last part asked when a player scrolls fast.
- The parts of a receipt are what the vehicle has. Keep them, not the parts
  you asked: given back with `create` and `only`, the vehicle comes out as it
  was.
- A receipt with `cut` is not the whole vehicle. Do not save it and do not
  give it back with `only`.
- A part may need another first: a rim size needs a rim, a livery may need a
  paint. When a part does not take, the receipt shows it.
- The game of a player knows one vehicle of this kind. The other players see
  the vehicle and its parts through the server, as any vehicle.

## Keeping what players own and wear

[Fleet](SYSTEMS-GAMEPLAY.md#fleet) is the system of kiwi6 that does this for a whole
server. It sends the orders of this page, and keeps for each player, under the
identifier of the player (`players.identifier`), the vehicles of a garage with
their parts, one look, and the weapons the player carries with their rounds. A
player finds them again at the next visit, from any computer. Name it in
`game.staff`, or take from it what your own resource needs.

A server sets it with convars. They are read at each use, so a change applies
without a restart.

| Convar | Default | What it sets |
|---|---|---|
| `fleet.garage` | `8` | Vehicles one player may keep. `0` closes the garage. |
| `fleet.autosave` | `120` | Seconds between two readings of a vehicle that is out, so that what changed on it is kept even if the player leaves with it. `0`: a vehicle is kept only when it is parked. Never more often than every 10 s. |
| `fleet.looks` | `on` | The look a player saved comes back on arrival. `off` leaves it to your resources. |
| `fleet.arms` | `on` | The weapons a player kept come back on arrival, and what the player carries is kept at each `fleet.autosave`. `off` leaves it to your resources. |
| `fleet.commands` | `on` | Players type the commands below. `off` leaves every menu to your resources. |

| Function | What it does |
|---|---|
| `Garage.keep(player, name, model, parts, version)` | A vehicle the player owns from now on: bought, won, given by the staff. `name` is 1 to 24 of `a-z`, `0-9`, `-` and `_`. `version` is a version of the model, or `nil`. |
| `Garage.out(player, name, place, done)` | The vehicle leaves the garage in its version, with the parts it was kept with, and no other. |
| `Garage.save(player, done)` | Reads the vehicle that is out and keeps what the game says it has now: call it after a shop fitted something. |
| `Garage.park(player, done)` | Reads and keeps the vehicle, then takes it away. |
| `Garage.list(player)`, `Garage.forget(player, name)` | The garage of the player, and one vehicle less in it. |
| `Wardrobe.read(player, done)` | What the character wears now. |
| `Wardrobe.save(player, done)` | Keeps the look: the body the server last gave with `Wardrobe.dress`, and the pieces the game says the character wears. |
| `Wardrobe.restore(player, done)` | The saved look goes back on the character. The shape given with `body` is no part of a look: keep it with the character in your resource. |
| `Armory.give`, `fit`, `strip`, `read`, `inspect` | The weapon orders, in `systems/fleet/armory.luau`. |
| `Armory.save(player, done)`, `Armory.restore(player, done)`, `Armory.forget(player, weapon)` | Keeps what the player carries, gives it back, and forgets one weapon. A weapon the game no longer names stays kept until it is forgotten. |

A list the game cut short, or an empty one, is never kept in place of a whole
one: the garage then keeps the list it has. A vehicle that leaves with its
player is in the garage as it was last read.

Players type `/garage`, `/car <name>`, `/park`, `/look save`, `/look back`,
`/arms`, `/arms save` and `/arms back`. The operator gives a vehicle from the
console with `keep <player> <name> <model> [part ...]`, and tries the weapon
orders with `arm <player> <weapon> [rounds] [equip]`, `arm <player> fit <weapon>
<rounds>`, `arm <player> read`, `arm <player> inspect <weapon>`, `arm <player>
strip <weapon>` and `arm <player> parts <weapon> <part ...>`. The last two answer
`unsupported`.

### From another resource

One resource sends the orders of a server, and the others use it through
exports: a shop, a job or a house calls `exports.fleet.<name>(...)`. Where a
function takes `done`, its export takes a tag of yours instead, a text or a
number, and the answer comes as an event of the server:

```lua
-- A dealer: the player pays, the vehicle is in the garage, then out at the counter.
exports.fleet.keep(player, "coupe", model, nil, "dealer:kept")

on("fleet:done", function(tag, player, ok, status, list, cut)
    if tag == "dealer:kept" and ok then
        exports.fleet.out(player, "coupe", {x, y, z, heading}, "dealer:out")
    elseif tag == "dealer:out" and not ok then
        chat.send(player, "Your vehicle waits in your garage.")
    end
end)
```

The exports are `give`, `fit`, `strip`, `read`, `slots`, `take`, `dress`,
`look`, `saveLook`, `restoreLook`, `keep`, `forget`, `garage`, `out`, `park`
and `save`, with the arguments of the functions of the same name in
`systems/fleet/server.luau`; and `arm`, `kitWeapon`, `stripWeapon`, `arms`,
`inspectWeapon`, `saveArms`, `restoreArms` and `forgetWeapon` for the
functions of `Armory` in `systems/fleet/armory.luau`; and `tune` and `untune` for the workshop below. An export that
could not start answers the same way, with the word of its refusal as `status`.

### The workshop

`systems/fleet/workshop.luau` fits neon, exhaust flames, wheels and performance parts by their name, on the
vehicle that the resource gave. It sends the `fit` order, so everybody sees the parts, and it keeps the vehicle in the
garage once the game says that the step is on.

| Function | What it does |
|---|---|
| `Workshop.kinds()` | The kinds of the table below, in order. |
| `Workshop.steps(kind)` | The steps of a kind, from the smallest, or `nil`. |
| `Workshop.fit(player, kind, step, done)` | The step goes on, in the place of the one of its kind. |
| `Workshop.clear(player, kind, done)` | What the vehicle has of that kind comes off. |

| Kind | Steps |
|---|---|
| `neon` | `1` to `4`. |
| `flames` | Exhaust flames, one step for each colour. |
| `engine` | `1` to `4`. |
| `transmission` | `1` to `3`. |
| `boost` | `turbo`, `nitrous`. |
| `suspension` | `lowered`, `raised`. |
| `build` | `racing-` or `off-road-`, then `standard`, `advanced` or `elite`: the whole set at once. |
| `wheels` | `-8` to `+15`: the size of the wheels, in inches from the one of the model. |
| `rims` | `1` to `39`: the size of the rims. These are steps of the game, not inches. |
| `width` | `1` to `31`: the width of the tyres, in steps of the game too. |

`Workshop.steps` gives the exact names. The game decides which vehicle takes what. `done(ok, status, fitted, cut)`
gets `false` and `"not fitted"` when nothing of the step is on the vehicle: a size of rims, for example, may want a rim
first. Charge the player once `ok` is `true`. A call that cannot start returns `false` and `"kind"`, `"step"` or the
word of `Fleet.fit`.

```lua
-- A workshop of another resource: /neon 2, paid once the vehicle has it.
registerCommand("neon", function(player, args)
    exports.fleet.tune(player, "neon", args[1] or "1", "workshop:neon")
end)

on("fleet:done", function(tag, player, ok, status)
    if tag ~= "workshop:neon" then return end
    chat.send(player, if ok then "Your neon is on." else "This vehicle takes no such neon.")
    -- if ok then: take the price from the money your server keeps
end)
```

The operator tries it in the console with `workshop`, `workshop <kind>` and `workshop <player> <kind> <step|off>`.

There is no tyre smoke and no exhaust smoke to choose: the game has no part and no function for them. The parts whose
name says smoke are tints of the windows. The exhaust flames are what comes nearest.

## A picture with a request for help

A player can join a picture of the game to a message for your team. Your page
offers it, shows the picture and sends it when the player agrees.
[The script API](SCRIPT-API.md#pictures-of-the-game) describes
each function.

```lua
-- server.luau
local asked = {}   -- whose ticket it is: the player may have left when the picture comes
net.on("help:ticket", function(player)
    local ticket, why = images.expect(player, {seconds = 60})
    if ticket then
        asked[ticket] = players.identifier(player)
        setTimeout(100000, function() asked[ticket] = nil end)
    end
    net.emit(player, "help:ticket", {n = 2, args = {ticket, why or ""}})
end, {per_s = 1, burst = 3})

-- Keep the number with the request. The picture is gone after seven days at most.
on("imageReceived", function(player, ticket, image)
    local owner = asked[ticket]
    if owner then store.set("help:" .. owner, image) else images.delete(image) end
end)

-- For the page of a member of the team who may read the request.
function openPicture(member, image)
    local address = images.url(image, member)   -- nil: it is not kept any more
    net.emit(member, "help:picture", {n = 1, args = {address or false}})
end
```

```lua
-- client.luau
local number
RegisterNUICallback("take", function(_, reply)
    local why
    number, why = screen.capture()
    reply({ok = number ~= false, why = why})
end)
RegisterNUICallback("look", function(_, reply)      -- every 100 ms, for 3 s at most
    local address, why = screen.capture_url(number)
    reply({src = address, why = why})
end)
RegisterNUICallback("send", function(_, reply) net.emit("help:ticket") reply({}) end)
RegisterNUICallback("leave", function(_, reply) reply({ok = screen.capture_forget(number)}) end)
net.on("help:ticket", function(ticket, why)
    local left = false
    if ticket then left, why = screen.capture_send(number, ticket) end
    if not left then SendNUIMessage({sent = false, why = why}) end
end)
on("captureSent", function(_, sent, why) SendNUIMessage({sent = sent, why = why}) end)
```

The page calls `take` and `send` from a click, a key or the button of a
controller: a call on its own is refused, and the click that takes the picture
never sends it. Open the button that sends one second after the picture shows,
as a sooner click may be taken for a double one. The page puts `src` in an
`img`. It can show the picture and never read its bytes.

What is in the picture:

- The game as it draws it, with its own display: the map, the objective, the
  hints, the wanted level.
- No page of a server, menu, chat, phone or notification of KIWI6, and no window
  of another program. They are not in the frame of the game, so your page may
  stay open meanwhile.
- A program or another plugin that draws inside the frame of the game, such as a
  frame counter, is in it. The player sees the exact picture before it leaves.

`screen.capture` is `nil` with an older client or server, on a server that keeps
no pictures, for a game whose adapter takes none, and when the player lets the
plugins draw inside the frame (`in_frame=1` in the settings of the script
runtime). Keep your form useful without it.

## The photos of the phone

A player takes photos in the game, keeps some on the server, and your resource
sends them to other players. [The script API](SCRIPT-API.md#photos-of-the-phone)
has the functions and a whole example of a message with a photo. There are two
ways to take one, and both end in `phone.photo_poll`:

- **The camera of the phone of the game**, with its zoom, its filters and its
  selfie. Wait with `phone.photo_poll` every 100 ms while it is open: each photo
  the player takes in it comes to your script. It is the square in the middle of
  the picture, as high as the screen and 1 024 points at most, without the
  buttons around it nor the white corners in its middle. The grid is in it when
  the player shows it.
- **A button of your page**, with `phone.photo`: what the player sees at that
  moment, without any page or menu of KIWI6. The map and the hints of the game
  are in it. The phone in the hand of the character goes away for it, for about
  two seconds, then comes back: prefer the camera of the game when your page is
  on the phone.

```lua
-- client.luau, for a page that shows the last photo and asks before it keeps it
local last, stop
RegisterNUICallback("take", function(_, reply)
    local ok, why = phone.photo(1024)
    if ok and not stop then
        stop = set_interval(100, function()
            local photo, why = phone.photo_poll()
            if photo == nil then return end
            stop() stop = nil
            last = photo or nil
            SendNUIMessage({ photo = last, why = why })
        end)
    end
    reply({ ok = ok, why = why })
end)
RegisterNUICallback("keep", function(_, reply)      -- the click on "Keep it"
    local ok, why = false, "nothing to keep"
    if last then ok, why = phone.photo_save(last.id) end
    reply({ ok = ok, why = why })
end)
on("photo_saved", function(id, saved, why) SendNUIMessage({ saved = saved, why = why }) end)
```

The page puts `photo.src` in an `img`, before and after the photo is kept, and
does the same with an address that `photos.src` gave on the server. In a long
gallery, write `<img loading="lazy">`: the photos then come as the player reaches
them. `phone.photo_save` answers to a click made after the photo was taken: the
one that took it never sends it. The four
functions are not there with an older client or server, on a server that keeps no
photos, and wherever `screen.capture` is not: test `phone and phone.photo`.

The journal of the client says at the start whether the photos of the camera of
the game are seen, then each time the game takes one, and why when there is none.

## Checks that belong to the server

- Every event from a client is a request: check its shape, where the player
  stands (`players.position`), what the player owns and what it pays, on the
  server.
- Never fit a part, put on a piece or give a vehicle because a client says it
  owns it. The lists you save are the ones the receipts gave.
- A hit between players is a claim of one game. [Hits](systems/hits.md) judges them by
  distance, pace and strength; a server that keeps the weapons of its players adds
  its own check there.
- Answer every outcome. `refused`, `expired`, `timeout` and a part that did
  not take leave the player as before: refund what was paid.
