# Welcome

Greets each player by name, says who is online and lets the staff speak to everyone.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure welcome` in the
console.

## Commands

| Command | What it does |
|---|---|
| `/players` | Says who is online. |
| `/whoami` | Shows the name and the key of the player, for a role or a support request. |
| `announce <text>` | Speaks to everyone. Console, and roles with `command.announce`. |

A role opens `announce` to your staff:

```toml
[[role]]
name = "host"
members = ["key:<64 characters>"]
allow = ["command.announce"]
```

## Set it

The greeting is the first line of `server.luau` that sends a message. Change its words
and type `resource restart welcome`: nobody leaves.

## What it stores

Nothing. It writes the departures in the log of the server.
