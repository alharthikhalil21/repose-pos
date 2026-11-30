# Repose Cafe POS

Point of sale for Repose Cafe (Azaiba, Muscat): order taking, table tickets, queue with prep timer,
cash/card checkout, VAT modes, receipts, reports, menu editor and manager passcode.

- **App:** `index.html` (single page, no build step), served by GitHub Pages.
- **Data:** Firebase Firestore in the cafe's own Firebase project. Works offline on each device and syncs when back online.
- **Login:** the cafe account (staff) signs each device in once. Owners (Khalil, Al Julanda) have their own logins.
- **Purchases:** `purchases.html`, opened from the POS's Purchases tab. Owners only, with its own sign-in.
- **Security:** `firestore.rules` — only the cafe account can read or write. The values in `config.js` are public by design.

## Data layout (Firestore)
- `config/menu`, `config/settings`, `config/security`, `config/sound`
- `tickets/{id}` — open pay-later tickets
- `days/{YYYY-MM-DD}/orders/{id}` — every order (totals in baisa, 1 OMR = 1000)
- `daySummary/{YYYY-MM-DD}` — each day's totals in OMR, written by the POS, read by Purchases
- `purchases/state` — the Purchases sheet (owners only)
