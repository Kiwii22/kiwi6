# Security

## Reporting a problem

Something that could be used against players or servers must not be described
in public.

1. Write to the team in [the kiwi6 community on Fluxer](https://fluxer.gg/uW83V4H6) or
   [on Discord](https://discord.gg/hXETTSKKeq).
   Say only that you found a security problem, in which part (client, bridge,
   server, server manager) and in which version. Write no detail
   and no step where everybody reads.
2. Send the rest in a private message to the team: what is affected and the
   steps that show the problem.

You can also open [an issue](https://github.com/Kiwii22/kiwi6/issues) that says no more than the first
step. You are then given a private way to send the rest.

Please give a reasonable time for a fix before you talk about it in public.
Any other problem goes [the usual way](docs/PLAYING.md#report-a-problem).

## Supported versions

Fixes go into the latest release. Because versions are compatible both ways,
updating the client or the server alone is always possible.

## Scope

In scope: kiwi6 itself, with the packages of its release page.
Out of scope: servers run by other people, their resources, and the game.

## What kiwi6 keeps private

* A server learns a player's public key, display name and address; it never
  receives a password.
* It also learns which mods the player has, and the names, versions and
  digests of the other files that programs add to the game. It never learns
  a folder, nor the programs of the computer.
* A server may ask to know a computer again, for its bans. The menu asks the
  player first. Only prints leave the computer, made for that server alone,
  and the player takes the agreement back in the settings.
* A server may ask its players to keep the last seconds before each of their
  deaths. The pictures stay on the computer of the player who agreed,
  encrypted for their account, for seven days at most. The server receives
  those of one death, and only when the player sends them.
* The client log holds no chat, no coordinates and no identity.
* Keys stay in the files of the player and of the server. Keep the `data/`
  folder of a server and the release key of a publisher private.
