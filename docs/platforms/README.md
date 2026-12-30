# kiwi6 on each system

kiwi6 is made for Windows, Linux, macOS and PS5. This page says what exists on each of them.
Every system has its own page.

| System | Play | Host a server |
|---|---|---|
| **[Windows](windows.md)** | **Works.** One archive | **Runs** |
| **[Linux](linux.md)** | **To try**, with an archive for Proton or Wine | **Runs** on x64. For arm64, an archive to try |
| **[macOS](macos.md)** | **To try.** No mod of its own: an archive for a Mac where a layer for programs of Windows already runs the game | **To try.** An archive for each processor |
| **[PS5](ps5.md)** | **Not yet.** There is no kiwi6 client for the PS5 yet; we are working on one. | **No.** No server runs on the console |

You host and your players see everybody jump at the same time? Read [A server that never stops](smooth.md).

## What each package holds

| Package | For | Inside |
|---|---|---|
| `kiwi6-<version>-beta-player-windows.zip` | Players on Windows | `kiwi6.dll`, `kiwi6_host.dll`, `kiwi6_game.asi` and the script runtime beside it, two pictures, the licences and the notice |
| `kiwi6-<version>-beta-player-linux.zip` | Players on Linux, through Proton or Wine | The same files, and a first page for Linux |
| `kiwi6-<version>-beta-player-macos.zip` | A try on a Mac | The same files, and a first page for macOS |
| `kiwi6-<version>-beta-server-windows.zip` | Hosts on Windows | The server, its systems, their settings, the server manager, the licences and the notice |
| `kiwi6-<version>-beta-server-linux-x64.tar.gz` | Hosts on Linux with an Intel or AMD processor | The same, for Linux |
| `kiwi6-<version>-beta-server-linux-arm64.tar.gz` | Hosts on Linux with an ARM processor of 64 bits | The same |
| `kiwi6-<version>-beta-server-macos-apple-silicon.tar.gz`, `…-server-macos-intel.tar.gz` | A try on a Mac | The same, for macOS, and a first page |

**The three archives for players hold the same files.** On Linux they go in the same folder as on Windows,
and nothing has to be added: a part that Wine does not bring, the view that draws the menu over the game,
is replaced by the browser of the system.

Check the SHA-256 of a package before you use it, with the `SHA256SUMS` file of the same release.
