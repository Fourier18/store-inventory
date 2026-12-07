# Dev log

Plans and decisions for the store inventory app. Finished builds are listed in the [release notes](release-notes.html), newest first.

## Planned

Nothing planned right now. Items 1 to 4 that were here (in-app tag scanner, QR codes readable only by the app, Import a report, hang tags with key details) shipped in Test 019, together with Change label.

## Decisions

### Tag codes (Test 019)
- A sticker's QR code holds `I1` plus 32 letters and digits: the permanent ID, scrambled with a tag key. A hang tag's holds `H1` plus the ID, SKU, title, price, condition, where it's kept and up to 3 details (about 125 bytes at most), scrambled the same way. Tags from before Test 019 hold the plain 26-character ID and still scan.
- The key comes from a tag word. The app has a built-in word, so tags work on every phone with no setup. Because the app's code is public, anyone with the app could read tags made with the built-in word. A shop that wants more privacy sets its own word in Settings, the same on every worker's phone. Each phone keeps every word it has used, so older tags keep opening. Reports never carry the tag word.

### Change label (Test 019)
- Reissues the SKU from the item's kind, the building it is in now and the worker making the change. The permanent ID never changes. The old SKU goes into the item's history and its list of earlier labels, and search still finds it.

### Import a report (Test 019)
- Reads the data inside a report page (or its .json). Matched by permanent ID: a newer edit replaces an older one; equal or older changes nothing. Imported items that nobody changed on this phone are left out of this phone's own inventory list.
