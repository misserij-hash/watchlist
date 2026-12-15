# Joe & Lauren's Watchlist

Curated Movies & TV for Free-Time Viewing — 30 verified free-with-subscription picks across 6 collections for Parents Mode (with wine, beer, and food pairings), plus a **Kid Mode** toggle for **Emilia (5) & Clara (3)** featuring a pastel pink, purple, and green theme and 30 kid-safe picks across 6 collections (Family Movie Classics, Modern Animated Classics, Kids TV Under 1 Hr, Kids TV Under 35m, Educational Shows, and a rotating seasonal Holiday collection — currently **Holiday · Christmas**) with snack, drink, and tie-in activity menus.

- **Live Site:** https://misserij-hash.github.io/watchlist/
- **Source Google Doc:** [Joe & Lauren's Watchlist — Movies & TV](https://docs.google.com/document/d/1whFL8uKHER8hUd7erPPow0ICma5K9bYdQ6lfA-Y-QjI/edit)
- **Live Veto Replacements & Taste Notes:** Powered by Firebase Auth, Cloud Firestore (`/watchlist/shared` for Parents Mode and `/watchlist/kids` for Kid Mode), and Firebase AI Logic (Gemini). Publish [`firestore.rules`](./firestore.rules) in Firebase Console → Firestore Database → Rules and enable **AI Logic (Gemini Developer API)** to sync both modes and generate live replacements when Joe or Lauren vetoes a title.
