# Ledger

A personal strength log and progressive overload coach. One HTML file, no build step.

## Put it online (GitHub Pages)
1. Create a new GitHub repository (for example `ledger`).
2. Upload everything in this folder to the repository root (Add file > Upload files) and commit.
3. Settings > Pages > Build and deployment: Deploy from a branch, branch `main`, folder `/ (root)`, Save.
4. After about a minute your app is at `https://YOURNAME.github.io/ledger/`.

## Install on your phone
- iPhone: open the link in Safari, Share, Add to Home Screen.
- Android: open in Chrome, menu, Install app.

## Your data
Outside Claude, workouts save in this browser only (localStorage). Use More > Backup > Export regularly, and Restore to move data to a new device.
Clearing Safari website data deletes it.

## Updating
Edit `index.html`, commit, then change `V='ledger-v1'` in `sw.js` to `ledger-v2` so phones pick up the new version.
