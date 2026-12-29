# kiwi6 on each system

kiwi6 is made for Windows, Linux, macOS and PS5. This page says what exists on each of them, what
was tried and what nobody has tried yet. Every system has its own page.

| System | Play | Host a server |
|---|---|---|
| **[Windows](windows.md)** | **Works.** One archive | **Runs**, tested with simulated players, and with the game by one person at a time |
| **[Linux](linux.md)** | **To try**, with an archive for Proton or Wine. The network, the menu, the voice and the profile work under Wine with a stand-in for the game. Nobody has played in the game itself yet | **Runs** on x64, tested with simulated players. For arm64, an archive to try |
| **[macOS](macos.md)** | **Never tried.** No mod of its own: an archive for a Mac where a layer for programs of Windows already runs the game | **To try.** An archive for each processor: nobody has started it on a Mac yet |
| **[PS5](ps5.md)** | **To try, by people who already have what it takes.** A relay on a computer beside the console, tried with simulated consoles only. No application for the console is supplied | **No.** A PS5 joins a server that runs on a computer |

"Works" means that players use it there. A passing test on one system says nothing about another.

You host and your players see everybody jump at the same time? Read [A server that never stops](smooth.md).

## What each package holds

| Package | For | Inside |
|---|---|---|
| `kiwi6-<version>-beta-player-windows.zip` | Players on Windows | `kiwi6.dll`, `kiwi6_host.dll`, `kiwi6_game.asi` and the script runtime beside it, two pictures, the licences and the notice |
| `kiwi6-<version>-beta-player-linux.zip` | Players on Linux, through Proton or Wine | The same files, and a first page for Linux |
| `kiwi6-<version>-beta-player-macos.zip` | A try on a Mac | The same files, and a first page for macOS |
| `kiwi6-<version>-beta-ps5-relay-windows.zip`, `…-ps5-relay-linux-x64.tar.gz`, `…-ps5-relay-macos-apple-silicon.tar.gz`, `…-ps5-relay-macos-intel.tar.gz` | Testers with a PS5 | The relay, `kiwi6-player`, for the computer beside the console, with a first page and the licences |
| `kiwi6-<version>-beta-server-windows.zip` | Hosts on Windows | The server, its systems, their settings, the server manager, the licences and the notice |
| `kiwi6-<version>-beta-server-linux-x64.tar.gz` | Hosts on Linux with an Intel or AMD processor | The same, for Linux |
| `kiwi6-<version>-beta-server-linux-arm64.tar.gz` | Hosts on Linux with an ARM processor of 64 bits | The same |
| `kiwi6-<version>-beta-server-macos-apple-silicon.tar.gz`, `…-server-macos-intel.tar.gz` | A try on a Mac | The same, for macOS, and a first page |

**The three archives for players hold the same files.** On Linux they go in the same folder as on Windows,
and nothing has to be added: a part that Wine does not bring, the view that draws the menu over the game,
is replaced by the browser of the system.

Check the SHA-256 of a package before you use it, with the `SHA256SUMS` file of the same release.
