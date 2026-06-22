# Study Tracker — PWA / APK Deployment Guide

This folder contains a complete, self-contained web app:
- index.html  (the app)
- manifest.json (PWA config)
- sw.js (offline support)
- icon-192.png, icon-512.png

## Step 1: Host it online (free, ~5 min)

You need a public HTTPS URL for installation to work. Easiest free option: **GitHub Pages**.

1. Go to https://github.com and create a free account (if you don't have one)
2. Create a new repository, name it anything (e.g. `study-tracker`)
3. Upload all 5 files from this folder into the repo (drag and drop on the GitHub web page works fine)
4. Go to repo Settings → Pages → under "Branch" select `main` and `/ (root)` → Save
5. Wait ~1 minute. Your app will be live at:
   `https://YOUR-USERNAME.github.io/study-tracker/`

(Alternative: drag this folder onto https://app.netlify.com/drop — gives an instant free URL, no account needed.)

## Step 2: Install it on your phone (real PWA, works offline)

1. Open the URL from Step 1 in **Chrome** on your Android phone
2. Tap the **⋮ menu** → **"Add to Home screen"** / **"Install app"**
3. It now appears as a real app icon on your home screen, opens full-screen, and works offline after the first visit

This already gives you an app-like experience without needing an APK at all.

## Step 3 (optional): Get an actual installable .apk file

If you specifically want a `.apk` file:

1. Go to https://www.pwabuilder.com
2. Paste your GitHub Pages URL from Step 1
3. Click "Start" — it scans your manifest + service worker
4. Click the **Android** package option → Download
5. It gives you a signed `.apk` file
6. Transfer it to your phone, tap to install (you may need to allow "Install unknown apps" once in Android settings)

## Notes
- All your study progress is saved in the browser's local storage on your phone, tied to that one device.
- If you clear browser data/cache, the progress will be lost — so avoid clearing site data for this app.
- No internet is needed after the first load (service worker caches everything).
