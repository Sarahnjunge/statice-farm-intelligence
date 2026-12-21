# Statice Farm Intelligence

A small, offline-first farm record and decision-support app for the six-bed statice farm.

## Start using it
1. Download and unzip the package.
2. Open `index.html` in Chrome, Edge or Firefox.
3. No installation, account, server or internet connection is required.
4. Use the tabs to record watering, plant health, harvests, sales, farm tasks and costs.

## Preloaded farm information
The app starts with the plant counts supplied on 21 December 2026:

| Bed | White | Purple | Total |
|---|---:|---:|---:|
| 1 | 11 | 170 | 181 |
| 2 | 29 | 155 | 184 |
| 3 | 19 | 174 | 193 |
| 4 | 21 | 174 | 195 |
| 5 | 6 | 166 | 172 |
| 6 | 12 | 131 | 143 |
| **Total** | **98** | **970** | **1,068** |

It also starts with three estimated irrigation records for Beds 1–3 on 21 December 2026: 40 L each, based on four 10-litre watering cans per bed. These are estimates from the user's reported routine, not independently measured flow. Edit/delete them if inaccurate. Weeding, pruning and dead-foliage removal are recorded as completed farm tasks with zero cost.

## Features
- Six-bed plant population and colour tracking.
- Irrigation records with litres, method and soil moisture before/after.
- Plant health observations, symptom severity and root/crown checks.
- Harvest and sales records, colour, grade, buyer, price and gross sales.
- Farm tasks, fertiliser/input notes, labour, transport and other costs.
- Local rule-based farm insights based on entered records.
- JSON backup/restore and CSV export for analysis in spreadsheets or Python.

## Important notes
- **The “AI” advisor is an offline, rule-based decision-support feature.** It does not call a cloud AI model, diagnose plant disease, or replace an agronomist. Its recommendations are based on transparent rules and your records.
- Records are stored in the browser's local storage on the device/browser where the app is used. They do not sync automatically. Export JSON backups regularly, especially before clearing browser data or changing devices.
- The app is not a validated irrigation calculator. It does not prescribe a universal water volume. Use field moisture checks, bed dimensions, crop stage, weather and local agronomic advice to guide irrigation.
- Gross sales minus recorded costs is only a partial balance. Add all relevant costs before treating it as profit.

## Backup
Use **Export backup** at the top of the app. To restore, choose **Import backup** and select a previously exported JSON file. Import replaces current records, so export a backup first.

## Privacy
All data stays in the browser on your device unless you manually export or share a backup. Do not use a shared/public computer for private farm records.

## Plant photo uploads (v1.2)
- Open **Plant health** and use **Add plant photographs** to choose one or more images (up to eight per observation). On supported phones, the chooser may offer the camera.
- Select the bed, symptom, severity and root/crown condition, then press **Save observation & photos**.
- Photos appear in the **Plant photo library** with their date, bed and symptom. Images are resized/compressed before saving to reduce storage use.
- Photo files are stored in this browser's IndexedDB database on this device; observation details remain in local browser storage. No image is sent to a server.
- Use **Export backup** to include saved photos in the JSON backup. Importing that backup restores photo files as well as farm records. Keep backups somewhere safe.
- Browser storage can be cleared by browser settings, so export backups regularly. The app should be opened in the same browser profile to see its locally saved photos.
