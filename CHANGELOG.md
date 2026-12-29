# Changelog

Every release has an entry here and a page in [docs/releases](docs/releases). Versions
follow [Semantic Versioning](https://semver.org): the protocol stays compatible in both
directions within a major version, and new protocol features are optional additions.

## 0.1.3 Beta

This version corrects what you see of the other players in a fight.
[The page of this version](docs/releases/v0.1.3.md) says which file to take.

**In the game**

* The body of a player who is hit no longer twists. It plays the reaction of the game.
* The weapon of a player who aims while walking no longer hangs down for seconds.

## 0.1.2 Beta

You see more of what the other players do, their blows included. A host can change the version of a server without closing it: so far, we did that with simulated players inside.
[The page of this version](docs/releases/v0.1.2.md) says which file to take.

**In the game**

* The other players are shown closer to where they are, on foot and at the wheel.
* The other players move evenly, whatever the number of pictures a second of your game.
* A start, a stop, a turn, a jump, a gesture or a wound of another player no longer waits for the next turn of the server, once the server and both players have this version. One that is lost on the way to the server is told again at once.
* When the game or the line of a player stops for a moment, the others no longer see them trail behind for seconds after it.
* When your line is cut for a few seconds, the other players stay on your screen. They used to vanish, then to come back one by one.
* When the line of another player is cut for a few seconds, they stay where they were. They used to vanish for a moment, just as they came back.
* A player who walks or runs no longer trails behind their own place, and their legs keep up.
* A player who stops no longer runs on the spot, nor slides on their feet.
* A player who jumps is seen jumping, also from a standstill.
* A player who falls is seen on the ground, and getting up. They used to slide on their feet.
* A player whom you knock over, and who still stands in their own game, no longer stays on the ground for you.
* You see another player strike, once you both have this version: punches, kicks, blades and the butt of a gun. They used to stand still.
* A player who is hit by hand or by a bullet flinches, and can still walk and strike back.
* A player who climbs onto something, or over it, is seen climbing. They used to hop.
* A player who gets into a vehicle, or out of it, is seen doing it: they walk to the door, open it and sit down. They used to be in the seat at once.
* The car of another player no longer slips back for a moment as it comes near you, and it stops where its driver stops.
* When your game stops for an instant, as while a place loads, the car of another player is at its place again at once.
* When the line of a driver is cut for a moment, you see their vehicle slow down. It used to stop dead, then to jump.
* A player who dives is seen as deep as they are. They used to stay near the surface.
* A player who swims is seen at their place. They used to trail behind.
* A player who walks with their weapon raised is seen at their place, with the weapon up. They used to trail behind, and to lower it.
* A weapon that a player takes out no longer waits its turn before it goes in their hand, also right after another one.
* A player who walks crouched is seen crouched, at their place. They used to be seen upright, and behind it.
* A crouched player who reloads no longer stands up for the others.
* A player who reloads as they walk or run is seen going on. They used to stop for a second, and to fall behind.
* You see the hands of a player who reloads. They used to stay still.
* The head of a player who stands turns towards where they look, once the server and both of you have this version.
* A server can change its version while you play. You stay in the game and go on from your place.
* A player who arrives, or who changes character or clothes, is no longer seen half dressed or in the wrong clothes.
* Some shirts, hoodies and shoes no longer show holes, for you and for the others. They are worn in the cut that the game has for them.
* A player who lands after a jump or a fall no longer bounces or floats for the others.
* A hard punch, or a blow with the butt of a gun, no longer kills another player at once. They fall, and lose what such a blow takes.
* A player who is put down by a blow gets up with the health that is left to them. They could get up almost dead.
* When you die, the other players go on at their own pace. They used to go in slow motion, then to jump.
* A door of the map that a player pushes opens for the players near them too, once the server and both of you have this version. It used to stay shut for everybody else.
* When you get into a car beside another player, your radio looks for the song that they hear, at the same second. It does not find every song, and the next one can differ.
* When you leave a server, you are back where you were in the story of the game. You used to be back at your last save.
* On a server, the whole map is open before you start to play. It used to open a little later, and held the picture up.
* The first car near you no longer stops the picture for a moment.
* When too many players come to a server from your address, the game says so, once the server has this version too. It used to say that you had tried too often.
* The card of a server has its own words, and says how many files it sends you and how large they are.
* An update installs on a disk in exFAT or FAT32 too. On such a disk, an earlier version cannot install this one: extract it over the old files by hand, once.
* When a new version does not start, the game says that the one before comes back at the next start, and that there is nothing to do.
* A crouched player who aims stays low for the others, and their bullets go where they aim.
* Players who are near each other share a part of the people who walk by and of the cars that drive by, once the server and both of them have this version.
* A player on their knees gets up at the end of a gesture. They used to be on straight legs at once.
* When you come near a player who runs, they show at their place from the first picture.
* You see as many shots as another player on foot fires, once the server and both of you have this version: one for one, and the whole burst for a burst.
* The bullets of another player who stands go where they aim, once the server and both of you have this version.
* The others see your bullets go to what is under the cross of your screen, also when it is close to you.
* The bullets of another player who walks go where they aim, once the server and both of you have this version.
* A player who joins with a compatible client sees you set off sooner when you start to walk or run.
* Another player's car now stops where its driver stops it, without rolling past and coming back.
* A car that its driver leaves in the street stays there for everybody near it.
* Another player who turns on the spot while they aim points their weapon close to where they aim.
* Another player whom the server keeps alive after a hard hit no longer falls or vanishes for a moment on your screen.
* The weapon of another player stays up when they aim and stand up from a crouch.
* Players who fight are shown closer to where they are.
* A new version of kiwi6 can come in while you play, without closing the game. The first one to do so is the one after this one.
* The relay for a PS5 from 0.1.1 is no longer supplied. There is no kiwi6 client for the PS5 yet; we are working on one.

**For hosts**

* Type `update in 5` in the console of a server. It gets the new version ready while everybody plays, tells the players, then changes its program. The kiwi6 players keep their place.
* `update` gets the new version ready and says so, `update now` does not wait, and `update cancel` calls it off.
* The server manager does the same with a button: choose **With the players** for an update or a restart. Waiting for an empty server stays the usual choice.
* When the new version does not start, the one before comes back, with its databases and its players.
* A server that cannot keep the place of its players, on a full disk for example, says why and goes on with them.
* We changed a server from 0.1.1 to this version with 24 simulated players in it. All of them were back in less than two seconds.
* `quit` ends with the exit code 0 and `handover` with 6, so that a service can tell a stop from a change of program.
* A service of systemd that still runs a release from before 0.1.2 needs `Restart=always` in its unit before its first change with the players inside. Stop it with `systemctl stop` after that.
* The permissions `console.update` and `console.handover` let a role give these orders from the remote console.
* Your staff can type `/update in 5`, `/update now` and `/update cancel` in the chat, with the permissions that open these orders on the remote console.
* `require_proxy = true` no longer keeps the bridge of the same server out.
* The log says when players are turned away because too many come from one address, as behind a tunnel, and names the setting to raise.
* `status` says how long what a player does waits on your machine, and how many late ticks the machine itself caused. Only Linux tells the cause of a late tick.
* A new guide, [A server that never stops](docs/platforms/smooth.md), says what makes everybody jump at the same time, and what to change.
* The log says how a player left: `goodbye`, `cut` or `silent`.
* A blow that puts a player down takes 23 points at most with empty hands, and 70 with the butt of a gun. The variable `game.knockout`, set to `whole`, brings the count of before back.
* The check of the mods knows the libraries of the game by what they hold. One that was replaced is named in your log, and a game without mods has no unknown file any more.
* After an update of the game, set `unknown = "watch"` until your players have a version of kiwi6 that knows it. With `refuse`, nobody could come in.
* The comments of a new `server.toml` say in plain words what each line is for.
* The players of the bridge see the vehicles of the kiwi6 players closer to where they are. The line `guest_shows_in_vehicle_ms` of `gateway.toml` sets it.
* A new command, `kiwi6-server identifiers`, reads the keys of the players of a compatible client and gives the identifier of each one on your server. With it, the bans of a compatible server can come over.
* In a crowd, the players of a compatible client no longer see the others stop for seconds when their line is unsteady.
* Players who are near each other now share a part of what fills their streets. Set `shared_people` and `shared_traffic` of `[environment]` and `shared_parked` of `[cars]` to `false` to leave each player their own.
* When a full server restarts, every compatible client that comes back at once gets in. We tried it with 200 simulated players.

**For resources**

* `resourceRestarted` says that the scripts of a player start again while they stay. Show them there what they saw.
* The colour of a weapon now shows. `weapons.tints(weapon)` names those that a weapon takes, such as `gold`, `wasabi-gloss` or `camo-12`. Some weapons take none.
* A colour that a weapon does not take is refused in words, and `true` means that the colour is on the weapon.
* `raw` in `kiwi6:hit` is what the game counted, where `damage` is less.
* A resource hears the events of its own call before its next call. On a busy server, they could come after others that were waiting.
* After an update of the server, a resource takes back the vehicles that it made: `vehicleKept` names each one, `cars_kept` lists them and `car_keep` takes one.
* `car.radio_track()` gives the song that plays and its second. The variable `game.radio_titles`, set to `off`, leaves each game its own songs.
* A player runs 64 packs with client scripts, instead of 16. All the scripts of a server hold 512 MiB of memory at most in the game of a player: near that, the heaviest rests until there is room.
* `sdk/models.csv` says what each animal can do.
* An animal that rides on a vehicle keeps its place when it is told to follow somebody.
* `peds.at` gives the heading of a character or an animal that turns on the spot.
* `world.road` gives the way of the street beside a ramp and on a bridge too, and `sure` says when it is a guess.
* `doors.open` with a ratio such as `-0.5` opens the door on the same side for every player. It used to open away from each of them: if you chose the sign by eye, look at that door again.
* With `pair.play`, the hands of two players who give something come closer to each other. They used to pass side by side.
* `players.fly(id, true, {checked = true})` lets a resource answer for its own moderators: the role `staff.fly` is not asked.
* `status` says how many players came back after a change of program, and after how long.
* A player of the bridge whose game dies leaves with the reason `lost`, and no longer `left`.
* A part of `weapons.addPart` can be a real one of the game: `piece = "zoom-3x"` puts its scope, its magazine or the end of its barrel on the weapon, and `weapons.pieces(weapon)` names those that it takes. They change the look, not the shots.
* `peds.near` names the people of the shared streets too, whichever game walks them. Guards, soldiers and officers stay those of each game.
* When a player kills somebody of the shared streets, `ped_killed` of the server says it once, whichever game walked them.

**Not seen in the game yet**

These work in our tests without the game: a real server with simulated players, or a stand-in for the game. Nobody has
seen them in the game itself yet. [Tell us](docs/PLAYING.md#report-a-problem) how they go.

* On a line that is full, that gets slower all at once or that changes all the time, such as 4G or a busy Wi-Fi, the players near you no longer fall seconds behind, once the server and the players have this version.
* A player who strikes somebody turns to them.
* On a line that loses packets, a blow reaches the player it is for sooner, once the server and both of you have this version.
* When the line of a driver is cut, their vehicle stays where it is, for everybody. It used to vanish for some seconds. The driver has it again when they come back, unless somebody took it.
* A vehicle that is put away in a garage leaves the screen of the others at once, once the server and they have this version. It could stay there for minutes.
* A player who raises a weapon no longer walks off for a moment on the screens of the others.
* From the second time on, a weapon comes out in the hand of another player as they take it, once the server and both of you have this version.
* A crouched player who opens the pause menu or the map no longer stands up for the others.
* The mouth of a player near you moves while you hear them.
* When a player drinks, eats or works, you see in their hand the thing that they really hold, once the server and both of you have this version. Each game used to pick its own.
* You keep the vehicle you sit in when a server changes its version, even one that the server made.
* An animal that comes to a player, or attacks one, stops in front of them. It used to walk into them.
* The names of the players in a vehicle show while it goes slowly.
* You hear the siren of most police cars that another player drives. Only its lights came on.
* The picture freezes less while the resources of a server start.
* A busy script no longer makes your game wait.
* On a server that has a radio station of its own, the loading page stays until the picture moves again.
* On a computer that loads slowly, your first arrival on a server no longer fails. The loading picture stays until you are there.
* When your game puts you somewhere else than where a server sends you as you arrive, the server takes you there. It used to pull you back, again and again.
* When a page of a server closes, your keys go back to the game sooner, also on a busy computer.
* When a server turns you away as you come back by yourself, you have twelve seconds to read why.
* Two buttons of a pad, held together, can be your radio key. Choose them in the settings, under Voice.
* Discord can show that you play kiwi6, on which server and with how many players. A server that is in no public list is never named. The settings hide the server, or everything.
* When a program on your computer gives your keys to the game by itself, the talk key no longer opens the phone of the game, and writing in the chat sets nothing off.
* On a compatible server, you see the vehicles that it makes, also the parked ones, and you can drive them. They did not show.
* On a compatible server, you can move as soon as the loading page leaves.
* On a compatible server, you wear the look that a resource gives you. Your character used to stay as it was.
* The vehicle of a player who joins with a compatible client is shown closer to where they are, once the server and you have this version.
* When a compatible server turns you away while you load, the menu gives its reason.
* The menu lists your other mods again when your launcher has changed the name of its program.
* The report of a crash also says how much memory the game used, and how much your computer had left.
* When your line is cut for a moment, the other players move again as soon as it is back. They could stand still a little longer.
* When the game stops without a word while you are on a server, the next start keeps a short note of it on your computer. Nothing sends it.
* The report of a crash says when the game fell while it loaded its world.
* What the pages of a server show stays on your screen while that server changes its version.
* Players who come through the bridge from the Internet or a tunnel are no longer pulled back again and again when the server blocks teleports or speed.
* A player of the bridge is shown once their world is there, and no longer in the middle of the map while they load.
* A vehicle that a resource gives to a player of the bridge comes out on level room, in their sight. It used to fall from above, or to stand behind a wall.
* The marks of `marker.set` are low and seen through for the players of the bridge. They used to hide their screen.
* While a server starts, it no longer turns the players of the bridge away for good. Their game can try again by itself.
* The variable `game.recoil`, set to `off`, keeps the players who are hit from flinching.
* A moderator can watch a player in a plane, a helicopter or a boat too, with a resource that uses `players.observe`.
* `[[environment.calm]]` in `server.toml` makes a circle of the map with quieter streets, or empty ones: the square where your players meet, for example. `reload` applies it while they play.
* With `traffic` and `people` at 0, the streets are empty. The game used to put some vehicles and people there by itself.
* A moderator who watches a player, or flies the camera, hears who speaks around it. Nobody hears them, but on their radio channel.
* The log names a player whose clock makes no sense. The variable `anticheat.server_dates`, set to `1`, has the server give its own time to what they send.
* `car_break` breaks the tyres, the doors or the windows of a vehicle, and `car_mend` puts them right one at a time. `car_engine(id, false)` keeps an engine off.
* `car.lights({siren = 1})` also makes the siren sound. Only the lights came on.
* The variable `names.aboard_kmh` sets the speed up to which the names in a vehicle show: 40 km/h without it.
* `marker.set` without a `height` stays low, however wide the marker is.
* Large dogs sit, lie down and eat with `peds.act`.
* `calm.set`, `calm.clear` and `calm.list` make a calm circle like those of `server.toml`, take it away and list them while the server runs.
* A character that is told to drive ends what it did before, a fight for one.
* `input.game_hands(false)` also stops throwing a grenade, drawing or changing weapon, the guns of a plane and the radio of the vehicle.
* `input.down` and `input.pressed` also know `alt`, `ctrl`, `capslock`, `mouse3`, `mouse4` and `mouse5`.
* `anim.stop` also takes the can, the hammer or the cloth of a gesture out of the hand of the player. It could stay there.
* `skin.left_out()` names the clothes of a look that do not fit the body of the player, each with its reason, as soon as the game takes the look or refuses it.
* The order `dress` also changes the cut of a piece that is on already, with `packs`. It used to stay as it was.
* `ped.pose("hands_up")` also works in a vehicle, for its driver and for a passenger. It used to answer `in a car`.
* A vehicle of the order `create` that the game takes away comes out again. It could stay `absent` for good.
* The order `create` waits until a player who travels is there. It used to answer `busy`.
* With `car.lights({siren = n})`, a short call of the siren lasts as long as the script asks, and one that sounds can always be silenced.
* The order `dress` answers `ok` also when the vehicle of the player is put away at the same moment. It could end with `expired`.

## 0.1.1 Beta

First public version of kiwi6, in beta: it works, some things are still rough, and updates come often.
[Report a problem](docs/PLAYING.md#report-a-problem) says how to tell us what goes wrong, and
[the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) or [on Discord](https://discord.gg/hXETTSKKeq) is the place to ask and to
give your opinion.

It holds everything of 0.1.0, below, which served for the tests. What changed since:

* After a death, the view comes back as soon as the game shows its picture, instead of eight seconds later.
* The weapon that the story of the game gives no longer comes back into the wheel after a death.
* When a server takes the wanted stars away, the stars and the red zone leave the screen too, and the officers who were there leave the player alone.
* A motorcycle or a bicycle that a server parks stands on the ground, on its stand.
* A parked vehicle has the damage that the server knows. A wreck does not start until it is repaired, and one that is repaired with its driver at the wheel starts at once.
* A parked car that nobody drove has the same paint, wheels and plate for every player, on a slow line too.
* A boat or a helicopter is no longer given a plate that it cannot show.
* Changing the station of a car radio no longer stops the picture, for a passenger or from a resource.
* Putting a car away, leaving a car park or walking around parked cars no longer stops the picture while a plate is read.
* The menu brings a player back to a server that announced two long absences in a row.
* A chat command that a server does not know is answered in the language of the player.
* Pressing Escape twice, or holding it down, no longer closes a question of the menu without an answer, nor the first nickname screen. One press goes back one step.
* In a small window or with large letters, the words of the menu stay inside their buttons, in every language.
* With the largest letters, the two answers to a question of the menu are in sight as soon as it opens.
* When a launcher sorts the archive and puts a file of the mod in a folder of plugins, the mod takes it back at its start.
* A launcher that loads the files of the mod by itself no longer makes the game run them twice.
* The servers hold the list of servers between them. The menu asks a few first servers, then every server that they name, and marks as not verified one that has not answered this computer yet. No site keeps the list, and one server that runs is enough to give it.
* A server behind a tunnel is in the list, and holds it for the others, without sending anything: the address of its machine stays unknown. A listed server that does not say whether a tunnel hides it only answers until it knows.
* The logo of a server shows once the server answered the menu, with no directory in between.
* A player of a compatible client reads the address of the last release in the message that invites to install kiwi6.
* What a player of a compatible client writes with `say` comes once to the others, where it came twice in the same line.
* The menu and the guides also give the Discord of the community.
* A picture of the game that you join to a request for help still goes when the game is minimised right after.
* Joining a server with a page for the phone of the game holds the picture up for less time.
* The automatic update also works for a player who is alone in the story of the game, where each save of the game held it back.
* A thing dragged on a slow page of a server falls where it was let go, whatever the player clicked since.
* A server can ask its players to keep the last fifteen seconds before each of their deaths, as small pictures on their own computer. It is off until the server turns on `[moments]` and the player agrees, once for each server. Nothing leaves the computer until the player has seen the pictures and sends them.
* `hud.map()`, `hud_map` and `hud.hide("map")` put the small map of the game away and bring it back.
* `screen.fade` hides the world and leaves the chat, the pages and the menu above the black.
* A car tuned with `car.tune` stays tuned after a trip, a pause or a long picture, until its driver leaves the wheel.
* `power` in `car.tune` and `car_tune` gives what it says: with 1.2 the engine pulls 20 percent harder, where it pulled more than twice as hard, and the car is its own again afterwards.
* `car.health()` and `health` of `entities.get` say the real state of a vehicle, from 0 to 1 for the player and from 2 to 1000 for the server.
* `kiwi.parked` takes a last option that sets the vehicle on the ground, whatever the height of its wheels.
* A car that a resource puts near a player stands on the road at once, instead of five seconds later.
* A resource that takes a vehicle away is told that it is gone, where it could hear that there was none.
* A thing of the street that breaks under a car is told once, at its own place.
* `world.road()` under a bridge names the street below, and not the one on the bridge.
* `sound.volume` brings a sound that plays to another volume without a step, and `sound.play` takes `start`, in seconds: whoever arrives late hears what the others hear.
* An `.mp3` that loops has half of its silence left between two turns, about 25 ms. A `.wav` has none: take one for music that loops.
* `car.next_radio` no longer skips a station when the radio went away and came back while the resource slept.
* `light.set` and `light.clear` say why they refuse.
* A character that a resource makes with `falls = true` is hurt by a fall, and `pedFell` tells from how high.
* The guide has a fitting room to copy: a body that one player alone sees, with a view that goes around it.
* The report of a game that stopped says how many players were around, and the script guide has an example that counts the stops by it.
* `print` and `log` of a client pack write in `scripts.log`, next to `host.log`. What failed in a pack is there too, on every server.
* A resource uses nearly all of the memory it may have, where its calls could fail from half of it on. The log of the server names one that keeps 80 percent of it, with the setting to raise.
* A call into a resource may take 100 ms, instead of 50. A server that already has a `server.toml` keeps the time written there.
* The protection of a server knows the fastest models of the game: one of them driven flat out raises no alarm.
* A player who wakes up elsewhere after a death is not counted as teleported, nor one whom the server sends somewhere.
* With the life kept by the server, a player who stands still loses life as any other, and a heal does not forget the hits around it.
* `players.revive` puts a player back on his feet under a ceiling of life too, and a first place of arrival that fails can be asked for once more.
* A server that sets `max_health` no longer asks a game for more life than that, then takes it back.
* The server keeps the model of a parked vehicle, whatever a game says of it.
* `players.client(id)` names the build of a player who comes through the bridge.
* The web console checks a restart, a backup or an update before the server stops for it. When the rest would be refused, the server stays up, and the page names the file and the line to correct.
* A web console that is cut off while it saves settings opens again, on the former settings or the new ones, never on some of both.
* What you write by hand in `server.toml` and `gateway.toml` stays when the web console saves. When a line of yours stops the server, the page names it.
* A server whose files cannot be read is named in the web console, with the file and the reason. The other servers open as usual.
* The web console has a choice for a server behind a tunnel. It asks for the address of the tunnel, and the server never shows the one of your machine.
* A backup of the web console never leaves out data without a word: when a line of yours keeps some outside the folder of the server, the page names that line.
* The web console says what a field lacks in the language of the page, not in the one of the browser.
* A backup that was cut off before its end no longer hides the others in the web console. It is shown as incomplete, can be deleted there, and is never restored.
* The server gives a copy of its database its name once the copy is whole. One that a full disk or a power cut left unfinished never replaces a damaged database: the newest whole copy does. A full disk at the hour of the copy no longer keeps the server from starting.
* The same backup can be restored as many times as you want. Each time makes a separate copy, and the page says where. When the server refuses the settings of a copy, the page names the line to correct.
* When a server holds more than a backup takes, the web console names the folder, the file or the path to look at.
* The web console says every refusal in words. No internal code is left on its page.
* Changing the language of the web console keeps the chosen server, the open tab and what you are writing.
* Behind a tunnel, all the players of a full server can come back at once when the tunnel starts again.
* The script guide says that `car_props` can name a window that the car does not have.
* The bridge opens no port on the other addresses of a machine whose server only listens to itself.
* The guide of the web console says how to go back to the release before.

## 0.1.0 Beta

The version of the tests, with no download of its own. Its content is in every later one.

* The client, with the menu on F8, the characters, the vehicles and the pages of a server
  over the game.
* The menu and the pages of the servers drawn at the real points of a screen that Windows enlarges.
* A menu, words over the game and answers of the server in 17 languages. The player comes back by itself
  after a restart of the server or a long cut.
* For the resources, with the players: names given by the server, choices by looking, vests, players
  carried, led or seated, a life given back, a wanted level, gestures, walks, a seat to sit on, gestures
  for a house, a gesture of two players, 1,532 objects for a hand, the shape of the body, whole looks kept
  and put back on.
* For the resources, with the world: doors and their keys, objects for everybody or for a few, houses
  furnished otherwise, characters and animals for one player or for everybody, lights, fireworks, what
  breaks in the town, the counters and the robberies of the shops, the camera, photos that players share,
  sounds, the point of the player on their map.
* For the resources, with the vehicles: locks, tanks, seats, sirens, the horn, indicators, a searchlight,
  paint, tuning, vehicles that wait in the street, repairs from outside, one radio for all who sit in one
  and stations of your own.
* For the resources, with the weapons: what a player may hold, rounds counted and added, parts of your own,
  and the weapons of the others on their back and at their belt.
* For the resources, on the screen: pages that a controller steers too, a page and icons on the phone of
  the character, choices on the buttons of the game, objectives, looks over the picture, a picture taken to
  black, and one that a player joins to a request for help.
* The server for Windows x64, and for Linux x64 with glibc 2.28 or later. Those for Linux arm64 and for macOS
  are to try: the first ran under emulation only, and nobody has started either on such a computer yet.
* Twelve gameplay systems with every server: Homes, Fleet, Arena, Hits, Coop, Estate, Atelier,
  Bank, Money, Welcome, Moderation and Anticheat. Four examples to copy: counters, a page on the phone, a
  home screen for it, and a radio station.
* Resources in Luau with storage, client packs and pages, accounts, hour, weather, streets
  and police set by the server.
* Moderation, checks of what each game reports, one table that says what the server accepts, rules on the
  mods of the players, a server that may decide who gets up after a death, a ban that holds a PC once its
  player agreed to be known again, kinds of network that a server keeps out, words of the team for whoever is
  turned away.
* Local and remote console, a server manager in English and French, metrics, backups, a warning about a
  damaged database.
* Signed listings with the logo of the server, and lists that servers pass on to each other.
* The compatibility bridge, on the port of the server. The voices of a call, a group and a radio channel
  cross it, with the clothes, the lights and the siren of a vehicle. It turns no build of the other client
  away. Seen in the game in both directions, with build 198. The voice and the newer builds ran outside the
  game only.
* Account linking with `/link`, and an optional community sign in, new and tested only against a
  simulated provider.
* The player mod works on Windows. On Linux it is to try, through Proton or Wine; on macOS nobody has
  tried it; for a PS5, a relay for a computer beside the console was tried with simulated consoles only.
  Each has its archive, and [its page](docs/platforms/README.md) says where it stands.
* The programs and their guides. The source code will be published later.
* Automatic update, on from this version: the client installs new versions by itself, and so does a server
  each time it starts. The server manager installs them at the hour that you choose, once a server is empty.
  Every version is signed, the previous one is kept, and a mirror takes over when the site of the releases
  does not answer.
