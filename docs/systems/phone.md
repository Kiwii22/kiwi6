# Phone

An example rather than a system: a page of your own on the phone that the character holds. The
players write to each other there, and send the photos they take with its camera.

The page needs the page view of the client on Windows. Everywhere else, the player keeps the phone of the
game, sees who wrote and cannot answer.

## Switch it on

Copy this folder into `resources/`, beside `server.toml`, then type `resource ensure phone` in the
console. The photos need a server that [keeps them](../server/PHOTOS.md). Without that, the
messages work alone. One resource has the phone at a time: choose between this one and
[phone-home](phone-home.md), or change that one to a single icon.

## Use it

| Keys | What they do |
|---|---|
| The up arrow, on the keyboard or on the controller | Takes the phone out. |
| The arrows, then Enter or A | Move from one line to the next, then choose. |
| Escape or B | Goes back, and puts the phone away from the first screen. |

## How it is made

| File | What it does |
|---|---|
| `server.luau` | Says who is there. Names who writes, takes 240 characters at most, five messages at once and then one a second. Shares a photo with the person it is for, and nobody else. |
| `client.luau` | Asks for the phone with `phone.page`, opens the camera, and keeps a photo only after a press of the player. |
| `ui/phone.html`, `phone.css`, `phone.js` | The page on the phone. It measures 512 by 1024. |
| `ui/index.html` | The ordinary page: a line with the name and the text when a message comes while the phone is away. |

[The phone in the hand](../CLIENT-API.md#the-phone-in-the-hand) lists the functions, what the
keys do in such a page and what it cannot open.

## What it stores

Nothing of its own: the messages last as long as the page. The photos that a player sends stay on the
server, as its settings say.
