# The HUD of KIWI6 on your server

KIWI6 draws a small HUD in the game of each player: health, who is speaking, the state of the
connection and the like, and a short notice at the start that names the key of the menu. A
server that draws its own HUD turns the one of KIWI6 off, or hides the parts it replaces.
Nothing else changes for the player: the menu, the chat and the voice keep working.

## Settings

```toml
[hud]
enabled = true
hidden = []
```

| Setting | Meaning |
|---|---|
| `enabled` | `false` turns the whole HUD of KIWI6 off on this server. |
| `hidden` | Names of the widgets this server hides while the rest stays. |

The names: `health`, `armour`, `stamina`, `voice`, `vehicle`, `weapon`, `compass`,
`notifications`, `prompts`, `network`, `hint`. `hint` is the notice that names the key of
the menu. A name that is not in this list is refused when the file is read, so that a typing
mistake never leaves a widget on the screen.

`reload` applies a change to the players who are there, without a restart. The reply says
`hud applied`.

## From a resource

A resource that draws part of the HUD hides the matching widgets from its client script, and
only while it runs:

```lua
hud.hide("health", "armour", "weapon")   -- some of them
hud.hide()                               -- all of them
hud.show("weapon")                       -- give one back
```

What a resource hid shows again when the resource stops or restarts. A widget stays hidden
while the server or any running resource hides it. A call that names no widget changes nothing
and writes a warning in the log of the resource.

These names are the widgets of KIWI6. The bars that the game itself draws, such as its money and its
health, are another matter: a pack puts them away with a `hud.hide(part)` of its own.
[On the screen](../CLIENT-API.md#on-the-screen) says how.

A resource that draws the money of the player reads it in its client scripts, with
`money.mine()` and the event `moneyChanged`: see [the money](MONEY.md#in-the-client-scripts).

Server scripts read the two settings as variables: `convar.get("hud_enabled")` is `"1"` or
`"0"`, and `convar.get("hud_hidden")` the names, separated by commas.

## What stays with the player

Two things are shown whatever the server asks: who is speaking, when the player asked in the
accessibility settings to always see it, and the notice that the screen is being captured.

## On the wire

The clients read two replicated variables, `hud_enabled` and `hud_hidden`, in the Welcome and
in the updates of variables. They are set by the server: a `[[convar]]` of the same name is
replaced. A client that does not know them draws its HUD as before; a
server that does not send them leaves the whole HUD on.
