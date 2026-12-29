# Arena

A match on any open space. The server keeps the health, the rounds and the score of each player
who joined. A client sends a direction, never a hit: the server finds the target from the
positions it knows, in the same instance of the world. Nothing touches the save of the player.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure arena` in
the console.

## Commands

Players type these in the chat. No permission is needed.

| Command | What it does |
|---|---|
| `/arena join [weapon]` | Joins with 100 health and the rounds of that weapon. A pistol when no weapon is named. |
| `/arena status` | Health, rounds loaded, rounds left and score. |
| `/arena reload` | Loads the weapon again. |
| `/arena leave` | Leaves the match. |
| `/equip <weapon>` | Takes a weapon that the player owns in hand. |

A weapon is named by its 8 hexadecimal digits, from `weapons.csv` in the `sdk` folder.

## Set it

The classes are at the top of `server.luau`, one line per class: damage, range in
metres, magazine, reserve, milliseconds between two shots and milliseconds to reload.

| Class | Damage | Range | Magazine | Reserve | Between shots | Reload |
|---|---|---|---|---|---|---|
| Pistols | 25 | 65 m | 12 | 36 | 250 ms | 1.7 s |
| Revolvers | 40 | 80 m | 6 | 24 | 500 ms | 2.2 s |
| Submachine guns | 15 | 65 m | 30 | 90 | 100 ms | 1.9 s |
| Shotguns | 55 | 28 m | 6 | 24 | 720 ms | 2.4 s |
| Assault rifles | 26 | 110 m | 30 | 90 | 130 ms | 2.2 s |
| Tactical rifles | 32 | 140 m | 20 | 60 | 220 ms | 2.1 s |
| Sniper rifles | 70 | 240 m | 5 | 15 | 1 s | 2.8 s |
| Machine guns | 21 | 125 m | 60 | 120 | 110 ms | 3.4 s |

Launchers, thrown weapons, melee weapons and tools have no practice rules: `/equip` takes them in
hand, `/arena join` refuses them.

## From your resources

The event `arena:hit` gives the shooter, the target, the weapon, the damage and the health left.

## What it stores

Nothing. A match ends with the session, the instance or the restart of the resource.
