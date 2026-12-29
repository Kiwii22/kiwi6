# Phone home

An example rather than a system: the home screen of your server on the phone that the character holds,
with a wallpaper that each player chooses and icons of your own.

A server cannot change the wallpaper of the game: this page covers the whole screen of the phone instead.
It needs the page view of the client on Windows. Everywhere else, the player keeps the phone of the game.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure phone-home` in the
console. One resource has the phone at a time: do not run it with [phone](phone.md), unless it takes one icon
alone, as below.

## Use it

| Icon | What it opens |
|---|---|
| Services | The people to call. Your resources hear the call. |
| Camera | The camera of the game. |
| Wallpaper | Three pictures to choose from. |
| Phone | The phone of the game, with its own applications, until the player puts it away. |

The arrows and Enter or A choose, Escape or B goes back, as on [any page of the
phone](../CLIENT-API.md#the-phone-in-the-hand).

## Set it

- `SERVICES`, at the top of `server.luau`: who can be called. `WALLPAPERS`: the pictures, the
  first one for a player who chose none.
- Your own pictures go in `ui/`, their names in `WALLPAPERS`, and the files in `resource.toml` and
  `kiwi6.play.json`.
- `WHOLE = false`, at the top of `client.luau`: the phone stays the one of the game, with one
  more icon that opens this page.

## From your resources

```luau
on("home:called", function(player, service)
    print(players.name(player) .. " calls: " .. service)
end)
```

A player calls twice at once at most, then once every five seconds.

## How it is made

| File | What it does |
|---|---|
| `server.luau` | Keeps the wallpaper of each player and hands the calls to the other resources. A name that is not in its lists changes nothing. |
| `client.luau` | Asks for the phone, opens the camera, and gives the phone back to the game when the player asks. |
| `ui/home.html`, `home.css`, `home.js` | The screen, and the pictures beside it. |

## What it stores

The name of the wallpaper, in the store of the resource, under the identifier of the player.
