# Macro Tracker

Jeremy's diet macro tracker. Snap a photo of a meal and get rough calories, protein, carbs and fat, then check and save it. It's a single HTML page that works in iPhone Safari as a Home Screen app and on a work computer.

- **Work link (Firebase Hosting):** https://workout-tracker-js-14dd2.web.app/macro-tracker.html
- **GitHub Pages:** https://jsmootzprime.github.io/macro-tracker/macro-tracker.html

## Features
- **Photo estimates:** take a photo or pick one from the library, and add an optional note like "8 oz chicken, 1 cup rice". The photo is shrunk to about 1024 px and sent to Gemini through Firebase AI Logic (Gemini Developer API, free tier). The model returns a structured JSON list of foods with portion, kcal, protein, carbs, fat and a confidence level. Photos are never stored.
- **Barcode:** scan with the camera, take a photo of the barcode, or type the number. Products come from [Open Food Facts](https://world.openfoodfacts.org) (no key needed). iPhone Safari has no built-in `BarcodeDetector`, so the page loads the MIT-licensed [barcode-detector](https://github.com/Sec-ant/barcode-detector) ponyfill (ZXing) from jsDelivr when needed.
- **Manual entry** and **Log again** for recent meals.
- **Daily view** by date (with a Today button), grouped into breakfast, lunch, dinner and snack, with progress bars against your targets.
- **Last 7 days** table with averages.
- **Editable targets** in Settings. The suggested starting point is 2,200 kcal, 180 g protein, 70 g fat and about 213 g carbs.
- **Sign in with Google and sync** across devices through Firestore (`users/{uid}/trackers/macros`), using the shared `firebase-sync.js`. Signed out, everything stays in `localStorage` (`macroTracker.v1`), and manual entries work offline.
- **Export** through the share sheet and **import**, which merges instead of replacing.

## Files
- `macro-tracker.html`: the app.
- `firebase-sync.js`: the shared sign-in and sync module, the same one the workout and incline trackers use.
- `index.html`: redirects to the app.
