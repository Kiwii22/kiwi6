# Atelier

The fitting room of a server. Players see pictures, characters, styles, outfits, rims and paints
before anything is worn or fitted, and keep eight outfits each. The catalogue stays on the server:
a client sends a name from that list, never an identifier, a price or the number of another player.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure atelier` in the
console.

## Set it

Two things at the top of `server.luau` say what is offered, and to whom:

- `options` holds the offers by name. An offer is a picture, a character, a style, an outfit with
  its pieces, one piece to wear, an object or a vehicle part. The identifiers come from the tables of
  the `sdk` folder. `catalog` names the offers that a player may save.
- `allowed(player, name)` answers whether this player may see an offer. It runs at each preview,
  save, return and selection. Put the rule of your server there: a role, a licence, a purchase.

## Commands

Players type these in the chat. No permission is needed: `allowed` decides.

| Command | What it does |
|---|---|
| `/atelier <name>` | Shows an offer. The list that comes with the system has `picture`, `fitting`, `style`, `outfit`, `summer` and `bench` on foot, `wheel` and `paint` for the driver of a vehicle. |
| `/atelier hat`, `/atelier offer` | Shows one piece, or one vehicle part, with the command that puts it on. |
| `/atelier select` | Takes the character of the outfit on show. |
| `/atelier save <1 to 8>` | Keeps the outfit on show. |
| `/atelier load <1 to 8>`, `delete` | Shows a kept outfit again, or forgets it. |
| `/atelier home` | Shows the home marker of the player. |
| `/atelier clear` | Ends the preview. |

## What it stores

In its own database, `atelier_looks`: for each player and each instance of the world, the name of
the offer in each of the eight places. An offer that you take off the list is no longer given back.
