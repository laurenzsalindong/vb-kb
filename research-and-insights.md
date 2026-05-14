# Research & Insights

## Low Value Users Research

*Source: Product Research — Low Value Customers | Customer Lifecycle Tribe | July 2025*
*Methodology: Phase 1 qualitative interviews (N=8, UAE/QA/EG) + Phase 2 survey (N=700, UAE/QA/EG)*

### Who Are Low Value Customers (LVCs)?

LVCs are not low-frequency food delivery users overall — they are high-frequency users who order via other means (group accounts, partner devices, competitor apps).

| Characteristic | Detail |
|---|---|
| Group living | ~60% live in smaller groups (colleagues, spouse, flatmates) |
| Income | ~55% below 10k AED monthly household income |
| Order frequency | At least 2x/week — but not on individual talabat accounts |
| Price sensitivity | Delivery fee represents a significant % of order total at this AOV level |
| App behaviour | Browse talabat weekly to compare prices and explore offers — rarely to order |

### Two LVC Personas

**Persona 1 — Doesn't see value in talabat:**
- Uses talabat only to compare offers; prefers competitor apps
- Locked in via competitor subscription bundles
- Core frustration: compounded effect of talabat fee structure + lack of personalised offers + higher item pricing vs. competitors
- Hardest to move; requires fundamental repositioning on value

**Persona 2 — Sees value but orders collectively:**
- Uses talabat for group orders (especially in Qatar where alternatives are limited) or urgent grocery needs
- Core frustration: delivery fee on small/individual orders
- Opportunity: products that drive individual-level usage (MFO, Postpaid, Health & Beauty)

### Market Dynamics

| Market | LVC Behaviour | Time to Mid-Value |
|---|---|---|
| UAE | Highest competitor-led abandonment | ~2.1 months |
| Qatar | Lowest abandonment; limited app alternatives | ~1.8 months (fastest) |
| Egypt | Competitor abandonment moderate; also slow to upgrade | ~1.9 months |

### Key Findings

- Despite low individual order frequency, LVCs report using the talabat app at least once a week — primarily for price comparison and offer browsing
- Free delivery and Super Saver collection tiles drive the most engagement within verticals (HoF); homepage propositions like MFO are largely missed
- Grocery exploration is concentrated in search and item-level pricing — not browsing
- Incentive-seeking behaviour is pervasive but often leads to abandonment when no offer is found

### Strategic Recommendations

- **Reward frequency, not just order value** — current Pro MOV of 30 AED and per-order delivery fee structure are misaligned with this segment
- **Products for individual needs**: MFO, Postpaid, Health & Beauty, Snacks & Beverages, Desserts are highest-fit verticals
- **Surface value within verticals** (HoF, search), not just on the homepage
- Avoid Pro/Rewards pushes to this segment — 30 AED MOV is a conversion barrier, not a motivator

---

## Segmented Homescreen Insights

*Source: Customer Lifecycle Tribe | Q1–Q3 2025*

### Overview

The Lifecycle Tribe sandboxed 30% of homescreen traffic to test segmented experiences via the **PageRanker** — a framework enabling dynamic homescreen ranking by user segment. The remaining 70% served as BAU control.

### Experiment Evolution

| Phase | Approach | Key Learning |
|---|---|---|
| Baseline | One homescreen for all users | Status quo — no segmentation |
| Experiment 1 (1x) | 1 unique home per segment | Segmentation can influence platform metrics |
| Experiment 2 (10x) | 10 home variants per segment, model selects best | Segment-level objectives can be impacted; engagement can be driven from home |

### Segmented Homescreen Results (10% traffic, model-recommended variant)

| Segment | Key Metric Uplift |
|---|---|
| Prospects | +6.91% HS CTR, +1.07% activations, +5.66% HS orders, +6.38% GEM Revenue |
| New Customers | +15.36% HS CTR, -0.05% orders, +0.55% GMV (~+€5.4M yearly) |
| LVC | +20.1% HS orders, +39.49% HS CTR, -0.01% profit per user |
| MVC | +22.32% HS orders |
| HVC | +0.59% HS CTR, +1.66% acquisitions, +2.88% 2nd order, +1.71% session visits |

MVC + HVC combined: **+€10M QC uplift** from engagement-optimised homescreen.

### Prospect Homescreen Rollout

New prospect-specific homescreen ranking deployed across markets with the following component order:

| Component | Market Availability |
|---|---|
| HVA component | All markets |
| Prospect ACB | All markets except Iraq |
| GEMS | Experiment live in QA & KW |
| Yalla Explore | Live in AE, KW, QA, BH, OM |
| Meals for One | All markets (positioned under GEMS in KW) |
| DineOut Deals | AE only |

**Removed from prospect view**: tPro component and Rewards + Voucher wallet — both deemed irrelevant pre-first-order.

### Key Convictions (as of Q3 2025)

- Segmented homescreens demonstrably drive engagement and growth — validated
- Impact of re-ranking diminishes for certain segments over time; E2E experience improvements are required alongside homescreen optimisation
- Prospect segment responds strongly to incentives — an incentivised ACB variant is planned for Q4
- Misclassification risk: a portion of "activated" users are ordering collectively under one account, inflating activation metrics

---

## Topline Acceleration Analysis

*Source: Topline Acceleration Weekly Task Force | Mar–Apr 2026*

### Business Context

April 2026 revenue run-rate tracking **-4% vs. budget**, driven by a combination of geopolitical headwinds across markets and product execution gaps.

### Market-Level OKR Risk (Apr 2026)

| Market | Status | Primary Driver |
|---|---|---|
| AE | MAUs & Acquisitions at risk | Resident base not recovered; tourist drop from war impact |
| BH | All OKRs at risk | Drop in Saudi visitors and tourists |
| IQ | QC MAU at risk | Delayed tMart store launches |
| JO | Acquisitions impacted | War impact |
| KW | All OKRs at risk | Affordability gap (CMM action in progress) |
| OM | All OKRs impacted | Rider inspections |
| QA | All OKRs at risk | Beyond geopolitical — QA turnaround project active with CBO office |
| EG | Expected to offset | QC MAU outperforming; buffer for regional targets |

### Missions (Churn Prevention & Reactivation)

- **Churn Prevention Mission** (Frequency Droppers): Live in AE, BH, KW
  - +1.5% incremental platform orders per user (stat sig)
  - -1.3% AOV per customer
  - +0.07 incremental GMV
- **Reactivation Mission**: Building and launching for churned users in KW, AE, QA, BH
- Design principle: maintain real-world incentive environment in experiments; exclude only Bento users to avoid double incentivisation

### Best Seller (All-in-One Property) Findings

The Best Seller swimlane experiment in UAE (50/50 split) established a baseline with mixed results:

- **What worked**: +3.4% Best Seller orders; +1.36% incentivised item orders per user; 6% avg CTR
- **What didn't**: No segment-specific patterns; market-fit problem — the lane reached everyone, solving no specific problem for a specific user
- **Revenue cannibalization**: Display Ads -4.8% (~€0.5M annual); Sponsored Deals -2.3% (~€1.1M annual) — users skip HoF and SD by going directly through the swimlane
- **Relevance gap**: 'Burgers' are the #1 impression at 8AM (16% of impressions) — wrong context for 20% of the day
- **Quality issue**: Only 30% of items are true Top 10; 50% of vendors are HQ. HQ vendors drive 2.11% CTR vs 1.67% for LQ vendors
- **UX gap**: 83% of swimlane clicks result in no add-to-cart; 52% of tPro drop-offs fail to hit free delivery MOV

### Strategic Direction

- Focus shift: **conversion optimisation** over exposure expansion
- Move from vendor-first to item-first selection logic in swimlane
- Enable Time-of-Day (ToD) targeting (breakfast first) to fix relevance gap
- Swimlane expansion to QA, EG, OM, JO — pending IP approval and POS unblocking
- CPC base-bid impressions growing +4.9% — improving conversion on these impressions is the primary offset strategy for ad revenue losses

### Eid al-Adha 2025 Benchmark (Reference)

- WAU up ~6% during Eid week vs. pre-Eid baseline
- Acquisitions spiked +44% vs. pre-Eid baseline; ~34% retained beyond 90 days
- 60K Eid-acquired customers retained 90+ days (vs. 47K pre-Eid cohort)
- Orders up 3.5% during Eid week, driven primarily by WAU growth
- Reactivation growth was primarily incentive-led; W1 retention in line with historical trends
