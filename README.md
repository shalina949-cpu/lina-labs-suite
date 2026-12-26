# Lina Labs · Small Business Suite

One page, three dashboards: **Business**, **Developer**, **Marketing**.
Switch with the buttons at the top. Each app has Home / Ledger / Notes / Guide.
Data saves in your own browser. Nothing is uploaded anywhere.

## Files
- `index.html` — the full suite (open this one)
- `business.html`, `developer.html`, `marketing.html` — each dashboard alone, same design
- `README.md` — this file

## Put it on GitHub Pages (about 5 minutes)
1. github.com → New repository → name it `lina-labs-suite` → Public → Create.
2. Add file → Upload files → drag in all four files → Commit changes.
3. Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
4. Wait 1–2 minutes. Your link is `https://<your-username>.github.io/lina-labs-suite/`
5. Open it on your phone. Add to home screen if you use it daily.

## What changed in this build
- Fixed taps at the bottom of the screen: the bottom tab bar was invisible but still
  capturing taps, so buttons near it did nothing. The bar no longer blocks them.
- Bottom content now clears the bar with room to spare.
- Added a **Guide** tab to every dashboard: how to use it in three steps, the money
  basics worth knowing, and one honest sentence you can put in a portfolio.

## Honest scope
Local only. No login, no server, no sync between devices. Export the JSON backup
(top-right arrow) before clearing site data or changing phones.
