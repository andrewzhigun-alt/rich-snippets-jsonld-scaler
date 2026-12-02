---
name: rich-snippets-jsonld-scaler
description: >
  Rich Snippets & Product JSON-LD Scaler for multi-locale SaaS, digital products, and
  programmatic SEO landing pages. Audits Schema.org compliance, localized EUR/USD merchant
  offers, cluster-segmented reviews & aggregateRating parity, and UI-to-Schema consistency.
license: MIT
metadata:
  version: 1.0.0
  category: seo-and-structured-data
  domain: schema-org-and-rich-results
  updated: 2026-12-02
  tech-stack: json-ld, schema-org, rich-snippets, product-schema, nextjs, i18n
  tags:
    - json-ld
    - schema-org
    - rich-snippets
    - structured-data
    - product-schema
    - technical-seo
    - nextjs-seo
---

# Rich Snippets & Product JSON-LD Scaler

## Overview

Most SaaS and programmatic SEO sites either skip `Product` structured data completely or copy-paste a static JSON-LD snippet across every page. That breaks Google Rich Results eligibility: **currency mismatches** (`USD` schema on a `EUR` page), **phantom ratings** that don't match visible UI reviews, **missing digital merchant offers**, and **identical review blocks** repeated across unrelated feature clusters.

This skill audits and architects **centralized, locale-aware, cluster-segmented `Product` JSON-LD** across **5 Schema Integrity Pillars**.

**Language Rule:** Always generate the audit report in the exact language used by the user in their prompt.

---

## The 5 Schema Integrity Pillars (Mandatory Audit)

### Pillar 1: UI-to-Schema Parity (Zero Phantom Data)
- **Visible Review Sync:** Every `review` and `aggregateRating` (`ratingValue`, `reviewCount`) inside JSON-LD must match the exact reviews rendered visibly on the page.
- **Price & Plan Parity:** `offers.price`, `priceCurrency`, and plan names in JSON-LD must match the visible pricing table and Merchant of Record checkout (e.g., Paddle / Stripe).

### Pillar 2: Multi-Locale Currency & Offer Localization
- **Strict Currency Alignment:** Each locale must emit its native `priceCurrency` (`USD` for US/EN, `EUR` for DE/FR/ES/IT/PL, etc.) and localized offer URLs.
- **Digital Merchant Readiness:** Include valid `Offer` / `AggregateOffer` fields (`availability`, `priceValidUntil` or clean digital delivery properties) and real product/case images (`image` array) so Merchant listings validate cleanly.

### Pillar 3: Cluster-Segmented Reviews & Aggregate Ratings
- **No Global Copy-Paste Reviews:** Split reviews and `aggregateRating` by functional cluster (e.g., *Embroidery DST/PES* vs. *Laser DXF* vs. *Plotter SVG*) across all locales, rather than repeating the same 3 generic testimonials on 80 programmatic pages.
- **Authentic Localization:** Localize reviewer context, quote typography (e.g., `«…»` for FR/ES/IT, `„…“` for DE/PL), and dates consistently.

### Pillar 4: Centralized Schema Factory Architecture
- **Single Source of Truth:** Replace inline `<script type="application/ld+json">` copy-pasting inside individual routes with a typed schema builder (e.g., `lib/productSchema.ts`) fed by structured review/pricing configs (`config/reviewsData.ts`).
- **Shell Integration:** Inject the schema cleanly through shared programmatic shells (`ProgrammaticLandingShell.tsx`) as well as localized homepages and pricing routes.

### Pillar 5: Rich Results Validation & Anti-Spam Safety
- **No Self-Serving Schema Violations:** Ensure `Product` / `SoftwareApplication` markup is only placed on pages representing a clear product/tool offer, not on generic blog posts or legal pages (`/privacy`, `/terms`, `/impressum`).
- **Image & URL Hygiene:** Every `image` and `url` in JSON-LD must resolve with `200 OK` to canonical localized URLs (never 301-redirected slugs).

---

## Classification & Triage Rules

1. **🔴 CRITICAL (Rich Results Disqualification / Manual Action Risk):**
   - `aggregateRating` in JSON-LD not visible on page, mismatched `priceCurrency` (`USD` on `EUR` checkout), or `Product` schema injected on legal/non-product pages.
2. **🟡 SCALE & SEGMENT (Fix Within 14 Days):**
   - Identical reviews shared across unrelated clusters, missing `image` arrays in `Product` schema, or duplicated inline JSON-LD across route files instead of a shared builder.
3. **🟢 DO NOT BUILD (Anti-Patterns):**
   - Fake/fabricated review counts or injecting `FAQPage` / `HowTo` spam where Google no longer renders rich snippets.

---

## Output Report Structure

1. **Schema Inventory & Architecture Summary:** Current JSON-LD coverage across home, pricing, and programmatic routes.
2. **🔴 Parity & Currency Audit (Markdown Table):**
   `| Locale | Route / Cluster | Currency (UI vs Schema) | Rating Sync | Status | Fix |`
3. **🧩 Cluster Review Segmentation Plan:** How reviews and `aggregateRating` should be split by product cluster across all locales.
4. **🏗️ Centralized Schema Factory Refactor:** Recommended `lib/productSchema.ts` + config architecture.
5. **72-Hour Execution Plan:** Priority implementation steps and Rich Results Test verification checklist.
