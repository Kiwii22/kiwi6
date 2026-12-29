# Anti-cheat

One table to begin with, and three profiles ready to use, on top of the checks that the server makes at
every moment: teleports, speed, health, the bounds of the world and more. They are settings, not a script.

## Begin with one table

Most servers need [`[protection]`](../server/PROTECTION.md) of `server.toml` alone:

```toml
[protection]
preset = "protected"
trial = true
```

- Each subject takes one word: `allow`, `watch` (accepted, and told), `block` (corrected or refused, and
  told) or `kick` (blocked, and a player who is blocked again and again leaves, without a ban). The subjects
  are the mods, the entities, the weapons, the health, the jumps, the speed, the damage and the money.
- With `trial = true` nothing is blocked and nobody has to leave: the log, and the event `ruleBroken` of the
  resources, say what would have been. Play a few days this way, then take the line out.
- A resource that moves, heals or revives a player says so with `players.expectMove`, `players.heal` and
  `players.revive`. What a resource does without telling the server looks like a cheat: the trial shows it.

The profiles below are for whoever sets the detailed tables by hand. Use one or the other: what a profile
writes wins over `[protection]`.

## The profiles

| Profile | Mods of the players | What a client may create | Level of the checks |
|---|---|---|---|
| `compatible.toml` | Those of your list. Another mod of kiwi6 is kept off. What another loader started stays on, and the log says so. | Nothing | `standard` |
| `strict.toml` | None. Each client declares what it loads, and is refused otherwise. The players of the [bridge](../BRIDGE.md) are refused too: nobody sees their mods. | Nothing | `strict` |
| `off.toml` | All. | The limits of your settings | `off`: only the rules that protect the server itself |

`compatible` and `strict` hold the health of a player to 200, and correct a value above it.

## Switch one on

Copy a profile beside `server.toml` under the name `server.override.toml`, then restart the server.
When you already have that file, merge the tables into it.

```sh
cp systems/anticheat/compatible.toml server.override.toml
./kiwi6-server check
```

- `[admission.mods] allow` lists the mods that you accept, as `id`, `id@version`, the name of a file or its
  SHA-256. `message` is a line of yours that a refused player reads under the name of the file, such as
  where to ask. [The mods of your players](../server/MODS.md) has the whole table.
- A game also tells the foreign files that it loads. Four more keys decide about them: `unknown` for a file
  that nobody known signed, `gateway` for the players of the bridge, `require_loaded` to refuse a client too
  old to tell, and `trial = true`, which refuses nobody and writes in the log who would have been, and for
  which file. Begin with `trial`, complete `allow`, then take the line out.
- `[world.validation.rules]` gives one rule another action than the one of the level.
- `[world.validation.sanctions]` decides what happens at too many breaks. **No profile kicks or bans
  anyone**: `kick_at` and `ban_after_kicks` are 0 until you write a threshold.

After `reload`, `[world]` and its checks apply at once, and the mods are asked of the players who join
from then on.

To go back, stop the server and take the tables of the profile out of `server.override.toml`, or the whole
file when it holds nothing else.

## Weapons that a resource gives

When your resources decide who carries what, set `inventory_weapons = true` in the
[game rules](../HOSTING.md#game-rules). A resource then gives each player its list as they join, and
again at each change, with `players.setWeapons(id, {"362c337e"})`: 128 weapons at most, each a text of eight
hexadecimal digits. An empty list leaves the player no weapon.

## Commands and permissions

`evidence <player>` shows what the checks recorded about a player. Read it before you choose a
threshold. A role with `anticheat.exempt` is left out of the rules and of their sanctions, for the
staff. A system that moves a player tells the server first, so its moves are no break.

## Know its limits

A list of mods is the word of the client: a modified client can stay silent or lie. The list keeps
honest players on the mods that you want, and the checks of the server are what stops a cheat.

## What it stores

Nothing of its own. The server keeps the evidence of a player while they are connected, and the bans
in its database.
