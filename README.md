# Lifting Gear Manager V2

A responsive, local-first Progressive Web App for lifting equipment registers, staff, pre-use inspections, book-out/book-in movements, formal inspections, quarantine, reports and backup/restore.

## Important: publish the correct files

A PWA can only be installed when it is served over HTTPS (GitHub Pages provides HTTPS). **Upload the contents of this folder to the repository's publishing root**, not just a link to the ZIP and not an extra nested folder.

For a GitHub Pages repository:
1. Extract `lifting-gear-manager-v2.zip` on a computer.
2. Open the extracted `lifting-gear-manager-v2` folder.
3. Upload all its contents (`index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.webmanifest`, `README.md`, and the `assets` folder) into the root of the GitHub repository. Keep the `assets` folder intact.
4. In GitHub, open **Settings → Pages**.
5. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to finish publishing. Open the exact HTTPS Pages address in Chrome (not the GitHub repository page or a preview inside another app).
7. In Chrome, open the three-dot menu and choose **Install app**. If the install option does not appear immediately, close the tab, reopen the published HTTPS address, and check again after the page has fully loaded.

## If Chrome says “This app cannot be installed”

Check all of the following:
- The address starts with `https://`.
- `index.html` and `manifest.webmanifest` are at the published site root (or the same project subdirectory).
- The `assets` folder was uploaded with both 192×192 and 512×512 PNG icons.
- `sw.js` is published beside `index.html` and is not renamed.
- The page has loaded once while online so the service worker can install and cache the app.
- The site is opened in Chrome itself, not a GitHub preview or an embedded browser.

The updated service worker uses a new cache version so the previous app shell is replaced after the browser activates the update. If an old version remains visible, close all tabs for the site, reopen it, and allow the update to finish. If needed, clear only the site's cached files (do not clear site data if you have records you need to keep).

## Device storage and data transfer

Records are saved in local browser storage on each device. They do not automatically synchronise between devices. Use **Backup & Restore** to export a JSON backup and manually transfer it to another device. Back up regularly; clearing browser site data can delete records.

## Features

- Four equipment categories: Shackles, Flat Webbing Slings, Endless Round Slings and Extra Equipment.
- Equipment and staff registers.
- Category-specific pre-use checklists and configurable pre-use validity (default 24 hours).
- Book-out blocked unless the equipment is available, has a current passed pre-use inspection and is not overdue for formal inspection.
- Book-in and movement history.
- Formal inspections with entered next-due dates and inspection intervals.
- Quarantine, competent-person release authorisation, reports, CSV export, print/save-to-PDF and validated JSON backup/restore.
- Offline app shell after the first successful online load.

## Local browser test

Serve the folder from `localhost` rather than opening `index.html` directly from a file manager. For example, run `python -m http.server 8000` in the folder and visit `http://localhost:8000`.

## Safety notice

This application is a record-keeping aid. It does not replace applicable South African legal requirements, competent-person inspections, manufacturer instructions, formal examination, certification or approved site procedures.
