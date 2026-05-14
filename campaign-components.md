# Campaign Components

_Source: Campaign Component Playbook (Apr 2026), Home Carousel Campaign Guidelines (Nov 2025), Solving Campaigns Written Narrative (Mar 2026)_

---

## Component Types

Talabat's homescreen campaign components are organized by page surface. Each component has a defined SLA, ownership chain, and tooling configuration.

### tHome Components

| Component | SLA | Ramadan 2026 | Tool |
|---|---|---|---|
| Splash Screen | 2 weeks | Yes | Content Ops, Screen Ops |
| Seasonal Header | 2 weeks | Yes | Content Ops, Screen Ops |
| Vertical Navigation | 1 week | Yes | Content Ops, Screen Ops |
| Segmented tHome (user & time of day) | 1 week | Yes | Screen Ops |
| Campaign Carousel | 8 working days | Yes | Strapi |
| QC Flash Sale Item Swimlane | TBC | Yes | TBC |
| QC Vendor Swimlane | TBC | Yes | TBC |
| QC SIS Swimlane (Categories) | TBC | Yes | TBC |
| QC <> Pro Deals Swimlane | TBC | Yes | TBC |
| Food Items Swimlane | TBC | Yes | Hardcoded |
| Yalla Explore | 1 week | No | Disco Service |
| Food Vendor ACB | 8 working days | Yes | Disco Service, Screen Ops |
| Pro Slim Banner | BAU (no SLA) | BAU remained | Hardcoded |
| DineOut Vendor Swimlane | Case to case | No | Hardcoded |

### Home of Food (HOF) Components

| Component | SLA | Ramadan 2026 | Tool |
|---|---|---|---|
| Vendor List Banner | 8 working days | Yes | Strapi |
| OT IPM Banner | 8 working days | Yes | Strapi |

### gHome Components

| Component | SLA | Ramadan 2026 | Tool |
|---|---|---|---|
| Segmented gHome | TBC | Yes | TBC |
| QC Flash Sale Item Swimlane | TBC | Yes | TBC |
| QC <> Pro Deals Swimlane | TBC | Yes | TBC |
| QC SIS Swimlane (Categories) | TBC | Yes | TBC |
| NMR Banner | TBC | Yes | TBC |
| Big Brands Near You | TBC | BAU remained | TBC |
| Flyer Deals | TBC | Yes | TBC |
| Browse Stores Categories | TBC | Yes | TBC |
| Buy Again | TBC | Yes | TBC |

### Grocery VLP Components

| Component | SLA | Ramadan 2026 | Tool |
|---|---|---|---|
| Flyer Deals | TBC | Yes | TBC |
| Shop in Shop Banner | TBC | Yes | TBC |
| Collection Recipes | TBC | Yes | TBC |

### Food Home Components

| Component | SLA | Ramadan 2026 | Tool |
|---|---|---|---|
| Seasonal Header | TBC | Yes | Hardcoded |
| Food Collections List | TBC | Yes | Strapi |

---

## Asset Specifications

### Campaign Carousel — Card Specs

| Parameter | Value |
|---|---|
| Padding | 16px all around |
| Arabic font | Noto Sans Arabic |
| English font | TT Commons Pro |
| Export format | PNG @3x |

### Copy Limits by Campaign Type

#### Single Vendor (Food / QC)
- 1 vendor logo
- 1 image only (max 3 items/SKUs in the image)
- Maximum **40 characters** including spaces

#### Multi-Vendor Collection
- Max **3 vendor logos**
- Max **30 characters** including spaces
- No more than 2 lines of copy

#### Ecosystem Products (Pro core value / partnership / 1 vendor)
- 1 image only
- Image may include max 3 items/SKUs
- Maximum **35 characters** including spaces

#### Ecosystem — ADCB
- 1 image with max 3 cards
- Maximum **35 characters** including spaces

#### Ecosystem — DineOut
- 1 image with max 3 logos
- Maximum **35 characters** including spaces
- Maximum **2 offers**

#### Ecosystem — PostPaid
- 1 image with max 3 items/illustrations
- Maximum **35 characters** including spaces

### Arabic / Kurdish Copy Limits

| Element | Character Limit |
|---|---|
| Title | 32 characters (including spaces) |
| Subtitle | 60 characters (including spaces) |

> Note: Kurdish text runs longer than Arabic — validate overflow separately.

### Copy Structure

Every carousel banner uses two copy layers:
- **Primary message** — main point or key takeaway; the headline users remember
- **Secondary message** — supporting context or reinforcement; must not overshadow the primary

English benchmarks: ~12 characters for titles, ~14 characters for subtitles.

---

## Campaign Types

The carousel supports three campaign archetypes, each with distinct creative rules and landing requirements:

| Type | What it promotes | Applicable verticals |
|---|---|---|
| Single Vendor | One vendor, driving direct orders | Food, tMart, Grocery, other QC |
| Collection of Vendors | Multiple vendors, seasonal or branded campaigns | Food, Grocery, other QC |
| Ecosystem Product | Acquisition or engagement for a product | Pro, Rewards, DineOut (UAE), PostPaid (UAE), ADCB (UAE), Raffles |

### What the Carousel is NOT for
- Campaigns with relatively smaller investment
- Donations
- Service delay notifications (e.g. weather)
- NCR Ads

### Top Campaign Criteria
- Significant marketing budget with mixed-channel activation (in-app, off-app, CRM)
- User and area coverage >90% for single vendor; collective >90% across ≥4 brands for multi-vendor
- Exclusive or competitive offers — not generic awareness
- Cohesive visual and landing experience

---

## SLAs & Lead Times

### Component-Level SLAs (Apr 2026)

| SLA | Components |
|---|---|
| 2 weeks | Splash Screen, Seasonal Header (tHome) |
| 8 working days | Campaign Carousel, Food Vendor ACB, HOF Vendor List Banner, HOF OT IPM Banner |
| 1 week | Vertical Navigation, Segmented tHome, Yalla Explore |
| Case to case | DineOut Vendor Swimlane |
| TBC | All QC swimlanes, all gHome, Grocery VLP, Food Home components |

### Campaign Tier Lead Times

| Tier | Examples | Brief Lead Time | Product Involvement |
|---|---|---|---|
| Tier 1 — Flagship | Ramadan, White Friday, DSF, National Days | T-90 days minimum | Full: new capabilities can be scoped and built |
| Tier 2 — Structured | Valentine's, Back-to-School, recurring monthly promos | T-45 days | Standard: existing component toolkit only |
| Tier 3 — Self-serve | Flash sales, local market initiatives, ad-hoc promos | T-14 days (template-driven) | Self-serve: CMS only, no product ops involvement |

### End-to-End Campaign Timeline (Tier 1)

| Phase | Timing | Gate to Proceed |
|---|---|---|
| Brief & scoping | T-90 to T-75 | Brief signed off by Campaign Lead + Commercial |
| Supply priming | T-60 to T-30 | Supply scorecard Green ≥80% by T-30 |
| Demand activation | T-21 to T-0 | Full QA pass; no open P0/P1 issues |
| Live campaign | Day 0 → end | Continuous; war room if GMV >20% below target at Day 3 |
| Post-campaign | +14 to +28 days | Playbook published before next campaign brief |

### Content Approval Flow (Carousel)
Four steps, three mandatory approval phases:
1. Campaign plan approval → Regional Marketing
2. Content brief and landing proposal approval → Content Ops
3. Content revisions → Content Studio
4. Configuration → Content Ops / Local Marketing (tool-dependent)

---

## Ownership

### tHome — Roles by Component

| Component | Briefs / Allocates | Content Creation | Configures |
|---|---|---|---|
| Splash Screen | Reg Brand (design), Local (copy & message) | Content Studio | Content Ops, Screen Ops |
| Seasonal Header | Reg Brand (design), Local (copy & message) | Content Studio | Content Ops, Screen Ops |
| Vertical Navigation | Sequence & copy: Local; Icon design: Reg Design | Allocation: Local Mktg; Design: Content Studio | Content Ops, Screen Ops |
| Segmented tHome | Case to case | CLT Tribe | Content Ops, Screen Ops |
| Campaign Carousel | Local Marketing | Content Studio | Local Marketing |
| QC Flash Sale Item Swimlane | Local QC | Local QC | QC Product Ops |
| QC Vendor Swimlane | Local QC | Local QC | QC Product Ops |
| QC SIS Swimlane | Local QC | Local QC | QC Product Ops |
| QC <> Pro Deals Swimlane | Local QC | Local QC | QC Product Ops |
| Food Items Swimlane | Local Food Commercial | Local Food Commercial | Shopping Tech |
| Yalla Explore | Default: DH algorithms; Seasonal: Local Marketing | Default: DH algorithms; Seasonal: Local Marketing | CLT Product Ops |
| Food Vendor ACB | Local Marketing | Local Marketing / Content Studio | Content Ops |
| Pro Slim Banner | Pro P&T (Targeted) | Pro P&T (Targeted) | Pro P&T |
| DineOut Vendor Swimlane | DineOut P&T | DineOut P&T | DineOut P&T |

### HOF, gHome, Grocery VLP, Food Home — Ownership

| Surface | Component | Briefs / Allocates | Content Creation | Configures |
|---|---|---|---|---|
| Home of Food | Vendor List Banner | Regional Marketing | Regional Marketing / Content Studio | Content Ops |
| Home of Food | OT IPM Banner | Regional Marketing | Regional Marketing / Content Studio | Content Ops |
| gHome | Segmented gHome | QC P&T | QC P&T | QC P&T |
| gHome | QC Flash Sale / Pro Deals / SIS Swimlanes | Local QC | Local QC | QC P&T |
| gHome | NMR Banner | Local QC | Local QC | TBC |
| gHome | Big Brands Near You, Browse Stores, Buy Again | Local QC | Local QC | QC P&T |
| gHome | Flyer Deals | Local QC | Local QC | Content Ops |
| Grocery VLP | Flyer Deals, Shop in Shop Banner | Local QC | Local QC | Content Ops |
| Grocery VLP | Collection Recipes | Local QC | Local QC | Local QC |
| Food Home | Seasonal Header | Shopping P&T | Content Studio | Shopping P&T |
| Food Home | Food Collections List | Local Marketing | Local Marketing / Content Studio | Local Marketing |

### Strategic Roles

| Role | Responsibility |
|---|---|
| Regional Marketing & Commercial | Sets commercial big bets; guards brand consistency; activates CRM and push; defines which components are activated |
| Campaign P&T | Sets in-app component experience direction; delivers new product capabilities; ConOps as execution support |
| Local Teams | Execute local commercial plan; define market-specific messaging and creative; manage locally owned components |
| Campaign Conductor (proposed) | Runs campaign end-to-end — brief to post-retro; sits in Regional Marketing; coordinates Commercial, Product, and Local Markets |
| Campaign Performance & Analytics | Owns growth target cascade (L0→L3); live dashboard; post-campaign attribution; campaign log database |

---

## Tool Configuration

| Tool | Used For | Who Configures |
|---|---|---|
| **Strapi** | Campaign Carousel (tHome), HOF Vendor List Banner, HOF OT IPM Banner, Food Collections List | Local Marketing (Carousel), Content Ops (HOF) |
| **Screen Ops** | Splash Screen, Seasonal Header, Vertical Navigation, Segmented tHome, Food Vendor ACB | Content Ops, Screen Ops |
| **Disco Service** | Yalla Explore, Food Vendor ACB | CLT Product Ops (Yalla Explore), Content Ops (ACB) |
| **Hardcoded** | Food Items Swimlane, Pro Slim Banner, DineOut Vendor Swimlane, Food Home Seasonal Header | Respective P&T teams — no CMS interface |
| **Content Ops (general)** | gHome Flyer Deals, Grocery VLP Flyer Deals, Grocery VLP Shop in Shop Banner | Content Ops |

### Tool Notes
- **Strapi**: primary self-serve CMS for marketing-owned components. Local Marketing configures Carousel directly after Content Studio delivers assets.
- **Screen Ops**: handles all tHome takeover components alongside Content Ops — both must be in sync for seasonal header and splash.
- **Hardcoded components** (Pro Slim Banner, DineOut Vendor Swimlane, Food Items Swimlane, Food Home Seasonal Header): not configurable via CMS; changes require P&T.
- **Disco Service**: powers algorithmic placement for Yalla Explore; seasonal overrides require CLT Product Ops.
- HOF OT IPM Banner is managed via Strapi; confirm active configuration path with Content Ops.

---

## Landing Experience Guidelines

Each carousel campaign type has a required landing destination:

| Campaign Type | Required Landing | Avoid |
|---|---|---|
| Single Vendor | Vendor or item page with the relevant assortment/offer | Generic home pages |
| Collection of Vendors | Collection page with the relevant assortment and offer | Collection with 1 vendor only |
| Ecosystem Product | Benefit or collection pages with the relevant offer | Landing pages with no stated offer |

**Key rule**: If copy or creative highlights a specific offer, that offer must be live and accessible on the landing page. No surprises, no mismatched messaging.
