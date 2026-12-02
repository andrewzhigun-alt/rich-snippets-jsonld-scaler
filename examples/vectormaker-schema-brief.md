# Rich Snippets & Product JSON-LD — VectorMaker Input Brief

## 1. Product & Tech Stack
- **Product Name / Domain:** VectorMaker (`vector-maker`)
- **Framework:** Next.js App Router (Static Export)
- **Checkout / MoR:** Paddle (`Maker Pack` & `Studio Pro`)

## 2. Locales & Pricing Matrix (6 Locales)
| Locale | URL Prefix | UI Currency | Pricing Route |
| :--- | :--- | :--- | :--- |
| `en` | `/` | `USD` | `/pricing` |
| `de` | `/de` | `EUR` | `/de/preise` |
| `fr` | `/fr` | `EUR` | `/fr/tarifs` |
| `es` | `/es` | `EUR` | `/es/precios` |
| `it` | `/it` | `EUR` | `/it/prezzi` |
| `pl` | `/pl` | `EUR` | `/pl/cennik` |

## 3. Product Clusters & Reviews
- **Embroidery Cluster:** `/convert/image-to-embroidery-dst`, `/convert/image-to-embroidery-pes`, and localized equivalents
- **Laser / Plotter / Utilities Clusters:** `ProgrammaticLandingShell.tsx`-powered routes across all 6 locales
- **Initial State:** US schema lacked enriched case images and digital merchant offers; EU locales needed unified `EUR` offers and localized quote typography; reviews were not segmented by cluster across all 6 locales.
