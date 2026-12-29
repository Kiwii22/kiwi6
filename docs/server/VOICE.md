# Voice

The server relays the voice of the players. A client sends frames of its codec as datagrams;
the server never decodes them, and sends each one at once to the players who hear its speaker.
The mode of the frame decides who that is:

| Mode | Who hears the frame | Who decides |
|---|---|---|
| nearby | the players within the range of the speaker, in the same bucket | where the players are |
| radio | the players on the radio channel of the speaker, wherever they are | the resources |
| group | the members of the group of the speaker, wherever they are | the resources |
| call | the one player the speaker is in a call with | the resources |

A player who speaks without a key sends nearby frames. They also reach its call, its group and,
when its radio is open, its channel. Each player hears the voice once: from where the speaker
stands when it is near enough, by the call, the radio or the group otherwise.

Nobody hears itself, and a client that did not ask for voice when it joined receives none. A
player who [watches another through a camera](../SCRIPT-API.md#observing-a-player), or
[flies its camera](../SCRIPT-API.md#flying-the-camera), hears whoever speaks around that
camera, and no longer what is said around its character. Nobody hears it meanwhile, but its radio
channel while it holds the radio key. Its client must be of version 0.1.2 or later: an older one
stays silent until the view is over.

## Settings

```toml
[voice]
enabled = true
range_m = 25.0
frames_per_s = 60
max_frame_bytes = 240
max_listeners = 64
local_mute = true
radio_nearby = true
```

- `enabled = false`: nothing is relayed. A frame that still comes is dropped, and is no fault.
- `range_m`: how far a voice carries, 500 at most. A resource may give one player another
  range.
- `frames_per_s`: what one player may send in a second, 10 to 200. A client that sends one
  frame every 20 ms sends 50. A second of frames may come at once. Beyond it, up to ten seconds
  of frames that a stalled connection held back are lost, and are no fault.
- `max_frame_bytes`: the longest frame, 16 to 480 bytes.
- `max_listeners`: the nearest players that hear one voice, 255 at most. On a crowded square
  the furthest are left out first.
- `radio_nearby = false`: a player who talks to a radio is heard on its channel alone. By
  default, those who stand near hear the player too.
- `local_mute = false`: a player may not silence another player on its own side. The server
  only says so: it is the client that keeps to it, and the KIWI6 client does. A resource may
  still let a player block someone, as after a report: see `voice.setBlocked`.

A server that relays voice says so in the server list: its listing carries `voice` without
`[listing] voice = true`.

These settings are read when the server starts: `reload` names `voice` among the tables that
wait for a restart.

The server tells every client, and its resources, what it does through five variables:
`voice_enabled` and `voice_local_mute` (`1` or `0`), `voice_range_m`, `voice_frame_bytes` and
`voice_frames_per_s`. They are set by the server: a `[[convar]]` of the same name is replaced.

## What resources decide

| Function | What it does |
|---|---|
| `voice.setRadio(id, channel, options)` | Puts the player on a radio channel, a whole number from 1. `nil` takes the player off the radio. A player is on one channel at a time, and heard on it while it holds its radio key. With `{ listen = true }` it hears the channel and is never heard on it. With `{ open = true }` the channel hears all it says, without a key. Both at once are an error. |
| `voice.setGroup(id, channel)` | Puts the player in a group, a whole number from 1, beside its radio: the members hear all it says, wherever they are, without a key. `nil` takes it out. |
| `voice.setCall(id, other)` | Starts a call between two players: each hears the other, and the call either of them was in ends. `nil` ends the call of the player. False when `other` is nobody, or the player itself. |
| `voice.setRange(id, metres)` | How far the voice of this player carries: a whisper, a shout, a megaphone. 500 at most. `nil` gives back the range of the server. |
| `voice.setMuted(id, muted)` | Silences the player for everyone, on the radio and in a call too. The player still hears the others. |
| `voice.setBlocked(id, other, blocked)` | The player no longer hears `other`, whatever the mode; `other` still hears the player. `false` ends it, as does the end of the session of either. False when `other` is nobody, or the player itself. |

Each one is false when nobody has the id, and applies at once, except a range, which the next
look at the world applies: within a quarter of a second. A channel that is no whole number from 1 and
a range that is not above 0 are errors. What was decided for a player ends with its session, and
survives a connection that is lost and resumed. It also stays when the resource that decided it
stops: take it back in `resourceStop`. The guide of a gateway to another network says what does not
hold between two of its own players who stand near each other.

```lua
registerCommand("radio", function(source, args)
    voice.setRadio(source, tonumber(args[1]))
end)

on("playerJoined", function(id)
    if players.allowed(id, "police.radio") then
        voice.setRadio(id, 1)
    end
end)
```

The server has no command to report a player: a resource that takes reports blocks the voice of
the reported player for the one who reported it, whatever `local_mute` says.

```lua
registerCommand("report", function(source, args)
    local reported = tonumber(args[1])
    if reported and voice.setBlocked(source, reported, true) then
        chat.send(source, "Reported. You no longer hear this player.")
    end
end)
```

The KIWI6 client watches a radio key once the server puts the player on a channel that it may talk
on: Caps Lock, or the key or the button of a pad that the player chose in Settings, Voice. The
player reads its name the first time. With `{ listen = true }` or `{ open = true }` the key does
nothing. An older client has no radio key: give its player `{ open = true }`, or a group.

The server does not know what a channel means: a job, a frequency, a vehicle. The resource
keeps that. A client always says in which mode it speaks, and the server only relays the frame
when the resources gave the speaker that radio, that group or that call.

## Moderation and limits

- `mute <id>` at the console silences a player for the chat and for voice. `unmute <id>` ends
  it.
- `blocks` at the console lists who blocked whom with `voice.setBlocked`. In the chat, `/blocks`
  needs the permission `server.blocks`, as `/mute` needs `server.mute`.
- A frame that is malformed, longer than `max_frame_bytes`, or sent by a client that did not
  ask for voice counts as a fault, as does a frame of a client that keeps sending more than its
  allowance. After `abuse_strikes` faults within `abuse_window_s` (`[limits]`), the connection
  is closed.
- Voice has an allowance of its own: frames never count against the datagrams of the world.
- A frame is 4 bytes longer than its payload on the way up and 12 on the way down. With 64
  listeners and 80-byte frames at 50 a second, one speaker costs the server about 300 kB/s.

The metrics count `mp_voice_listeners`, `mp_voice_frames_total`, `mp_voice_copies_total` and
`mp_voice_frames_lost_total` (frames that reached nobody).

## On the wire

Voice is the capability `voice-v1`. A client names it in its Hello, and the Welcome retains
it. An older server does not, and the client then sends nothing; an older client never names
it, and receives nothing.
