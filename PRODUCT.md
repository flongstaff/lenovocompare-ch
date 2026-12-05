# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primarily the author: a Switzerland-based buyer researching Lenovo laptops for their own purchases. The tool is public (GitHub Pages), but public use is a side benefit, not the design target. Typical session: shortlist models across lineups, compare specs and scores side by side, check Linux support, then sanity-check CHF prices before going to a Swiss retailer.

## Product Purpose

A local-first comparison tool for 124 Lenovo laptops (ThinkPad, IdeaPad Pro, Legion, Yoga; 2018–2025) in the Swiss market. Success means answering "which of these is the better buy for me, at this CHF price?" faster and with more confidence than juggling PSREF, review sites, and price aggregators.

## Positioning

The combination, not any single feature:

- **Cross-lineup scoring**: absolute 6-dimension scores (Performance, Display, Memory, Connectivity, Portability, Value) put a ThinkPad, a Legion, and a Yoga on one scale. Scores are intentionally not normalized per lineup.
- **Swiss CHF pricing**: CH-specific seed prices, baselines (MSRP / typical / historical low), buy/wait deal signals, and Swiss retailer links.
- **Linux compatibility**: per-model certified distros, kernel, and driver notes.
- **Local-first, no tracking**: static site, no accounts, no external APIs at runtime; user prices live in the browser.

## Operating Context

- Routes: home grid with lineup/series filters, `/model/[id]` detail, `/compare` (up to 4 models), `/pricing`, `/hardware` (CPU/GPU guide), `/deals`.
- Used on desktop for deep comparison; mobile has swipeable compare cards.
- Sources consulted alongside: Lenovo PSREF, NotebookCheck / LaptopMedia reviews (outbound links), Digitec, Brack, Toppreise, Ricardo, Tutti (outbound search links).

## Capabilities and Constraints

- Static export (`output: "export"`), deployed to GitHub Pages. No server runtime.
- Specs hardcoded from public PSREF data. No automated collection from retailers whose robots.txt/ToS forbid it; the deal scanner uses Ricardo.ch only, politely.
- Pricing is user-contributed (localStorage + curated seed prices), never scraped. Import/export of prices is supported.
- Currency CHF with `de-CH` number formatting.
- UI language: English only today. DE/FR/IT localisation is a planned future requirement, so copy and layouts must stay i18n-ready (no hardcoded string concatenation, room for longer German/French labels).
- Compare max: 4 models. Compare selection persists per tab (sessionStorage).
- Terminology: lineup (ThinkPad / IdeaPad Pro / Legion / Yoga), series (e.g. X1, T, P, L, E; Legion 5/7/Pro/Slim), iGPU / dGPU, gaming tier.

## Brand Commitments

- Name: **LenovoCompare CH**. Independent project; footer carries a Lenovo trademark notice and data-source attribution. Must never imply Lenovo affiliation.

## Evidence on Hand

- Data: `data/laptops.ts` (124 models), CPU/GPU benchmarks, per-model chassis benchmarks, Linux compat, editorial, seed prices, price baselines, hardware guide.
- Screenshots: `public/screenshots/` (home, detail, compare).
- Existing design notes: `design/signal-precision.md` + `.pdf` (a design philosophy document; not confirmed as binding during init).
- No testimonials, user counts, press, or partnerships exist. Do not fabricate any. Benchmarks partly include community estimates; label estimates as such.

## Product Principles

1. **Built for one demanding buyer.** Optimise for depth and speed of the author's own research over onboarding strangers.
2. **One scale across lineups.** Scores must stay comparable across ThinkPad, Legion, Yoga, IdeaPad Pro; never hide a lineup's weakness by rescaling.
3. **Swiss reality over global MSRP.** CHF prices and local retailers are first-class, not an afterthought.
4. **Honest data.** Source, date, and confidence of specs, benchmarks, and prices stay visible; estimates are never presented as measurements.
5. **Nothing leaves the browser.** No tracking, no accounts, no runtime external calls.

## Accessibility & Inclusion

WCAG 2.2 AA is a hard requirement across all routes, including charts (text alternatives / data tables for recharts visualisations), keyboard access to filters and compare, and contrast on the dark theme.
