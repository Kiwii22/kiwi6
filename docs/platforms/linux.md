# kiwi6 on Linux

## Play

**To try.** kiwi6 has no separate mod for Linux. Its files for Windows go where the game already runs,
through Proton or Wine.

| Tried under Wine 10, with a stand-in for the game | Never tried |
|---|---|
| The mod loads and writes its log | The game itself with kiwi6, under Proton or Wine |
| The menu opens in the browser of Linux and lists servers. Firefox and Chromium both show it well | The part that shows the other players in the game |
| A join, on a kiwi6 server and on a compatible one: the other player is seen walking | The picture, the pages of a server in a real session |
| The microphone and the speakers of the voice, with a pretended sound card | A real microphone, a controller |
| The profile is kept, protected by what Wine gives for it | A handheld |

### Install

1. Take `kiwi6-<version>-beta-player-linux.zip`. Its files are the ones for Windows, unchanged, with a first
   page for Linux.
2. Extract all its files into the `mods` folder of your launcher, as on Windows. The files stay
   together and unchanged.
3. Run the game in a window or without borders, so that you can reach your browser.
4. Start the game with your launcher. No launch option is needed for kiwi6.

A server may refuse other mods, and programs that enter the game, on Linux too: see
[the page for Windows](windows.md#other-mods-and-programs-in-the-game).

### Play with the menu in your browser

The view that draws the menu over the game is a part of Windows, and Wine does not bring it. kiwi6
opens the same menu in your browser instead.

| What you want | What to do |
|---|---|
| Open the menu | It opens by itself when the game starts. Later, press **F8** in the game: it says where the menu is. Press F8 again at once to open it once more |
| Join a server | Choose it in the browser, then go back to the game. A game that rested behind the browser is waited for |
| Read and write in the chat, see names and notices | Stay in the game: it draws them itself |
| Answer a page of the server, such as a character to create | Go to the tab of the menu. The game says when a page waits there |

- **No browser opens?** Press F8 in the game. Ten seconds later the game says so, and the address of the
  menu is copied: paste it into a browser on the same computer. The address holds the key of this
  session: do not share it.
- **A tab says that the menu is not there any more?** You opened it again elsewhere, or you loaded the
  tab again. Press F8 in the game.
- The newest tab has the session. A tab in the background is slowed down by the browser: keep it in
  sight when a page of the server matters.
- **The menu and a page of the server both stand still?** That page is stuck. Chrome, Chromium and Edge
  give each page a process of its own: kiwi6 closes the page after 45 seconds without a sign, and the rest
  goes on. Other browsers, Firefox among them, may keep them together, and the menu then waits with the
  page. Close the tab and press F8 in the game. For a server where it happens again, make one of the first
  three your default browser.
- The controller stays with the game: in the browser, use a mouse and a keyboard.
- On a handheld, start with its desktop mode: the menu needs a browser beside the game.
- **Settings has a part for Discord, and your profile there shows nothing?** kiwi6 runs as a program for
  Windows, and Wine alone does not lead it to the Discord of Linux. Some versions of Proton do, such as
  GE-Proton 11 and Proton-CachyOS, with the launch option `PROTON_DISCORD_BRIDGE=1 %command%`. Nobody has
  tried it with kiwi6 yet.

### If you try it, tell us

1. The distribution, the version of Proton or Wine, and the launcher.
2. Whether the game starts with kiwi6, and what it shows in the first ten seconds.
3. Whether the menu opens in the browser and lists servers.
4. A join: do you see the other players, their cars and their names? Do they see you?
5. The voice: the trial of the microphone in the menu, then what another player hears.
6. The controller, before and after F8.
7. Whether your name and your favourites are still there after a restart of the game.

Send the file `host.log` with it. It is in the folder `KIWI6/logs` of the local data of the Windows
user, inside the prefix of the game: `drive_c/users/<user>/AppData/Local/KIWI6/logs/host.log`. It
holds no chat, no position and no identity.

## Host

**Runs** on x64, tested with simulated players, with glibc 2.28 or later: Ubuntu 20.04, Debian 10, Red Hat
Enterprise Linux 8 and newer. It was started on Ubuntu 22.04 and 26.04; for the others, this follows from
what the program asks for.
On an older system the server does not start.

```sh
tar -xzf kiwi6-<version>-beta-server-linux-x64.tar.gz
cd kiwi6-<version>-beta-server-linux-x64
./kiwi6-server
```

The first start writes the settings and the key of the server in that folder. Open UDP port **30200** in
the firewall. Your invitation is your public address and the fingerprint that the server prints:
`kiwi6://join/play.example.org:30200?fp=<fingerprint>`. Your players paste it in the menu.

Your players see everybody jump at the same time? [A server that never stops](smooth.md#linux) helps you.

**To try** on **arm64**: `kiwi6-<version>-beta-server-linux-arm64.tar.gz` is for a machine with an ARM processor
of 64 bits. It needs the same glibc and starts the same way. It ran under emulation, with 24 simulated players
and another C library than the one of a real system. Nobody has started it on such a machine yet: tell us the
machine, its system, and whether a player could join.
