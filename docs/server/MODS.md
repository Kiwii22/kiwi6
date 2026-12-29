# The mods of your players

A server may keep out the players whose game loads mods that it does not accept. The game of each
player says what it loads when it joins, and again whenever that changes while it plays.
`[admission.mods]` of `server.toml` decides what the server does with it, and the resources read
all of it.

```toml
[admission.mods]
policy = "listed"
action = "disable_or_refuse"
allow = ["radio", "Better Lights.asi@1.4.0.0"]
require_declaration = true
trial = true
```

This server accepts two mods. With `trial` it still refuses nobody: its log names whom it would
have refused, and for which file. Read it for a few evenings, complete `allow`, then take `trial`
out.

```text
on trial: the player would have been refused player="Ana" rule="loaded" mods=["Menu.asi@1.2.0.0 sha256:9f86d0…"]
```

## What a game says

| Kind | What it is | What decides |
|---|---|---|
| `mod` | What the folders of mods held when the player joined. A mod of KIWI6: KIWI6 starts it itself, once the server accepted it, and can keep it off. A plugin that another loader started: nothing can turn it off. | `policy` |
| `plugin` | A plugin of another loader that came later, or from another folder of mods: an `.asi` file, or a library. | `policy` |
| `proxy` | A library outside the folder of Windows that has the name of one of its own: `version.dll`, `dinput8.dll`, `dxgi.dll`… | `policy` |
| `script` | A script that one of those loaders runs, such as `scripts/radio/main.lua`. | `policy` |
| `unknown` | A library that no known publisher signed, wherever it comes from: a program that enters the game while it runs is one, and so is a file that somebody put in the place of a library of the game. | `unknown` |
| `part` | An unsigned file of the launcher or of the script runtime, known by its name and its folder alone, or a library that the game brings, known by its code. | accepted, unless `deny` names it |

Each comes with a name, its version when it has one, and the SHA-256 of its bytes when they can be
read. The name is the id of a `mod`, and the name of the file for the others: the id of a plugin is
the name of its file in small letters, `better-lights` for `Better Lights.asi`. Some launchers write
the libraries of the game again under names of their own: each keeps the name that its build gave it.
A game tells 64 mods and 64 other files at most, the unknown ones last. A player who comes in with
more than about fifty mods names them all, but the last ones come without their SHA-256.

What never leaves the computer of the player: the folder of a file, and the name of any known
software. Graphics drivers, overlays, recorders, voice programs, tools of keyboards and mice,
antivirus programs and text input are known by the publisher of their signature, never by the name
of a file; the server gets their number and nothing else. Windows, the program of the game and KIWI6
are not told at all. No list of the programs of the computer is ever made. The player reads in the
settings of the menu exactly what a server is told.

The game looks when a library comes or goes, and every minute. A join never waits for it more than
a second: what is not ready by then follows during the game, and meets the same rules. A player whose
game loads a file that you refuse is out within seconds. A menu that comes under any name is an
`unknown` file: the log names it as fast, but its player stays until you write `unknown = "refuse"`.

## What the server does

| Key | Values | Effect |
|---|---|---|
| `policy` | `any`, `listed`, `none` | Which mods, plugins, proxies and scripts it accepts: all, those of `allow`, or none. Left out, the line `mods` of [`[protection]`](PROTECTION.md) decides. |
| `action` | `disable`, `disable_or_refuse`, `refuse` | What happens to one that it does not accept. Only a mod of KIWI6 that does not run yet can be kept off. **With `disable`, anything else stays on and the player plays with it**: the log says `refused mods stay on`. With `disable_or_refuse`, that player is refused. Left out, the preset `protected` takes `disable_or_refuse`. |
| `allow`, `deny` | lists | See below. `deny` wins over everything, the `part` files included. |
| `unknown` | `allow`, `watch`, `refuse` | The `unknown` files that `allow` does not name. `watch`, by default, lets the player in and tells the log and the resources. |
| `require_declaration` | `true`, `false` | Refuses a client that says nothing of its mods. |
| `require_loaded` | `true`, `false` | Refuses a KIWI6 client too old to say what else its game loads. Its player reads that it has to update. |
| `gateway` | `allow`, `watch`, `refuse` | The players who come through the gateway from the other client. See below. |
| `trial` | `true`, `false` | Refuses nobody and keeps nothing off: the log says what the rest of the table would have done. |
| `message` | a text | What a refused player also reads, in your words: where to ask, or which mods you accept. One line of 200 characters at most. Left out, nothing. |

Keep `unknown = "watch"` at first, whatever the preset. Any program that enters games counts
there, those that nobody listed yet as well: read a week of your log before `refuse`.

A library of the game among the `unknown` files was replaced, or comes from another version of the
game than those that KIWI6 knows: after an update of the game, most of your players have it. Never
write its name in `deny`: every player has a file with that name, and the digest alone tells them
apart.

**With `unknown = "refuse"`, an update of the game keeps everybody out.** When it comes, write
`unknown = "watch"` and type `reload`. Go back to `refuse` once your players have a release of KIWI6
that knows the new files, and your log no longer names them.

`trial = true` in [`[protection]`](PROTECTION.md) puts the mods on trial too, unless this table writes a
`trial` of its own.

`reload` applies a change of this table to the players who join from then on. A server of an
earlier release refuses to start with a key that it does not know: update the program first.

## Naming a file

An entry of `allow` or `deny` takes one of these forms. Each list holds 1 024 entries at most.

| Entry | Names |
|---|---|
| `radio` | The mod with this id, or the plugin `Radio.asi`. |
| `Better Lights.asi` | The file with this name, in any case of letters, and the plugin `better-lights`. |
| `Better Lights.asi@1.4.0.0` | The same, in this version only. |
| `sha256:` and 64 hexadecimal digits | This very file, whatever its name. |

**A name proves nothing: anybody can rename a menu to a name that you allow.** Only the digest
names the bytes, so only the digest holds against a renamed file. The log and the resources give the
name, the version and the digest of each file, ready to copy. The digest of a script covers its
files of code, and changes with any of them.

The log names a file once for each visit of a player, 16 files in a line and 256 in a visit: the
resources read the others.

## Programs that give the game the keyboard and the mouse

Many players use one, and it is no cheat menu. Nobody signed its library, so your table takes it for
any other file:

| Where its library is | What it is | With `policy = "listed"` and `action = "disable_or_refuse"`, or with `protected` |
|---|---|---|
| In a folder of mods | `mod` or `plugin` | The player is refused, at the door or within seconds of its coming |
| Elsewhere | `unknown` | The player plays, and the log names the file, until you write `unknown = "refuse"` |

To let such a program in, copy the name of the file from your log, with its `.dll`:

```toml
allow = ["keys.dll"]
```

* The name of the file accepts all its versions, wherever they are. The id alone, `keys`, misses the
  one that is `unknown`.
* Such a program may be started by a second file, which takes the name of a library. With a name of
  Windows, that file is a `proxy` and needs a line of its own, such as `"version.dll"`. With a name of
  the game, it is `unknown` and needs one only with `unknown = "refuse"`.
* A name proves nothing, as above: a menu that takes it comes in too. A digest accepts one version,
  so it needs a line at each update of the program.

The player who is refused reads the name of the file, and that it can take it out, close the program
that adds it, and come back. Say in `message` what you accept.

With the best known of these programs, KIWI6 keeps its own keys: talking takes no phone out, and
opening the chat sets no bomb off. A page of the server or the menu keeps the clicks and the camera
too. With another one, the player gives those actions of the game other keys in that program.

## What the player reads

The screen of a refused player, in the language of its menu, names the file and says what to do:
close the game, remove that file, come back. When a mod of KIWI6 is refused only because it runs
already, it says to restart the game. The player is not banned and no mark is kept: it comes back
as soon as its game is clean. A player put out during the game reads the same words.

Your `message` comes under that, as the words of your server and as plain text: nobody translates
it, and an address in it is not a link.

The menu also says before the join, on the card of a listed server, whether it accepts mods: every
one, some or none. The server signs that word with the rest of [its listing](LISTING.md): `none` for
the policy `none`, `listed` as soon as anything can be refused, `any` otherwise and while `trial` is
on.

## Players who come through the gateway

Nobody sees the mods of the players who come with the other client. They are asked for no
declaration: `require_declaration` and `require_loaded` leave them alone, and `gateway` alone
decides. `watch`, by default, lets them in, and the log says that nobody sees their mods when the
table refuses anything. `allow` says nothing. `refuse` keeps them out, and they read, in the language
of the server, that it takes the KIWI6 mod only. A server that wants no cheat menu at all takes
`refuse`: any other value leaves that door open.

A gateway that runs as a program of its own is known by the name of its build, which a modified
client can take too. That client would hide its mods in any case.

## Resources

`players.mods(id)` gives the mods and the files of a player with what the server did with each, and
`player_mods` tells a change: see [the scripts guide](../SCRIPT-API.md#the-mods-of-the-players).
A player who is refused at the door never entered: only the log of the server names its files.

## What this does not stop

All of this is the word of the game of the player. A modified client can stay silent or lie, a menu
written straight into the memory of the game leaves no file to name, and a file can bear the name of
a `part`. These rules keep honest players on the mods that you want, stop the menus that people
download, and give your team a trace. What holds against a cheat is the authority of the server over
the health, the speed, the moves, the weapons and the money: [the protection of your
server](PROTECTION.md).
