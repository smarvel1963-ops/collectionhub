# Collection Hub
Save path: C:/MarvelApps/collectionhub/README.md

Live (once pushed): https://smarvel1963-ops.github.io/collectionhub/ - app #13 of the Marvel Corp Hub family (Scott 2026-11-27: the
concept + design board, "yes but we will charge for it cause need storage for pics and ai for values"). Board + notes:
C:/MarvelApps/docs/collectionhub_design_2026-11-27/ (idea row A17 in C:/MarvelApps/docs/APP_IDEAS_MASTER_LIST.md).

This repo is Collection Hub's OWN shell: index.html, manifest.json, icons, sw.js, privacy.html. The app itself is the shared Hub engine
in the Day Hub repo, run with window.DH_MODE = "collection" plus collection.js and collectiontiles.css (Collection Hub's navy and gold
look, loaded only here).

- Screens (the board): Home (total estimated value, items, invested, gain %, category tiles, value trend, recent additions), Snap &
  Value, My Collections (search, category tiles, sort), Item Details (photos, details, value history, research sold prices), Values,
  Should I Get It Graded?, Sell It (listing text + a link to UseMart), Insurance Report (print / save as PDF), Export Inventory (CSV),
  What You Collect, More. Bottom bar: Home, Scan, Collection, Values, More.
- Categories: coins, comics, cards, games, toys, watches, jewelry, vinyl, antiques.
- Values are always labeled with where they came from: your estimate, a real sale you typed in, or "AI estimate - not sold-price
  evidence". Asking prices are never values. Research Sold Prices opens eBay sold listings, PriceCharting and Heritage Auctions.
- Snap & Value: one photo (shrunk to ~1024px on the phone) -> the relay task "cscan" (relay v24, Haiku 4.5, about $0.003 a photo) ->
  every field shown on the edit form to check before saving. 60 scans a month per phone (CL_SCAN_CAP). Without the AI helper, or
  until relay v24 is deployed, the person fills the details in themselves.
- Own data on the phone (collectionhub.v1, S.cl) in the normal backup; photos in IndexedDB "collectionhub.photos" (NOT in the backup
  yet - cloud photo storage is a later step, on the Photo Hub cloud). Erase deletes the photos too. Where a piece is kept is never
  sent to Ask and never put in the listing text.
- Price: 30 days free from setup, then COLLECTION_MONTHLY on Whop (proposal $4.99/month). Nothing locks and nothing sells until
  Scott sets the price and COLLECTION_CHECKOUT_URL in dayhub/features.js (his Whop product, his yes). Day Hub Pro also unlocks it.
  The Play app never shows a price or a Whop link.
- Icons: gold stacked layers on deep navy, drawn in code - docs/collectionhub_design_2026-11-27/make_collectionhub_icons.py.
- Release order: create the repo smarvel1963-ops/collectionhub, Pages Source = "Deploy from a branch" (main, root), push THIS repo,
  then the Day Hub repo (the engine with collection.js).
- Tests: the Day Hub repo (python tests/test_collection.py; plus tests/run_tests.py for the whole engine).
