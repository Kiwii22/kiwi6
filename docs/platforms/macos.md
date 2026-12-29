# kiwi6 on macOS

## Play

**Never tried.** kiwi6 has no mod of its own for macOS, and nobody has run it on a Mac.

A Mac can play only where the game itself runs there, through a layer that runs programs of Windows,
such as CrossOver, Whisky or another tool made with the Game Porting Toolkit of Apple, and with a
launcher that loads native mods. In that case, `kiwi6-<version>-beta-player-macos.zip` is the one to try: the
files for Windows, unchanged, with a first page for the Mac. What [Linux](linux.md#play) needed is in it: a
network that starts without the options that such a layer refuses, and the menu in the browser of the Mac.
These layers come from Wine, so it may help there too.
The menu was tried in the engine of Safari, on another system. That is a reason to try, not a result.

What nobody knows yet: whether the script runtime beside the mod loads in such a layer, whether the
other players appear, the voice, the controller, and the speed of the game.

### If you try it, tell us

1. The Mac, its processor, the version of macOS, the layer and its version, and the launcher.
2. Whether the game runs without kiwi6 first. If it does not, stop there: kiwi6 cannot help.
3. Then the seven points of [the Linux page](linux.md#if-you-try-it-tell-us), and the same `host.log`,
   in the folder of Windows that the layer made for the game.

## Host

**To try.** The server is built for macOS 13 or later, for Apple silicon and for Intel. The programs were
checked without a Mac, and nobody has started one there yet.

1. Take `kiwi6-<version>-beta-server-macos-apple-silicon.tar.gz`, or
   `kiwi6-<version>-beta-server-macos-intel.tar.gz` for an Intel processor. Each one fits its own processor only.
2. Check it, extract it with `tar` in the Terminal, not with a double click, and enter its folder:
   [the commands](../HOSTING.md#macos).
3. macOS marks what a browser downloads, and stops a program that Apple did not check, such as this one. Take
   the mark away, then start the server. `No such xattr` is a good answer: there was no mark.

   ```sh
   xattr -d com.apple.quarantine kiwi6-server
   ./kiwi6-server
   ```

- The first start writes the settings and the key of the server in the current folder. The invitation for
  your players is made as [on Linux](linux.md#host).
- The firewall of macOS asks once whether the program may accept connections. Allow it, and forward UDP
  port **30200** on your router.
- Ctrl+C and SIGTERM both stop it cleanly.
- Your players see everybody jump at the same time? [A server that never stops](smooth.md#macos) helps you.

Tell us the version of macOS, the processor, and whether a player on another computer could join. A
result on Apple silicon says nothing about Intel.
