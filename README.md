# 🍪 Cookie Eater

A tiny browser game with one rule: **eat cookies**. Every cookie you eat makes **you** bigger... and the **cookies** bigger too.

Built as a single self-contained `index.html` — no dependencies, no build step, no install.

## How to play

1. Clone the repo:
   ```bash
   git clone https://github.com/melshell331-spec/cookie-eater.git
   cd cookie-eater
   ```
2. Open `index.html` in any modern browser (double-click it, or run `open index.html` / `xdg-open index.html`).
3. Click to start.

You can also host the file anywhere static — it's fully self-contained.

## Controls

| Input | Action |
| --- | --- |
| Mouse | Move your blob toward the cursor |
| Touch | Drag your finger — the blob follows |

## Rules

- You are a blue blob that chases cookies around the screen.
- Eat a cookie: **you grow**, and the next wave of cookies spawns **larger**.
- Growing makes you **slower**, so as the cookies balloon in size you have to work harder to catch them.
- 8 cookies are always on screen; each one you eat respawns at a bigger size.
- Chase your high score — the HUD tracks cookies eaten, your size, and the current cookie size.

## Features

- Pac-Man-style mouth that opens in your direction of travel and chomps while moving
- Randomized cookie chips, wobble, and crumb textures per cookie
- Crumb particle bursts on every bite
- Combo system — eat quickly in succession for `x3 COMBO!` bonuses
- Works with mouse or touch, fully responsive

## Tech

- Plain HTML + CSS + JavaScript (Canvas 2D)
- Single file, zero dependencies
