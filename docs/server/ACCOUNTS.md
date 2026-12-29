# One character for a player, whatever client they come with

A server knows a player by the key of their client. Another client, or another computer, has
another key: the server meets a stranger, with no character, no money and no car. Account linking
keeps the character. The player types `/link` where they play today, gets a code, and types it
where they play next. From then on both open the same account, for the server and for every
resource, which have nothing to change.

## Settings

```toml
[accounts]
link = true
commands = true
code_minutes = 10
max_devices = 4
```

| Setting | Meaning |
|---|---|
| `link` | `true`, the default: the players can link their clients. `false`: no code is made or taken any more. The links made before stay, so that nobody loses a character. |
| `commands` | `true`, the default: the players type `/link` and `/unlink` in the chat. `false`: only the resources do it, for a server whose own pages offer it. |
| `code_minutes` | How long a code is good, from `1` to `60` minutes. |
| `max_devices` | How many clients and computers may open an account besides its own, from `1` to `16`. A lower number takes off none of those that are linked. |

`reload` applies a change to the players who are there, without a restart. The reply says
`account linking applied`.

With `link = false` or `commands = false`, `/link` is a command like any other: it goes to the
resources, and the player is told that it is unknown when none of them has it.

## What the players type

| Command | What it does |
|---|---|
| `/link` | Gives a code such as `K7QM-2XPA`, good once, for ten minutes. A new `/link` replaces the code before. |
| `/link K7QM-2XPA` | Typed with another client or on another computer: that client now opens the account of the code. |
| `/unlink` | Takes the client in use off the account: it opens its own character again. |

The server answers the player alone, in the language of their menu. After `/link` with a code and
after `/unlink`, it ends the session a few seconds later and asks the player to join again: they
come back with the right character.

Nothing is ever deleted. What a client had under its own key stays as it was, and comes back with
`/unlink`. The two clients of a player are never on the server together: the one that joins last
takes the place of the other, as when a player joins twice.

A code opens the character of its player, who shows it to nobody. When it is typed on another
client while that player is on the server, they are told at once.

## Moving your players to the KIWI6 client

Your players come with another client, through the gateway. The gateway gives each of them one key
of its own, always the same, and the KIWI6 client has another one. To bring them over:

1. Keep the gateway open. Its first message to each player says that KIWI6 exists and, while
   `/link` answers on your server, to type it first.
2. The player types `/link` with the client they have, in its chat or its console, and writes the
   code down.
3. They install the KIWI6 client, join your server and type `/link` with the code.
4. They leave a few seconds later, join again, and have their character, their money and
   everything else.

Both clients open that character for as long as the player wants, so nobody has to choose a day.

- **The code comes from the client that has the character.** A player who did it the other way
  round finds the new character in the client they had: `/unlink` typed there brings the old one
  back, then they start again in the right order.
- **A player who forgot** joins once more with the client they had and types `/link` there. What
  they did meanwhile with the KIWI6 client is set aside, not lost.
- **Keep the data folder of the gateway** for as long as it runs. The keys of these players come
  from the seed in it: with another seed, all of them are strangers.
- **Close the gateway last.** A player who never typed `/link` has no other way to their character.
- **With a whitelist**, the key of the new client must be in `[admission] whitelist` once, for its
  player to come in and type the code. The log of the server names that key when the list turns the
  player away, and the server reads the list when it starts. After the link you may take the key out
  again.

## Roles, whitelist and bans

Admission turns a client into its account before anything else reads the key: the whitelist, the
places kept for a return, the roles, the money, the storage, the identifier that the resources
read, the voice and the logs all use the account. In `[admission] whitelist` and in the members of
a `[[role]]`, write the key of the account, as the console command `players` shows it. The key of a
linked device opens nothing there.

Linking is no way around a decision of your team:

- A ban holds the whole family. Given to the account or to one of its devices, it refuses them all
  and ends the session of the one who plays. It stays on the key it was given to, and `unban` names
  that key. A ban of the account also takes the clients that left it less than a minute before:
  `/unlink` typed in haste changes nothing. Those that the console took off are left out.
- A banned player gets no code, uses none and takes no device off.
- A mute and the suspicion of the anti-cheat go with the player, to the account and back.
- A code never leads to an account that the whitelist keeps out.

A sanction that a resource keeps by itself, such as a time in jail, is under the identifier of the
account. A resource that [says who may come in](../SCRIPT-API.md#who-comes-in) is given that
identifier too, whichever device the player uses. The resource hears `accountLinked` and `accountUnlinked`, and can carry the sanction to the
other identifier. A server that wants to decide each time sets `commands = false` and offers the
link in its own pages.

## The codes

A code has eight letters and digits drawn at random, none of which looks like another one. It is
read in either case, with or without the dash. A wrong code, a used one and an old one get the same
answer. The codes are in memory only: no log and no file has them, and a restart of the server
forgets them.

After five wrong codes in ten minutes, a player waits. After sixty in one minute on the whole
server, the addresses that typed five of them or more wait too, and the log says so: the others
still link. An IPv6 address counts with its /48 network. Below sixty, no address counts: on a host
where all the players come from one address, the mistakes of one lock nobody else out. After six
hundred in one minute, every code waits for the next minute.

## The file of the links

The links are in the data folder, next to the database: `server.db.devices` beside `server.db`. The
server writes the file whole at each change, never a part of it, and copies it as it copies the
database: once a day, and with the console command `backup`, to the folder `backups`.
`[database] backups_keep` says how many copies stay. A server keeps 50,000 links at most.

A file that was cut or changed stops the start, and is left as it is. The message names the file,
what is wrong with it and the newest copy. Put that copy in its place, or move the file away to
start without any link: each linked client then opens its own character until it is linked again.
When you put back an old copy of the database, put back the links of the same day with it.

Each server keeps its own links. A second server with a data folder of its own knows nothing of
them.

## From a resource

These functions pause the task until the server answers. A player is its id, or its identifier
(`kiwi6:` then 64 hexadecimal characters), which also reaches a player who is away.

| Function | What it does |
|---|---|
| `players.linkCode(player)` | A new code for the account of the player. Show it to that player alone. |
| `players.link(id, code)` | Makes the client of a connected player a device of the account of that code, and gives the identifier of the account. |
| `players.devices(player)` | The devices of the account, the oldest first, each `{ device, since, here }`. |
| `players.unlink(player, device)` | Takes a device off the account, the one in use when none is given, and gives its identifier. |

The server writes nothing in the chat for them: the resource tells its players, also the one whose
code was used. An id that nobody has is an error of the script, except in `players.link`. A refusal
gives `nil` and a word:

| Word | Why |
|---|---|
| `code` | No live code is this one: mistyped, used or too old. |
| `tries` | Too many wrong codes lately. |
| `own` | The player typed the code of the client they are using. |
| `linked` | This client already opens the account of another one. |
| `devices` | Other clients open the account of this one. |
| `full` | The account has as many devices as `max_devices` allows. |
| `none` | There is nothing to take off. |
| `banned` | A ban holds one of the two. |
| `whitelist` | The whitelist keeps the account out. |
| `off` | `link` is `false`. |
| `gone` | The player of `players.link` is not connected. |
| `busy` | The server takes no more codes or links for now. |
| `failed` | The file of the links could not be written: nothing was changed. |

A server with its own pages sets `commands = false` and does it from there:

```lua
net.on("town:linkCode", function(player)
    local code, why = players.linkCode(player)
    net.emit(player, "town:code", { code = code, why = why })
end)

net.on("town:link", function(player, typed)
    local account, why = players.link(player, typed.code)
    net.emit(player, "town:linked", { done = account ~= nil, why = why })
end)
```

Two events tell the resources when a link is made or removed, whoever did it:
`accountLinked(player, account, device)` and `accountUnlinked(player, account, device)`. `player` is
the id of the player who uses the device, `nil` when nobody does.

## A resource with a command named `link`

It keeps its command. The server answers `/link` and `/unlink` only while no resource that runs has
a command of that name, each of the two names by itself: you put that resource there, and your
players already know what its command does. The first message of the gateway then says nothing of
`/link`, as with `commands = false`. To have both, give the command of the resource another name,
or call `players.linkCode` and `players.link` from it.

The gateway goes by `/link` alone: while a resource has that name, the server does not hear the
`/unlink` of the players who come through it either. Such a resource offers `players.unlink` too.

On the console it is the other way round: `devices` is a command of the server, like `players` and
`ban`.

## Console

```
devices <player>
devices <player> remove <device>
```

`<player>` is the id of a player in the world, or the key of the account or of one of its devices.
`<device>` is its number in the list, or its key. A player who uses that device leaves the server
and comes back with its own character. Taking one off works with `link = false` and for a banned
account too: the reply then says which of the two the ban still holds. The remote console opens
`devices` with the permission `console.devices`.

## On the wire

The clients read one replicated variable, `account_link`, in the Welcome and in the updates of
variables: `"1"` while `/link` answers, `"0"` while it does not. The server sets it. An older server
does not send it, and the gateway then says nothing of the command. The session of a client whose
account changed ends with the close code 16, `disconnect.account_changed`, and the sentence that
asks to join again. A client that does not know the code ends its session as for any other one.

## Sign-in with a community account

The community service is the one behind the community button of the menu, which also shows its name. A
player who signs in with their account there finds the same character from any client or computer, with
no code to type. The client opens a page of the service in the browser, the player accepts, and the
server asks the service itself whose account it is. Nobody else stands in between.

- The first sign-in gives the account of the client its community account.
- A later sign-in with the same community account, from another client or computer, makes that one a
  device of the account, as `/link` with a code does: `max_devices`, the bans and the whitelist
  apply, the resources hear `accountLinked`, and `devices` lists it. The player enters at once
  with the account, on the same connection.
- The accounts of bots are refused.

The identity of the client always works. A client whose account has its community account, or that is
already a device of an account, is not asked again, and the service is not contacted when it joins.
`link = false` stops the codes, not the sign-in: its own `mode` decides.

### The application of your server

Each server has its own application. You create it once, on the page of the service for developers:

1. Create an application. It needs no bot.
2. Add the redirect address `http://127.0.0.1:47411/fluxer/callback`. You may add the same
   address with the ports `47412` and `47413`, for the players whose port 47411 is taken.
3. Ask for the scope `identify` and nothing else.
4. Note the id of the application and its secret.

The id goes in `server.toml`:

```toml
[accounts.community]
mode = "optional"
app = "1234567890"
secret_file = "community.secret"
```

The secret goes alone in that file, in the data folder. It never goes in `server.toml`, in a
repository, in a screenshot or in a message. On Linux and macOS, run `chmod 600 community.secret`:
the server warns when other users can read the file. On Windows a file has the permissions of its
folder: keep the data folder closed to the other accounts of the machine. If the secret leaks, reset
it on the page of the application, write the new one in the file, then type `reload`. An environment
variable can hold the secret in place of the file: a server that finds no secret names it.

| Setting | Meaning |
|---|---|
| `mode` | `"off"`, the default: nobody is asked. `"optional"`: a player who chose to sign in is asked, and everyone enters. `"required"`: nobody enters without a community account. |
| `app` | The id of the application, in digits. Needed as soon as the mode is not `"off"`. |
| `secret_file` | The file of the secret. A name without a folder is looked for in the data folder. Without this line, a server that finds no secret says which file it looked for. |
| `wait_s` | How long a player has to accept in the browser, from `30` to `600` seconds. `180` by default. |

`reload` applies the four settings and reads the secret again, without a restart. The reply says
`sign-in applied`, or `sign-in not applied` and why: the settings before then stay. When the
mode is not `"off"` and the secret is missing, `check` and the start say where to write it, and
the server does not start.

The listing announces the mode as soon as it is not `"off"`. A file that announces a sign-in in
`[listing.sign_in]` while `[accounts.community]` is off gets a warning at the start.

### The three modes

- `"off"`: the server asks nobody. The community accounts given before stay.
- `"optional"`: only a player who chose to sign in is asked. A player who declines, who lets the
  wait end, or whose sign-in fails enters with the identity of the client, as before.
- `"required"`: a player enters with an account that has its community account, or signs in now.
  Anyone else is refused with the close code 17, `disconnect.sign_in_required`. This includes
  the clients that cannot sign in, and so the players who come through the gateway: keep
  `"optional"` while the gateway is open.

### When the service does not answer

The players whose account has its community account enter as always: the service is not asked. With
`"optional"`, a player who signs in for the first time enters with the identity of the client and
is told that the service did not answer; they sign in at a later join. With `"required"`, that player
is refused until the service answers again.

The server waits for the browsers of 64 players at once, and of 2 from one address. Past that,
`"optional"` lets the next player in without asking, and `"required"` answers that the server
is busy. The time in the browser is not taken from `admission_timeout_s`.

### Console

```
community <player>
community <player> remove
```

The first line says whether the account of the player has a community account, and its id. The
console is the only place that shows the id: no log has it. `remove` takes it off: the next
sign-in with that community account starts as a first one. The devices that it linked stay, and
`devices` removes them. The remote console opens the command with the permission
`console.community`.

### The file of the community accounts

They are in a file next to the database and to `server.db.devices`, whose name starts as theirs: one
line for each account, with the id of its community account, its key and the date. The server keeps no code,
no token and no name. The file is written whole, has its daily copy in `backups` beside those of
the database, and `backup` copies it too. A file that does not read stops the start and is left
as it is: the message names the newest copy. The file holds 50,000 accounts at most.

The metric `mp_sign_ins_total` counts the sign-ins by result, and the admission stage `sign_in`
measures the time that the players take.
