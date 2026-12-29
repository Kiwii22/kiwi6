# Estate

Property on the buildings of the world. The staff registers a building and its holder, then a
second point: the door becomes a passage between the two. The holder shares and revokes keys. A
revoked key never traps a visitor inside.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure estate` in the
console.

## Commands

Players type these in the chat. No permission is needed: the deed and the keys decide.

| Command | What it does |
|---|---|
| `/estate locate <house>` | Shows where the door is, to the holder and the players with a key. |
| `/estate use <house>` | Goes through the door, within 4 m, one way or the other. |
| `/estate share <house> <player>` | The holder gives a key. |
| `/estate revoke <house> <player>` | The holder takes it back. |
| `/estate clear` | Removes that mark. |

These two work in the console only. `<player>` is the number that `players` prints.

| Command | What it does |
|---|---|
| `estategrant <house> <player>` | Registers the building: its door is where this player stands, and the player holds the deed. An existing deed is never overwritten. |
| `estatelink <house> <player>` | Registers the other end of the passage where this player stands, more than 10 m from the door, in the same instance. Type it again to move it. |

A house name has up to 32 characters: `a-z`, `0-9`, `-` and `_`.

## From your resources

The event `estate:access` gives the player, the house and whether the player holds the deed. It
comes when a key opens the door, so that a housing resource adds rules of its own.

## What it stores

In its own database: `estate_deeds`, `estate_keys` and `estate_destinations`. Holders and guests
are stored by the key of their client, never by name.
