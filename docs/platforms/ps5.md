# kiwi6 and the PS5

## Play

**For testers who already have what it takes.** kiwi6 supplies no application for the console, and does
not explain how to run one. A tester needs a compatible multiplayer application that already runs on a
console of their own. Everything below was tried with simulated consoles only: no real one has joined
a kiwi6 server yet.

Two ways lead to a server:

| Way | What it needs | What it gives |
|---|---|---|
| **The relay of kiwi6**, on a computer beside the console | `kiwi6-player`, on Windows or Linux, or to try on a Mac, in the same home network | Any kiwi6 server, with its invitation |
| **The application alone**, with the bridge that it brings | A server that lets compatible clients in | No computer. The chat of the others is read, not written |

| | Relay of kiwi6 | Application alone |
|---|---|---|
| Walk, drive, ride as a passenger | Yes | Yes |
| The others, on foot and in their cars, with names and clothes | Yes | Yes |
| Lights, doors and siren of the cars | Yes, on a kiwi6 server | No |
| Chat | Yes, both ways | Reads it |
| Voice | Yes, when the application has it on | Not tried |
| Status and notices of the server on the screen | Yes | Yes |
| Why you wait to come in, or your place in the queue | Yes, on a kiwi6 server | No |
| Cars that nobody drives, the paint and the damage of a car | No | Not tried |
| Menus, pages and scripts of a server | No | As far as the application shows them |
| The hits that you take | Yes, where the server decides them | No |
| The hits that you give | When the application tells them. We know of none that does yet | No |
| Moved by the team or by a script of the server | Yes, on a kiwi6 server | No |

### Use the relay

Take the archive for the computer beside the console, and extract it into a folder of its own:

| The computer | Its archive |
|---|---|
| Windows, 64 bit | `kiwi6-<version>-beta-ps5-relay-windows.zip` |
| Linux, Intel or AMD processor | `kiwi6-<version>-beta-ps5-relay-linux-x64.tar.gz` |
| A Mac with Apple silicon | `kiwi6-<version>-beta-ps5-relay-macos-apple-silicon.tar.gz` |
| A Mac with an Intel processor | `kiwi6-<version>-beta-ps5-relay-macos-intel.tar.gz` |

Type the commands in a terminal in that folder: `kiwi6-player` stands for `.\kiwi6-player.exe` on Windows and
for `./kiwi6-player` elsewhere. Nobody has started the two for a Mac yet: take their mark away first, as
[for the server](macos.md#host), with `kiwi6-player` in place of `kiwi6-server`.

1. Ask the host for the **invitation** of the server: its address and its fingerprint in one line,
   `kiwi6://join/play.example.org:30200?fp=…`.
2. Look at it without connecting:

   ```sh
   kiwi6-player --join-link "kiwi6://join/play.example.org:30200?fp=…"
   ```

   The answer shows the address and the `fingerprint` of the server. Compare it with the one of the host.
3. Find the address of the computer and the one of the console in your home network. Close the bridge that
   the application brings, as its own notice says: only one of them can serve the console.
4. Start the relay, with that fingerprint in place of `PIN`:

   ```sh
   kiwi6-player --join-link "kiwi6://join/…" --confirm PIN --name YourName --console-bind 192.168.1.10:30180 --console-peer 192.168.1.20:30181 --trust-console-lan
   ```

   `192.168.1.10` is the computer and `192.168.1.20` the console. Leave out the last option only when
   both run on the same computer.
5. Walk with your character. The relay waits 45 seconds for the console, then joins the server. It leaves
   ten seconds after the last word of the console.
6. **L1 and right** opens the keyboard for the chat, **circle** closes it. **Hold the touchpad** to talk.
   **L1 and up** shows the status of the session.
7. Ctrl+C on the computer leaves the server.

The link between the console and the computer is not encrypted and proves no identity. Use it in your own
home network only, never over the internet.

### If you try it, tell us

1. The version of the application, and which of the two ways you took.
2. What you saw: the others, their cars, names and clothes, and what the others saw of you. Whether a hit
   took your health, and whether the server could move you.
3. For how long you played, and what stopped.
4. What the relay wrote on the computer, from its start to its end, and the log of the application. Remove
   addresses and names first if you do not want to share them.

## Host

**No server runs on the console.** Host on Windows, Linux or a rented machine: see
[Windows](windows.md#host) and [Linux](linux.md#host). To let the second way in, turn the gateway for
compatible clients on.

A resource of the server can count the players who came through the relay:

```lua
local consoles = 0
for _, id in players.list() do
    local client = players.client(id)
    if client and client.capabilities["console-relay-v1"] then consoles += 1 end
end
```

The relay says it of itself, so it is good for a number, never for a right. A relay made before this mark
does not say it. A player of the second way has the `kind` `gateway`, as every player of a compatible
client: nothing tells a console from a computer there.
