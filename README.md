# Lifting Gear Management System

A single-user, local-storage Progressive Web App prototype for Android and GitHub Pages.

## Run locally
Open `index.html` in a modern browser for a basic preview. PWA installation and offline caching require HTTPS (GitHub Pages provides HTTPS).

## Publish to GitHub Pages
1. Create a GitHub repository.
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, publish from the main branch and root folder.
4. Open the HTTPS Pages URL on Android Chrome.
5. Use Chrome menu → Add to Home screen / Install app.

## Data and backup
Records are stored in browser localStorage on the device. Use Management → Backup & Restore → Download Backup regularly. A backup JSON can be restored on another phone.

## Important limitations of this first prototype
- Data is stored in the browser profile on this device. Clearing browser storage can delete records; keep external backups.
- The app does not sync between devices.
- Pre-use and return checklists are screening/record-keeping aids, not formal examinations.
- Quarantine release captures the authorising person's name and assessment details. This prototype does not validate qualifications or legal authority.
- Inspection intervals and next-due dates must be set according to applicable South African requirements, manufacturer instructions and the site's inspection programme.
- Browser storage capacity is limited, especially when storing many photographs. Export backups regularly.
- This prototype should be tested and reviewed before operational safety-critical use.
