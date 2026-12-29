# Managing admissions on a running server

Use the trusted local console on the running server. These commands do not
restart the endpoint, change its identity or kick an active player.

| Command | Result |
|---|---|
| `admissions status` | Read current counts and the maintenance barrier. |
| `admissions limits <max_players> <queue_max>` | Apply both limits together without interrupting sessions or removing anyone from the queue. |
| `admissions pause` | Reject fresh entries, release the queue and wait up to five seconds for outstanding fresh joins. |
| `admissions resume` | Open a fresh admission window after the barrier has drained. Repeating this while open is harmless. |
| `traffic` | Read independent, anonymous transport observations. Check for a recent outage before scheduling an interruption. |
| `reload` | Read `server.toml` again. These apply at once: the `[world.validation]` rules, the rest of `[world]` but `cell_size_m` (caps of entities, distances, spawn point, relevance radii; a lower cap removes nothing and refuses what comes next), the `[chat]`, `[hud]`, `[police]`, `[cars]`, `[phone]`, `[weapons]`, `[explosions]`, `[map]`, `[environment]` and `[accounts]` tables, `[protection]` for the moves, the health, the entities, the hits, the kicks and the trial, the `[[role]]` tables, `[admission]` with its mods but `reconnect_grace_s`, `resume_grace_s` and `resume_hide_s` (`max_players` and `queue_max` within the startup ceilings; the players in game stay, unless `bans` names them now), `[limits]` but `max_downstream_kbps`, what `[listing]` shows (name, description, tags, images, locale and the like; not `enabled`, `hubs` or `interval_s`), `log_level` of `[telemetry]`, and each `[[convar]]` whose declaration changed, set as `set` does. A value typed since the last reload is kept. The reply names every other table that changed and waits for a restart. A file that fails its checks changes nothing. The file `server.override.toml` of the same folder, when there is one, is read again with it, and so is the file of `[connections]` that lists the [hosting providers](CONNECTIONS.md#connections-of-hosting-providers). |
| `backup` (or `db backup`) | Copy the database of the server and the one of the resources now, in their `backups` folders, without waiting for the daily copy. The reply names the files, also as `data.files` for a program. Players stay connected; resources wait for the short time the copy takes. |
| `say <text…>` | Write a line of the server in the chat of every player. |
| `tell <id> <text…>` | Write a line of the server in the chat of one player. |
| `mute <id> [minutes]` | Stop relaying the lines of a player, for some minutes or until `unmute`. The player is told when it writes. Its key stays muted across a reconnection, until the server stops. |
| `unmute <id>` | Let a muted player write again. |
| `evidence <id>` | Read the last breaks that counted against a player for the anti-cheat: the rule with the values that broke it, what the server did and how long ago, with the score. Read it before writing a sanction threshold, and after a sanction. |
| `network` | Read the lists that say what kind of network the players come through, and the marks of a tunnel: how many ranges, the date of each file, when it was read and what is wrong with it. Then how many players have each label. No address is shown. See [Lists with a label](CONNECTIONS.md#lists-with-a-label). |
| `network <id>` | The labels of one player, or why nobody can tell, with the bytes that a packet takes to it and the time to it and back. |
| `resources` | List the resources of the server: state, calls, errors, calls cut for time, memory, and the script time each one used over the last ten seconds, in milliseconds per second (`script=0.42ms/s`; `script_ms_per_s` in the data of the reply). See [the script API](../SCRIPT-API.md). |
| `bugs` | List the last 20 bug reports of the players (see below), with their number, time, player number and the start of their text; all of them as `data.reports`. |
| `bug <number>` | Read one bug report whole: time, player number, key, account, position and text. |
| `resource start\|stop\|restart <name>` | Start, stop or restart one resource. A restart reads its files again and keeps every player connected. |
| `ask <token> <command>` | Run a command of a resource and give what it returns, whole, to whoever asked. No log has the answer. A panel reads it under the token that it chose: see [Answers for a program](../SCRIPT-API.md#answers-for-a-program). |
| any other line | Run as a command of a resource when one registered it. |

## Players that a resource keeps out

A resource may refuse a player before it comes in, for a ban of its own or while the server is closed
to visitors: [Who comes in](../SCRIPT-API.md#who-comes-in) has the contract. The bans and the whitelist
of the server come first. The log says `player refused by a resource` with the key of the player, and
`mp_admissions_total{outcome="refused"}` counts them.

A resource never holds the door shut by its silence. When none answers within 3 seconds, the player
comes in and the log warns: `the resources did not answer in time about a player, who comes in`.
Resources are asked about 32 players at once. In a crowd, a player whose turn does not come within 5
seconds, or 20 after a wait in the queue, is told that the server is busy and may try again, and the
log warns: `too many players arrive for the resources: one has to try again`.

A restart of a resource lets nobody in unasked either. The 3 seconds count from when the resources look
at the player. When one of them starts, stops or keeps the others busy for longer than 3 seconds, or 20
after a wait in the queue, the player may try again: `the resources were busy with something else: a
player has to try again`. The same goes for a player about whom a resource was still asked when it
stopped: `a resource stopped before it answered about a player, who has to try again`. A player who
waited in the queue keeps its place, and is asked about once more.

A resource that is stopped, or that does not start again because of an error in its files, keeps nobody
out: after a change to the one that has your bans, look at `resources`.

A resource can tell a new key that comes through the connection of a banned player:
[Knowing a connection again](CONNECTIONS.md) says how, and how to set it for your host. A ban can hold the
PC of the player too, on a server that asks its players: [Knowing a PC again](MACHINES.md).

The server can keep out some kinds of network by itself, a VPN for one:
[Keeping a network out](CONNECTIONS.md#keeping-a-network-out).

## Players who wait for a place

A player who comes to a full server waits in its queue for as long as that takes. The menu says where the
player stands and has the button that leaves the queue. Closed, it leaves the game to them under a notice.
The next in line comes in as soon as a place is free. One who just left the server goes before the others,
and the way back after a restart waits in the queue too.

With `queue_max = 0`, or once the queue is full, the menu says that the server is full. The network test of
the menu says so at once and never has a place in the queue. A player of the compatibility gateway waits for
12 seconds, then reads their place and has to try again.

## Private lines, the staff label and the word filter

Three settings of `[chat]` in `server.toml`, off by default and applied again by `reload`:

- `private = true`: a player types `/msg <player number> <text>` (or `/pm`) to write to one
  player of the same bucket. The reader sees the line under the name of the writer followed by
  `(private)`; the writer sees its copy followed by `(private to #<number>)`. Nobody else reads
  it, and the resources do not hear it as a public line. The mute, the limit on lines and the word
  filter hold as for a public line, and `log = true` writes it in the log with the scope
  `private`. A wrong number, a player who is not there or who does not read the chat is told to
  the writer in a line of the server. Off: `/msg` lines go on as before, to the resources.
- `staff_label = "Staff"`: the lines of a player whose `[[role]]` allows `chat.staff` (or `*`)
  show `[Staff]` before the name, public and private lines alike. At most 16 characters.
- `blocked_words = ["word", …]`: a line that holds one of these words, whole and in any case, is
  not sent. Its writer gets a line of the server that says so; the line is never changed. Up to
  1000 words of letters and digits.

Today's clients show these lines as they are, with no change on their side: the label and the
marks are part of the name, kept to 64 characters (a longer name goes out without them).

## Bug reports of the players

With `bug_reports = true` in `[chat]` (off by default, applied again by `reload`), a player
types `/bug <text>` to leave a report for the team. The player reads a line, in the language of
their menu, that gives its number, or why it was not kept. Each report is one line of JSON in
`bug_reports.jsonl` of the data folder of the server, and holds:

- `id`: its number, its line in the file;
- `time_unix_s`: when the server received it, in seconds since 1970 (UTC);
- `key`: the key of the player, and `account`: the key of the account it opens (the same key
  when it is no linked device);
- `client`: the number of the player at that time;
- `position_m`: where its character stood, in metres, when the server knew it;
- `text`: what the player wrote, without control characters and cut to 500 characters.

A player may leave one report a minute. The file grows to 1 MiB at most. A new report that does
not fit makes room: the oldest reports of the account that takes the most of the file go first,
so one player cannot fill it for the others. The log and the command `bugs` say how many were
removed, and the number of a report never changes. Copy the file elsewhere to keep them all.
Nothing is sent outside the server. The remote console reads the reports with the permissions
`console.bugs` and `console.bug`.

## Staff commands in the chat

A `[[role]]` of `server.toml` opens commands of this table to players, who type them in the
chat with a slash: `/kick 12 spam`. The answer comes back as lines of the server that only the
player reads.

| Permission | Opens |
|---|---|
| `server.kick`, `server.mute`, `server.unmute` | `/kick`, `/mute`, `/unmute` |
| `server.ban`, `server.banip`, `server.banpc`, `server.unban`, `server.bans`, `server.find` | The ban commands. A ban and its lifting record the key of the staff member as their author. |
| `server.say`, `server.tell`, `server.players`, `server.bucket`, `server.evidence` | `/say`, `/tell`, `/players`, `/bucket`, `/evidence` |
| `server.resource` | `/resources` and `/resource start\|stop\|restart <name>` |
| `server.*` | All of the above. |

`/update in 5`, `/update now` and `/update cancel` need what `update` needs on the
[remote console](REMOTE-CONSOLE.md#what-a-key-may-run): a role with `console.connect` and `console.update`. That
console may be off, and `server.*` does not open them.

Each `/update` waits for its player. The script of a resource, in the game of a staff member, can send
the same line as that player, and the server cannot tell them apart. So KIWI6 shows the order and a number
of six digits at the bottom left of the screen, where no resource reads, and the player types
`/update confirm` and that number within a minute. A wrong number calls the order off. After three in ten
minutes, and for a player who comes through the gateway, the order is for the console of the server.

`quit`, `reload`, `set`, `admissions`, `entities`, `machines` and `network` stay on the console of the
machine, whatever the roles say. A player without the permission is told the command is unknown: the
line is never relayed to the other players. Every command run this way is logged with the key
of the player, under the log target `staff`.

A line that starts with a slash is always a command: it goes to the staff commands, then to
the resources, and is never shown in the chat.

The JSON console includes `paused`, `drained`, `fresh_in_progress`,
`queued`, `players`, `absent_sessions`, `slots_in_use`, `empty`,
`max_players`, `queue_max`, `max_players_ceiling` and `queue_max_ceiling` in
the admission reply. Inspect `ok` and the returned state. Treat a failed
pause as incomplete and recheck status. A timeout leaves the gate closed.
A concurrent resume is refused while the barrier is draining. Serialize
operator actions and keep the gate paused throughout maintenance.

## Changing capacity during play

Read `admissions status` first. The two ceilings come from the startup
`[admission]` configuration and remain fixed. On a server started with 64
places and a queue of 32, `admissions limits 48 8` sets the active limits to
48 and 8. Use `admissions limits 64 32` to restore the original pair.
Player capacity must be at least one. A zero queue limit means anyone
without a free place or a valid reserved session gets a queue-full reply.

The server checks and applies both values under the slot lock. Occupancy
includes active sessions, reservations for disconnected players and slots
already granted to incoming clients. Increasing capacity immediately grants
the free places to existing waiters in their usual priority and arrival
order. A queue reduction can succeed if the waiters remaining after those
grants all fit. Otherwise both limits remain unchanged and no one is moved.
An impossible numeric change returns `ok=false`, an explanation and the
unchanged admission state. Invalid syntax returns the normal usage error.
While paused, changing limits leaves the gate paused. Use the limits command
alone to preserve the queue during play. The separate pause command releases
queued clients.

The change is local to this process and expires on restart. The server
does not rewrite TOML files, restart the listener or resize the transport,
proxy or compatibility gateway. Native `status` and `/readyz` consult the
effective limits immediately. Native announcements and probes use the next
snapshot and publication cycle. With metrics enabled, the server samples
`mp_admission_slots_max`, `mp_admission_slots_in_use`,
`mp_admission_queue_max` and `mp_admission_queued` once per second.

## What the barrier guarantees

Each connection captures an admission window before the transport handshake.
An old window remains closed across a later reopen. Authentication, bans and
the whitelist still apply. A client with a valid one-time resume token for the
proven identity can take over its existing place, including after a lost
connection. An incorrect token cannot evict a retained reservation while paused.
Fresh attempts receive the existing `SERVER_BUSY` refusal with the reason
`maintenance` and a 30-second retry hint. The hint is independent of the actual
maintenance duration. Clients that were queued must try again after reopening.

- `paused` closes new entry claims. A client that reached the final Welcome
  before the check may finish as a live player while the barrier drains.
- `drained` means the gate is paused and no fresh entry claim remains. An
  unproven connection can still be waiting for its handshake or proof.
  It cannot obtain a fresh place through a closed generation.
- `empty` additionally requires zero live sessions, absent reservations,
  occupied slots and queued players. A retained reservation keeps this false
  even if the player list is empty. Allow it to expire or the player to leave.
  This flag concerns network occupancy only.
- `/readyz` returns HTTP 503 during the pause. The liveness route continues to
  reflect the sync thread. Probes and directory announcements use the updated
  `accepting` flag on the next snapshot and publication cycle. A cached
  listing may lag behind the authoritative admission gate.

Embedded hosts use `RunningServer::pause_admissions().await`,
`admissions_status()` and `resume_admissions()`. Check the returned
`AdmissionsStatus` and its `empty()` method. Cancelling a wait after it
starts leaves the gate closed. The gate lives in memory for this process.
An actual restart creates a new running instance with fresh admissions open.

## Planned maintenance and writes

1. Check transport health and active scenes. Pause new entries before the
   final occupancy check. A sudden group departure may reflect an outage.
   Give authenticated clients time to return. For an empty-region copy,
   require `ok`, `paused`, `drained` and `empty`.
2. Stop scheduling resource mutations. Checkpoint in-memory progress and
   await the actual write confirmations. A network pause supplies no database
   durability guarantee. Use a storage-aware snapshot after the host confirms
   its drain. Preserve SQLite WAL consistency and test restoration in isolation.
3. Keep all producers stopped while copying or reloading. On failure keep
   admissions paused, recover failed saves and repeat the checks. Resume once
   the trusted host has verified the new state.

The resource pool's `Database::drain`, `reload` and `shutdown` wait for accepted
database work up to the configured `query_timeout_ms` (5,000 ms by default)
when acquiring the drain barrier. Timeouts and unresolved profile saves are
errors. This is a wait budget, never a guaranteed time to persist all changes.
The separate network server shutdown waits up to two seconds for live sessions,
up to one second for endpoint idle and up to five seconds for its own metadata
store flush. A flush timeout produces a warning. A process crash can still
lose unsubmitted mutations and work without a commit acknowledgement.
