# Counters

An example rather than a system: shops that your server keeps at the counters of the game. The goods
and the prices are yours, the money is the money of the server, and the shop of the game sleeps at
these counters.

## Switch it on

1. Set `enabled = true` under `[money]` in `server.toml`, then restart the server.
   [Money](../server/MONEY.md) explains the accounts.
2. Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure counters` in
   the console.

The shop of the game sleeps only for the resource that `game.arrival` names, with the licence
`characters`: see [Rights](../CLIENT-API.md#rights). To any other resource the game keeps its own
shop open beside yours. To have both, put these scripts in the resource that you named there.

## Set it

`counters.luau` is read by both sides. The game of a player shows it, and only what the
server reads counts.

- `COUNTERS` lists the counters: `id`, `kind` and the place. kiwi6 comes with no list of the shops of
  the map: go to each counter once and note where it is, with the command below.
- `GOODS` lists what each kind of shop sells, with prices in whole numbers of the smallest unit of your
  money.

Three values at the top of `server.luau` complete it: `REACH`, the metres between a counter and
who buys there (4), `ACCOUNT`, the account that pays (`cash`), and `hand_over`, the function where you
put the goods in the bag of the player. When it answers `false`, the money goes back.

## Use it

| Keys | What they do |
|---|---|
| 1, 2 and so on, at a counter | Buy the first article, the second and so on. The list shows when the player arrives. |

| Command | Who | What it does |
|---|---|---|
| `/counter <kind>` | A role with `command.counter` | Writes the line of this place in the log of the server, ready to copy into `COUNTERS`: `/counter food`. |

## From your resources

```luau
on("counter_sold", function(player, item, price)
    print(players.name(player) .. " bought " .. item)
end)
```

## How it is made

The game of a player only says which article was picked. The server looks where the player stands, reads its
own price, takes the money in one step and answers. Two orders a second go through at most, four at once.
[Counters and what the player carries](../CLIENT-API.md#counters-and-what-the-player-carries) lists
the functions, and what the game sells all the same.

## What it stores

Nothing of its own. The accounts of the server keep the money and its journal.
