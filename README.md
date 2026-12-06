# $GRIN Arcade

A tiny, static arcade site for **$GRIN — Got Rugged Into Nihility**. Play a Pong-style game against the void, race to five points, and save your initials to the leaderboard.

## Run it

Open `index.html` in a browser, or publish the repository with GitHub Pages (in the repository settings, choose the `main` branch and `/ (root)` as the publishing source). No build step, framework, paid service, or external dependency is required.

## High scores

The top ten scores are stored in the browser's `localStorage`. That means they persist on that browser and device, but are **not shared across visitors**. A genuinely global leaderboard needs a small backend/database service; this static version intentionally needs no account or paid hosting.

## Make it yours

- Edit the text and About section directly in `index.html`.
- Change the theme colors in the CSS variables near the top of the file.
- Adjust `WIN_SCORE`, `PADDLE_SPEED`, and `BALL_SPEED` near the beginning of the script to tune the game.
- This project currently makes no token purchase, wallet, price, or investment claims. Add only links and details you control and want to publish.
