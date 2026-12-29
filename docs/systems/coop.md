# Coop

A route for two players in story mode. One invites, the other accepts. Both stand at each point
and confirm together, and the checkpoint of each pair is kept between visits. At the end each
player claims one reward, paid once per player.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, with [bank](bank.md) for the rewards.
The server plays the story world:

```toml
[[convar]]
name = "game.mode"
value = "story"
scope = "published"
```

Type `resource ensure coop`, then survey the two points. A player stands at each one, at least 10 m
from the other:

```text
coopmark 1 12
coopmark 2 12
```

A point is never overwritten.

## Commands

| Command | What it does |
|---|---|
| `/coop invite <player>` | Invites a player within 8 m, for 30 s. |
| `/coop accept` | Makes the pair, at its last checkpoint. |
| `/coop route` | Shows the next point. |
| `/coop ready` | Confirms the point. Both players stand within 4 m and confirm within 20 s of each other. |
| `/coop status` | Says which checkpoint the pair has reached. |
| `/coop claim` | Asks for the reward once the route is complete. |
| `/coop leave` | Ends the pair. Its checkpoint is kept. |
| `coopmark <1 or 2> <player>` | Surveys a point. Console only. |

No permission is needed for the commands of the players.

## From your resources

The event `coop:checkpoint` gives the two players, the instance and the checkpoint reached. The
reward is the event `bank:reward` with the job `coop`: its amount is in the script of the bank.

## What it stores

In its own database: `coop_marks`, the points of each instance, and `coop_progress`, the
checkpoint of each pair of players.
