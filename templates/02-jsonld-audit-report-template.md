# Product JSON-LD & Rich Snippets Audit Report

**Product:** `[Product Name]`  
**Audit Date:** `[YYYY-MM-DD]`  
**Locales Audited:** `[e.g., EN, DE, FR, ES, IT, PL]`

---

## 1. Schema Inventory & Architecture Summary
- **Routes Covered:** `[Home, Pricing, Programmatic Clusters]`
- **Primary Risks Identified:** `[1–2 sentence summary]`

---

## 2. 🔴 Parity & Currency Audit

| Locale | Route / Cluster | Currency (UI vs Schema) | Rating Sync | Status | Engineering Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `[de]` | `[/de/preise]` | `[EUR vs USD]` | `[Desynced]` | `CRITICAL` | `[Emit EUR Offer via productSchema.ts]` |

---

## 3. 🧩 Cluster Review Segmentation Plan
- **Cluster A:** `[Target rating & specific review count]`
- **Cluster B:** `[Target rating & specific review count]`
- **Typography & Localization:** `[Quote style per locale]`

---

## 4. 🏗️ Centralized Schema Factory Architecture
- **Schema Builder:** `[e.g., lib/productSchema.ts]`
- **Review Data Store:** `[e.g., config/reviewsData.ts]`
- **Shared Shell Injection:** `[e.g., ProgrammaticLandingShell.tsx]`

---

## 5. 72-Hour Execution Plan
1. **Priority 1 (`CRITICAL`):** `[Centralize schema builder & fix currency/UI parity]`
2. **Priority 2 (`SCALE`):** `[Roll out across all EU locales & pricing pages]`
3. **Priority 3 (`SEGMENT`):** `[Split reviews and aggregateRating by cluster]`
