# Knowing a PC again

A player whom your server banned can come back with a new key: a key costs nothing to make. A VPN
changes the [connection](CONNECTIONS.md) too. The PC stays. A server that asks for it knows the PC of a
player again, once the player agreed, and a ban can then hold it.

It is off until you set it, and it never refuses anybody by itself: only a ban that you gave with the
PC does.

## How it goes

1. The player joins. When your server asks for the first time, the menu of the client shows a question
   in the language of the player: who asks, what is read, what for, for how long, and whom to write to.
   Nothing is read before the answer. The player has three minutes, which the join does not count.
2. A player who agrees is not asked again by this server, unless its `operator` changes or it keeps
   the PC for longer. The agreement is taken back in the settings of the client, under the local
   profile.
3. A player who refuses comes in like the others. So does one who does not answer. A client that comes
   back by itself after a restart of the server asks nothing: nobody may be there to answer. Without an
   agreement, its player is at the level `none` until the next join.
4. The client reads the numbers of a few components, without administrator rights and without a window
   of Windows. It turns each into a print, with your `operator` name inside, and sends the prints
   alone.
5. The server turns each print into a mark, with a secret of its own. It keeps the marks, never the
   prints.

| What is read | How much it says |
|---|---|
| The motherboard | Strong |
| The disks inside the PC, never a USB one | Strong |
| The graphics card, for the makers that number theirs | Strong |
| The identifier that Windows gives to one publisher | Strong |
| The network cards, by the address from the factory | Weak |
| The installation of Windows | Weak |

The client leaves out the values that a factory never filled in, and the cards that a program made up.
A value that the server saw on three PCs or more says nothing any more, and no longer counts.

## The level of a player

| Level | Who |
|---|---|
| `declared` | The player agreed, and the client declared enough to know the PC again |
| `none` | Everybody else: a player who refused, a PC that says too little, a client of Linux, of macOS or of a console, a client older than this question, a player who comes through the gateway |

A player at the level `none` loses nothing else.

## What it is not

The client *declares* the PC, and a modified client can lie. `declared` is a hint that makes it harder
to come back. It is never a proof:

- A cheater with a modified client can declare another PC each time, or none.
- A cheater who played with three accounts before the ban makes the PC look like one that a family
  shares. Your team and your resources are told, and nobody is refused.
- Somebody who saw the prints that a client sent to a server of your `operator` name can declare them
  again. A player trusts that name: pick one of your own, and keep it.
- A PC is sold, lent and shared. The one who has it now is maybe not the one you banned.

## Set it

```toml
[machine]
ask = "declared"
operator = "example-town"
contact = "team@town.example"
```

| Key | What it does |
|---|---|
| `ask` | `"none"`, the usual one, asks nobody. `"declared"` asks each player. |
| `operator` | Who asks, as the player reads it: up to 32 lowercase letters, digits, `-` and `_`. Use the same on all your servers, and another one than anybody else. With another name, every PC is a new one. |
| `contact` | Whom a player writes to about what is kept: an address or a page. |
| `refuse` | What is enough to refuse the PC of a ban. `"strong"`, the usual one, or `"none"`: nobody is refused for the PC, your team and your resources are told. |
| `keep_days` | How many days a PC is kept after its last visit, 30 when you say nothing, 1 to 365. |
| `key_file` | The file of the secret, `machine.key` in the data folder when you say nothing. |

A change needs a restart.

## Ban a PC

`banpc <player> [length] [reason]` bans the key of a player and the PCs that it came from in the last
`keep_days` days. The player is its number, or its key when it is gone. It ends with the ban, and
`unban #<number>` lifts both. A role opens it in the chat with `server.banpc`.

```text
banpc 12 7d cheating
#41 key:0a1b2c3d4e5f6071… 1 PC (Sam), 6 d 23 h left, until …, by console: cheating; 1 player(s) disconnected
```

| What the player who comes has in common with the banned PC | What happens |
|---|---|
| Two strong components of different kinds, or more | The player is refused, with the reason and the end of the ban. Nothing tells the player that the PC was recognized. |
| One strong component, or two weak ones | The player comes in, and your team is told: somebody may have bought the card. |

- A PC that changes a component stays known: the new one is added to what is kept, at each visit. To be
  taken for another PC, it must change all but one of its strong components between two visits.
- Everybody who comes from the PC is refused, a brother too. To let him in, set `refuse = "none"` and
  let a resource decide, as [the one below](#from-a-resource) does.
- When three players or more came from the PC, the banned one included, it is an internet café, a school
  or a family. The ban then holds it as shared: who comes from there is reported, and nobody is
  refused. The clients that one player [linked](ACCOUNTS.md) count as one.
- The log has a line for each player who comes in from a PC that a ban holds.

## Take it back

- `unban #<number>` lifts a ban with its PCs.
- `machines forget <key>` erases the PCs that this player came from. The ban of the key stays. Use it
  when a PC was sold, or when a player asks for what you keep to be erased.
- `machines` counts the players in the game at each level.

## What is kept

`machines.db`, in the data folder, holds for each PC a random number, its marks, the keys of the players
who came from it, and when. No log, no command and no resource shows a mark or a print.

- A PC that nobody came from for `keep_days` days is erased, with everything about it. The PC of a ban
  is kept for as many days after the end of the ban, with the banned player alone.
- The daily copies of the database leave the file out: what is erased there is erased.
- Whoever steals `machines.db` alone finds no component in it, and cannot compare it with the file of
  another server. It still says which keys came from the same PC, and when.
- Whoever steals the secret too can try the numbers of a component one by one, and see whether that one
  came: keep `machine.key` out of the copies that you give or send. `key_file` can name a file in another
  folder.
- Without the secret, no PC is known again and the bans hold the keys alone. Keep a copy of it, apart
  from the others. A damaged one stops the start and is left as it is.

## What to tell your players

What is kept of a PC is personal data. The client asks the question, but the answer is owed to you and
not to us. Where a law protects such data, the GDPR for one:

- Say in your rules that the server can know a PC again, why, and for how long.
- Name in `contact` somebody who answers. A player who asks to be forgotten gets `machines forget`.
- Show who came from the same PC to your team alone, never to the other players.
- Do not make the refusal of the question a reason to stay out without a thought: the players of Linux,
  of macOS, of a console and of the gateway are never asked.

## From a resource

| Function | What it does |
|---|---|
| `players.machine(id)` | `{ level, banned, match }`. `banned` is the number of the ban in force that holds the PC, and `match` how sure it is: `"strong"`, or `"possible"` for a hint and for a PC that several players share. Both are `nil` without one. |
| `players.machine_keys(id)` | The other players who came from the PC, 16 at most, the surest first: `{ key, match, last }`, with the identifier of the player and its last visit in Unix seconds. |
| `bans.add({ key, length, reason, machine })` | Bans a player, by its identifier. `machine = true` holds its PCs too. Gives `true`, the number of the ban and how many PCs it holds. |
| `bans.lift(number)` | Lifts a ban, with its PCs. |

`player_arriving` has the same in `who.machine`, before the player is in, with the other players in
`who.machine.keys`: [who comes in](../SCRIPT-API.md#who-comes-in) has the whole contract.

With `refuse = "none"`, your resource decides. This one bans a player with its PCs, with the command
`ban_pc <player> <length> <reason>` of the console and of the roles that grant `command.ban_pc`. Until
the end of the ban, a new account that comes from there stays out. An account that is older than the ban
is only reported: it may be a brother or somebody who shares the home.

```lua
registerCommand("ban_pc", function(_, args)
    local id = tonumber(args[1])
    if not id or not args[2] or not players.exists(id) then
        return nil, "ban_pc <player> <length> <reason>"
    end
    local key, reason = players.identifier(id), table.concat(args, " ", 3)
    local done, number = bans.add({ key = key, length = args[2], reason = reason, machine = true })
    if not done then
        return nil, number
    end
    store.set("ban:" .. number, { made = os.time(), reason = reason })
    return number
end, true)

-- When each account came for the first time. Use the date of your own database if it has one: an
-- account without a date counts as new.
on("playerJoined", function(id)
    local key = "first:" .. players.identifier(id)
    if not store.get(key) then
        store.set(key, os.time())
    end
end)

on("player_arriving", function(who)
    -- Nil on a server that is older than this. The number is there as long as the ban is in force.
    local number = who.machine and who.machine.banned
    local ban = number and store.get("ban:" .. number)
    if not ban then
        return
    end
    local first = store.get("first:" .. who.identifier)
    if who.machine.match == "strong" and (not first or first > ban.made) then
        return false, ban.reason, "banned"
    end
    log.warn(who.name .. " comes from the PC of a banned player")
end)
```

A server that refuses by itself (`refuse = "strong"`) also notes the new components of the PC that it
refuses, so that changing them one by one is not enough. One whose resources refuse does not.
