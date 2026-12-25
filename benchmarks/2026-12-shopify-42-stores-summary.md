# Dec 2026 Cross-Border Shopify Multi-Locale Telemetry Benchmark (n = 42 Stores, 86 Reviews)

Methodology & sanitized summary compiled by **Hiro Lin ([@lhiro](https://github.com/lhiro))** for [LocaleSafe](https://localesafe.com).

## 1. Live Storefront HTML Telemetry (n = 42 Active Shopify Stores)
- **64.3% (27/42)** emitted at least 1 verifiable multi-locale technical SEO or localization leak.
- **28.6% (12/42)** suffered from Shopify Markets `/en-xx/` duplicate English subfolder bloat (up to 27 competing subfolders on one EU store).
- **21.4% (9/42)** served completely untranslated English `<title>` tags on non-English localized homepages.
- **16.7% (7/42)** emitted zero `hreflang` tags on the storefront root.
- **95.2% (40/42)** loaded 3rd-party conversion widgets (Judge.me, Klaviyo, Loox, PageFly, GemPages) vulnerable to untranslated strings or bulk-translate metafield corruption.
- **100% (12/12 re-sampled Dec 25)** served Shopify’s universal ~5.7 KB WebMCP `/llms.txt` boilerplate returning `HTTP 200`, confirming that legacy Admin URL Redirects to CDN files no longer override `/llms.txt` (native `templates/llms.txt.liquid` is required).

## 2. Recent 1–3★ Shopify App Store Complaints (n = 86, 2025Q4–2026)
Across 7 major localization apps (Weglot, Translate & Adapt, Transcy, LangShop, Hextom, Langify, T Lab):
1. **59.3%** — 3rd-party widgets, checkout strings, or metafields (e.g. Judge.me JSON) skipped or corrupted.
2. **36.0%** — Unexpected word-count / SKU-cap billing jumps (including €49 → €300/mo overnight jumps) or post-uninstall billing/URL residue.
3. **27.9%** — Duplicated products inheriting stale translations or bulk auto-translate overwriting manual human edits.
4. **15.1%** — Direct `hreflang`, canonical, or localized URL 404 failures.

Run a live read-only check on your own store: https://localesafe.com/
