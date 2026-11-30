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
- Snap & Value: one photo (shrunk to ~1024px on the phone) -> the relay task "cscan" (Haiku 4.5, about $0.003 a photo) -> every field
  shown on the edit form to check before saving. AI value refresh: the relay task "crefresh" (text only, 10 pieces = 1 credit, about
  $0.0003 a piece); a piece the person valued themselves in the last 30 days is left alone. Without the AI helper, or until the relay is
  deployed, the person fills the details in themselves.
- AI credits (Scott 11/27 "yes those numbers"): 100 a month with the plan, counted on the RELAY per member (relay v25): a scan = 1, a
  refresh = 1 per 10 pieces; +100 a month per "+100 AI credits" add-on ($0.99/month, web only). Out of credits: the app says so and
  offers more; typing values by hand never needs credits. tests/relay_check.js runs the real relay code against a fake Whop + Claude.
- Own data on the phone (collectionhub.v1, S.cl) in the normal backup; photos in IndexedDB "collectionhub.photos". Erase deletes the
  phone's photos (never the cloud's). Where a piece is kept is never sent to Ask and never put in the listing text.
- CLOUD PHOTOS (11/29): a member's photos back up to photohub-cloud /v1/cl/ (Cloudflare Worker -> Backblaze B2, cl/<member>/p/) with
  a cloud pass the relay signs (v29 clcloud; the Worker checks it once with clcheck). One request a photo up, one a photo back on a new
  phone, one "how much" when the plan box opens. On/Off in More, "Delete my cloud photos", deleting a piece deletes its cloud photo.
- Price (Scott 11/27 ~8:10 PM): $2.99/month after 30 free days, with 100 AI credits a month and 10 GB of cloud photo storage; the
  +50 GB $1.99/month add-on shows once its Whop link exists. Nothing locks and nothing sells until Scott creates the Whop products and
  their links go in dayhub/features.js (COLLECTION_CHECKOUT_URL, COLLECTION_CREDITS_URL, COLLECTION_STORAGE_URL). Day Hub Pro also
  unlocks it. The Play app never shows a price or a Whop link.
- Google Play (prepared 11/29, nothing uploaded): C:\MarvelApps\android\collectionhub (TWA, com.marvelcorp.collectionhub, bundle
  app-release-bundle.aab), listing\ (listing.txt + art from make_play_listing_collectionhub.py), data_safety\collectionhub_data_safety.csv.
- Icons: gold stacked layers on deep navy, drawn in code - docs/collectionhub_design_2026-11-27/make_collectionhub_icons.py.
- Release order: create the repo smarvel1963-ops/collectionhub, Pages Source = "Deploy from a branch" (main, root), push THIS repo,
  then the Day Hub repo (the engine with collection.js).
- Tests: the Day Hub repo (python tests/test_collection.py; plus tests/run_tests.py for the whole engine).
