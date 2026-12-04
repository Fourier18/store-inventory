# Store Inventory

**Install the app: https://fourier18.github.io/store-inventory/**

Version: Test 018

A phone app for walking through a store once and building a digital archive of every item: photo, category, condition, location, notes and a printed SKU label. It works offline and keeps all data on the phone. No account needed.

## Install on Android
1. Open **https://fourier18.github.io/store-inventory/** in Chrome.
2. Tap **Install the app**.
3. If there's no button: tap **⋮** (top right) → **Add to home screen** (or **Install app**) → **Install**.
4. Open the green **Inventory** icon on the home screen.

## Install on iPhone or iPad
1. Open **https://fourier18.github.io/store-inventory/** in **Safari**.
2. Tap **⋯** next to the web address, then **Share**. (Older iPhones: tap the Share button at the bottom.)
3. Scroll down and tap **Add to Home Screen**.
4. Leave **Open as Web App** on and tap **Add**.
5. Always open the green **Inventory** icon. Items saved in a Safari tab can be erased by iOS after 7 days without use and don't move into the home screen app.

To use it without installing: https://fourier18.github.io/store-inventory/app.html

Every change, newest first: [release notes](https://fourier18.github.io/store-inventory/release-notes.html)

Plans for future builds are in the [dev log](DEVLOG.md).

## Files
- `index.html`: install page with a big Install button and large-print fallback steps
- `app.html`: the app itself
- `manifest.webmanifest`, `icons/`: what makes it installable
- `sw.js`: service worker that keeps the app's files on the phone for offline use

## Data
Items are stored in the phone's IndexedDB (one record per item, photos compressed to about 1280 px JPEG). Nothing leaves the phone unless you use **Send inventory list**, which shares a report page (photos and details), a spreadsheet (CSV) or a PDF through the share sheet. Each list is named by the date it was started plus a short running number, e.g. `2026-11-30-01`.

Each item has a hidden permanent ID (ULID, which encodes the creation time) and a regenerable SKU label: `CATEGORY-SUBCATEGORY-ORIGIN-WORKER-NUMBER`, e.g. `MED-REC-BB-D-0001`.
