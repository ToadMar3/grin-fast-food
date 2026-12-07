# $GRIN Arcade

A small static arcade for **$GRIN — Got Rugged Into Nihility**. Play Pong against the void, enter initials on the local high-score table, and make a pixel-art profile picture from your own image.

## Run and publish

Open `index.html` in a browser or publish the repository with GitHub Pages from `main` and `/(root)`. No build step, framework, paid service, or external dependency is required.

## GRIN PFP maker

Open **Make a PFP** from the arcade page or visit `pfp.html`. Choose an image (PNG, JPEG, WebP, or GIF; up to 15 MB), randomize one of 100 grin styles, then adjust the position and size sliders to line it up. The full square composition is exported as a 1024 × 1024 PNG; the page shows a circular profile-crop preview. The image is handled locally in your browser and is not uploaded or saved by this site. Pixelation uses nearest-neighbor scaling. The generator does not automatically detect faces, so use the sliders to place the grin.

Only use images you have permission to edit and share.

## High scores

The top ten Pong scores are stored in browser `localStorage`. They persist on that browser and device but are **not shared across visitors**. A global leaderboard requires a database/API service.

## Customize

Edit page text, colors, and game settings directly in `index.html` and `pfp.html`. This project does not make token purchase, wallet, price, or investment claims; add only links and details you control and want to publish.
