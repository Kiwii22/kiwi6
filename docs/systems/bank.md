# Bank

Accounts, a shop and rewards for jobs. Each operation is a single row that holds the money and the
goods together, under a receipt number: the same order sent twice is charged once. The server checks
the price, and each item has a limit per player.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure bank` in the
console. A new player starts with 500.00.

## Set it

At the top and in the middle of `server.luau`, in cents:

- `START_CENTS`: the first balance, 50000.
- `goods`: what the shop sells. `water` costs 250, 20 at most per player; `toolkit` costs 4500, 4 at
  most.
- `rewards`: what a job pays. `delivery` 1250, `shift` 3500, `coop` 2500.

## Commands

| Command | What it does |
|---|---|
| `/balance` | Shows the balance of the player. |
| `/bag stock <item>` | Shows the price of an item and how many the player has. |
| `/bag buy <item> <price> <receipt>` | Buys one, at the exact price in cents. |
| `/bag use <item> <receipt>` | Uses one. |
| `grant <player> <amount>` | Gives whole units of money, 1,000,000 at most. Console, and roles with `command.grant`. |

A receipt is any text of up to 64 letters, digits, `-` and `_`. A menu makes a new one for each
order and sends the same one again when it got no answer.

## From your resources

```lua
emit("bank:reward", player, "delivery", "parcel-1042")        -- pays a job once
emit("bank:order", player, "buy", "water", "order-7", 250)    -- buys for a player
on("bank:committed", function(key, receipt, kind, item, units, cents) end)
```

`exports.bank.balance(key)` gives the last balance read of a player, in cents. No client can send
`bank:reward` or `bank:order`.

## What it stores

In its own database: `bank_accounts`, the balances, and `bank_entries`, every operation with its
receipt. A player is stored by the key of their client. These accounts are not those of
[money](money.md): a server chooses one of the two, or uses both for different things.
