# Big Weird Dig

Drive a bulldozer underground and dig up the weirdest stuff ever buried.

Play: https://jwildfire.github.io/big-weird-dig/

Made by Jeremy. Part of the [GameOn arcade](https://jwildfire.github.io/gameon/).

## How to play

- You drive a chunky yellow **bulldozer** down through the ground. Wherever you drive, you carve a tunnel.
- Each level hides a few **weird things** in the dirt: a rubber duck, a giant sock, a toaster, a tiny UFO... Their shapes show faintly, and they **glow** when you get close. Dig to one and it pops out with a TA-DA!
- Find them all to clear the level. Everything you find goes in the **Weird Museum** (30 things in all), saved on your device.
- **Fuel** runs down as you drive, faster in hard dirt. Red **fuel cans** are buried too. Run out and you try the level again, but you keep your finds.
- **Boulders** fall if you dig out the dirt under them. They wobble first, so get out of the way! You can push one sideways into a tunnel, or drop one on a mole for a BONK.
- **Moles** in miner hats wander their tunnels. If one bumps you, it costs a little fuel. Push it back with the **blade**. From level 5, sneaky moles dig their own tunnels.
- 8 levels, each one deeper and harder to dig. Up to 3 stars a level for fuel left over.

### Controls

| | Keyboard | Touch |
|---|---|---|
| Drive and dig | arrows or WASD | the arrow pad, or hold and slide on the dirt |
| Blade push | Space | PUSH |
| Pause | `P` or Esc | the pause button |
| Restart the level | `R` | pause, then Restart level |

Enter or Space presses the main button on each screen.

## Notes for builders

- Plain HTML and JavaScript, no build step, no libraries, no image files, nothing loaded from the internet. Open `index.html` to play.
- `engine.js` is the whole underground world: digging, boulders, moles, fuel and finds, stepped 60 times a second. It has no drawing, sound or clock, so the same code runs in the game and in the level checker. Each level is made from a fixed seed, so it's the same every time.
- `bot.js` is a robot driver that plays a level through the engine. The title screen uses it to dig behind the menu.
- `node tools/check.mjs` lets the robot play every level with 12 different mole moods, and fails if any run doesn't clear its level. Run it again whenever you change a level.
- `art.js` draws every picture with canvas shapes.
- `game.js` handles the screens, controls, sound (WebAudio) and saves.
- Saves are in `localStorage` under `gameon.big-weird-dig.`: `museum`, `progress` and `sound`. Don't rename these keys: players have progress saved under them.
- `window.__bwd` is a small test hook.
- `share.png` is the picture shown when the link is shared.
