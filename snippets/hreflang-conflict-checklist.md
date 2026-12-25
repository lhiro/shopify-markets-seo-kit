# Shopify Multi-Locale Hreflang & Canonical Cleanup Checklist

Always duplicate your active theme first (**Online Store → Themes → `...` → Duplicate**) before editing Liquid code.

## 1. Duplicate `hreflang` Codes (e.g. `de`, `fr`, `nl` emitted twice)
**Symptom**: View Source (`⌘U`) shows two `<link rel="alternate" hreflang="de" ...>` tags pointing to different URLs or origins. Google discards conflicting clusters.

**Where to check**:
1. Open `layout/theme.liquid` and search for:
   - `weglot_hreftags`
   - `transcy` / `transcy-hreflang`
   - `langify` / `ly-languages`
   - `langshop`
   - Custom `{% for locale in ... %}` loops printing `<link rel="alternate" hreflang=`
2. Remember: Shopify Markets already injects native `hreflang` tags automatically inside `{{ content_for_header }}`.
3. Keep **exactly one** authoritative emitter (prefer Shopify Markets native) and comment out the overlapping snippet on your duplicate theme.

## 2. `/en-xx/` Duplicate English Subfolder Cannibalization
**Symptom**: Dozens of `/en-de`, `/en-fr`, `/en-es`, `/en-nl` folders serving identical English copy.
1. Go to **Settings → Markets**.
2. Keep localized non-English subfolders (`/de`, `/fr`, `/es`, `/ja`) active for markets you actually translate.
3. Consolidate identical English-only EU markets under a single English web presence instead of spinning up 15–27 separate `/en-xx/` subfolders.

## 3. Non-Self Canonicals on Localized Storefronts
**Symptom**: `/de` outputs `<link rel="canonical" href="https://yourstore.com/">` instead of `https://yourstore.com/de`.
1. Check `layout/theme.liquid` for `<link rel="canonical" href="{{ canonical_url }}">`.
2. Ensure no legacy SEO snippet hardcodes `{{ shop.url }}` instead of `{{ canonical_url }}`.

## 4. Safe Verification
1. Inspect your live or staging URL via [LocaleSafe Free Auditor](https://localesafe.com/) or `curl -sS https://yourstore.com/de | grep -iE 'hreflang|canonical'`.
2. Confirm every localized route returns `HTTP 200`, matching `<html lang="...">`, self-referencing canonical, and bidirectional `hreflang` tags.
