# Repose Cafe POS

Point of sale for Repose Cafe (Azaiba, Muscat): order taking, table tickets, queue with prep timer,
cash/card checkout, VAT modes, receipts, reports, menu editor and manager passcode.

- **App:** `index.html` (single page, no build step), served by GitHub Pages.
- **Data:** Firebase Firestore in the cafe's own Firebase project. Works offline on each device and syncs when back online.
- **Login:** one cafe account (Firebase Authentication, email/password). Each device signs in once.
- **Security:** `firestore.rules` — only the cafe account can read or write. The values in `config.js` are public by design.

## Data layout (Firestore)
- `config/menu`, `config/settings`, `config/security`, `config/sound`
- `tickets/{id}` — open pay-later tickets
- `days/{YYYY-MM-DD}/orders/{id}` — every order (totals in baisa, 1 OMR = 1000)
