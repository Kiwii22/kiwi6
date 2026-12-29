# The pictures of the players

A player can join a picture of the game to a request for help, when a resource of your server
offers it. This page says what your server keeps then, where and for how long, and what is left to
you. The [guide of the resources](../SCRIPT-API.md#pictures-of-the-game) has the functions.

## What is kept

- One JPEG for each picture that a player sent: the game alone, 1 280 points a side and 200 KiB at
  most. The pages of your server, the chat, the notifications and the other programs of the player
  are not in it. The server refuses a file that holds anything else, such as a place or a date.
- The player asked for the picture, saw it, then sent it. The server cannot take one, and refuses
  every picture for which a resource gave no ticket to that player. It keeps 32 pictures of one
  player at most, those of before its last start left out, so that nobody takes the room of all.
- The server checks the form of each file and does not open the picture. A modified client can send
  another picture than that of the game: treat it as what a player says, not as a proof.
- The files have a number drawn at random and the second they came at for a name. The folder does
  not say who sent them: only the resource that received the number does. The log tells the number
  when a picture is kept and when it is erased, and nothing more.

## Where, and for how long

The pictures are in the folder `images` of the data folder, in no database. Neither the daily
copies nor the command `backup` take them.

The server erases each one by itself seven days after it came: at its start, then as long as it
runs, whether the resource that asked for it still runs or not. A picture whose time ended while
the server was stopped goes at the next start. Moving the clock back does not keep one longer. A
resource can erase one before.

## Settings

```toml
[images]
enabled = true
folder = "images"
keep_days = 7
total_mib = 100
```

| Setting | Meaning |
|---|---|
| `enabled` | `false`: no resource may ask for a picture. Those already there are still erased in time. |
| `folder` | Where they are: a folder of the data folder, or a whole path. It is theirs alone: the server does not use one that holds other files, save those that a system puts there by itself. |
| `keep_days` | How many days a picture is kept, from 1 to 7. |
| `total_mib` | What all of them may take, from 1 to 1024 MiB. Without room for another, the resources are told that none can be sent. |

The four lines are the defaults. A change waits for the next start, and `reload` says so. After a
change of `folder`, erase the former one yourself: the server does not look at it any more.

## What is left to you

- **Your own backups.** A copy of the whole data folder holds the pictures, and outlives them. The
  folder carries the mark `CACHEDIR.TAG`. The server manager leaves it out, and so do `tar`,
  `borg` and `restic` with `--exclude-caches`. Tell the others, `rsync --exclude images/` for one,
  and think of the snapshots of your disk.
- **Who sees them.** The resource decides who opens a picture. Each opening makes an address that
  only the page of that player can read, for two minutes.
- **Your rules.** A picture of the screen of a player is about that player. Say in your rules that
  your team sees it and that it is gone after seven days.

## When it does not work

| The log says | What to do |
|---|---|
| `the folder of the pictures cannot be used` | The reason follows: no right to write there, a full disk, or a folder that holds other files. The rest of the server runs, no picture is taken, and the server looks again every minute. Those that came since its start still end in time. |
| `picture not erased` | A file is held by another program or its rights changed. The server tries again every minute. |

An older client is never told of any of this. One whose game takes no picture shows those that the
server opens to its player, and gets no ticket, unless it is of an earlier version, which does not
say so. The function is not there for either.
