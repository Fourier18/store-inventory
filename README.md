# Store Inventory

**Install the app: https://fourier18.github.io/store-inventory/**

Version: Test 020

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
- `jsqr.js`: QR code reader (jsQR, Apache 2.0), used for scanning tags on phones without a built-in reader

## Data
Items are stored in the phone's IndexedDB (one record per item, photos compressed to about 1280 px JPEG). Nothing leaves the phone unless you use **Send inventory list**, which shares a report page (photos and details), a spreadsheet (CSV) or a PDF through the share sheet. Each list is named by the date it was started plus a short running number, e.g. `2026-11-30-01`.

Each item has a hidden permanent ID (ULID, which encodes the creation time) and a regenerable SKU label: `CATEGORY-SUBCATEGORY-LOCATION-WORKER-NUMBER`, e.g. `MED-REC-BB-D-0001`. The permanent ID is the item's identity and never changes. The SKU is the item's address and can be reissued with **Change label** when the item moves; old SKUs stay in the item's history.

## Tags
Each printed tag's QR code holds the item's permanent ID, scrambled with a tag word so a normal phone camera shows only meaningless letters. **Scan a tag** in the app turns it back into the item and opens its full entry. Hang tags also carry the SKU, title and a few key details in the QR code, so they show something even on a phone that doesn't have the item yet. The app has a built-in tag word; a shop can set its own in Settings (the same word on every worker's phone).

A phone can open a tag only for an item it holds. **Import a report** (Settings) loads another worker's report page, so every phone can hold everyone's items. Items are matched by permanent ID: importing a report twice changes nothing, and a newer edit replaces an older one.
