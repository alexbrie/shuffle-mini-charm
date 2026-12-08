# AGENTS.md — Installing Shuffle Mini for Muse Charm

**You are installing a finished game — Shuffle Mini for Muse Charm — as a Muse Space in the user's own Muse account. Follow this file exactly.**

## First: read before you create anything

- Read this file fully before creating anything.
- The game is a single self-contained file, `index.html`. There are no other app files, no links to rewrite, and no launcher to install: this repo is one game, one Space.

## The key fact: slugs belong to the installing account

- The game is **one Muse Space in the installing user's own Muse account** — not a shared page, not a file on the Charm.
- **The slug is assigned when the Space is created in that account, and it CAN differ from this repo's name** — name collisions, an existing Space with the same name, or a rename can all change it.
- The Charm device itself doesn't change the slug. Any Charm signed into the same Muse account sees the same Space, with the same slug.
- **Therefore: never assume a slug. Always use the slug the create call actually returned.**

## Install steps

### Step 1 — Create the game Space

Create one Space from `index.html` as the source for the app. **Record the actual slug** the Space was given:

| File | Actual slug |
|---|---|
| `index.html` (Shuffle Mini) | _(fill in)_ |

Do not move on until the slug is recorded.

### Step 2 — Verify on the Charm

- Open the Space on the Charm and play a full game: confirm a fresh puzzle appears on every open, tiles swap on tap and on drag, and the board's centre shows the moves made so far next to **15 Max**.
- Confirm the end screen: stars on the 1–4 scale (4 stars at 8 moves or fewer, 3 at 9–10, 2 at 11–12, 1 at 13–15), a green **Solution** button on a loss, and an amber **Play** button that starts a new game.
- Only report the game installed when a full game has been played through on the device.

### Step 3 — Optional final step: quick access on the Charm

After verification, offer to set up quick access (or just do it if the user asked): create a side chat named **"Games"**, send the game's open card into that chat, and tell the user to pin the chat. The game card then lives in the pinned Games chat, always quick and easy to find on their Charm.

## Do not redesign while installing

Do not change gameplay, layout, or styling while installing. This file is a finished build, fitted to the Charm's 480×480 screen, its 48px safe inset, 144px rounded corners, top-middle 150×58 camera zone, type 17px and up, and tap targets 48px and up. There are no edits authorised during install. If something doesn't fit or doesn't work on the device, report it — don't quietly restyle it.
