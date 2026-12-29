# Gut Run

A multiplayer 3D party game inside a groom who ate bad biryani on his wedding day. It runs in the browser on Windows, Mac, Android and iPhone.

**Play:** https://lootweed.github.io/gut-run/

## Save the Groom (main mode)

You are the food inside him. Fix 8 rooms of his body in 6 minutes, before the ceremony. But some of you are rotten.

| Players | Rotten |
|---|---|
| 4 to 5 | 1: Rotten Chicken |
| 6 to 7 | 2: plus Bad Egg |
| 8 to 10 | 3: plus Old Onion |

- **Good food wins** by fixing all 8 rooms or voting out every rotten food.
- **Rotten food wins** if time runs out or only one good food is left.
- Friends join with a 4-letter room code. Bots fill the empty places.

The map: Mouth, Food pipe, Stomach, Liver, Heart, Small intestine, Colon and Back door, joined by 13 corridors. Each room has its own job.

On phones, play sideways: joystick on the left, buttons on the right. Controls: move, **Action** (E), **Shove** (R), and **Power** (Q) for special roles.

## Race (second mode)

First food out wins. 1 to 4 players on one laptop, or up to 10 in a room.

"Real burp" in Race uses the microphone to measure loudness. The sound is never recorded or sent.

Everything is in `index.html`. Music is in `audio/` and character images are in `characters/`.

Built with [three.js](https://threejs.org) and [PeerJS](https://peerjs.com).
