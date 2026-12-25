# Shopify Markets SEO & Multi-Locale Engineering Kit

Open-source Liquid templates, technical SEO diagnostic checklists, and 2026 live storefront benchmark findings maintained by **Hiro Lin ([@lhiro](https://github.com/lhiro))** — founder of **[LocaleSafe](https://localesafe.com)**.

> Run a free 20-second read-only HTML telemetry audit on any Shopify storefront (zero store login required): **[https://localesafe.com](https://localesafe.com)**

---

## What’s Inside

| File | Purpose |
| :--- | :--- |
| [`templates/agents.md.liquid`](./templates/agents.md.liquid) | **2026 Canonical Shopify Agent Discovery Override** — controls `/agents.md`, `/llms.txt`, and `/llms-full.txt` together using Shopify's restricted `agents.*` Liquid context (`shop`, `collections`, and `shop.published_locales` render blank in agent templates!). |
| [`templates/llms.txt.liquid`](./templates/llms.txt.liquid) | Optional `/llms.txt`-only override (also uses Shopify's restricted `agents.*` object) when `/llms.txt` must diverge from `/agents.md`. |
| [`snippets/hreflang-conflict-checklist.md`](./snippets/hreflang-conflict-checklist.md) | Step-by-step Liquid debugging runbook to eliminate duplicate `hreflang` codes, `/en-xx/` subfolder cannibalization, non-self canonicals, and orphaned Weglot/Transcy/Langify scripts on a duplicate staging theme. |
| [`benchmarks/2026-12-shopify-42-stores-summary.md`](./benchmarks/2026-12-shopify-42-stores-summary.md) | Sanitized Dec 2026 telemetry summary across 42 live cross-border Shopify storefronts and 86 recent 1–3★ translation-app reviews. |

---

## Free Companion Utilities (No Login)

- **Markets SEO & Hreflang Auditor**: https://localesafe.com/
- **Sitemap-Based Weglot Word-Count Calculator**: https://localesafe.com/tools/weglot-calculator
- **4-Field Shopify Currency Formatter (HTML + Plain-Text Email)**: https://localesafe.com/tools/currency-format
- **2026 Shopify `llms.txt.liquid` Studio & Live Inspector**: https://localesafe.com/tools/llms-txt

---

## License

MIT — free to copy into your own Shopify duplicate staging theme. Always preview on an unpublished duplicate theme before publishing live.
