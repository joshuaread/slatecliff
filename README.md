# SlateCliff

Curated gift guides for the men in your life. Served at https://slatecliff.com by GitHub Pages from `main`.

- All content lives in `_src/site.json` (products, prices, guide text).
- **Affiliate links:** set `affiliate_url` on a product in `_src/site.json`, then run `python3 _src/build.py` and commit. Buy buttons use `affiliate_url` when set and fall back to `url`.
- The previous "Claims desk for public adjusters" page is preserved on the `archive-claims-desk` branch.
- **Analytics:** set `GA4_ID` at the top of `_src/build.py` to SlateCliff's own GA4 Measurement ID, run `python3 _src/build.py`, and commit. That adds gtag.js plus an `outbound_click` event to every page and switches the privacy page to the GA4 wording. Empty = no analytics.
- **Sitemap dates:** when changing a page, update that guide's `best.updated` or the page's entry in `page_lastmod` in `_src/site.json`, then rebuild. Do not change `price_checked` unless prices were actually checked.
