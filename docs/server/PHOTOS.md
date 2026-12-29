# The photos of the players

The players of your server can take photos in the game and keep them there, when a resource offers it:
a phone that sends them to a friend, a wall in town, a file of the police. This page says what your
server keeps then, where, who sees it, and what is left to you. The [guide of the
resources](../SCRIPT-API.md#photos-of-the-phone) has the functions.

The [picture of a request for help](PICTURES.md) is another thing: it is for your team alone and is
gone after seven days. A photo stays until somebody erases it.

## What is kept

- One JPEG for each photo that a player chose to keep, 1 024 points a side and 200 KiB at most. It is
  the picture of the game, without the pages of your server, the menus, the chat or another program.
  A photo of the camera of the phone is the square that the player saw.
- The player acts in the page of the resource for each one. Neither the server nor a script takes a
  photo or keeps one alone.
- The server reads each file whole before it keeps it, and refuses one that holds anything beside the
  picture, such as a place or a date. It does not open the picture. A modified client can send another
  picture than that of the game: treat a photo as what a player says, not as a proof.
- With it: its number, its size, the resource it came to, the player who took it, when it came, and
  the people it is shared with.

No photo comes when no resource listens to them: a server without such a resource has nothing to do.

## Who sees a photo

- The player who took it, and those the resource shares it with. The right goes with the person, from
  one session to the next and to the account of a [linked client](ACCOUNTS.md), not with a place on
  the server. The resource takes it back when it wants.
- Your team, with the console command `photos read`, which writes a line in the log.
- Nobody else. A photo has no public address: it travels in the session of the player, encrypted like
  the rest. Somebody who learns the number of a photo gets nothing with it.

A player who saw a photo may have copied its screen: a resource that takes a photo back cannot undo
that.

## Where, and for how long

The photos are in the file `photos.db` of the data folder, apart from the database of the server. The
daily copies and the command `backup` leave it out, as it may be large. It stays there for as long as you
keep it: the server erases no photo by itself. An erased photo is wiped from the file too, and so is
the copy that `photos read` made of it.

## Settings

```toml
[photos]
enabled = true
file = "photos.db"
per_player = 200
total_mib = 2048
regulars_percent = 25
```

| Setting | Meaning |
|---|---|
| `enabled` | `false`: no photo comes and none is shown. Those already kept stay in the file. |
| `file` | The file of the photos, in the data folder, or a whole path to use another disk. It is theirs alone. |
| `per_player` | How many photos one player keeps at once, from 1 to 2000, for all the resources together. Past them, the next one is refused until one is erased. |
| `total_mib` | What all of them may take, from 1 to 65536 MiB. Past it, no photo comes. |
| `regulars_percent` | The last part of `total_mib`, from 0 to 90 percent, that only the regulars may fill: the players your server first saw a week ago or more. 0: all of the room is for everyone. |

The five lines are the defaults. A change waits for the next start, and `reload` says so. With a smaller
`per_player` or `total_mib`, the photos already there stay.

### When the room runs out

Anyone can come back with a new identity, and each one may keep `per_player` photos. With the lines above,
newcomers fill 1536 MiB together and no more: the 512 MiB that are left go on taking the photos of your
regulars. The week counts from the first time the server let the player in, and goes with it to its account.
Someone who came once and waits for a week is a regular as well: this part slows them down, and stops nobody.

The log warns you three times, long before the photos of everybody stop: when they take 80 percent of the
room that is for everyone, when newcomers can keep none, and when nobody can. It says each step once, and
again only after the photos went down under 70 percent. Then:

1. `photos` in the console names the five players whose photos weigh the most.
2. `photos <player>` lists them, and `photos read <photo>` shows you one.
3. `photos forget <player>` erases those of one who fills the room on purpose. Or raise `total_mib` and
   start the server again.

A photo never holds back the game: a player sends 64 KiB a second at most and one photo every two
seconds, and receives 256 KiB a second at most.

## Console

| Command | What it does |
|---|---|
| `photos` | How many photos there are, what they weigh, and the five players whose photos weigh the most. |
| `photos <player>` | The photos of a player, the newest first: number, size, date, resource, and with how many people each is shared. The player is its number on the server, or its identifier when it is away. |
| `photos read <photo>` | Writes the photo as a file of the folder `photos-read` of the data folder, for your team to look at. Erase the file when you have seen it. |
| `photos erase <photo>` | Erases a photo for everybody. |
| `photos forget <player>` | Erases every photo that this player took. |

## What is left to you

- **Your own backups.** Copy the file yourself, with the server stopped, if the photos matter to you.
  The backups of the server manager take the whole data folder, this file included: count its size, and
  think that a photo erased since then is still in an older backup.
- **What players send each other.** Say in your rules what a photo may show, that your team can read
  those of the server, and how a player asks for its own to be erased: `photos forget` does it.
- **Room.** A thousand photos take 200 MiB at most.

## When it does not work

| What you see | What to do |
|---|---|
| `the server keeps no photo: their file cannot be used` in the log | The reason follows: no right to write there, a full disk, or a file that is not one of photos. The rest of the server runs without photos until its next start. |
| `full` in a resource | The player has `per_player` photos, or all of them take `total_mib`, or the player is new and the room for everyone is full: see [When the room runs out](#when-the-room-runs-out). |
| `the photos soon fill the room that is for everyone` in the log | Make room while everybody can still take photos: see the same part. |
| `the resource takes no photo` in a resource | Its server script has no `on("photo_saved", ...)`, or it stopped. |
| `the file of the photos refuses a change` in the log | The disk is full or fails. The change holds until the server stops: a photo erased then may be back at the next start. Make room, and erase it again. |
| `a row of the photos is left out` in the log | Something else changed the file. The other photos are there. |

An older client is never told of any of this: it takes no photo and shows none, and the rest works as
before. A client whose game takes no picture shows those of the others.
