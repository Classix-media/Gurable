# Gurable, Milestone 1

The app shell: opening screen, Home, project creation, the editor (canvas, five tabs, layers, undo and redo, selection box with move, scale and rotate), auto-save, and saving and opening project files.

## Put it online (GitHub Pages)
1. Upload all six files to the top level of your repository, replacing the old benchmark files.
2. Pages is already on. Wait a minute or two, then open your link in Chrome.
3. The first open caches the app. After that it works with no internet.

Updates appear on the second open after you upload a new version, because the app keeps a saved copy for offline use.

## Files
`index.html` (the app), `sw.js` (offline support), `manifest.webmanifest` (install settings), `icon-192.png` and `icon-512.png` (your logo).

## Project file extension
Set once, near the top of `index.html`: `const EXT='grb'`. Change it there if you choose a different extension.
