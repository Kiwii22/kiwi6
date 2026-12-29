# Playing

![The list of servers in the kiwi6 menu, with the search and the filters, the button Join, and Find by address](assets/first-join.png)

kiwi6 is not installed yet? Start with [Installing](INSTALL.md).

## Open the menu

**F8** opens and closes the menu over the game. While it is open, the keyboard, the mouse and the
controller belong to the menu. The key never reaches the game. If you need F8 for something else, choose
another key in **Settings**, then **Keys**: F1 to F12, Insert, Pause or Scroll Lock. **Escape** goes back
one step for each press: out of a question, of a page, then of the menu.

The first time, choose the nickname that the other players will see. There is no account to
create and no password.

If you played with another multiplayer client on this computer, the menu asks once:
**Keep your character?** With **Keep**, you are the same player on the servers where you
played with it, with your character, your money and your vehicles. With **Start fresh**, you
are a new one. The settings let you change your mind.

![The home page of the kiwi6 menu: the last server played, the featured servers, the favourites and the profile of the player](images/menu-home.png)

## Find a server

![The list of servers in the kiwi6 menu: search, filters by style, language and tags, and the card of the selected server with its Join button](images/menu-server-list.png)

| I want to | In the menu |
|---|---|
| Go back where I played last | The **Home** tab starts with it |
| Search | The search field, or the keys **/** and **F3** |
| Narrow the list | Free roam or story, styles, language, tags, open slots, featured |
| Sort it | Recommended, players, name or queue, or a click on the title of a column |
| Read more before I join | Select the server: description, players, queue, styles, files, address and fingerprint |
| Keep a server | The star. Your favourites are in the **Favorites** tab, up to 500 |
| See where I played | The **History** tab keeps the last 30 servers |
| Go straight to a server of the list | **Find by address**, with its address or its link |
| Add a server that is not in the list | **Find by address**, with its link, [see below](#add-a-server-yourself) |

kiwi6 servers come first in the recommended order. A server reached through the
compatibility bridge carries its own mark: some features are not available there. A shield beside a
name, **Protected**, means that the server declares that it decides the health, the moves, the weapons
and the hits itself. No directory checks that word. When a search finds nothing, the menu offers to
add the server by its address.

The servers hold the list between them. The menu asks a few first servers, those where you played and
your favourites, then every server that they name. One that has not answered your computer yet is marked
**Not verified**: its name and its number of players are only what it says. The mark goes once it answers,
and its logo comes.

| Favorites | History |
|---|---|
| ![The Favorites tab of the kiwi6 menu, with the servers that the player kept](images/menu-favorites.png) | ![The History tab of the kiwi6 menu, with the last servers played](images/menu-history.png) |

### Add a server yourself

The team of a server can give you a link like this one:

```text
kiwi6://join/play.example.org:30200?fp=<fingerprint>
```

Choose **Find by address** and paste it: the card of the server opens. A server that is not in
the list goes to your favourites, so you paste its link once. The fingerprint makes sure that
you reach that very server and no other. An address alone, without a fingerprint, works for a
server that publishes its card. For any other, ask its team for the link.

A text file does the same for several servers at once. Name it `servers.txt` and put it beside
the files of kiwi6 in the mods folder, with one link and one name per line, 64 at most:

```text
kiwi6://join/play.example.org:30200?fp=<fingerprint> The name of the server
```

These servers are in your list at the next start of the game.

## Join

Choose **Join**, look at the server, your nickname and your microphone, then confirm. The
menu connects, downloads the files of the server, checks each one, and starts. The next
visit only downloads what changed.

![The end of the review before joining a server: the microphone, the way to talk, the talk key and the microphone test](images/menu-join-voice-check.png)

One page covers the wait, from there to the world of the server. It shows the step under way,
the seconds that passed and the share of the files already there. Escape cancels.

One click is enough. When your game is not ready, the menu waits for it, two minutes at most,
and says why: the world is loading, the game is saving, your character is down. If you have
something to do, such as closing the pause menu or loading your story, a small notice says
what and leaves you the keys of the game.

When something stops you, the menu says what: kiwi6 needs an update, the server does not accept
one of your mods or your name, its files did not pass their check, you are banned, or the server
only takes the players of its list. For that list, ask the team of the server: they decide who
joins. What the team wrote stands below, under **Message from the server**, and a ban says when it
ends. The settings can hide these messages. **Try again** shows when it can help.

Some servers ask to know your PC again, so that a banned player does not come back with another key.
The menu then asks you before anything is read: **This server wants to recognize your PC**. With
**Accept**, the numbers of a few components are turned into prints on your computer, and the prints
alone leave it. With **Refuse**, you come in like the others, unless the owner of that server chose
otherwise. The settings list these servers, and take your agreement back.

Some servers ask to **Keep the last seconds before your deaths**, to settle a death that is disputed. With
**Accept**, your computer keeps the last 15 seconds before each one as small pictures, encrypted for your
account, for 7 days at most. The menu, the pages of the server and what you type are never in them. Nothing
leaves by itself: when the team asks for a death, you see who asks, why and the pictures, then choose **Send**
or **Do not send**. Refusing, then or now, does not disconnect you. In the settings, **Seconds before a death**
shows what is kept, with a switch for each server and a button that erases.

A full server keeps a queue. The menu, and a small notice over your game, say your place in it, such
as "you are number 2 of 5", for as long as it takes. You can change your settings meanwhile. To leave
the queue, open the menu with **F8** and cancel. When a server needs longer to let you in, the page
shows its own words.

When the network drops, a line over the game says so after 3 seconds. If it comes back within a
minute, you are where you were.

After that, and when the server itself stops or restarts, kiwi6 brings you back by itself: a line
over the game says when it tries again, after 5, 10, 20 and 30 seconds, then every 30 seconds, for
10 minutes. In the menu, **Try now** does not wait and **Stop** gives it up; **Join again** stays
there. It never brings you back after you left, were kicked or banned, or once the server refuses you.

To leave, use **Disconnect** in the menu or type `/disconnect` in the chat. Closing the game leaves
the server too: the other players see you go at once.

![The kiwi6 menu during a session: a bar names the server and offers to disconnect](images/menu-session-bar.png)

## Chat and commands

**T** opens the chat, Enter sends, Escape closes it. A message holds 240 bytes, about 240
plain letters. A line that starts with a slash is a command: the other players never see it.

The server answers your commands in the language of your menu, one that it does not know too.

What a server offers depends on its owner. These systems come with every kiwi6 server, and
the owner decides which ones run:

| You want to | Type |
|---|---|
| See your vehicles, take one out, put it away | `/garage`, `/car <name>`, `/park` |
| Save your look, then put it back | `/look save`, `/look back` |
| See and take back your weapons | `/arms` |
| Go into a house or out of it, lock it, share a key | `/enter <house>`, `/house lock <house>`, `/house key <house> <player>` |
| Use the buildings you hold | `/estate use <house>`, `/estate locate <house>`, `/estate share <house> <player>` |
| Fight in the arena | `/arena join`, `/equip <weapon>`, `/arena leave` |
| Play a route for two | `/coop invite <player>`, `/coop accept`, `/coop status` |
| Try outfits and keep up to 8 of them | `/atelier fitting`, `/atelier save 1`, `/atelier load 1` |
| Read your balance, give money | `/balance`, `/wallet`, `/give <player> <amount>` |
| See who is there | `/players` |
| Show your own name and key, for the staff | `/whoami` |
| Keep one character with two clients or two computers | `/link` on the first one, then `/link <code>` on the other |
| Write to one player, where the server allows it | `/msg <player> <text>` |
| Leave a report for the team, where the server allows it | `/bug <text>` |

`<player>` is the number that the server gives to a player. You read it beside their name,
above their head. The details of each system are in
[The systems](SYSTEMS-GAMEPLAY.md#gameplay-systems).

## The screen

Above the head of each player nearby you read their name, their number and their health. A mark
says that they talk. A server may write another name there, the one of their character for example,
or leave it out.

A small panel shows the mode, the players nearby and your health. You choose what stays on
screen:

```text
/k6hud panel off
/k6hud hint off
/k6hud voice on
/k6hud off
```

The names are `panel`, `health`, `network`, `hint`, `voice`, `weapon` and `notifications`.
Without a name, everything goes or comes back. Your choice is kept for the next time. What the
server hides stays hidden. The settings of the menu can hide the panel too.

Two more choices are in a text file, `%LOCALAPPDATA%\KIWI6\hud.ini`. kiwi6 reads it when the
game starts. Add the lines you want at its end, or create the file:

```ini
[screen]
calm = 1

[sound]
volume = 60
```

With `calm = 1`, no server puts a look over your picture, such as the one of a character who is
drunk. Turning off the animation effects of Windows does the same. `volume`, from 0 to 100, is
for the sounds that the servers play.

## In the game

What you find there depends on the server.

* **Choose by looking.** Where a server has something to offer, a label stands by the player, the
  vehicle or the thing that you look at, with its key: **E**, or the right arrow of a controller. When
  there are several, the wheel of the mouse or the left arrow goes to the next one.
* **The phone.** The up arrow takes out the phone of your character. A server may show a page of its own
  on it, or add an icon beside those of the game: the arrows, Enter and the mouse use it, and Escape puts
  it away. You still walk and drive with the phone in the hand. Hold the right button of the mouse to look
  around.
* **The radio.** All who sit in a vehicle hear the station of its driver, who switches it off and on for
  everybody. A passenger can switch it off for themselves alone. A server may add stations of its own.
* **Weapons.** The others see what your character carries: the long weapons on the back, the pistol at
  the belt. Some servers offer parts for them, such as a lamp or a colour: they change the look, not the
  shots.
* **Animals.** A server may give you a dog that follows you, sits or barks. It lives in your game alone,
  unless the server shares it with everybody.
* **A vest.** When a server gives you one, its points take the bullets, the blows and the explosions
  before your health, except on the head.
* **Repairs.** Some servers let you repair the vehicle beside you, or put it back on its wheels, with
  nobody at the wheel. Others keep that for their garages. A wreck does not start before it is repaired.

## Voice

Voice works between simulated players. It is [in progress](SYSTEMS.md#in-progress) until
people have confirmed it in real sessions.

In **Settings**, then **Voice**:

1. The **Microphone** is on at your first start, with **Push to talk** on the **N** key: hold N
   to talk. A line on the screen reminds you for the first seconds on a server with voice, or
   says that no microphone was found. Turn the microphone off here if you do not want to be
   heard.
2. Choose another **Talk key**, on the keyboard or on the mouse, or **Always on**, which only
   sends while you speak.
3. Use **Test the microphone** and speak: the bar moves when the game hears you, and you hear
   yourself. The test stays on your computer.
4. On a server that gives you a radio channel, hold the **Radio key** to talk on it: **Caps Lock**, until
   you choose another key, a button of the controller, or two of its buttons held together. The players beside
   you hear you too. Without a channel, this key does nothing.

![The voice settings of the kiwi6 menu: the microphone switch, the way to talk, the talk key and the microphone test](images/menu-voice.png)

While your voice leaves, `MIC` stands on the screen, or `RADIO` on your channel, with a short sound when
it opens and when it closes. The names under it are the players who talk. When you hold a key and your
microphone gives nothing, a line says so, once.

kiwi6 uses the default microphone and the default speakers of your system. Who hears you
depends on the server: the players nearby, a radio channel, a team or a call.

## Your profile

Your nickname, language, appearance, favourites and keys stay on your computer. Your key is
your identity: your garage, your house or your role on a server belong to it.

* The team of a server reads the public half of your key when you join, or when its allow
  list turns you away. The settings show it as **Player ID**, with a button that copies it: a team may
  ask for it to put you on its list or in its staff. Nobody can play as you with it.
* To move to another computer, leave the server, then choose **Export KIWI6 account**. You
  get two files, an encrypted backup (`.k6backup`) and its key (`.k6key`). Keep them in two
  separate private places: together they open your account. On the other computer, choose
  **Import KIWI6 account** before you pick a nickname. An import never replaces an identity
  that is already there.
* Two servers that see the same key know that it is the same player.

## Language, comfort and controller

The menu, the words that kiwi6 writes over the game and the answers of a server speak 17 languages: English,
Français, Bahasa Indonesia, Deutsch, Español, Italiano, Nederlands, Polski, Português (Brasil), Türkçe,
Русский, العربية, ไทย, 日本語, 한국어, 简体中文 and 繁體中文. Choose yours in **Settings**. A launcher can set the first
language with the environment variable `KIWI6_LOCALE`, for example `de` or `pt-BR`. The language saved in
your profile wins.

English and French are sure. The fifteen others were not read yet by people who speak them: a sentence may
sound odd there, or say less than it should. When in doubt, read the same line in English.

The settings also offer day and night themes, high contrast, opaque panels, reduced motion,
colour palettes for colour blindness, an interface from 80 % to 150 % and a text size from 90 %
to 200 %. A preview shows each choice at once. If your system uses a contrast theme, the menu
follows it.

![The settings of the kiwi6 menu: the language, the theme, the sizes of the interface and of the text, the colour palette and the high contrast, with a preview](images/menu-settings.png)

| Arabic, from right to left | German | Day theme |
|---|---|---|
| ![The list of servers of the kiwi6 menu in Arabic, laid out from right to left](images/menu-arabic.png) | ![The home page of the kiwi6 menu in German](images/menu-german.png) | ![The list of servers of the kiwi6 menu with the day theme](images/menu-day-theme.png) |

The whole menu works with a controller and with the keyboard alone:

| You want to | Keyboard | Controller |
|---|---|---|
| Move | The arrows, Page Up, Page Down, Home and End | The stick or the pad |
| Join or confirm | Enter | A |
| Go back | Escape | B |
| Read the details of a server | Space | X |
| Keep a server in your favourites | F | Y |
| Search | / or F3 | |
| Change tab | Tab, then Enter | LB and RB |

## What Discord shows

When Discord is open on the same computer, your profile there shows that you play kiwi6, since when, and on
which server, with how many players. It also has two links to the community. A server that is not in the public
list is never named: your friends only read **On a private server**. Your nickname and the address of the server
are never there. In **Settings**, then **Discord**, you hide the name of the server, or everything, at once.

## Your own mods

Put each kiwi6 mod in a folder of its own in `%LOCALAPPDATA%\KIWI6\mods`, with a
`kiwi6-mod.json` file that gives its id, its version and its file. The settings show the
list. A mod starts only on the servers that accept it. The card of a server says whether it accepts mods.
On Linux or on a Mac, that folder is the one inside your Wine or Proton prefix.

When you join, a server learns which mods you have, and which other files your game has loaded when
neither Windows, the game nor a known program brought them: their names, their versions and their
digests. It is never told a folder, nor the programs of your computer. The settings show all of it.

A server may keep a mod off while you play there, or refuse you if its owner chose to. The menu then
names the file: close the game, remove it or close the program that adds it, and join again. It is no
ban. After you join, the menu names the mods that stay off, those that still run and those that could
not start. kiwi6 cannot turn off a mod that something else started: restart the game without it.

## If you need help

* **Help**, the book at the top of the menu, answers the usual questions.
* If the game closed by accident, the menu says so at the next start. **Copy the report** takes
  the short report that kiwi6 kept on your computer. It says how many players were around you, never who.
  kiwi6 sends nothing by itself.
* Money, a ban, another player: these belong to the team of the server. Ask it.
* For kiwi6 itself, ask in [the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) or [on Discord](https://discord.gg/hXETTSKKeq).
  The two buttons of the community, at the top of the menu, open them in your browser.
* A server may offer to join a picture of the game to a request for help. You take it, look at
  it, then decide whether it leaves:
  [how it works](SYSTEMS-SERVER.md#pictures-for-a-request-for-help).

## Report a problem

kiwi6 is in beta, and a clear report helps a lot.

1. In the menu, open **Help**, then **Report a problem**, and copy the text. It holds technical details
   only: no name, no server, no key.
2. Post it in one of these places:
   * [the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) or [on Discord](https://discord.gg/hXETTSKKeq), where you can also ask
     for help. The two buttons of the community beside the report open them;
   * [the page of the problems](https://github.com/Kiwii22/kiwi6/issues), where a problem stays until it is solved. Somebody may have
     written yours already: add your word there. If not, start a new one. A free account of that site is enough.
3. Paste the text, then say what you did, what you expected and what you saw. A picture helps.

Hosts report the problems of a server in the same places, with its version and the lines of its log.
Something that could be used against players or servers takes [another way](../SECURITY.md).
