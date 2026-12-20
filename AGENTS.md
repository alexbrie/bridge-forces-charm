# AGENTS.md — Installing Bridge Forces for Muse Charm

**You are installing a finished game — Bridge Forces for Muse Charm — as a Muse Space in the user's own Muse account. Follow this file exactly.**

## First: read before you create anything

- Read this file fully before creating anything.
- The game is a single self-contained file, `index.html`. There are no other app files, no links to rewrite, and no launcher to install: this repo is one game, one Space.
- It has no external assets or network calls (the 3D library is inlined). Highscore and sound choice persist in `localStorage`.

## The key fact: slugs belong to the installing account

- The game is **one Muse Space in the installing user's own Muse account** — not a shared page, not a file on the Charm.
- **The slug is assigned when the Space is created in that account, and it CAN differ from this repo's name** — name collisions, an existing Space with the same name, or a rename can all change it.
- The Charm device itself doesn't change the slug. Any Charm signed into the same Muse account sees the same Space, with the same slug.
- **Therefore: never assume a slug. Always use the slug the create call actually returned.**

## Install steps

### Step 1 — Create the game Space

Create one Space from `index.html` as the source for the app, with the Charm device target. **Record the actual slug** the Space was given:

| File | Actual slug |
|---|---|
| `index.html` (Bridge Forces for Charm) | _(fill in)_ |

Do not move on until the slug is recorded.

### Step 2 — Verify on the Charm

- Open the Space on the Charm and play: tap to start, slide left/right to steer, confirm the squad auto-fires, math gates resolve, and the soldier count changes.
- Tap the score in the top corner: the menu with score, highscore, **Resume**, **Sound On/Off**, and **Restart** must appear and the game must pause; Resume must continue exactly where it paused.
- Close and reopen the game: the highscore and sound choice must persist.
- Only report the game installed when it has been played on the device.

### Step 3 — Optional final step: quick access on the Charm

After verification, offer to set up quick access (or just do it if the user asked): create a side chat named **"Games"**, send the game's open card into that chat, and tell the user to pin the chat. The game card then lives in the pinned Games chat, always quick and easy to find on their Charm.

## Do not redesign while installing

Do not change gameplay, layout, colors or styling while installing. This file is a finished build, fitted to the Charm's 480×480 screen, clear of the rounded corners and the top-centre camera, with graphics deliberately simplified for the device's GPU (pixel ratio 1, no shadows, flat materials) and equations sized to be read at arm's length. There are no edits authorised during install. If something doesn't fit or doesn't work on the device, report it — don't quietly restyle it.
