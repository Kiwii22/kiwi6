# The moments before a death

Two players do not agree on how one of them died. Your server can ask its players to keep the last
fifteen seconds before each of their deaths, as small pictures, and your team can ask to see them. This
page says what is kept, where and for how long, who sees it, and what is left to you. The [guide of the
resources](../SCRIPT-API.md#moments-before-a-death) has the functions.

It is off by default. Turned on, nothing is taken yet: each player agrees first, once for your server,
in the menu of KIWI6. Without both, the game takes no picture and nothing slows it down.

## What is kept, and where

- **On the computer of the player.** The game takes about three small pictures a second, 640 points wide
  at most, and holds the last fifteen seconds in its memory. When the player dies, they become one file
  of that computer, sealed for the account that runs the game as its profile is, with the hour, your
  server and the number of the death. A player who does not die leaves no file.
- **Never what a player writes.** The pictures show the game alone. None is taken while the menu, the
  chat, a page of your server that has the keys, one on the phone in the hand or another field for text is
  open, nor just after.
- **For seven days at most**, ten deaths on your server and twenty in all: the oldest gives way. The
  player sees them in Settings and erases one, those of your server, or all of them. What gets too old
  while the game is closed goes at its next start.
- **On your server, only what the player sent**, in the folder of the [pictures](PICTURES.md), in no
  database and in no copy that the server makes. It is erased `keep_days` days after it came, seven at
  most.

## When your team asks

A resource asks for a death, or you do in the console. The player hears of it in the game, and reads in the
menu who asks, why, for which death and how long your server keeps it. They see the very pictures that would
leave, then choose to send them or not.

- Only the player sends. Without an answer in time, nothing leaves.
- **A refusal disconnects nobody and punishes nobody.** What it is worth is for your team to say, in your
  rules and before it happens: a player may have good reasons to keep a picture of its screen.
- A death that was sent or refused cannot be asked for again.
- A player who did not agree looks like one who did not die: the answer is `nothing kept` for both. Your
  team cannot tell them apart, and should not hold it against anybody.

**A film helps to judge, and proves nothing alone.** A modified client can send other pictures than those of
the game, or say that it has none. Weigh it with what your server knows of the fight: the hits, the
distances, the words of the others.

## Settings

```toml
[images]
enabled = true
keep_days = 7

[moments]
enabled = true
```

| Setting | Meaning |
|---|---|
| `enabled` | `true`: the server asks its players to keep their moments. It needs `[images]`, whose folder, days and room serve for the films too. `false`, the default: no client hears of it. |

A change waits for the next start, and `reload` says so. The films that came before you turn it off stay
until their time: the console still reads and erases them, and your resources can erase them too.

A film weighs 1 MiB or so, 2 MiB at most: with `total_mib = 100`, count fewer than a hundred of them beside
the other pictures. The server keeps four films of one player at once, asks one player for one death at a
time, and waits for eight answers at once. A player sends 64 KiB a second at most, after everything else the
game says: a film takes about twenty seconds to come and holds nothing back.

## Console

| Command | What it does |
|---|---|
| `moments` | The films that the server keeps, with their number, their size and when they came, and how many players are asked now. |
| `moments <player>` | The deaths that this player can be asked for, with their hour. |
| `moments ask <player> [<death>]` | Asks for a death, the last one when you give no number. The player reads the name of your server, and has two minutes. The answer comes in the log: `sent`, `refused`, `late`, `lost` or `busy`. |
| `moments read <moment>` | Writes the pictures of a film in `moments-read`, a folder of the data folder, for your team to look at. The name of each says how long before the death it was. They go within a minute of the film. The log keeps a line of it. |
| `moments erase <moment>` | Erases a film now, and what `moments read` wrote of it. |

## What is left to you

- **Your rules.** Tell the players that your server asks for moments, who of your team may ask, what for, and
  what a refusal means. These are pictures of the screen of a person.
- **Who asks, and who sees.** The resource decides: give the right to those who judge, and write in your own
  journal who asked for what. Each opening makes an address that the page of one member of the team can read,
  for ten minutes.
- **Your own backups.** The folder of the pictures and `moments-read` carry the mark `CACHEDIR.TAG`: the
  server manager leaves both out. Tell the other programs, as for [the
  pictures](PICTURES.md#what-is-left-to-you).

## When it does not work

| What you see | What to do |
|---|---|
| `[moments] enabled: it needs the folder of [images]` at the start | Write `enabled = true` in `[images]` too. |
| `off` in a resource | `[moments]` is not turned on, or the server was not started again since. |
| `unsupported` | The client of this player keeps no moment: an older version, the relay of a console, or a player of another program who came through the gateway. |
| `nothing kept` | The player did not die lately, did not agree, or its game had no picture of the last seconds: the menu was open, its graphics card makes none, or its game shows the pages of the server in its own picture. |
| `busy` | The player already has a death to answer for, or eight players are asked at once. As an answer, it says that the player was asked too often: three times in ten minutes at most, and no more for a death that was left twice without an answer. |
| `full` | Four films of this player are kept already, or the folder of the pictures has no room: erase one, or raise `total_mib`. |
| `lost` | The player left for good, the film was gone, or it did not come whole. Ask again if the death is still listed. |

An older client is never told of any of this, and a newer one on an older server keeps nothing: the rest works
as before.
