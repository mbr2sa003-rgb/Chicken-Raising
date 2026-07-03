# ការដំឡើងកម្មវិធីលើទូរស័ព្ទ (Installing the app on your phone)

This folder has 3 files — keep them together in the same folder:
- `index.html` — the app itself
- `manifest.json` — makes it installable
- `service-worker.js` — lets it work offline once installed

A real phone "Install app" prompt only works when the files are served over **HTTPS** (or from `localhost`) — opening `index.html` directly from a downloaded file won't trigger the install prompt, only a basic bookmark. The easiest free way to get an HTTPS link, no coding needed:

## Option A — Netlify Drop (easiest, 1 minute)
1. On your computer, go to **https://app.netlify.com/drop**
2. Drag this whole folder (`chicken-tracker-app`) onto the page
3. Netlify gives you a link like `https://random-name.netlify.app`
4. Open that link on your phone's browser

## Option B — GitHub Pages (if you already use GitHub)
1. Create a new repository, upload these 3 files
2. Settings → Pages → set source to the main branch
3. Open the generated `https://yourname.github.io/repo` link on your phone

## Once you open the HTTPS link on your phone:

**Android (Chrome):**
- You'll usually see an "Install app" banner automatically, or
- Tap the **⋮** menu → **Install app** (or **Add to Home screen**)
- You can also open the app → **Settings tab (កំណត់)** → **"ដំឡើងកម្មវិធីលើទូរស័ព្ទ"** button

**iPhone (Safari):**
- Tap the **Share** button (square with arrow)
- Tap **"Add to Home Screen"**
- Confirm — the app icon appears on your home screen like a normal app

## Notes
- All your data (families, flocks, visits, members) is stored **on the device itself** (browser local storage). It does not sync between devices automatically.
- Use **Settings → នាំចេញទិន្នន័យទាំងអស់** to export a CSV backup regularly.
- If you update `index.html` later, re-upload all 3 files together so the service worker refreshes properly.
