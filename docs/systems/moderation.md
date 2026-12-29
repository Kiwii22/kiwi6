# Moderation

The staff actions of a server: move a player, protect a staff member for a while, create a vehicle
for a player and remove it. Each action is closed until you open it. Each request and its result go
to the log, with player numbers and no name. When a staff member leaves or loses the role, what they
set is taken back.

## Switch it on

`staff.luau` goes into a resource of your own, before your scripts:

```toml
# resources/staff/resource.toml
version = "1.0.0"
server_scripts = ["staff.luau", "server.luau"]
```

The server names that resource, then opens each action:

```toml
[[convar]]
name = "game.mode"
value = "freeroam"
scope = "published"

[[convar]]
name = "game.staff"
value = "staff"
scope = "published"

[[convar]]
name = "staff.travel"
value = "moderator"

[[role]]
name = "moderator"
members = ["key:<64 characters>"]
allow = ["staff.moderator"]
```

| Variable | Default | What it sets |
|---|---|---|
| `staff.travel` | `off` | Who may move a player. |
| `staff.protect` | `off` | Who may protect themselves. |
| `staff.create` | `off` | Who may create a vehicle. |
| `staff.remove` | `off` | Who may remove it. |
| `staff.seconds` | `60` | How long a protection lasts, from 1 to 300 s. |

| Level | Who it opens the action to |
|---|---|
| `off` | Nobody. |
| `moderator` | Roles with `staff.moderator` or `staff.admin`. |
| `admin` | Roles with `staff.admin`. |
| `permission` | Roles with the permission of that name, such as `staff.travel`. |

## From your scripts

It has no command and no menu of its own. Your menu or your commands call these functions. Each one
answers `true`, or `nil` and one word when it cannot start, and calls `done(ok, reason, entity)` at
the end:

```lua
-- resources/staff/server.luau
function Moderation.catalogue(model)          -- the vehicles that your staff may create
    return model == "01A1AE9AB2380F78"
end

registerCommand("bring", function(source, args)
    local x, y, z = players.position(source)
    if not x then return end
    Moderation.travel(source, tonumber(args[1]), {x = x, y = y, z = z}, function(ok, reason)
        chat.send(source, ok and "Done." or "Not done: " .. reason)
    end)
end)
```

| Function | What it does |
|---|---|
| `Moderation.travel(actor, target, place, done)` | Moves a player in the same instance. With `ground = true` in `place`, they land on the ground below. |
| `Moderation.protect(actor, enabled, done)` | Protects the staff member, or ends it. |
| `Moderation.createVehicle(actor, target, model, done)` | Creates a vehicle beside a player, one at a time. |
| `Moderation.removeVehicle(actor, target, entity, done)` | Removes the vehicle that it created. |
| `Moderation.role(id)`, `Moderation.can(id, action)` | The role of a player, and whether an action is open to them. |
| `Moderation.active(id)`, `Moderation.vehicle(id)` | Whether a protection runs, and the vehicle created for a player. |

`createVehicle` refuses every model until `Moderation.catalogue` accepts some.

## What it stores

Nothing. It ends every protection and removes every vehicle that it created when the resource stops.
