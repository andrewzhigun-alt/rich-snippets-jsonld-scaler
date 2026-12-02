# Product JSON-LD & Rich Snippets Audit Report — VectorMaker

**Product:** VectorMaker  
**Locales Audited:** `en` (US), `de`, `fr`, `es`, `it`, `pl`

---

## 1. Schema Inventory & Architecture Summary
- **Routes Covered:** Localized homepages (`app/page.tsx`, `app/{de,fr,es,it,pl}/page.tsx`), pricing pages (`/pricing`, `/de/preise`, `/es/precios`, `/fr/tarifs`, `/it/prezzi`, `/pl/cennik`), and programmatic converter routes (`ProgrammaticLandingShell.tsx`, `image-to-embroidery-dst`, `image-to-embroidery-pes`).
- **Primary Risks Identified:** Unsegmented testimonials shared across unrelated converter clusters; incomplete `Product` JSON-LD on EU pricing/home routes; missing digital merchant offers and case images in US schema.

---

## 2. 🔴 Parity & Currency Audit

| Locale | Route / Cluster | Currency (UI vs Schema) | Rating Sync | Status | Engineering Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `en` (US) | Home, `/pricing`, Embroidery | `USD` | 4.8-star sync needed | `CRITICAL` | Enrich `lib/productSchema.ts` with case images, digital merchant offers, and synced 4.8 reviews |
| `de`, `fr`, `es`, `it`, `pl` | Home & `/preise`, `/tarifs`, `/precios`, `/prezzi`, `/cennik` | `EUR` | Needed full EU rollout | `CRITICAL` | Scale complete `Product` JSON-LD with `EUR` offers, images, 4.8 reviews, and localized quote typography |
| All 6 Locales | `ProgrammaticLandingShell` & `MakerReviewsSection` | `USD` / `EUR` | Shared global reviews | `SCALE` | Split reviews and `aggregateRating` by cluster in `config/reviewsData.ts` |

---

## 3. 🧩 Cluster Review Segmentation Plan
- **Centralized Store:** Move review data out of UI components (`MakerReviewsSection.tsx`) into `config/reviewsData.ts`.
- **Cluster Segmentation:** Split maker reviews and `aggregateRating` by cluster across all 6 locales so embroidery, laser, plotter, and utility pages emit cluster-relevant reviews.
- **Typography:** Localize quotation marks per EU locale (`de`, `fr`, `es`, `it`, `pl`).

---

## 4. 72-Hour Execution Plan
1. **Phase 1 (US Baseline):** Upgrade `lib/productSchema.ts` for US home, pricing, and embroidery pages with case images, digital merchant offers, and synced 4.8-star reviews.
2. **Phase 2 (EU Scale):** Roll out `EUR` offers, images, 4.8 reviews, and localized quote typography across `de`, `fr`, `es`, `it`, and `pl`.
3. **Phase 3 (Cluster Split):** Refactor `config/reviewsData.ts`, `MakerReviewsSection.tsx`, `ProgrammaticLandingShell.tsx`, and `lib/productSchema.ts` to segment reviews and `aggregateRating` by cluster across all 6 locales.
