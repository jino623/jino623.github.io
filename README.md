# 단비아트 · DANBI ART — Seoul studio hub

Source for **[jino623.github.io](https://jino623.github.io/)** — the storefront hub of a one-person
studio in Seoul selling digital goods and studio tools in English and Korean (KR/EN).

Two product lines, two free tools and one free web app:

| Page | What it is |
|---|---|
| [jino623.github.io](https://jino623.github.io/) | Hub: both paid packs, both free tools, one page |
| [freelance-os](https://jino623.github.io/freelance-os/) | Free calculator: what a freelancer actually keeps from an overseas payment after platform fee, FX spread, 3.3% withholding and May income tax. No signup, nothing leaves the browser. |
| [studio](https://jino623.github.io/studio/) | One-page service: e-commerce PDP conversion redesign for food & supplement sellers in Korea (free purchase-resistance diagnosis → copy & structure kit → 5-day sprint). |
| [danbi-focus](https://jino623.github.io/danbi-focus/) | Free focus timer web app: focus timer & lap stopwatch, four-channel white-noise mixer (rain, fireplace, waves, focus noise), weekly study planner, focus stats and four themes. Opens in the browser; records stay on the device. |

## Digital products (Gumroad, instant download)

| Product | Price | Contents |
|---|---|---|
| [Seoul Modernist — Risograph Editorial Illustration Pack (6)](https://jinoispooh.gumroad.com/l/seoul-modernist-risograph-pack) | $14.99 | 6 PNG illustrations (864×1152, sRGB, no watermark), 6 A4 print files at 300 dpi (2481×3508), contact sheet, personal & commercial licence. Four-ink risograph palette: cream, terracotta, cobalt, sage. AI-assisted, hand-curated — disclosed on the product page. |
| [Slow Morning Duo — 2 Mini Risograph Prints (A4)](https://jinoispooh.gumroad.com/l/mini-print-duo) | $3.99 | Two A4 print files at 300 dpi (2481×3508, ratio 1:1.41): Weekend Cafe Ritual and Botanical Ceramic Still Life, plus a print guide and licence. Entry-level duo from the Seoul Modernist collection. AI-assisted, hand-curated — disclosed on the product page. |
| [Global Studio Suite — Invoice, Proposal, Brief & Settlement Ledger (KR/EN)](https://jinoispooh.gumroad.com/l/global-studio-suite) | $10 | Four single-file HTML documents: invoice (USD/EUR/KRW, export 0% / withholding 3.3% / VAT 10%), project proposal, client brief, settlement ledger. Korean ↔ English toggle, autosave in the browser, A4 print to PDF. Hand-coded, no install, no account. |
| [Seoul Modernist + Global Studio Creator Bundle (10-in-1)](https://jinoispooh.gumroad.com/l/seoul-creator-bundle) | $21.99 | Both packs — Seoul Modernist ($14.99) + Global Studio Suite ($10) = $24.99 separately, so $3.00 off together. |

Also on the storefront: a 2027 planner kit ($14) and a free starter kit ($0+).

Storefront: **[jinoispooh.gumroad.com](https://jinoispooh.gumroad.com/)**

## Keywords this repo is about

digital products · risograph-style art prints · printable wall art · Korean design / Seoul ·
freelance invoice template · proposal & client brief templates · bilingual KR/EN documents ·
solo studio tools · GitHub Pages static site (no build step, no framework, no tracking) ·
프리랜서 3.3% 실수령액 계산기 · 크몽 수수료 계산기 · 업워크·파이버 외주 정산 역산

## Structure

```
index.html            hub (single file, inline CSS/JS)
danbi-focus/          free focus timer web app (single file, PWA manifest)
freelance-os/         free payout calculator (single file) + og.png
studio/               one-page service site (single file)
assets/               product images used by the pages
robots.txt            allow all + sitemap pointer
sitemap.xml           /, /danbi-focus/, /freelance-os/, /studio/
```

Every page is a single self-contained HTML file: no build step, no CDN, no external fonts,
no analytics. Pages are served by GitHub Pages from `main`.
