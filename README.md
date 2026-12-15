# Buzz Pilot

A one-tap arcade game inspired by Flappy Bird. Tap to keep a little bee in a pilot headset flying through a pastel meadow, between flower stems, honeycomb columns and fence posts.

- Starts gentle and gets harder as your score rises
- Collect pollen puffs and spend them in the Hangar on seven bee colour schemes
- Power-ups: bubble shield, slow-mo nectar, shrink and honey magnet
- Bronze (10), silver (25), gold (50) and platinum (100) medals, plus a saved best score
- Music and sound effects, each with its own switch
- Made for phones held upright, with touch controls; also plays with a mouse or the space bar

It's an installable progressive web app (PWA): once installed it opens full screen from the home screen and plays offline.

## Project layout

```
index.html              The whole game (HTML, CSS and canvas JavaScript in one file)
manifest.webmanifest    App name, colours, icons and screenshots for installing
sw.js                   Service worker that caches the game for offline play
vercel.json             Vercel headers (no caching on sw.js / manifest, long caching on fonts)
fonts/                  Fredoka font files, self-hosted so the app works offline
icons/                  App icons: regular, maskable (Android), Apple touch icon, favicons
screenshots/            Shown in the richer install dialog on Android and desktop Chrome
```

There's no build step and no dependencies: it's plain static files.

## Run it locally

Service workers need a real web server (opening `index.html` as a file works, but won't install or cache):

```bash
npx serve .
# or
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repository.
2. Leave **Framework Preset** as **Other**, with no build command and the output directory left empty (the repository root is served as-is).
3. Click **Deploy**. Every push to `main` redeploys automatically.

Or from the command line: `npx vercel` (preview) and `npx vercel --prod` (production).

## Installing the app

- **Android / Chrome / Edge:** an **Install app** button appears on the home screen of the game (or use the browser menu's *Install app*).
- **iPhone / iPad:** open the site in Safari, tap **Install app** in the game for instructions, or tap **Share → Add to Home Screen**.

## Updating

When you change any file, bump `VERSION` in `sw.js` (for example `v1` → `v2`) so installed copies pick up the new version on their next launch.

Best score, pollen and unlocked bees are stored in the player's browser (`localStorage`), so they stay on that device.
