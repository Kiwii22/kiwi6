# The phone of the game on your server

The game gives each player a phone, on the up arrow of the controller. A server whose resources
draw a phone or a menu of their own turns it off, so that one button does not open two things. A
server without one has nothing to write: the phone stays.

## Setting

```toml
[phone]
game = false
shown = true
```

| Setting | Meaning |
|---|---|
| `game` | `false`: the phone of the game stays closed. `true`, or the line left out: the player opens it as usual. |
| `shown` | `true`, or the line left out: the players nearby see the phone in the hand of a player who has it out, on foot. `false`: they do not. A gesture, a movement or an object that a resource gives the player comes first. |

Only the phone is kept closed. Everything else that the same button does in the game still works,
and the button still reaches the resources of the server. A phone already in the hand of a player
when the server turns it off is put away.

`reload` applies a change to the players who are there, without a restart. The reply says
`phone applied`.

## From a resource

A client script keeps the phone closed for its own player, for as long as it runs:

```lua
input.game_phone(false)  -- this script draws the phone
input.game_phone(true)   -- the game has its own again
```

A resource can also show a page of its own on that phone, in the hand of the character:
`phone.page("ui/phone.html")`. While a page is there, `game = false` no longer keeps the phone
closed: it is the one of the server. `input.game_phone(false)` still does. Or it adds icons to the
home screen of the game with `phone.app`, on a server that leaves the phone to the game.
[The phone in the hand](../CLIENT-API.md#the-phone-in-the-hand) lists the functions of
`phone`. Two resources are ready: `systems/phone`,
messages between the players, and `systems/phone-home`, a home screen with its wallpaper and icons.

The phone of the game opens only when neither the server nor a script of the player keeps it
closed. A script that stops gives it back. Server scripts read the setting as a variable:
`convar.get("game.phone")` is `"off"`, `"on"` or empty. Empty means that the server does not say.

## On the wire

The clients read one replicated variable, `game.phone`, in the Welcome and in the updates of
variables. With the line left out, the server does not set it, and a `[[convar]]` or a resource
may. An empty value, or a value that is not one of its words, counts as unsaid. A client that does
not know the variable leaves the game as it is.
