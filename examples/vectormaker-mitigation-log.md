# VectorMaker — Product JSON-LD Mitigation & Rollout Log

Summary of production commits in `vector-maker` scaling `Product` JSON-LD across all 6 locales (`en`, `de`, `fr`, `es`, `it`, `pl`).

---

## 1. US Product JSON-LD Enrichment (`commit a6725f0`)

- **Centralized Builder (`lib/productSchema.ts`):** Added enriched `Product` JSON-LD with case images, digital merchant offers (`USD`), and synced 4.8-star reviews.
- **Routes Updated:** `app/page.tsx`, `app/pricing/page.tsx`, `app/convert/image-to-embroidery-dst/page.tsx`, `app/convert/image-to-embroidery-pes/page.tsx`, `components/templates/ProgrammaticLandingShell.tsx`, and `components/testimonials/MakerReviewsSection.tsx`.

---

## 2. EU 5-Locale Rollout & Currency Localization (`commit f1704ba`)

Scaled complete `Product` JSON-LD (`EUR` offers, images, 4.8-star reviews) and localized quote typography across all 5 EU locales:
- **Germany:** `app/de/page.tsx`, `app/de/preise/page.tsx`
- **Spain:** `app/es/page.tsx`, `app/es/precios/page.tsx`
- **France:** `app/fr/page.tsx`, `app/fr/tarifs/page.tsx`
- **Italy:** `app/it/page.tsx`, `app/it/prezzi/page.tsx`
- **Poland:** `app/pl/page.tsx`, `app/pl/cennik/page.tsx`
- **Shared Modules:** Expanded `lib/productSchema.ts`, `components/pricing/PaymentMethodsBadge.tsx`, `components/templates/ProgrammaticLandingShell.tsx`, and `components/testimonials/MakerReviewsSection.tsx`.

---

## 3. Cluster-Segmented Reviews & Aggregate Ratings (`commit fc7d6c6`)

- **Centralized Data Store (`config/reviewsData.ts`):** Extracted 1,000+ lines of structured, localized review data out of `MakerReviewsSection.tsx`.
- **Cluster-Level Parity:** Split maker reviews and `aggregateRating` by product cluster across all 6 locales in `lib/productSchema.ts`, `ProgrammaticLandingShell.tsx`, `MakerReviewsSection.tsx`, and embroidery converter routes (`image-to-embroidery-dst`, `image-to-embroidery-pes`).
