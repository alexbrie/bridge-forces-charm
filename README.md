# Bridge Forces for Muse Charm

An endless math-gate runner for the [Muse Charm](https://www.meta.com/muse-charm/) (480×480), installable as a Muse Space on your own Charm. Slide your squad left and right at the bottom of the screen, choose between math gates and weapons, dodge barriers and incoming bombs, and shoot down the horde — and the boss every 500m.

Created by **Alex Brie**. Find him on [Threads](https://www.threads.com/@alexbrie) and [LinkedIn](https://www.linkedin.com/in/alexbrie).

This is the Charm port of Bridge Forces Infinite, trimmed down from the web game for the Charm's square screen: small 3D cartoon soldiers, big readable equations, slow enemies, and graphics simplified hard so it runs smoothly on the device.

## Screenshots

Exactly as it renders at 480×480:

| Start | Math gates | Desert biome |
| --- | --- | --- |
| ![Bridge Forces start screen](screenshots/bridge-forces-charm-start.png) | ![Choosing between math gates](screenshots/bridge-forces-charm-gates.png) | ![Desert biome with weapon crate](screenshots/bridge-forces-charm-biome.png) |

| Menu | Gameplay |
| --- | --- |
| ![Pause menu](screenshots/bridge-forces-charm-menu.png) | ![Squad advancing on the bridge](screenshots/bridge-forces-charm-gameplay.png) |

## How it plays

- **Slide left/right anywhere** to steer your squad at the bottom. Your soldiers auto-fire; your soldier count is both your health and your firepower, and the squad on screen literally counts it out (small soldier = 1, bigger striped = 10, armored = 50, caped hero = 100, banner-carriers = 500 and 1000).
- **Math gates are neutral** — no red/green giveaway. Each gate shows an expression like `25+29 −38` or `×1.12 −7`; do the math and slide through the one that grows your squad, or slip between them and take neither. The resolved result flashes briefly after you pass.
- **Enemies come slowly** in a continuous stream of varying density. Bigger enemies are groups of smaller ones and shrink as you shoot them down. If one touches you it dies, but you lose half its remaining count in soldiers. Some shoot back — dodge the red orbs.
- **Incoming bombs** arc in with a red landing ring: slide away before they detonate.
- **Coins** buy timed weapon crates (small multipliers, capped, so the math still matters); crates you can't afford show **LOCKED**. Diamonds are pure score points.
- **Barriers** block part of the deck — steer around them. The road periodically splits into two paths with different mixes, then merges.
- **A boss every 500m** marches straight at you, firing heavy volleys. Shoot it down before it reaches you: on contact it trades health 1:1 with your soldiers.
- **Landscape rotates** after every boss — sea bridge, desert canyon, pine forest, snow pass, ruined city, sunset coast.
- **Tap the score** (top corner) to pause and open the menu: score, highscore, **Resume**, **Sound On/Off**, and **Restart**. Highscore and sound choice are saved between sessions.
- Tap to start, then a big 3·2·1·GO. Full-screen 480×480 Charm layout, clear of the rounded corners and the top-centre camera.

## Install it on your own Charm

1. **Send your Muse the link to this repo.**
2. **Tell your Muse: "Install Bridge Forces for Charm — follow AGENTS.md."**
3. Your Muse builds the game as a Space in your own Muse account and shows you its card. **Tap the card** to open the game full-screen on your Charm.
4. **Keep it one tap away:** ask your Muse to put the game's card in a side chat called **Games**, and pin that chat. The card then lives in the pinned Games chat — open the chat, tap the card, and you're playing.

No account or sign-in is needed beyond your own Muse. The game runs entirely on your Charm as a Muse Space. It is a single self-contained `index.html` with no external assets, so it also plays in any browser.

## License

MIT — see `LICENSE`.
