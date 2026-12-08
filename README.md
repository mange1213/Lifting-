# Lifting Gear Manager V2

A responsive, browser-based lifting equipment management app. It stores records locally in the browser using `localStorage`; it does not require accounts, cloud sync, a server, camera, photos or QR codes.

## Run the app

1. Extract the ZIP file.
2. Open `index.html` in a modern browser (Chrome or Edge recommended).
3. Start by adding staff members, then register equipment.
4. Use the navigation to record pre-use inspections, book-outs, book-ins, formal inspections and quarantine actions.

For best browser storage reliability, run the folder from a local web server rather than opening the HTML file directly. For example, if Python is installed, open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Important data-storage warning

- Data is stored only in the browser profile and device where the app is used.
- Clearing browser data, using private/incognito mode, or changing browser/device may remove or make records unavailable.
- Use **Reports & Backup → Download Full Backup** regularly and keep backup files somewhere safe.
- Restoring a backup replaces the current data after validation; the app downloads a safety backup first.
- No cloud synchronisation or multi-device sharing is included.

## Included functions

- Dashboard with six status counters and four equipment category tiles.
- Equipment register with unique IDs and editable details.
- Staff register with active/inactive status.
- Category-specific pre-use checklists (PASS / FAIL / N/A).
- Pre-use validity window configurable in settings (default 24 hours).
- Book-out gate checks availability, quarantine/status, pre-use validity and overdue formal inspection.
- Book-in with return condition; defects automatically quarantine equipment.
- Formal inspection records, next due date and inspection status.
- Quarantine history and competent-person release authorisation.
- Movement history retained independently from equipment edits.
- CSV reports and browser print / Save as PDF.
- Full JSON backup and validated restore.
- Responsive phone, tablet and desktop layout.

## Safety and compliance

This app is a record-keeping and equipment-management aid. It does not replace applicable South African legal requirements, competent-person inspections, manufacturer instructions, formal examination or certification, approved lifting procedures or site safety requirements. Equipment with a failed inspection or suspected defect must remain out of service until appropriately assessed and authorised.

Inspection intervals and pre-use validity must be configured to match the approved site procedure and competent-person requirements. The default interval is not a declaration of legal compliance.

## Project files

- `index.html` — application shell and navigation
- `styles.css` — industrial orange / neon green / charcoal responsive styling
- `app.js` — local data model and application functions
- `manifest.json` — future PWA metadata
