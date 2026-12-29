# Knowing a connection again

A player whom your server banned can come back with a new key: a key costs nothing to make. The
connection that the player comes through changes less often. `players.connection(id)` gives your
resources a short text for it, the same at each visit: a new key that comes through the connection
of a banned player can then be kept out. No resource ever sees an address.

## What it is

The id of a connection is 32 hexadecimal characters, such as `0dd4a3ad4ff1c91ccccfec7104c652e5`.
The server makes it from the address that it sees and from a secret of its own, with a keyed hash
(HMAC-SHA256):

- The same connection has the same id at each visit, whatever the key, the name or the client. A
  player who comes through the gateway of this server has the id of its own connection too, the same
  as with the KIWI6 client.
- An IPv4 address counts whole. An IPv6 address counts by its first 64 bits: the computers of one home
  change the rest by themselves.
- Two servers give two ids that say nothing of each other.
- Without the secret, nobody finds the address behind an id.

## What it is not

An id names a connection, never a person. A household, a school, a café or a mobile operator puts many
people behind one. A home gets another address now and then, and a VPN gives one at once. So:

- Ban the key or the account first. The connection only makes it harder to come back.
- Keep out a new key, or an account made after the ban. Only report an older account to your team: it
  may be somebody else of the same home.
- Let what you keep of a connection end with the ban.

## When there is none

`players.connection(id)` gives `nil` and a reason when it can tell nothing:

| Reason | What happened |
|---|---|
| `shared address` | Several players may come through the address that the server sees: an id would name all of them |
| `not known` | An earlier version of the server let the player in, and the player has not come back since |
| `no such player` | Nobody has this number |

| The player comes from | What the resources read |
|---|---|
| `127.0.0.1` or `::1` | `shared address`, always: a tunnel, a proxy or a gateway on the same computer brings everybody through it |
| Another `127.x.y.z` | An id: some tunnels give each player a loopback address of its own |
| A private address (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`), one inside an operator (`100.64.0.0/10`), a link-local one, or an IPv6 address that a translator made | `shared address`, unless you say otherwise: behind a relay or in a container, everybody has the same |
| A proxy of `trusted_proxies` that does not say who is behind it | `shared address` |
| Any other address | An id |

An IPv4 address written inside an IPv6 one counts as the IPv4 address.

## Set it for your host

`shared_addresses` in `server.toml` lists the networks that several players may share. The list that
you write replaces the usual one whole. A change needs a restart.

```toml
[network]
shared_addresses = ["10.0.0.0/8", "100.64.0.0/10", "172.16.0.0/12", "192.168.0.0/16", "203.0.113.7/32"]
```

| Your host | What to write |
|---|---|
| The players reach the server directly, or through its own gateway | Nothing |
| A tunnel that gives each player its own `127.x.y.z`, the same at each visit | Nothing |
| A tunnel that gives a player another `127.x.y.z` at each visit, or the one of somebody else | The usual list and `"127.0.0.0/8"` |
| A relay, a tunnel or a gateway on another computer that brings everybody through its own address | The usual list and that address, as `"203.0.113.7/32"` above |
| A proxy that says the address of each player | `proxy_protocol` and `trusted_proxies`: the server then sees the players themselves, those of its own gateway too when both share one port |
| A local network, where each computer has its own address | `shared_addresses = []` |

To know which one you have, let two people of two homes join twice each, and compare their ids. The id
of one person must stay, and the two must differ. Until you are sure, only report.

The limits of connections and of players for one address follow the address itself: a tunnel that
gives each player its own `127.x.y.z` has each of them counted alone. One that brings everybody
through a single address needs room there for all of them, twice: when it starts again, they come back
while the server still counts the connections that they lost. Count two in
`network.max_connections_per_ip` for each place of the server and of its queue. The
[server manager](../SERVER-MANAGER.md#a-server-behind-a-tunnel) does it by itself.
A player who finds the address full reads why. The log says it too, once a minute at most, with the
number of connections and the setting to raise.

## The secret

It is in `connection_secret.key`, in the data folder of the server, which draws it at its first
start. No log and no command shows it.

- Copy it with the data folder when the server moves: the ids stay the same.
- To change it, stop the server, delete the file and start again. Every connection then has another
  id. What your resources kept under the old ones matches nobody any more: delete it too.
- Change it when somebody may have read the file. Whoever has it can try every IPv4 address in little
  time, and find the one behind an id.
- A damaged file stops the start and is left as it is. Put a copy back, or delete it to start with
  new ids.

## What to tell your players

An id is personal data, as an address is: it points at the connection of somebody, even without saying
where. Where a law protects such data, the GDPR for one:

- Say in your rules that the server keeps a code of the connection of a banned player, why, and for
  how long.
- Keep it for the time of a ban. Do not build a list of the connections of everybody.
- Show it to your team alone, never to the other players nor to another server.
- Delete it when a player asks for it and the law gives that right.

## From a resource

`player_arriving` asks your resources about a player before it comes in, with its connection:
[who comes in](../SCRIPT-API.md#who-comes-in) has the whole contract. This resource bans a player
for some hours, with the command `ban_for <player> <hours> <reason>` of the console and of the roles
that grant `command.ban_for`. Until the end of the ban, a new key from the same connection stays out
too, and an older account is only reported.

```lua
-- The ban kept under this key, as long as it lasts. What was kept of it goes with it.
local function banOf(key)
    local ban = store.get(key)
    if ban and ban.ends <= os.time() then
        store.delete(key)
        return nil
    end
    return ban
end

registerCommand("ban_for", function(_, args)
    local id, hours = tonumber(args[1]), tonumber(args[2])
    if not id or not hours or not players.exists(id) then
        return nil, "ban_for <player> <hours> <reason>"
    end
    local now = os.time()
    local ban = { made = now, ends = now + hours * 3600, reason = table.concat(args, " ", 3) }
    local connection = players.connection(id)
    store.set("ban:" .. players.identifier(id), ban)
    if connection then
        store.set("ban:line:" .. connection, ban)
    end
    players.kick(id, ban.reason)
    return true
end, true)

-- When each account came for the first time. Use the date of your own database if it has one: an
-- account without a date counts as new.
on("playerJoined", function(id)
    local identifier = players.identifier(id)
    -- Banned while it came in.
    local ban = banOf("ban:" .. identifier)
    if ban then
        players.kick(id, ban.reason)
        return
    end
    local key = "first:" .. identifier
    if not store.get(key) then
        store.set(key, os.time())
    end
end)

on("player_arriving", function(who)
    local ban = banOf("ban:" .. who.identifier)
    -- The identifiers that the same player had here with another client.
    for _, former in who.former do
        ban = ban or banOf("ban:" .. former)
    end
    if ban then
        return false, ban.reason, "banned"
    end
    ban = who.connection and banOf("ban:line:" .. who.connection)
    if not ban then
        return
    end
    local first = store.get("first:" .. who.identifier)
    if not first or first > ban.made then
        return false, ban.reason, "banned"
    end
    log.warn(who.name .. " comes through the connection of a banned player")
end)

setInterval(3600 * 1000, function()
    for _, key in store.keys("ban:") do
        banOf(key)
    end
end)
```

## Connections of hosting providers

`players.hosted(id)` says whether a player comes through a hosting provider, as most VPNs do. The server looks the
address up in a file that you keep: it asks no other service, and no resource sees the address.

```toml
# server.toml
[connections]
hosting_ranges = "hosting_ranges.txt" # read from the folder of server.toml
```

One range to a line, IPv4 or IPv6, or one address. What follows a `#` is a comment:

```text
# A provider
198.51.100.0/24
2001:db8:1::/48   # its other network
203.0.113.7
```

- The server comes with no list. Providers publish their ranges and others collect them: look at the licence and at
  the age of the one you take.
- `reload` reads the file again, even when nothing else changed. It counts for who comes in from then on: a player
  keeps the answer of its arrival.
- A line that is no range is refused with its number, and so is a range that holds every address. The server then
  does not start, and `reload` changes nothing.
- 1 000 000 ranges and 64 MiB at most. A long list does not slow an arrival down.

| `players.hosted(id)` | What it says |
|---|---|
| `true`, `false` | The address is in the file, or it is not |
| `nil`, `not known` | The server has no file, or an empty one. Or it only sees a tunnel that gives each player an address of its own. Or an earlier version of the server let the player in |
| `nil`, `shared address` | The server only sees what several players come through: a tunnel, a relay, a local network |
| `nil`, `no such player` | Nobody has this number |

**Behind a tunnel, this file cannot tell.** The server sees the tunnel and not the player, even when each player has its
own `127.x.y.z`. A proxy that says the address of each player changes that, with `proxy_protocol` and
`trusted_proxies`. So does a program of this computer that knows the players of the tunnel, and that
[marks their addresses](#behind-a-tunnel). A relay on another computer has to be in `shared_addresses`,
[as above](#set-it-for-your-host): otherwise the server takes it for the player, and a relay often stands at a provider.

A yes is no fault: people play through the VPN of their work, on a computer that they rent, or with an operator whose
network counts as a provider. A no proves little: the file may lack that network, and some VPNs go through homes. So
ask for something rather than ban. Here, a key that the server never saw comes in without a VPN the first time:

```lua
on("player_arriving", function(who)
    if who.hosted and not store.get("known:" .. who.identifier) then
        return false, "Come in without your VPN the first time. You may use it after that."
    end
end)

on("playerJoined", function(id)
    store.set("known:" .. players.identifier(id), true)
end)
```

## Lists with a label

`players.hosted` has one file, and answers yes or no. Give the server several lists, each with a label that you choose,
to tell a VPN from the Tor network or from a rented server:

```toml
# server.toml
[[connections.networks]]
label = "vpn"
file = "networks/vpn.txt" # read from the folder of server.toml

[[connections.networks]]
label = "tor"
file = "networks/tor.txt"
```

- A label has 1 to 32 characters among `a-z`, `0-9`, `_` and `-`. A server has 16 lists at most, and several of them may
  share a label.
- The files are written as the one above, with the same limits. A list of 500 000 addresses takes 4 MB of memory, and an
  arrival searches it in less than a millisecond.
- The server looks at each file every 30 seconds, away from the game, and reads it again when its date or its size
  changed. `reload` reads all of them at once. A program of yours can so keep them up to date while people play.
- A file that is missing, that has a wrong line or that names nothing any more leaves the list before it in place, and
  the log says why. It does not stop the start either, as a program may write it later: until then, nobody has its
  label.
- The server comes with no list and fetches none. Look at the licence and at the age of the ones you take.

`players.network(id)` gives the labels of a player, in the order of `server.toml`:

| `players.network(id)` | What it says |
|---|---|
| `{ "vpn", "tor" }` | These lists hold the address, or the [mark](#behind-a-tunnel) of the address has these labels |
| `{}` | The address is in no list |
| `nil`, `not known` | The server has read no list. Or it only sees a tunnel that gives each player an address of its own, and this one has no mark |
| `nil`, `shared address` | The server only sees what several players come through, and that has no mark |
| `nil`, `no such player` | Nobody has this number |

At the door, `who.network` and `who.network_reason` of `player_arriving` say the same. For a player who is in, the event
`player_network` tells each change: a list that was read again, or a mark that came. No resource sees an address.

## Behind a tunnel

Some tunnels give each player an address of this computer, as `127.31.7.2`. The server then knows nothing of the network
of a player, but a program of this computer may: the one of the tunnel often writes down who is behind each address.
Such a program gives the server a label for each of them, and nothing else:

```toml
[connections]
network_marks = "network_marks.txt"
```

```text
# One address to a line, then one label or more
127.31.7.2 vpn
127.31.7.3 home
127.31.7.4 vpn rented
```

- The server looks at the file each second and at each arrival. A mark that comes just after its player counts too: the
  resources hear `player_network`, and the rule below puts the player out.
- Write the whole file under another name in the same folder, then give it its name: the server never reads half of one.
  In a container, mount the folder and not the file alone: a file mounted alone stays the old one once it is replaced.
- The account of the server has to be able to read the file: a temporary file is often private to its program.
- Any label will do, also one that no list has. A mark counts for every address, even one of `shared_addresses`.
- An address without a line has no mark. Take a line away, or change it, when the tunnel gives the address to somebody
  else.
- 200 000 addresses, 16 labels for each and 16 MiB at most. A file with a wrong line leaves the marks before it in
  place. The log gives the number of the line, and never what is on it.

## Keeping a network out

This table of `server.toml` refuses some labels by itself, without a resource:

```toml
[admission.networks]
refuse = ["vpn", "tor"]
except = ["kiwi6:<64 hex characters>"] # who comes in all the same: players.identifier gives it
message = "Come in without your VPN. Write to the staff if you need it."
```

- The refusal comes after the bans and the whitelist. No resource is asked about the player, who has no place in the
  queue and gets no file of the server.
- The player reads the message, with the KIWI6 client and through the gateway. Left out, the server has words of its own
  in the language of the player.
- A player who is in leaves with the same words when its network becomes a refused one: a mark or a list that came
  later, or a label that `reload` added.
- `except` holds for a player whatever the client or the linked computer.
- Nobody stays out because nothing is known: behind a tunnel, a player without a mark comes in. Mark every address, as
  `unknown` for one, and refuse that label too if you want it otherwise.
- A label that no list has does not start on a server without marks: the rule would never act.
- The log says `player refused for its network`, or `player put out for its network`, with the key and the label.
  `mp_admissions_total{outcome="network_refused"}` counts the ones who stayed at the door.

No list holds every VPN: some go through homes, and a home gets another address now and then. People share an address
too. Give those whom you keep out a way to reach you, and use `except` for them.

The console command `network` says when each file was read and what is wrong with it, how many ranges it has and how
many players have each label. `network <id>` says what is known of one player.

## The way to a player

`players.path(id)` gives `{ mtu, rtt_ms }`: how many bytes one packet takes to the player at most, and the milliseconds
to the player and back. The server measures both, and the player says nothing. A VPN puts each packet in one of its own,
so it often leaves less room than the line of a home. That is a hint and no more: some homes have as little.

Every connection starts at 1200 bytes and looks for more during its first seconds: do not read `mtu` at `playerJoined`,
wait for some of them. Compare it with the one of your other players: a tunnel takes some bytes for itself too. A player
of the gateway gives `nil` and `unsupported`, since the way that the server sees ends at the gateway. `not known` says
that the connection of the player is lost for now.
