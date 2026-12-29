# Updates

![The update in five steps: ask the release hosts, check the signed manifest, download, swap the files over one or two starts, and keep the new version once the world loads, or go back to the previous one](assets/update-flow.png)

**kiwi6 keeps itself up to date, since 0.1.1.** The client installs new versions by itself,
and so does a server that you start yourself, each time it starts. So does the server manager, for the servers
that it runs, at 5 in the morning unless you choose another hour. No server is cut off from its players for it:
the host chooses [an empty server, or a change with the players inside](#with-the-players-inside). Old and new
versions play together, so nobody has to update on the same day.

| | The client | The server |
|---|---|---|
| Windows | By itself: the new version runs after one or two more starts of the game | By itself, each time it starts, when you type `update`, or by the server manager |
| Linux | The same code under Proton and Wine: [to try](INSTALL.md#linux) | The same as on Windows |
| macOS | The same: [never tried](INSTALL.md#macos) | The same: [never tried](HOSTING.md#macos) |
| PS5 | There is no kiwi6 client for the PS5 yet; we are working on one | No server runs on it |

Your nickname, favourites, settings and key are not in the folder of the mod. A new version
finds them again.

All of this was tried with a stand-in for the site of the releases. The client also did a whole update in the
game, from a test site: found by itself, downloaded during a session, installed over two starts. The first
update that players and hosts receive for real is the one from 0.1.1 to the version after it. A test version,
with `-rc.` in its number, does not look for updates: put a published one in its place by hand, once.

## Where new versions come from

From [the page of the releases](https://github.com/Kiwii22/kiwi6/releases). It has three addresses, with the same files:

* <https://git.gtahub.st/kiwi/kiwi6/releases>
* <https://git.gtahub.pk/kiwi/kiwi6/releases>, the mirror.
* <https://github.com/Kiwii22/kiwi6/releases>, on GitHub, from version 0.1.2 on.

kiwi6 asks them in turn: when one does not answer, the next one is enough. It installs nothing that is not
signed by its publisher, wherever the file comes from.

New versions are also announced in [the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) and
[on Discord](https://discord.gg/hXETTSKKeq), with what they change for players and for hosts.

## Compatibility

A new protocol feature is an optional addition. An older client joins a newer server, and a
newer client joins an older one: both use what they have in common.

Nothing has to be set for that. Leave `min_client_minor` at 0 in the table `[admission]`: every release so
far speaks the same protocol, so any other value refuses everybody. The menu shows **Update required** on a
server that asks for more than its client speaks.

## How the client updates itself

![The updates in the settings of the kiwi6 menu: the new version installs by itself, and a switch turns that off](images/menu-update-notice.png)

The picture shows the notice with sample data.

1. **When.** The first check comes one minute after the game world has settled, then every
   hour. A failed check is tried again after 15 minutes, then less and less often, down to
   once a day. Nothing is checked or downloaded while the game loads or while the client
   connects to a server.
2. **What it trusts.** The manifest of a release lists, for each platform, the name of the package, its
   size and its SHA-256, and carries an Ed25519 signature. The client accepts only a
   manifest signed by the publisher, whose keys are built into it, in date, for a version
   newer than its own that was not withdrawn.
3. **Download.** In the background, at 1 MiB/s at most, and 256 KiB/s while you are on a
   server. It pauses when the game needs the computer. The package must match its size and
   its SHA-256.
4. **Install.** In two steps, so that files that work are always there. The next start takes the part that
   the game loads by itself. Once that start has reached the world, the one after it takes the client: the
   new version then runs, and the menu shows its number. A version that changes only one of the two parts
   takes **one start** instead of **two**. The previous files are kept. When the new version fails three
   starts, the previous one comes back by itself. Since 0.1.2, a new version may also come in
   [while you play](#without-closing-the-game).

A player turns the installation off with **Install updates automatically** in the settings of the menu: kiwi6
then only says that a new version exists. With the environment variable `KIWI6_UPDATES=off` for the game, it
does not look at all.

To update by hand, close the game, check the new archive against `SHA256SUMS` and extract it over the old
files.

### Without closing the game

Since 0.1.2, a new version can also come in while you play. The first one to do so is the one after 0.1.2. We
saw it in the game with one person on a server, from 0.1.2 to a version made for the test. They kept their place, their
weapons, their clothes and their health.

1. It is downloaded and checked as above.
2. kiwi6 waits for a calm moment: you have stood still for ten seconds, and you are not in a fight, at the
   wheel, in a scene, in a menu of the server or behind a loading screen.
3. A notice counts down 30 seconds. **Later** leaves you alone for an hour, **Update now** does not wait.
4. The mod changes under the open game, in a few seconds. The picture stops for about a third of a second. You keep
   your place, your character and your session. The other players see you stand still meanwhile.
5. When the new version does not answer, the one before comes back, and the game stays open.

On a server, it comes in by itself only when the server can show you its own screens again. Otherwise it is
ready and waits: it comes in once you have left, or when you ask for it in the menu, which says first that
what the server shows starts over. Scripts have [one event to listen
to](SCRIPT-API.md#when-the-client-scripts-start-again).

It waits for the next starts of the game, as above, on a server that keeps no place for you, with the menu in a
browser, under Wine and Proton, and with other plugins in the folder of the mod.

**Change version while the game is open**, in the settings of the menu, turns it off.

## Updating a server

### A server that you start yourself

It looks for a new version each time it starts, before anybody can join. While it runs, it installs one only when
you [order it](#with-the-players-inside). When one is published for its system, it takes it and goes on with it:

1. It checks the signature of the publisher, then the size and the SHA-256 of the package.
2. The new program reads your settings. If it refuses them, your server starts as it was, and says why.
3. The server copies its databases, then puts the new program in its place. The one before stays beside it,
   as `kiwi6-server.previous`, with `.exe` at the end on Windows.
4. The new program has five minutes to be ready for players. If it does not get there, the one before comes
   back by itself, with the databases as they were, and leaves that version alone.

When the site does not answer within ten seconds, or when anything else fails, the server starts with the
program that it has. An update is thus a restart, at the moment that you choose.

The table `[updates]` of `server.toml` says how far it goes:

| `mode` | What the server does |
|---|---|
| `"install"`, the default | All of this. |
| `"notify"` | It only says that a new version exists. |
| `"off"` | It asks nobody. |

`KIWI6_UPDATES=off` in the environment of the server stops it too, whatever the file says.

While it runs, the server looks once an hour and only tells: a line in its log, the answer of `status`, and the
event `engineAvailable` for [its resources](SCRIPT-API.md#releases-of-the-engine).

### With the players inside

Nobody has to leave for a new version. So far, we did this with simulated players and one real game. In the
console of the server, or in its remote console:

| Command | What it does |
|---|---|
| `update` | Looks for the new version, downloads it and checks it while everybody plays, then says what is ready. |
| `update in 5` | Lets it in in five minutes, from 1 to 60. The menu of the kiwi6 players counts down, and the chat tells everybody. Another number moves it. |
| `update now` | The same in five seconds. |
| `update cancel` | Calls it off, until the last second. |

Your staff can type the same in the chat of the game, as `/update in 5`, with
[a role](HOSTING.md#staff-and-moderation) that opens `console.connect` and `console.update`. Nobody else reads
the answer.

When the time comes, the new program takes the place of the other. The kiwi6 players stay in the game, at
their place or in their vehicle, and play on once it is ready. Those of the bridge read why the server
stops, and their game connects again by itself. If the new version does not start, the one before comes back, with the
databases as they were and with the players. A server that cannot keep their place, on a full disk for
instance, calls the change off and goes on with them: its log says why. Both versions read your settings:
add what only the new one knows once it runs.

The empty vehicles that your resources made go with the old program. A resource can
[take back the others](SCRIPT-API.md#vehicles-that-stay-through-an-update).

A server has these commands since 0.1.2. One that is not newer than 0.1.1 takes the new version
[when it starts again](#a-server-that-you-start-yourself).

The server manager does the same with a button: choose **With the players** in the plan of an update
or of a restart.
[The guide of the server program](SERVER-PROGRAM.md#replacing-the-program-while-players-are-in) has the details,
for a service and for a program that you put in place yourself.

### With the server manager

The [server manager](SERVER-MANAGER.md) updates the servers that it runs. It looks for new versions when
it starts, then every six hours, and you choose how far it goes, for each installation:

| Mode | What the manager does |
|---|---|
| `off` | It asks nobody. |
| `notify` | It says that a new version exists. |
| `download` | It also downloads the package and checks it. You plan the update. |
| `install`, the default | It also plans the update of each running server, at the hour you choose, 5 in the morning by default. |

When the hour comes, it lets the players finish, checks the copy of the data and the SHA-256 of the new
program, starts the new one and leaves the previous one in place. It disconnects nobody: the update waits
until the server is empty. For a server that never is, choose **With the players**: they are told as long
before as you like, five minutes by default, and keep their place while the program changes. You can postpone it or
call it off until the last moment, and the page then says how many came back, and after how long.

Before the stop, it asks the new program whether it accepts your settings, and
makes sure that a backup can be made: otherwise the server stays up, and the page names the file and the
line to correct. If the new version does not start, the manager puts the previous program back with the
data as they were, and does not plan that version again. **Stay on this version** keeps one server where
it is.

To stop all of it, choose **Off** in **Updates**, at the foot of the overview, or start the manager with
`--updates off` or with `KIWI6_UPDATES=off` in its environment.

![Maintenance and updates in the kiwi6 server manager: a planned action, the update mode, the install hour and the result of the last check](images/manager-maintenance-and-updates.png)

### By hand

1. Download the package of the new version and check it against `SHA256SUMS`.
2. Type `backup` in the console, then `quit`.
3. Extract the package over the folder of the server. It holds no `server.toml`, no `data`
   and no `resources`: yours stay as they are.
4. Start the server. It copies its databases before it brings them to a new format.

### After an update

A server that updates itself, or that its manager updates, gets the new program only. The systems, the tables
of `sdk` and the manager stay those of your archive: extract the new one over the folder to have theirs. Then
compare the systems that you copied into `resources` with the new ones in `systems`, and take what you want.

Your `server.toml` keeps the values written in it. A default that changes with a version, such as the 100 ms
that a call into a resource may take, `[scripts] call_ms`, is for the new folders: write it in yours to have it.

To go back to the version before, take the copy that was made for the update:
[the guide of the server manager](SERVER-MANAGER.md#backup-and-recovery) has the steps, and what to undo
first for a server behind a tunnel, or with lines written by hand.

From 0.1.2, there is nothing to change in your files. From 0.1.1, neither: the accounts, the money, the bans and the
data of the resources are read by both versions. Three things show after it:

* With `traffic` and `people` at `0` in `[environment]`, kiwi6 now takes away what the game used to leave in the
  streets, parked vehicles included. We tried it with a stand-in for the game only. Above `0`, nothing changes.
* A door that a resource holds half open with `doors.open` now opens on the same side for every player. It used to open
  away from each of them. If you chose the sign of its ratio by eye, look at that door again.
* Players who are near each other now share a part of the passers-by, the traffic and the parked cars. To leave each player their own
  streets, set `shared_people` and `shared_traffic` of `[environment]` and `shared_parked` of `[cars]` to `false`.

Before you go back to a release from before 0.1.2, undo what it does not know:

* In `server.toml`, the tables `[[environment.calm]]` and the lines `update_in_game` of `[scripts]`, `shared_parked` of
  `[cars]`, `shared_people` and `shared_traffic` of `[environment]`: with one of them, that release does not start, and
  names the line.
* The lines `guest_shows_on_foot_ms`, `guest_shows_in_vehicle_ms` and `max_joins` of `gateway.toml`: the same.
* `require_proxy = true` on a server with the bridge: that release starts with one or the other, not both.
* **With the players**, in the server manager: choose again to wait for an empty server. The manager of 0.1.1 keeps the
  updates off until you save a choice.

### For your players

They know before: `update in 5` and the server manager tell them, and `handover notice 300` does it before a
restart of yours. A script can do it with [`world.announce_restart`](SCRIPT-API.md#announcing-a-restart). Their
games come back by themselves once the server is there again.

To put a program in place yourself and keep the kiwi6 players, type `handover` in place of `quit` and start the
new program at once. They come back by themselves and keep their place:
[the guide of the server program](SERVER-PROGRAM.md#replacing-the-program-while-players-are-in)
has the order of the steps.
