# Server manager

A control panel in the browser for several servers on one computer. It needs
Node.js 20 or newer and nothing else. The browser and network endpoints are
local.

The page needs a recent browser: Chrome or Edge 123, Firefox 121, Safari 17.5,
or a later one. Its fonts and icons come with it, and it loads nothing from the
Internet. The fonts are under the SIL Open Font License, with one licence file
each in `public/fonts`. The icons are from Phosphor, under the MIT licence in
`public/phosphor-LICENSE.txt`. A copy without `public/fonts` uses the fonts of
the system.

Use a private account and a local folder excluded from synchronization.
The instance data includes server keys. Keep the executables in a trusted
folder separate from any data that resources can modify.

## Getting started

Open a terminal in the folder of the server package and run the manager.

```text
node server-manager/server.cjs
```

The manager looks for `kiwi6-server` (with the `.exe` suffix on Windows) in
the folder of the package. Use `--server` to select a trusted local
executable. Use `--root` to choose a dedicated private folder for instances.
The default is `KIWI6-Servers` in your home directory.

1. On the same computer, open the private link from the terminal in your
   browser. **The URL fragment grants full administrative access.** Keep it
   out of screenshots and shared logs.
2. Select **New server** and write its name. The page proposes a **Folder ID**
   from it, such as `coast-fr`: it names the folder and cannot change later.
3. Set the player capacity, queue size and simulation thread count. UDP port
   `0` lets the system assign an available port at startup. Choose distinct fixed
   ports to keep the same addresses across restarts.
4. If you enable **Compatibility bridge**, **Overview** shows both connection
   addresses. Both endpoints share the same world and native player limit.
   The bridge supports up to 1,024 visitors. By default, it allows four
   connections per IPv4 address or IPv6 /64 prefix, including attempts in
   progress. Adjust **Bridge connections per IP** if several players share a connection.
5. Select **Check configuration**, then **Start**. The first step validates
   the files. Startup also checks whether the ports are available.
6. Select **Stop** for each running instance and confirm, then press Ctrl+C in
   the terminal to exit the manager. Closing a browser tab leaves servers and
   scheduled operations running.

The region is a label. A server stays on the loopback interface of this
computer unless you open it to other players, as the next section says. The
manager itself always binds to the loopback interface, makes no Internet
announcement of its own and never opens firewall ports. A server outside the
manager has a folder and a configuration of its own: see
[Hosting](HOSTING.md). Never run
another server process against the manager's instance folders.

### The page

**Auto**, **Day** and **Night** set its colours. Auto follows the system. Every
action works from the keyboard: Tab moves, `/` goes to the search field of the
tab, and Escape closes a question without doing anything.

The page is in French for a French browser, and in English for the others. The
button above **Auto** changes it, and that browser keeps the choice. The chosen
server, the open tab and what you are writing stay. The button waits for the
end of an operation.

A server that did not start, or that stopped by itself, keeps the cause and the
time on the page, with a button to what repairs it: its ports, its settings or
its backups. A server that found a damaged database and started on its newest
copy says so on its overview, with the name of the file it set aside, until
you move that file elsewhere. A server that offers more packs than some clients
run says there which players go without some of them, and what to do.
**Activity** lists every operation and why one failed. If the
manager itself no longer answers, the page says so, shows the servers as
unknown and gives no order until it answers again. A manager that you start
again has a new private link.

To use the page from a phone or another computer, forward the port of the link
through SSH, with the same number on both sides. The manager refuses any other
address.

```text
ssh -L <port>:127.0.0.1:<port> <server computer>
```

Then open the private link on that device. Never publish this port.

### What players see of a server

**Game mode**, **Styles**, **Tags** and **Description** fill the entry of the
server in the F8 menu. The game mode says whether the game of the players loads
the online world or the story world. Up to eight styles say what players do
there: the menu groups and filters the servers under them. Tags are short words
of lowercase letters, digits, `-` and `_`, sixteen at most, which the menu
searches too. The description is plain text of up to 2,000 characters: the menu
shows and searches the beginning of it, about 200 letters.

### Player mods

**Player mods** sets what the server accepts of the mods that players load
besides KIWI6, as their client declares them. The manager writes it to the
`[admission.mods]` section of `server.toml`.

- **Accepted mods**: every mod except the refused ones, only the allowed mods,
  or none, which leaves only the resources of this server.
- **A mod that is not accepted**: by default, KIWI6 turns it off and the player
  joins. You can instead refuse a player whose refused mod would stay on,
  because it started before the player joined or outside KIWI6, or refuse
  every player who has a refused mod.
- **Allowed mods** and **Refused mods**: mod ids or file names, `@` and a
  version for one version only, or `sha256:` and the digest of a file, separated
  by commas. The log gives all three for each file of a player.
- **A file that KIWI6 does not know**: by default, the player joins and the log
  names the file. Read the log for a week before you refuse.
- **Players of the bridge**: nobody sees their mods. They join by default,
  and the next setting does not count for them.
- **Refuse players who do not say which mods they load**: for a server that
  wants a declaration from every client.
- **Refuse players whose KIWI6 is too old** to say what else is loaded in the
  game: they read that they have to update.
- **Trial**: nobody is refused, and the log says who would have been. Start with
  it, complete the allowed mods, then untick it.
- **Message to a refused player**: up to 200 characters that the player also reads,
  under the name of the file, as you write them. Nothing translates them.

The [guide on mods](server/MODS.md) says what a game tells, and what
a refused player reads.

A declaration is the word of the client: a modified client can stay silent or
lie. The policy keeps honest players on the mods that you want; the validation
rules of the world are what stops cheating.

### Money

**Money** enables a ledger that server resources and the manager can use. The manager
writes the `[money]` section of `server.toml` when enabled. The Windows game adapter
leaves the native pause and wheel balances unchanged. It sends no transaction reports
from native shops or cash machines.

- **Symbol** and **Decimals** control how the server displays amounts. With two
  decimals, 50000 units represent 500.00.
- **Starting cash** and **Starting bank** set initial balances.
- **Client transaction reports** defaults to **Server transactions only** (`shown`).
  In `linked` mode, the server considers reports from compatible clients. Clients
  can claim income they never earned. A report contains no merchant receipt or item ID.
- **Maximum reported income** sets per-change and hourly limits. Zero leaves a limit
  unset. Check the effective `[protection]` policy. Keep prices and inventory checks
  in server resources.
- **A dirty money account** adds a separate account for resource transactions.

See [Money](server/MONEY.md) for routes and optional transfer receipts. A server
with additional account settings can use `server.override.toml`.

## Open a server to other players

In the server form, tick **Open to other players** and give the **Public
address**: the domain name or IP address that players will type.

- The server then listens on every network interface, at the **KIWI6 port**
  of the form, and the bridge at its own port. Both must be fixed: an
  open server refuses automatic ports.
- Allow both UDP ports in the firewall of this computer and forward them on
  your router. The manager never changes a firewall or a router.
- **KIWI6 address** and the invitations carry the public address. The local
  directory of F8 on this computer keeps the loopback address.
- **Server lists** is optional: up to eight HTTPS addresses of server lists
  on which the server registers under its name. Leave it empty for a server
  reached by invitation only. A list needs an address that the whole
  Internet can reach: the form refuses one with a private network address.
- **Public server network** is on by default, also for a server that only this
  computer can join: the server reads the lists of the others on the Internet
  and gives its own to whoever asks. With a server list, it also makes itself
  known to them. Off, the manager writes `enabled = false` under `[discovery]`
  in `server.toml`, and the server contacts only the server lists that you
  named. Turn it off for a private server or a test.
- An address of a private network, such as `192.168.1.20`, opens the server
  to the players of that network only.
- One address may hold eight connections at once. The gateway of this
  computer has a limit of its own, the player slots plus the queue, because
  all its players reach the server through it. Change either in
  `server.override.toml`.
- The gateway tells its players the public KIWI6 address of the server.
- **Compatible list** is optional and needs the bridge: the HTTPS address of
  one list of compatible servers in which the bridge enters the server, signed
  with its own key, under the server name (40 characters at most). No list is
  ever implied: an empty field means that the bridge registers nowhere.
  Pausing admissions withdraws the entry; so does stopping the server.

### A server behind a tunnel

A tunnel gives the server an address of its own, so that nobody learns the one
of this computer. Tick **This server is behind a tunnel: never show the address
of my computer**, and give the **Public address of the tunnel** with its port.

- Players, invitations and server lists get that address alone. The local
  directory of F8 on this computer keeps the loopback address.
- **The tunnel runs on this computer**: the server then listens to this
  computer only, at the KIWI6 port of the form. Lead the tunnel to that UDP
  port, and open nothing on the router. When the tunnel runs elsewhere, untick
  it, and allow the port in the firewall from the machine of the tunnel only:
  at the address of this computer, the server would answer whoever tries it.
- Both clients come through the same port. The form asks for no port and no
  limit of the gateway, and for no list to register in.
- With **Public server network**, the manager writes `passive = true` under
  `[discovery]`: the server shows its entry to whoever asks at the address of
  the tunnel, and never contacts a list or another server itself. It is in the
  list all the same, and holds the list of the others: see
  [a server behind a tunnel](server/LISTING.md#a-server-behind-a-tunnel).
- A tunnel often gives all the players one address. The manager raises the
  limits of one address so that every slot can fill, and everybody can come
  back at once when the tunnel starts again. A ban of an address, or a limit
  that you write yourself, then counts for everybody. For each slot and each
  place in the queue, leave two connections in `network.max_connections_per_ip`,
  or four with a gateway, and two in `max_per_address` of `gateway.toml`.
- A line that you wrote by hand and that can show this computer, such as
  `passive = false` or another `hubs`, `public_endpoints` or `bind`, stops the
  check, the start and every change of the settings. The page names it. This
  goes for the remote console (`[console] bind`) too, also when the tunnel runs
  elsewhere: keep it on `127.0.0.1`, and lead a second tunnel to its port.
- What leaves this computer by another way shows its address to the site it
  goes to: the checks for updates, which `--updates off` stops, and the
  requests of your resources. A name that also leads to this computer, such as
  another service of the same domain, tells it too.

Untick the box to bring the server back to this computer only. Like every
setting of the form, it changes while the server is stopped.

## Local discovery in F8

The command-line manager provides a read-only native list at
`http://127.0.0.1:30219/v1/servers`. Open the local directory in F8 after
starting an instance. A compatible client can list it without entering
an address. Selecting a server still requires confirmation. All local
processes, including those run by another user, can read this list.
Use `node server-manager/server.cjs --no-discovery` on a shared computer
to disable it.

The listener only accepts `GET /v1/servers` without parameters. The JSON
object contains `servers` and a UTC `updated_at` timestamp. A matching
`If-None-Match` returns 304. Each summary contains the public native pin,
loopback game endpoint, display name, description, server version, protocol,
region, language and occupancy. The gateway, player names, account keys, instance
folders, console and private management link stay out of the list.
Discovery reads cached observations. Listing requests never send console
commands. The manager samples admissions every two seconds and discards
observations after 6.5 seconds. Paused, draining, stopped and fully booked
instances with no available queue slot disappear. The client can cache a
previous response until its next refresh.

Only one listener can use the fixed port. If the port is occupied, the
manager keeps its original private management URL and all server operations.
Use a local invitation instead. Another process can own the discovery port,
so compare the selected fingerprint with **Overview** before joining.
Programmatic `openManager()` callers opt in with `discoveryPort: 30219`.
Use `discoveryPort: 0` in isolated tests and read the chosen origin from
`app.discoveryOrigin`. An unavailable or disabled listener leaves it undefined.

## Copy a local invitation

Start the instance and open **Overview → How to join**. Choose the
**Copy** button beside the invitation for your client. The address buttons
copy just the address and port. If the browser denies clipboard access,
select and copy the value in the prompt.

| Invitation | Address and fingerprint used | Link format |
|---|---|---|
| **KIWI6 invitation** | Native game listener and its public fingerprint | `kiwi6://join/127.0.0.1:<port>?fp=<64 hex digits>` |
| **Bridge invitation** | Enabled compatibility bridge and its own public fingerprint | The link form of compatible clients, with the address, the port and the 64 hex digits |

These links work only on the server computer. Copying one does not register
a URI handler, publish a listing, grant admission or start a game. Use a
compatible client, check the identity against a trusted source and confirm
the selection there. A client may require a separate trusted catalog.
Never use the manager's private browser URL as an invitation.

Invitation buttons require a running server and a current sample showing
open admissions. They disappear during a pause, a maintenance drain or a
failed refresh. Pausing keeps the addresses visible for existing sessions.
The bridge invitation also requires an active bridge. After a restart, copy
fresh links because automatically assigned ports can change. A copied
invitation contains only the address of the server and a public fingerprint:
the loopback address, or the public address of an open server.

## Operations and moderation

**Overview** shows player and entity counts, queue length, reservations and
network counters. The chart plots the 99th percentile of the time the server
spends computing a tick. It does not measure frame rate or in-game latency.
The browser tab keeps the latest 60 samples.

The manager keeps the latest 200 administrative events in memory. The API
returns the 40 most recent events for an instance in its detail view. Server
process logs are in the instance's `logs` subfolder.

**Stop** and **Restart** ask first. A server only stops empty, and nobody is
disconnected for it. With players online, or places kept for players who lost
their connection, the question offers a plan instead: admissions close, now or
after a delay, and the server stops once the last player has left. A restart
and an update can also keep the players, as told in
[Changing the program with the players in](#changing-the-program-with-the-players-in).

What comes after a stop is checked before it. When the settings would keep the
server from starting again, or when its backup would fail, the server stays up
and the page says which file to correct, and which line.

**Kick** and **Ban** are next to each player. A kicked player can join again at
once. A ban lasts 30 minutes, 12 hours, 7 days, 4 weeks or until you lift it,
and needs a reason, which the player reads. **Active bans** shows the name, the
reason, the time left and the origin of each ban, and lifts one with **Unban**.
A ban made by a member of the staff reads **by the staff**. The manager rechecks
the session and player key before acting. It sends neither the player's address
nor their key to the browser. Advanced administration requires the native
console. Restrict access to a single trusted operator.

**Money** next to a player, on a server that keeps the money, shows its
accounts and their twenty newest changes, and changes one account: add, take or
set to, with a reason. The server logs the change with the source `console`.

**Anti-cheat record** next to a player shows the score, the count of breaks
and automatic kicks, and the last breaks that counted: the rule, what the
server did and the values that broke it. Read it before changing a threshold
in `server.toml` and after a sanction. A server executable that predates the
record shows none.

**Resources** lists the scripts in the instance's `resources` folder with
their state, call and error counts and memory. Start, stop or restart one
without stopping the server. A failed resource shows the reason. The manager
only sends the name of a resource that the server lists, in a state the
action applies to. A server executable without the script runtime shows no
resources. Create the `resources` folder in the instance folder and put each
resource in a folder of its own there.

For roles, anti-cheat rules, chat, resource limits and every other setting
that the form does not show, write a file named `server.override.toml` in the
instance folder. The server reads it over `server.toml`: a table is merged
key by key, any other value replaces the one of `server.toml`. The manager
never writes this file. **Configuration** shows whether the server has one.
You can also write in `server.toml` and `gateway.toml` themselves, while the
server is stopped: the manager keeps your lines, your comments and the values
that you changed, and **Configuration** names the file. When the form asks for
another value than one of yours, or when the server refuses both together, the
page says which setting it is and changes nothing. A line that you wrote before
the form asked for the same is still yours: it stays when the form no longer
asks for it. When the server refuses a line of yours, the check and the start
name it too. `instance.json` belongs to the manager alone.

A line of yours that takes the server where the manager does not follow it is
refused too: another interface or port than the form says, a gateway or its entry
in a list when the form does not ask for them, or a metrics page
(`[telemetry] metrics_bind`), whose measures the manager reads by itself. Open a
server with the form. A line that keeps the identity or the databases outside the
folder of the instance stops the backups, and the updates that need one.

Backups include `resources` and `server.override.toml`. Any other file or
folder that you add to an instance folder stops them, and the page names it: keep
notes and tools elsewhere.

A server whose files cannot be read does not keep the others from opening. The
page shows it as **Cannot be read**, with the file and the reason: a file that
your editor did not save as UTF-8, one that is missing or too long, a link in
the place of a file, or an `instance.json` that was changed. Put it right, then
select **Read again**. Its backups stay available meanwhile.

## Maintenance without disconnecting players

**Configuration → Live capacity** changes the player limit and queue size
together, up to the ceilings set at startup. The equivalent native command
is `admissions limits 12 4`. If the server refuses a reduction, both previous
values remain in effect. Temporary limits expire at shutdown. To change the
startup ceilings, stop the server and select **Edit**.

Use **Maintenance** to schedule an operation 0 to 1,440 minutes in advance.
At the scheduled time, the server pauses new admissions. Active players
remain connected. Reconnection still requires a valid native session.

The manager waits for players to leave, the queue to empty, reservations to
expire or be released, pending joins to finish and the network loss
protection period to end. A continuously occupied server can wait indefinitely.
**Cancel** reopens admissions if the manager initiated the pause. A scheduled
backup leaves the instance stopped. A restart reopens admissions. **Postpone
5 min** moves an operation until its admissions close. The manager stores
schedules in memory.

The manager checks what follows the stop when you schedule it, before it closes
admissions and once more just before the stop. When it is refused by then, the
operation is dropped and the server stays up. The admissions that the manager
paused reopen, and **Activity** names what to correct.

### Changing the program with the players in

A server that is never empty would never restart or be updated. **Restart**
and **Update** therefore have two choices: **Once it is empty**, the usual one
described above, and **With the players**.

1. The manager checks what comes next, as for any operation. For an update, the
   version that runs must accept the settings too, since it may come back. The
   manager also copies the databases once to know how long that takes. Beyond
   8 seconds or 16 GiB it refuses, since the players would lose their places:
   plan that update for an empty server.
2. The players are told ahead: 5 minutes by default, 60 at most, and
   10 seconds when you choose 0. The menu of KIWI6 shows a countdown. Everybody
   reads a line in the chat, in their language, then again 5 minutes, 1 minute
   and 10 seconds before.
3. **Postpone 5 min** and **Cancel** work until the last second, and the
   players are told. Admissions stay open all along.
4. Half a minute before, the manager checks again what comes next. For an
   update, the server also backs up its databases in `data/backups`. If
   something would fail, the operation is dropped, the server goes on and the
   players are told that nothing changes.
5. At the chosen time, the server leaves its players to the next program, which
   starts at once. The players of KIWI6 keep their place, what they drive and
   their health, and their game goes on meanwhile. The others come back by
   themselves. The server first tries everything that it needs for that: when
   something is missing, on a full disk for instance, it says no, goes on with
   its players, and its logs say why.
6. The page says how many players are back and how long it took. **Activity**
   keeps that line.

If the new version does not start, the manager puts the databases back as they
were at the change and starts the version before. The places are kept for
30 seconds, so the players normally find them again. When it takes longer, the
page says that they lost their places: they enter again as new players. What
the new version wrote is kept in `<root>-replaced/<reference>/data`. If the
databases cannot be put back, the server stays stopped and **Activity** says
why: the copies that are left are beside it, in `before`. Put them in the
`data` of the server before you start it again.

If the databases cannot be copied at the change, on a full disk for instance,
the update is not made: the same version starts again, with its players. The
manager starts it again too when the server ends in error at that moment, and
**Activity** shows both lines.

A server older than 0.1.2 has no command for these announcements. The manager
then sets its countdown and writes the lines in English and in French.

During an update, `<root>/.handover/<id>` holds the databases as they were just
before it. The manager deletes them once the server is back. If the manager
itself is cut off meanwhile, they stay there: the next update moves them to
`<root>-replaced/<reference>/before`, and **Activity** says where.

### Updating the server executable

Use a trusted executable and obtain its SHA-256 digest through a reliable
channel. A matching digest verifies the file contents. It does not establish
authorship. Keep the two executables in separate folders and leave the
running executable untouched.

1. In the manager's interactive terminal, enter
   `prepare <64-character SHA-256 digest> <full path to the new executable>`.
   At startup, the `--candidate` and `--sha256` options have the same effect.
2. In **Updates**, check the digest of the prepared release and select
   **Update this server**, or schedule **Update** in **Maintenance**.
   The browser cannot upload files or select a path. The manager checks the
   configuration with the selected version, and that a backup can be made,
   before scheduling the update and again immediately before shutdown.
3. Once the server is empty, or at the chosen time
   [with the players in](#changing-the-program-with-the-players-in), the
   manager installs the new version. On an empty server, it shuts it down
   normally, creates a backup and verifies the files. It records the selected
   digest in `.active-<id>.sha256` and starts the new version. An
   automatically assigned port may change. New connections are unavailable during the update.
   QUIC sessions do not transfer between processes.
4. Next time you launch the manager, supply the new executable with
   `--server`. If you use multiple versions, select the approved files with
   `prepare` or with `--candidate` and `--sha256`. An unknown digest prevents
   the affected instance from starting.

If an operation fails, check the dashboard and logs. If the backup fails after
shutdown, the version that ran starts again. A server that did not answer may
still have its admissions paused: select **Resume admissions**.

If the new version does not start, the one before it comes back by itself.
The new one may have changed the databases, so the manager puts back the
backup that it made just before, then starts the former executable. It never
schedules that version for this server again by itself. What the new version
left of the folder is kept in `<root>-replaced/<reference>`: look at it, then
delete it. If the former version does not start either, the instance stays
stopped: recover from the verified copy.

### Automatic updates

The manager looks for new releases of the server by itself, and installs them
at the hour you choose, once the players of a server have left. Nothing is
ever forced: choose another mode in **Overview → Updates**, or at start with
`--updates <mode>` or `KIWI6_UPDATES=<mode>` in its environment, which also
store the choice.

| Mode | What the manager does |
|---|---|
| `off` | Asks no host at all. |
| `notify` | Asks the release hosts, checks the signed manifest and says in **Updates** that a version exists for this system. Nothing is downloaded. |
| `download` | Also downloads and checks the package, unpacks the server executable and makes it the prepared release, as `prepare` does. You schedule **Update** yourself. |
| `install`, the default | Also schedules **Update** by itself, at the hour you choose (0 to 23, local time of this computer, 5 by default), for each running server that is not held. |

**Stay on this version** holds a server: the manager never schedules it
automatically and cancels an update that it had scheduled for it, while a
manual **Update** stays possible. A stopped server is left alone, and so is a
server whose executable is already that version or a newer one. The manager
goes back to an older version by itself only when a new one does not start, as
said above; otherwise only you can, with `prepare`. An automatic update is the same scheduled operation as a manual
one: it appears in **Maintenance**, and **Cancel** reopens admissions.

The manager checks at start, then every 6 hours. After a failure it tries
again after 15 minutes, doubling the delay up to 24 hours. A request has 60
seconds, a package the time its size needs at 64 KiB/s and 5 minutes at
least, and a whole check 2 hours; a host that runs out of time is left for
the next one. The choice is stored in `updates.json` in the root folder,
with the highest version that a valid manifest named and the versions that
manifests withdrew. If that file cannot be read, updates are off, and the
page says so until you save a mode.

What the manager checks:

- The release hosts and the publisher's public keys come from
  `server-manager/release.txt`. Without a readable file, **Updates** says that
  the release settings are missing and no host is asked. Without a key, the manager can only say
  that a host shows a newer version tag, and says that this notice is not
  verified. It then downloads nothing, whatever the mode.
- The manifest `kiwi6-release.txt` of a release must carry the publisher's
  Ed25519 signature, by the key or by the spare key of `release.txt`, must
  not have expired, must name a version newer than
  the executable given with `--server`, and must list a package for this
  system, such as `server-windows-x64`, `server-linux-arm64` or
  `server-macos-arm64`. The newest valid manifest among the hosts wins: a
  host that fails or gives a wrong manifest never stops the others, and
  **Updates** names what it refused. A host that is another name of the same
  site gives the files itself, when the main name is down. A host that serves
  an older release
  than one already seen is lagging and its release is not used. A version
  that a valid manifest withdraws is never installed; if it is the running
  version, **Updates** says so.
- The package must have exactly the size and the SHA-256 that the manifest
  gives. The manager keeps it in `.releases/<version>` in the root folder,
  takes out only the server executable, by its fixed name, then prepares it
  by its SHA-256 like `prepare`. After a restart, a server pinned to such an
  executable is approved again when the file still has the digest of its pin;
  otherwise **Updates** names the server. After each check the manager keeps
  only the versions that a server uses, the prepared one and the newest.

What the manager never does:

- It never updates a server in another mode than `install`, and never one that
  you hold.
- It disconnects nobody by surprise: the update waits until the server is
  empty. If yours never is, choose **With the players** next to the hour: they
  are told five minutes ahead and come back by themselves.
- It sends nothing about this computer or its servers. A request carries the
  agent name `kiwi6-update` and no cookie or token. Every address, also after
  a redirect, uses HTTPS.
- Closing the manager stops a check that is under way.
- The browser never gives a host, a key, an address, a file name or a path:
  only the mode, the hour, whether the players stay in, and the held servers.
- It starts the new executable only through the update described above. If it
  does not start, the version before it comes back, after a manual update too.

A server under the manager never replaces its own executable. It asks the same
hosts only to tell its scripts that a release exists, and only while the
manager may ask: `off` reaches a server at its next start.

Automatic updates need Node.js 20.3 or later. Their tests passed with Node.js
25.4.0 on Windows and 20.20.2 on Linux.

## Backup and recovery

With the server stopped, select **Back up** to copy `server.toml`,
`gateway.toml`, `instance.json`, `data` and `gateway-data`. On a running
server, **Stop and back up** does both once it is empty. The manager
verifies the files with SHA-256. It excludes logs, the executable and the
folders of `data` marked with a `CACHEDIR.TAG`, such as the
[pictures of the requests for help](server/PICTURES.md). The
[photos of the players](server/PHOTOS.md) are in it. Each
backup can contain up to 64 GiB and 16,384 entries. Allow enough space for
both the backup and its restored copy. The manager stores up to 1,024
backups per instance and never deletes them automatically. When a server goes
past one of these limits, the page names what to look at: the folder with the
most entries, the path that is too long or the file that has no room left.

A backup that was cut off before its end, by a power cut or the end of the
manager, stays in the list as **Incomplete**. It is never restored and counts
for none of the 1,024: **Delete** removes it, also while the server runs. One
whose files were changed since is shown as **Cannot be read**. The manager
leaves it as it is, in `<root>/.backups/<id>`: look at it, then decide.

**Verify** reads the backup and its manifest again. **Restore a copy** creates
a new folder at `<root>-restores/<reference>/<id>` without overwriting existing
files. The same backup restored again goes to `<reference>-2`, then to
`<reference>-3`: the page names the folder, and the former copies stay as you
left them. The server validates the configuration files. When it refuses them,
the copy stays, and the page says where it is and which line to correct. Check
the application data in the database before returning the instance to service.

Digests detect accidental changes. An operator who can also replace the
manifest can undermine that protection. Keep an encrypted backup off the
computer. The restored instance shares the original server identities.
**Keep the original stopped while testing recovery.**

To test the restored instance, restart the manager with
`--root "<root>-restores/<reference>"`, with the folder that the page named,
and select a compatible executable with `--server`. Verify the server
identity. To return to the state before an update, select the executable that
created the backup.

A `.manager-lock` file protects the folder. After an unexpected shutdown,
check the recorded process ID and look for game server processes using that
root. Once you have confirmed that they have stopped and all copy operations
have finished, rename the lock file and retain it for reference. Then restart
the manager.

The settings of a server change together or not at all. When the manager is cut
off while it saves them, its next start puts the former files back, and
**Activity** says so. It leaves two things to you, and the page then says what to
do: one of these files was changed by hand since, or the `.update` folder comes
from release 0.1.0, which did not write down how far it went. Never edit
`instance.json`.

The manager of release 0.1.0 cannot open a folder where a server is behind a
tunnel, or has a line written by hand in `server.toml` or `gateway.toml`: it
stops with `CHANGED`, and changes nothing. To go back to it, first undo both
with this manager, until **Operator settings**, under **Configuration**, names
neither of these files.

## Remote servers

A server that runs on another machine appears under **Other machines**. The
manager reaches it through [the remote console](server/REMOTE-CONSOLE.md)
of that server. It reads and writes no file of that
server, and it neither starts nor stops it.

1. The owner of the server opens the remote console with a `[console]` table
   in `server.toml`, then gives you its address and the fingerprint of the
   server.
2. Select **Add a remote server** and enter both. The address is an IP
   address or a name, with the UDP port. The manager talks to no other server
   at that address than the one with this fingerprint.
3. Copy **Key of this computer** from the page of that server and send it to
   the owner. The key is public. Its private half is the file `.operator.key`
   in the folder of the manager: keep it out of any archive that you share.
4. The owner adds the key to a `[[role]]` with `console.connect` and one
   permission for each command you may run, then has the configuration read
   again. The server keeps running.

| What the page does | Permissions in the role |
|---|---|
| Show players, queue, tick time and uptime | `console.status`, `console.admissions` |
| List the players | `console.players` |
| Kick a player | `console.players`, `console.kick` |
| Ban a player, with a length and a reason | `console.players`, `console.ban` |
| List the bans and lift one | `console.bans`, `console.unban` |
| Pause and resume admissions | `console.admissions` |
| List, start, stop and restart resources | `console.resource` |
| Read the configuration again | `console.reload` |
| Copy the databases now | `console.backup` |

The page names what the role does not let this computer read, and an action
without its permission says so. The badge reads **Key not accepted** until a
role has the key with `console.connect`, and **No answer** when nothing
answers at the address or when the fingerprint is another one. The browser
never receives the key of a player: an action names a player by a ticket that
the manager checks against the current list of the server. The list of
remote servers is the file `.remotes.json` in the folder of the manager. When
that file cannot be read, the manager does not start, and its terminal names it:
put it right, or move it away and add these servers again. The manager follows
32 remote servers at most.

## Scope

The manager runs and watches servers. A public list decides alone whether it
shows the entry that a server sends: look at the list itself after the
registration. The manager downloads new versions of the server program only, as
far as you chose under [Automatic updates](#automatic-updates). It changes no firewall, router or
game file.
