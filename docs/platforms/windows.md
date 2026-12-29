# kiwi6 on Windows

## Play

**Works**, on Windows 10 and 11, 64 bit.

1. Extract the whole player archive into the `mods` folder of your launcher. Keep the files together
   and unchanged.
2. Start the game with your launcher.
3. Press **F8**. The menu opens over the game.

The menu needs the WebView2 Runtime, which Windows 11 brings. Without it the menu opens in your browser
instead, and the pages of the servers with it: the game says so. Install the runtime from Microsoft to
have them over the game again.

While the computer is busy, the first page of the menu can take a minute or more. Play on: the game says
when the menu is there. If the menu went to your browser because it was late, **F8** tries the one of the
game again, and it takes over as soon as it comes.

When the game stops on an error, the next start keeps a short report in
`%LOCALAPPDATA%\KIWI6\Logs\crash.txt`, which the menu offers to copy. Nothing sends it. It names the
error, says when the game ended itself on purpose and, if it stood still before, what held it. It also
says how many other players the game was showing, never who or where they were, and how much memory
the game held and the computer had left when it was last read.

When the game ends without a word while you are on a server, there is no error to report. The next
start then keeps what was last counted in `%LOCALAPPDATA%\KIWI6\Logs\stop.txt`: how long the game
ran, how many players were around and the memory. Nothing sends it either.

To remove kiwi6, delete its files from the `mods` folder. Your profile and your settings stay in
`%LOCALAPPDATA%\KIWI6` until you delete that folder too.

### Other mods and programs in the game

Each server chooses the mods that it accepts, and a program that enters the game counts as one: a
program that gives the game your keyboard and your mouse, for example. When a server refuses one, the
menu names the file. Close the game, take that file out of the `mods` folder or close the program that
adds it, and come back: you are not banned. You can also ask the team of the server to accept it.
**F8 → Settings → Mods** shows exactly what a server is told.

With a program that gives the game your keyboard, each key has an action of the game too. With the best
known one, kiwi6 keeps its own keys: talking does not take the phone out, and **T**, for the chat, sets
no bomb off. If you want the phone or the bomb as well, give them other keys in that program, or talk
with another key in **F8 → Settings → Voice**. With any other program of this kind, do the same if two
things happen on one key.

## Host

**Runs** on Windows 10, 11 and Server, 64 bit, tested with simulated players, and with the game by one person
at a time.

1. Extract the server archive into a folder of its own.
2. Start `kiwi6-server.exe`. The first start writes the settings and the key of the server there.
3. Let the firewall accept the program, and forward UDP port **30200** on your router.
4. Your invitation is your public address and the fingerprint that the server prints:
   `kiwi6://join/play.example.org:30200?fp=<fingerprint>`. Your players paste it in the menu.

Your players see everybody jump at the same time? [A server that never stops](smooth.md#windows) helps you.
