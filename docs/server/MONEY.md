# The money of your server

KIWI6 keeps a server ledger for cash, bank, dirty money and other named accounts.
Resources and console commands can read and change these balances. A client can display
them in a server interface. The balance of the player's own game, in its pause menu, stays as it
is, and what the shops, the cash machines, the rentals and the trunks of the game take or give is
not told to the server. Sell with your own resources: the example
[Counters](../systems/counters.md) sells at the counters of the game, for this money.

## Running without the built-in credit shop

The optional built-in licence shop uses a separate credit balance per player key.
By default it keeps the original behaviour. To let RP resources handle purchases,
write this table in `server.toml`, then restart the server. A server does not start with a wrong
rule: `kiwi6-server check` says what is wrong beforehand.

```toml
[game_rules]
licence_shop = "resources"

[game_rules.features]
spawn = 0
```

A server that keeps these rules in the file named by `KIWI6_GAME_RULES` goes on doing so: the
file replaces the table. Its keys are the same, without `game_rules`: `licence_shop` at the top,
before any table such as `[features]`. It is read at the start only, and `kiwi6-server check` reads it
too when it runs with the same variable.

The server skips the built-in credit and licence tables, including `starting_credits`.
It hides the built-in purchase actions in the services menu and declines `/shop` and
`/buy <feature> <price>`. Use a distinct resource command for the RP shop. All other
commands follow their existing routes. No account is migrated or debited by this setting.

A feature priced at zero stays available subject to server permissions. A disabled feature
stays disabled. Positive prices keep the corresponding built-in features locked even for
past buyers. Resource actions continue to require their own permissions. The setting does
not add an API to grant built-in feature bits. To restore the historical credit shop and
its existing records, remove the option or set `licence_shop = "credits"`.

## Settings

```toml
[money]
enabled = true
symbol = "$"
decimals = 0
log_days = 90

[[money.accounts]]
id = "cash"
start = 500
shown = "cash"

[[money.accounts]]
id = "bank"
start = 5000
shown = "bank"

[[money.accounts]]
id = "dirty"
shown = "none"

[money.game]
rule = "linked"
income = ["pickup", "reward", "sale"]
max_income = 250000
max_income_per_hour = 2000000
routes = { pickup = "dirty" }
```

| Setting | Meaning |
|---|---|
| `enabled` | `false`, the default: the server keeps no money, and the game of each player keeps its own. |
| `symbol`, `decimals` | How amounts are written. Amounts are whole numbers of the smallest unit: with `decimals = 2`, a balance of 1050 shows as 10.50. |
| `log_days` | Days each change stays in the log. `0` keeps them all. |
| `[[money.accounts]]` | 1 to 8 accounts, the same for every player. |
| `id` | The name of the account for the resources and the console: a lowercase word. |
| `start` | What a player holds the first time the server sees it. |
| `shown` | Client display slot. Pick `"cash"`, `"bank"` or `"none"`. Cash and bank each have at most one account. |
| `min`, `max` | The bounds of the balance. Below `0`, a player may owe. |
| `[money.game] rule` | `"shown"` rejects game reports. `"linked"` evaluates reports sent by a compatible host against server rules. |
| `income` | What the game may earn while it is linked: `"pickup"`, `"reward"`, `"sale"`. |
| `max_income`, `max_income_per_hour` | The most one change of the game may earn, and a player in one hour. `0` sets no bound. |
| `settles_s` | Seconds that a character has to settle once it came, lived again or became another one: see [a character made again](#a-character-made-again). 30 by default, 600 at most, `0` for none. |
| `routes` | The account that takes what the game earns or spends for a cause, in place of the one it shows. |

The default file has `cash` (shown as cash), `bank` (shown as bank) and `dirty` (not
shown), each starting at 0. Remove an account the server does not use, or add up to five more:
`chips` for a casino, `crypto`, `tokens` for a job. The table is read when the server
starts. A mistake names its key and stops the start, so that no player sees a wrong balance.

## Dirty money and laundering

Dirty money is an account like the others, that the game never shows. The resources pay
robberies, drug sales and the other illegal activities into it, and a laundering resource
turns it into cash at the rate and the pace the server chooses, all at once or not at all:

```lua
money.add(player, "dirty", 25000, "robbery")

local balances, reason = money.exchange(player, { dirty = -10000, cash = 7000 }, "laundering")
if not balances then
    chat.send(player, "Not enough dirty money.")   -- reason is "funds"
end
```

With `routes = { pickup = "dirty" }` the server credits an accepted pickup report
to dirty money. It can route `reward`, `sale`, `shop` and `service` in the same way.
A transfer between cash and bank keeps its two accounts.

The system [money](../systems/money.md) has a wallet, gifts between
players and laundering with a rate, a ceiling and a delay.

## The game

The client receives the server balances and their display slots. A resource can
display them in its own HUD. The host needs a separate implementation to present
these accounts inside a game menu or report an action performed outside scripts.

With `rule = "shown"` the server keeps transactions in its own services and resources.
With `rule = "linked"` a compatible host can submit reports with a cause and signed
amounts. The table covers the server's handling of those reports. No report contains
an item identifier, a receipt from a merchant or a proof of delivery. Use authoritative
server prices and inventory checks for purchases. Never infer income or purchases from
a change to a character's local cash balance.

| Cause | What it is | What the server does |
|---|---|---|
| `pickup`, `reward`, `sale` | Money the game gives: picked up, a mission, a sale. | Takes it when the cause is in `income` and within the bounds. |
| `shop`, `service` | Money the game takes: a shop, a garage, a hospital. | Takes it when the account holds enough. |
| `transfer` | Money between cash and bank, at a cash machine. | Moves it when the account it leaves holds enough. |

A refusal leaves the server ledger unchanged. The client can refresh its interface
from the authoritative balances. A session sequence number prevents duplicate reports
within that session. It provides no guarantee of delivery across reconnects.

An optional `transfer_resource` in `[money]` requires an active consumer for game
transfers. The resource uses `money.transferWatch` and `money.transferAck` to reconcile
the server receipt with its own ledger. Enable this only on a server with a compatible
resource. This mechanism covers transfers between accounts only.

### Cheats

A client may claim income it never earned. Configure `max_income` and
`max_income_per_hour` and review the effective protection rules before accepting
reports. While the game is linked and neither is set, the log of the server says so at each start.
Limits can reduce exposure but cannot establish that an event occurred.
Resources can use `moneyRefused` to react to rejected reports.

| Word | Why |
|---|---|
| `invalid` | The report does not read, or its amounts do not match its cause. |
| `rule` | The game is not linked. |
| `cause` | The cause is not in `income`. |
| `limit`, `hourly` | Past `max_income` or `max_income_per_hour`. |
| `account` | No account is shown as the amount the game changed. |
| `funds`, `full` | The balance would pass `min` or `max`. |
| `transferReceiver` | A required transfer consumer is unavailable or has an outstanding receipt. |
| `rebuilt` | The game made the character again, and the report tells of another wallet: see below. |

### A character made again

The accounts are the only money that the server knows: a client never tells it a balance. When the
game makes a character again, its wallet is another one, often empty, until the game or the host
fills it. A host that compares two readings of it could report the whole fortune of a player as an
expense, and as an earning when it comes back.

The Windows adapter reports nothing of the kind: what its game does to the wallet moves no account.
The library of the client takes no report while the character is dead, nor in the first five seconds
of one that comes, lives again or is another one.
For the other hosts, and the older ones, the server watches by itself. From the moment a player
joins, comes back after a cut, shows its character or another one, dies or lives again, and until
`settles_s` seconds after it, a report that takes more than nine tenths of what an account holds, or that gives
exactly the whole of it, moves nothing. Nor does any other report of that game, transfers excepted,
until the character has settled. The host is told the accounts again and shows them.

The refusal is the word `rebuilt` for `moneyRefused`, and one line of the log for each character:

| What happened | `source` | `reason` | `change` |
|---|---|---|---|
| The player spent. | `game` | `shop` or `service` | What was taken. |
| The game made the character again. | `game` | `rebuilt` | `0`, and `balance` is what stayed. |

A purchase of nearly everything within that time is refused as well: the player keeps the money and
asks again. A character that is made again with the same model, without a death, is not seen from the
server nor by the library: its host reports nothing until the wallet is its own again.

## From a resource

These functions pause the task until the server answers, like `wait`. A player is its id
while it is in the world, or its identifier (`kiwi6:` then 64 hexadecimal characters), which
also reaches a player who is away. An unknown account or player is an error in the script:
`pcall` catches it.

| Function | What it does |
|---|---|
| `money.get(player, account)` | The balance of one account. |
| `money.all(player)` | Every account: `{ cash = 500, bank = 12000, dirty = 0 }`. |
| `money.add(player, account, amount, reason)` | Adds. Gives the new balance, or `nil` and `"full"`. |
| `money.remove(player, account, amount, reason)` | Takes. Gives the new balance, or `nil` and `"funds"`. |
| `money.set(player, account, amount, reason)` | Sets the balance. |
| `money.move(player, from, to, amount, reason)` | From one account of the player to another. |
| `money.transfer(from, to, account, amount, reason)` | From one player to another, in the same account. |
| `money.exchange(player, changes, reason)` | Several accounts of one player at once, all or none. Gives the balance of each account it changed, or `nil`, the word and the account that refused. |
| `money.accounts()` | The symbol, the decimals, the rule of the game and the accounts. |
| `money.history(player, count)` | The newest changes, the newest first: `at`, `account`, `change`, `balance`, `source`, `reason`. 20 by default, 100 at most. |

Amounts are whole numbers. The reason is kept in the log, 120 characters at most.

Two events tell the resources what happened, whoever made the change:

```lua
on("moneyChanged", function(player, account, balance, change, reason, identifier)
    -- player is nil when the player is away
end)

on("moneyRefused", function(player, cause, cash, bank, why)
    -- a change the game reported and the server refused
end)
```

Each change of an account is one `moneyChanged`. An exchange of two accounts makes two.

A transfer that the game makes between two accounts of a player makes two as well, with the reason
`transfer`. A resource that hears
`moneyGameTransfer(player, from, to, amount, fromBalance, toBalance, identifier, seq)` gets this one
event instead of the two.

### A shop of your own

A client that has `shops` tells its pack where the player stands and what the game sold there. Neither
is a proof. Take the money on the server, at your own price, once `players.position` says that the
player is at the counter:

```lua
local left, why = money.remove(player, "cash", item.price, "shop")
if not left then return end   -- why is "funds": the server said no, and nothing was handed over
```

Do not charge a `shop_sale` that a client reports as if it were an order of the player: it says what the
wallet of one game lost, and comes after the fact.

## In the client scripts

The client scripts of a player read the accounts that the server told its client last, to draw
them in a HUD of the server or in a menu. They read and never change: a client script that
wants money moved asks its server script with an event, and the server script decides.

| Function | What it gives |
|---|---|
| `money.mine()` | Each balance by account: `{ cash = 500, bank = 12000, dirty = 750 }`. |
| `money.get(account)` | The balance of one account, or `nil`. |
| `money.accounts()` | The accounts in the order of the server, each with its `id`, `balance` and `shown`. |
| `money.format(amount)` | The amount as the server writes it: `"10.50 $"` with 2 decimals and `$`. |

Before the server tells anything, and on a server without `[money]`, the tables are empty and
`money.get` gives `nil`. Each account whose balance changes is heard once:

```lua
on("moneyChanged", function(account, balance, change)
    -- change is nil the first time the account is told
    if account == "dirty" then
        ui.send({ dirty = money.format(balance) })
    end
end)
```

A resource that starts later reads `money.mine()` at once. On this side `moneyChanged` has no
player: it is always the player of this client.

## Console

```
money <player>
money <player> history [count]
money <player> <account> add|remove|set <amount> [reason]
```

`<player>` is the id of a player in the world or its identifier. The first form lists the
accounts, the second the newest changes of the player (20 by default, 100 at most). Changes from
the console are logged with the source `console`.

## The log

The database of the server keeps every change: when, the account, the change, the balance
after, the source (`resource:<name>`, `console`, `game` or `start`) and the reason.
A line whose change is `0` and whose reason is `rebuilt` says that the server refused to take the
wallet of a character made again for an expense.
Its daily copies keep the accounts with the rest of the server.

## On the wire

The server tells each player its accounts with the built-in event `kiwi6:money`, when the
player joins and after each change: a JSON object with `revision`, `accounts` (`id`,
`balance`, `shown`), `symbol`, `decimals` and `game`. A compatible host can submit changes
with `kiwi6:game-money`: `seq`, `cause`, `cash` and `bank`. Both travel on the event
channel that clients ask for with the capability `events-v1`. A client that does not take
events keeps the money of its game, and a server without `[money]` sends nothing.
