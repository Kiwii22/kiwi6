# Money

The wallet of each player on the accounts of the server: what they hold, gifts to another player,
and dirty money turned into cash. It writes large changes and refused earnings in the log.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, and open the accounts:

```toml
[money]
enabled = true
```

The accounts need a restart of the server. The system uses the three of the default file: `cash`,
`bank` and `dirty`. [The money of the server](../server/MONEY.md) describes every setting.

## Commands

Players type these in the chat. No permission is needed.

| Command | What it does |
|---|---|
| `/wallet` | Shows the accounts of the player. |
| `/give <player> <amount>` | Gives cash to another player. |
| `/launder <amount>` | Turns dirty money into cash, at 70 percent, 50,000 at most every 300 s. |

The staff reads and changes the accounts with `money <player>` in the console of the server.

## Set it

At the top of `server.luau`: `LAUNDER_RATE` (70 percent), `LAUNDER_MOST` (50000),
`LAUNDER_DELAY` (300 s) and `LOG_FROM` (1000000), the smallest change that goes to the log. Amounts
are whole numbers of the smallest unit of your money.

## From your resources

Any activity pays with the functions of the server, and the wallet shows it:

```lua
money.add(player, "dirty", 2500, "robbery")
```

## What it stores

Nothing of its own: the accounts are in the database of the server. The delay between two
launderings starts again when the resource restarts.
