# Installing kiwi6

kiwi6 is made for four platforms. Find yours, then follow its part.

| Platform | Playing today | Hosting today |
|---|---|---|
| **Windows** 10 and 11, 64 bit | [Works today](#windows). One archive, with the bridge inside | [Runs today](HOSTING.md#windows), tested with simulated players, and with the game by one person at a time |
| **Linux** | [To try](#linux), with an archive for Proton or Wine. The network, the menu, the voice and the profile work under Wine with a stand-in for the game. Nobody has played in the game itself yet | [Runs today](HOSTING.md#linux) on x64, tested with simulated players. For arm64, an archive to try |
| **macOS** | [Never tried](#macos), with an archive for a Mac where a layer for programs of Windows already runs the game | [To try](HOSTING.md#macos), with an archive for each processor. Nobody has started it on a Mac yet |
| **PS5** | [To try](#ps5), by people who already have what it takes: a relay on a computer beside the console. It was tried with simulated consoles only. No application for the console is supplied | [No server runs on it](HOSTING.md#ps5) |

This page is for players. To run a server, read [Hosting](HOSTING.md).

## Where to download

Take the archives from [the page of the releases](https://github.com/Kiwii22/kiwi6/releases/latest). It has three addresses,
with the same files:

* <https://git.gtahub.st/kiwi/kiwi6/releases>
* <https://git.gtahub.pk/kiwi/kiwi6/releases>, the mirror, for when the first one does not answer.
* <https://github.com/Kiwii22/kiwi6/releases>, on GitHub.

Take kiwi6 from there only. Each file has its sum in `SHA256SUMS`, beside it.

## Windows

![Installing kiwi6 in four steps: download one archive, extract it into the mods folder, start the game, press F8](assets/install-player.png)

You need:

* Windows 10 or 11, 64 bit.
* A launcher that loads native mods into the game, and a game that starts with it.
* The WebView2 Runtime, which draws the menu over the game. Windows 11 includes it. On
  Windows 10, install it from Microsoft if the menu opens in your browser instead.

Then:

1. [Download](https://github.com/Kiwii22/kiwi6/releases/latest) `kiwi6-<version>-beta-player-windows.zip` and `SHA256SUMS`.
2. Check the archive. In PowerShell, in the download folder:

   ```powershell
   Get-FileHash .\kiwi6-<version>-beta-player-windows.zip -Algorithm SHA256
   ```

   The value must equal the line of that file in `SHA256SUMS`. If it does not, delete the
   archive and download it again.
3. Extract the whole archive into the folder where your launcher loads native mods. Most
   launchers show this folder in their settings. Do it yourself rather than drop the archive on
   the window of the launcher: some sort its files into several folders, and kiwi6 needs all of
   them side by side. Keep them unchanged too: kiwi6 checks the size and the SHA-256 of its
   client before it loads it.
4. Start the game with your launcher. A short notice names the key of the menu once it is
   ready. Press **F8**.

![The first start of the kiwi6 menu: the player chooses a nickname, with no account and no password](images/menu-first-start.png)

The first time, the menu asks for the nickname that the other players will see. There is no
account to create and no password. The menu then opens on its home page.

![The home page of the kiwi6 menu: the last server played, the featured servers and the favourites](images/menu-home.png)

Keep one copy of kiwi6, and load one multiplayer mod at a time. With a second copy in
another mods folder, or beside another multiplayer mod, kiwi6 stays off and a line on the
screen says why.

While the computer is busy, the menu can take a minute or more to come the first time. Play on: the game
says when it is there.

Next: [Playing](PLAYING.md).

## Linux

**To try.** kiwi6 goes in the `mods` folder of your launcher, where the game already runs through Proton
or Wine.

1. [Download](https://github.com/Kiwii22/kiwi6/releases/latest) `kiwi6-<version>-beta-player-linux.zip` and `SHA256SUMS`, then
   check the archive with `sha256sum --check --ignore-missing SHA256SUMS`.
2. Extract all its files into that folder, and keep them together. They are the ones for Windows,
   unchanged. `START-HERE-Linux.txt` says the rest in a few lines.
3. Run the game in a window or without borders, so that you can reach your browser.

What changes:

* The menu opens in your browser instead of over the game: the part that draws it there, the
  WebView2 Runtime, is a component of Windows. **F8** says where it is and opens it again.
* The pages of a server are in the same tab. Names, chat and notices stay in the game.
* The network and the voice work under Wine as they are.

[kiwi6 on Linux](platforms/linux.md) has the steps, the list of what was tried and what nobody has
tried yet, and what to tell us after a try.

A Linux server runs today, tested with simulated players: see [Hosting](HOSTING.md#linux).

## macOS

**Never tried.** kiwi6 has no mod of its own for macOS. Where a layer for programs of Windows, such as
CrossOver, already runs the game on a Mac, `kiwi6-<version>-beta-player-macos.zip` is the one to try: the
files for Windows, unchanged, with a first page for the Mac. [kiwi6 on macOS](platforms/macos.md) says what
nobody knows yet. For a server on a Mac, see [Hosting](HOSTING.md#macos).

## PS5

**To try, by people who already have what it takes.** A relay runs on a computer beside the console, and
carries walking, driving, names, clothes, hits, chat and voice. It has been tested with simulated consoles
only. It needs a compatible multiplayer application that already runs on a console of your own: no
application is supplied.

| The computer beside the console | Its archive |
|---|---|
| Windows, 64 bit | `kiwi6-<version>-beta-ps5-relay-windows.zip` |
| Linux, Intel or AMD processor | `kiwi6-<version>-beta-ps5-relay-linux-x64.tar.gz` |
| A Mac with Apple silicon | `kiwi6-<version>-beta-ps5-relay-macos-apple-silicon.tar.gz` |
| A Mac with an Intel processor | `kiwi6-<version>-beta-ps5-relay-macos-intel.tar.gz` |

The two for a Mac were checked without one, and nobody has started them yet: they are the last to choose.
[kiwi6 and the PS5](platforms/ps5.md) has the steps.

## What the archive holds

| File | Role |
|---|---|
| `kiwi6.dll` | The client: network, world, scripts, voice, the menu and the compatibility bridge. |
| `kiwi6_host.dll` | Checks and loads `kiwi6.dll`, opens the menu over the game, and swaps the files during an update. |
| `kiwi6_game.asi` and the script runtime beside it | Connect the client to the game through a public script interface. |
| `kiwi6-coast.png`, `kiwi6-lockup.png` | The pictures of the page that covers your arrival on a server. |
| `LICENSE`, `COMMERCIAL.md`, `THIRD-PARTY-NOTICES.md` | The licence of kiwi6, what counts as commercial use, and the licences of the parts it includes. |
| `README.md` | This page. |
| `START-HERE-Linux.txt`, `START-HERE-macOS.txt` | The page to read first, in the archive of that system only. |

## Files on your computer

kiwi6 keeps its files in one folder, `%LOCALAPPDATA%\KIWI6`.

| In that folder | Content |
|---|---|
| `Players` | Your keys: servers know you by them. They are encrypted for your user account. |
| `Players\Moments` | On the servers where you accepted it, small pictures of the [last seconds before your deaths](PLAYING.md#join), encrypted for your user account, for 7 days at most. The settings show them and erase them. |
| `Menu\profile.json` | Your nickname, language, appearance, favourites and recent servers. |
| `Menu\voice.json` | Your voice settings. |
| `Menu\same-player.json`, `Menu\sign-in.json`, `Menu\sign-in-apps` | Whether you keep the player of another client, whether you enter with your community account, and the servers' sign-in pages you agreed to. |
| `Menu\machine.json` | The servers that you let know your PC again. The settings take that back. |
| `Menu\moments.json` | Your answer to each server that asked to keep these seconds. The settings change it. |
| `Menu\sources.json`, `Menu\found.json` | The servers that gave you the list, and those that it held last, for seven days. |
| `Menu\WebView` | Data of the web view that draws the menu. |
| `Cache\resources` | Files of the servers you visited, so that the next visit starts sooner, 512 MiB at most. |
| `Cache\sounds` | Sounds that the servers played, 64 at most. |
| `menu-key.txt` | The key of the menu, if you chose another one than F8. |
| `hud.ini` | The parts of the HUD that you turned on or off, and [two choices more](PLAYING.md#the-screen): the calm picture and the volume of the sounds of the servers. |
| `arrivals.txt` | Where you arrived on the servers you visited, to load that place ahead. |
| `solo-return.txt`, `solo-stats.txt` | The character of your own game, kept during a session and given back after it. |
| `mods` | Your own kiwi6 mods, if you add any. |
| `logs\host.log` | A short technical log, with no chat, no position and no identity. At each start, its line `files:` names the files of the mod and their versions. Its lines `game:` say what changed the life of your character, and by how much. |
| `logs\scripts.log`, `logs\scripts.old.log` | What the scripts of the servers wrote, and what failed in them, 256 KiB at most in each, with the addresses masked and no chat. |
| `logs\run.json`, `logs\crash.txt`, `logs\stop.txt` | When the game started, the short report that the menu offers after an accidental close, and what was last counted when the game ended without a word on a server. Nothing sends them. |

One more, `adapter.log`, is beside the files of the archive: short technical lines of the part that runs
in the game, such as why an object could not go in a hand. Nothing sends it.

## Update

kiwi6 updates itself: it downloads a new version while you play, and runs it after one or two more starts of
the game. The settings of the menu have a switch for it. To update by hand, quit the game, check the new
archive, extract it over the old files and start again. Versions stay compatible both ways: an older client
still joins a newer server. When a server needs a newer client, the menu says so. See [Updates](UPDATES.md).

Coming from a test version? Extract the whole archive over the old files, all of them. If one is missing or
comes from another version, kiwi6 does not start and says so on the screen; the game itself starts as usual.

## Remove

Quit the game, then delete the files of the archive from the mods folder. Delete
`%LOCALAPPDATA%\KIWI6` too if you want to remove your profile, your settings and the log.
Keep that folder, or an [export of your profile](PLAYING.md#your-profile), if you want
servers to know you again later.

## If something goes wrong

| What you see | What to do |
|---|---|
| F8 does nothing | Look for the notice at the start of the game: it names the key of the menu, which may be another one than F8. No notice: check that all the files of the archive are in the mods folder, that the launcher loads that folder, and that no other folder holds a second copy. |
| "KIWI6 did not start" | The line under it says why. Another multiplayer mod, or a second copy of kiwi6: keep one of them. A part that already runs from another mods folder: keep all your mods in one folder. A file from another version: extract the whole archive again. |
| A notice says that a file is missing, or that Windows blocked it | The launcher may have put it in another folder, when the archive was dropped on its window: extract the archive yourself into the mods folder. Or a security tool may have taken the file away, even after a first start that went well. Look for it in the protection history of Windows Security. Keep the protection on and do not restore the file. Check the SHA-256 of the archive and extract it again. If the file goes away again, report its name and the full name of the detection. |
| The menu opens in your browser | The part that draws it over the game could not start, or came too late on a busy computer. Press F8: kiwi6 tries the menu of the game again, and it takes over as soon as it comes. If it never does, install or repair the WebView2 Runtime, then start the game again: the pages of the servers need it too. |
| "The KIWI6 menu could not open" | Press F8 again. If it comes back, install or repair the WebView2 Runtime, then extract the whole archive again. |
| F8 belongs to another program | Choose another key in **Settings**, then **Keys**. If you cannot open the menu, write one line such as `F9` in the file `%LOCALAPPDATA%\KIWI6\menu-key.txt` and start the game again. |
| The menu or a page of a server is badly drawn, or slow beside a heavy game | On a screen that Windows enlarges, kiwi6 draws them at the real points of the screen. To have the view of before, quit the game, open PowerShell and type `[Environment]::SetEnvironmentVariable('KIWI6_VIEW', 'window', 'User')`, then start your launcher again. The same line with `$null` in place of `'window'` takes it back. |
| A server refuses you | The menu names the cause: an update of kiwi6, a file or a mod that the server does not accept, the list of its players, a ban and its end. What the team wrote stands below. For the list or a ban, ask that team: it decides who joins. |
| A page of a server disappears | Its script went on without end. kiwi6 closes such a page after about ten seconds: the game, the menu and the other pages go on, and the page comes back when the server needs it again. |
| The menu waits for the game | It says why and what to do, such as loading your story. The join goes on by itself as soon as you can move, two minutes at most. After that, choose **Try again**. |
| The game closed by accident | The menu says so at the next start. **Copy the report** takes a short text with the fault, the versions and the times, says whether the game stood still before it closed, and how many players were around: no name, no server, no folder. kiwi6 sends it nowhere: you choose who reads it. |

None of these helps? Ask in [the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) or [on Discord](https://discord.gg/hXETTSKKeq),
or [report the problem](PLAYING.md#report-a-problem).
