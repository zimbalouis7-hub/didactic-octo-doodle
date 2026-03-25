# PTO Tracker — Shovels & Excavators Loading Time
## Progressive Web App (PWA) Installation Guide

### Files in this package
- index.html     — main app
- manifest.json  — PWA configuration
- sw.js          — service worker (offline support)
- icon-192.png   — app icon (small)
- icon-512.png   — app icon (large)
- README.md      — this file

---

## Option 1: Host for FREE on GitHub Pages (Recommended)

1. Go to https://github.com and create a free account
2. Click "New repository" — name it: pto-tracker
3. Set it to PUBLIC, click "Create repository"
4. Upload ALL 5 files (index.html, manifest.json, sw.js, icon-192.png, icon-512.png)
5. Go to Settings → Pages → Source: select "main" branch → Save
6. Your app URL will be: https://YOUR-USERNAME.github.io/pto-tracker
7. Open that URL on your phone to install

---

## Option 2: Host on Netlify (Drag & Drop)

1. Go to https://netlify.com — create a free account
2. Go to "Sites" → drag the entire pwa-tracker folder onto the page
3. Netlify gives you a URL instantly (e.g. https://abc123.netlify.app)
4. Open that URL on your phone

---

## How to Add to Home Screen

### iPhone (Safari only)
1. Open the app URL in Safari
2. Tap the Share button (box with arrow, bottom of screen)
3. Scroll down → tap "Add to Home Screen"
4. Tap "Add" — done!

### Android (Chrome)
1. Open the app URL in Chrome
2. Tap the 3-dot menu (top right)
3. Tap "Add to Home Screen" or "Install app"
4. Tap "Add" — done!

---

## Features
- Username + password login (create account on first use)
- Auto-lock after configurable inactivity timeout
- Password reset without admin
- 8-pass cycle time tracking per truck
- T284, Komatsu 960, Komatsu 860 payload calibration
- Fill % color coding (yellow <95%, green >=95%)
- Fleet summary with averages
- Session save to device + JSON export
- Shared sessions visible to all users
- Works offline after first load
- Dark mode support
