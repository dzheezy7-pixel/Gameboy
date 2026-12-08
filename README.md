# Handheld Arcade

A retro handheld with eight games (Tetris, Pac-Man style, Galaga style, Breakout style, Invaders, Asteroids, Centipede, Snake). Runs in any modern browser and installs like an app.

## Put it online with GitHub Pages
1. Create a free account at github.com and click **New repository**. Name it (for example `arcade`), keep it **Public**, and create it.
2. Click **Add file > Upload files** and drag in ALL of these files (do not upload the zip itself):
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`
   Then click **Commit changes**.
3. Go to **Settings > Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/(root)**, and click **Save**.
4. Wait about a minute and refresh that page. It will show your link:
   `https://YOUR-USERNAME.github.io/arcade/`
5. Email that link. Open it yourself first to make sure it works.

## Installing it as an app
- **Android (Chrome):** open the link, then tap the menu (three dots) > **Install app**. Or open the gear menu inside the game and tap **Install as app**.
- **iPhone / iPad (Safari):** open the link in Safari, tap **Share**, then **Add to Home Screen**.
- **Windows / Mac (Chrome or Edge):** click the install icon at the right of the address bar.

After the first visit it also works offline.

## Updating later
Replace `index.html` in the repo, and change `arcade-v1` to `arcade-v2` (and so on) at the top of `sw.js` so installed copies pick up the new version.
