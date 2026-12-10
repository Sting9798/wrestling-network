# The Wrestling Network

A fan-built wrestling streaming catalog: eras, promotions, a live channel guide, a timeline, superstar pages and an admin area for curating the catalog. Videos are embedded from YouTube, Internet Archive and Rumble; nothing is hosted here.

## How it's hosted

- **GitHub Pages** serves `index.html` (Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`).
- **Firebase** (free Spark plan) stores the shared catalog in Cloud Firestore and handles Google sign-in. The Firebase web settings are near the top of the script in `index.html`, on the line starting `const FB_CFG=`.
- **`firestore.rules`** holds the database security rules. Paste them into Firebase → Firestore Database → Rules, with your own Google address in `isOwner()`, then click Publish.

## Using it

- Anyone can browse and watch. Viewers can sign in with Google to keep their watch list on every device.
- The owner signs in with Google (the link in the footer) to see the Admin area.
- Admin → Overview → "Back up or move this network" copies a full backup, or restores one.

The same `index.html` also runs as a Claude artifact. There it uses Claude's own database and sign-in, and the Firebase settings are ignored.
