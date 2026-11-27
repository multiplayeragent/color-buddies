# Color Buddies

Tap a crayon, tap the picture, watch it fill with colour. A multiplayer starter game from [Multiplayer Agent](https://multiplayeragent.com): 2D, co-op, 1–6 players, with animal buddies who help colour when you play alone.

![Color Buddies](poster.jpg)

## Who it is for

Children aged 2 to 5, on a phone or tablet, with a grown-up or a sibling on a second device (in the same room or far away). Nothing needs reading and nothing can go wrong: any colour anywhere is right.

## How it plays

A shared colouring book for ages 2 to 5: pick a crayon, tap any part of the picture and colour floods out from the finger. Fill it all and the picture comes alive, then a new one slides in. No reading needed and nothing to get wrong.

Everyone in the room colours the same picture and sees the others' fingers as little animals holding their crayons. When every part is coloured the picture wobbles, blinks and dances for a few seconds with confetti and a tune, then flies into the gallery strip and a fresh one slides in by itself. It never ends.

**Controls:** Tap or drag with one finger (several fingers work too); the mouse works too.

## Make it yours in the Game Builder

Open the [Game Builder](https://multiplayeragent.com), choose **Start from a starter game** and pick Color Buddies. It opens as version 1 in your studio, ready to play and publish. Then ask for changes, for example:

- Add a picture of a train with five carriages
- Add purple glitter as a crayon, my child's favourite
- Make the buddies dinosaurs instead of farm animals

## Run it yourself

1. Get a free publishable key (`pk_…`) at [multiplayeragent.com](https://multiplayeragent.com).
2. In `index.html`, put it in place of `pk_REPLACE_ME` in the `MP_CONNECT` block.
3. Open `index.html` in a browser. No build step and no server needed.

Without a key it still runs, offline with the animal buddies.

## How it is built

- One `index.html`. The comment at the top of the script maps the code and explains the multiplayer.
- **Pictures are data:** each one is a list of named regions (SVG path strings in a 1000×1000 page) in the `PICTURES` list, so adding a picture means adding an entry.
- **Bots:** Animal buddies colour slowly and leave the last parts to your child.
- **Live sync:** You see each other's fingers as animals, and every colour, at once.
- **Host-run rounds:** One player's browser keeps the page; if it leaves, the next takes over.
- **Collects nothing:** no names, no chat, no scores, no saves, no logins. Each player is an animal buddy.
- Sound is made in the browser (soft notes from one scale), with a mute button; colour names are spoken where the browser can.
- `?attract` runs it offline with buddies only. The preview video is recorded from it.

## License

MIT.
