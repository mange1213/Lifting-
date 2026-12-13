# Lifting Gear Manager V2

A responsive, local-first Progressive Web App (PWA) for lifting equipment registers, staff, pre-use checks, issue/return movements, formal inspections, quarantine, reports and backup/restore.

## Run it

A PWA must be served from **HTTPS** or `localhost` for installation and offline service-worker support. It will not install correctly by opening `index.html` directly from a file manager.

### Quick local test on a computer

1. Install Python 3 if it is not already installed.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`.
4. Open `http://localhost:8000` in a browser.

### Publish for tablet and phone installation

1. Upload the complete contents of this folder to a GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Set the source to **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for GitHub Pages to publish the site. Open the published **HTTPS** address on your Android phone/tablet using Chrome.
5. Use the browser's **Install app** prompt, or Chrome menu → **Install app** / **Add to Home screen**.

The app caches its interface for offline use after its first successful online load. Records are saved in that browser's local storage on that device. They do not automatically synchronise between devices. Use **Backup & Restore** to export a JSON backup and manually transfer it to another device.

## Important operating notes

- Use regular backups. Clearing browser data, uninstalling the browser or changing browser profiles can remove local records.
- The default pre-use validity is 24 hours per equipment record and can be adjusted in the equipment editor. Site procedures must determine the approved value.
- The formal inspection interval is entered per inspection; the app does not determine legal inspection intervals.
- Failed pre-use/formal inspections and damaged/defective returns automatically create quarantine records. Quarantined gear cannot be booked out until an authorised release is recorded.
- This is a record-keeping aid, not a substitute for competent-person assessment, statutory requirements, manufacturer instructions or site procedures.

## Project files

- `index.html` – app structure
- `styles.css` – responsive industrial theme
- `app.js` – local data and workflows
- `manifest.webmanifest` – install metadata and app icons
- `sw.js` – offline application cache
- `assets/` – logo, icons and category images
