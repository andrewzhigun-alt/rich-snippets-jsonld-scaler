# Rich Snippets & Product JSON-LD Scaler

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Domain: Schema.org & Rich Snippets](https://img.shields.io/badge/Domain-Schema.org%20%26%20JSON--LD-emerald.svg)](#the-5-schema-integrity-pillars)
[![Part of: Web Product Growth Skills](https://img.shields.io/badge/Suite-Web%20Product%20Growth%20Skills-purple.svg)](#web-product-growth-skills-suite)

An engineering-grade AI skill (`SKILL.md`) for scaling **`Product` JSON-LD structured data** across multi-locale SaaS, digital products, and programmatic SEO landing pages—without currency mismatches, phantom ratings, or copy-pasted review blocks.

Built from a real production rollout across **6 locales (`US`, `DE`, `FR`, `ES`, `IT`, `PL`)** with localized `EUR`/`USD` digital merchant offers, case images, and **cluster-segmented 4.8-star reviews**.

---

## The 5 Schema Integrity Pillars

```text
┌────────────────────────────────────────────────────────────────────────┐
│                      5 SCHEMA INTEGRITY PILLARS                        │
├────────────────────────────────────────────────────────────────────────┤
│ 1. UI-to-Schema Parity (Visible Reviews & Checkout Price Sync)         │
│ 2. Multi-Locale Currency & Digital Merchant Offers (EUR / USD)         │
│ 3. Cluster-Segmented Reviews & Aggregate Ratings (No Global Spam)      │
│ 4. Centralized Schema Factory (lib/productSchema.ts + reviewsData.ts)  │
│ 5. Rich Results Validation & Canonical URL/Image Hygiene               │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```text
rich-snippets-jsonld-scaler/
├── README.md                                 # Repository guide & suite overview
├── SKILL.md                                  # Core AI agent skill specification
├── LICENSE                                   # MIT License
├── .gitignore
├── templates/
│   ├── 01-schema-matrix-brief.md             # Blank JSON-LD audit brief
│   └── 02-jsonld-audit-report-template.md    # Clean Markdown audit report template
└── examples/
    ├── vectormaker-schema-brief.md           # Production case study: 6-locale schema brief
    ├── vectormaker-jsonld-audit-report.md    # Production case study: parity & cluster audit
    └── vectormaker-mitigation-log.md         # Production case study: productSchema.ts & rollout
```

---

## How to Install and Use

### 1. In AI-Assisted IDEs (Antigravity, Cursor, Windsurf)
Copy `SKILL.md` into your project's agent skills directory:

```bash
mkdir -p .agents/skills/rich-snippets-jsonld-scaler
cp ~/Developer/rich-snippets-jsonld-scaler/SKILL.md .agents/skills/rich-snippets-jsonld-scaler/SKILL.md
```

### 2. In Claude Projects / Custom GPTs
1. Create a Project or Custom GPT named **Rich Snippets & Product JSON-LD Scaler**.
2. Paste `SKILL.md` into the System Instructions.
3. Attach `templates/01-schema-matrix-brief.md` as reference knowledge.

### 3. Quick-Start Execution Prompt

```markdown
Act as the Rich Snippets & Product JSON-LD Scaler defined in SKILL.md.
Audit the attached schema matrix brief across all 5 Schema Integrity Pillars.
Flag UI-to-Schema mismatches, currency errors across locales, and unsegmented review blocks.
Design a centralized schema factory and 72-hour rollout plan.
```

---

## Web Product Growth Skills Suite

| Skill | Focus | Status |
| :--- | :--- | :--- |
| [web-product-premortem](https://github.com/andrewzhigun-alt/web-product-premortem) | Pre-launch risk audit across SEO, UX, paywall, performance & billing | Live |
| [multilocale-pseo-architect](https://github.com/andrewzhigun-alt/multilocale-pseo-architect) | Multi-locale pSEO, 301 anti-cannibalization, `hreflang` & zero-orphan crawl | Live |
| **rich-snippets-jsonld-scaler** | Scaling localized `Product` JSON-LD with EUR/USD offers & cluster reviews | **Current** |
| [local-market-competitor-benchmark](https://github.com/andrewzhigun-alt/local-market-competitor-benchmark) | Country-level competitor & keyword cluster research before locale launch | Live |
| [utility-saas-cro-auditor](https://github.com/andrewzhigun-alt/utility-saas-cro-auditor) | Above-the-fold dropzone UX, pricing alignment & conversion optimization | Live |
