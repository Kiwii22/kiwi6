# Remote console

An operator runs console commands on a server from another machine. The remote console is off
until the configuration gives it an address. It needs no password: an operator proves a key,
and the roles of the server say what that key may run.

## Setting it up

1. The operator makes a key and prints it:

   ```text
   kiwi6-server console --show-key
   ```

   The key is kept in `operator.key`, in the current folder; `--identity` names another
   file. The line it prints is public: it is what the owner of the server needs.

2. The owner of the server opens the remote console and gives the key a role, in `server.toml`:

   ```toml
   [console]
   bind = "0.0.0.0:30121"

   [[role]]
   name = "operator"
   members = ["key:…"]
   allow = ["console.connect", "console.status", "console.players", "console.kick"]
   ```

   The port is a UDP port of its own: open it in the firewall for the operators only when
   that is possible. A change of `[console]` needs a restart; a change of the roles needs
   `reload`.

   A server behind a tunnel answers on this computer only, with
   `bind = "127.0.0.1:30121"`: whoever connects to this port reads the fingerprint of the
   server, and would know from another address where it runs. Lead a second tunnel to that UDP
   port, and give the operators the address of that tunnel. The local server manager starts no
   server behind a tunnel whose console answers elsewhere.

3. The operator runs one command, or types several:

   ```text
   kiwi6-server console --connect 203.0.113.5:30121 --fingerprint <fingerprint> status
   kiwi6-server console --connect 203.0.113.5:30121 --fingerprint <fingerprint>
   ```

   The fingerprint is the one of the server, as `kiwi6-server fingerprint` prints it. With
   `--json` each answer is one JSON object on a line: `ok`, `code`, `text` and `data`, as on
   the JSON console. A command that no role opens to the key answers with the code `denied`. The exit code is 0 when every command worked, 1 when one failed or the
   console did not open, 2 when the address or the fingerprint is missing.

## What a key may run

| Permission | What it opens |
|---|---|
| `console.connect` | The key may open a remote console. Alone it runs nothing. |
| `console.<command>` | One command, by its first word: `console.status`, `console.players`, `console.kick`, `console.ban`, `console.say`, `console.resource` (also `resources`), `console.backup`, `console.reload`, `console.set`, `console.quit` and so on. A command of a resource is opened the same way, by its name, also when `ask` runs it: `ask 7f3a notes 12` needs `console.notes`, and `console.ask` opens nothing. |
| `console.*` | The connection and every command, `quit` included. |

- The permissions of the chat (`server.kick`…) open nothing here, and these open nothing in
  the chat: a moderator in the game is not an operator of the machine unless a role says so.
  `update` alone is in both: a player whose key may run it here may type `/update in 5` in the chat, then
  the number that KIWI6 shows for it.
- The roles are read at each command. After a `reload`, a key that lost its role is refused
  at its next command.
- A command runs exactly as if it were typed on the console of the server, in the order the
  server receives it.
- `console.update` lets a key replace the program of the server by a newer release that its
  publisher signed, and `console.handover` end it for the next one: give them as you give
  `console.quit`.
- The local server manager follows remote servers with this console: see
  [Remote servers](../SERVER-MANAGER.md#remote-servers) for the permissions each of its buttons needs.

## Reading the answer of a resource

A panel runs a command of a resource and reads what it returns, under a token of its choice:

```text
kiwi6-server console --connect 203.0.113.5:30121 --fingerprint <fingerprint> --json ask 7f3a notes 12
```

```json
{"ok":true,"code":"ok","text":"7f3a {\"text\":\"warned twice\"}","data":{"token":"7f3a","answer":{"text":"warned twice"}}}
```

The answer goes to this console alone. The question is written in the log of the staff like any
command, and the answer is not. It has 262,144 bytes at most as JSON and comes within 10 seconds, or
the reply says why there is none. A console runs its commands one after the other: a panel that
does not want to wait opens another one. [Answers for a program](../SCRIPT-API.md#answers-for-a-program) has
the codes and what the resource has to do.

## What protects it

- The server presents its identity: the operator pins its fingerprint, as a player does. The
  exchange is encrypted with TLS 1.3 over QUIC.
- The proof of the key is a signature over a value of this one connection and a number the
  server just drew. It cannot be replayed on another connection, and it is not a proof to
  join the game.
- A refusal says nothing about the reason: an unknown key and a key without the permission
  get the same answer.
- Five refused attempts from one address hold that address back for a minute. Eight consoles
  may be open at once. An operator has five seconds to connect and prove its key.
- A command is one line of plain text, of 4096 bytes at most. A line with control characters
  is refused and is not written as it came.
- Every command is written to the log of the staff with the key that ran it and whether it
  worked; a refused attempt is written with its address.
- A program that embeds the server takes the commands with `RunningServer::take_remote`, the
  `/update` of the chat among them. Until it does, an operator is told that no remote command is
  taken.
