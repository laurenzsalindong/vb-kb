## Personalization 2026

### Strategic Direction

Talabat's 2026 personalization strategy moves from manual screen optimization to a full experience orchestration engine across four capabilities: (1) Screen Ranker for data-driven component ordering, (2) unified in-app and CRM campaign orchestration, (3) transparent decisioning via a Personalization Portal, and (4) structured experimentation and continuous learning.

### Key Problem Spaces (Q2 2026)

- **Manual placement on Home and VLP:** ~€20M QC GMV unrealized. Q4 data: +39.49% CTR for HVCs, +22.32% orders/user when ranking is optimized.
- **No decision transparency:** Stakeholders can't see why decisions are made → low trust → manual overrides persist.
- **No unified experimentation:** Isolated launches, unreliable learnings, no cross-market reuse.
- **Coarse personalization:** Only HVC/MVC segments; no context, behavior, or intent signals; no NBA layer.
- **Fragmented surfaces/channels:** Home, VLP, HoF, HoG, and CRM operate in silos — conflicting user signals.

### Screen Ranker

Screen Ranker dynamically ranks Home Screen components for MVC and HVC segments. The model (trained on an 11-variant multivariate experiment) separates position bias (rank 1 gets more clicks regardless of content) from relevance (component type × user segment).

**Q4 learnings:** Full rollout drove GMV uplift but caused -€3M CPC impact (Order Again swimlane cannibalized ad placements). Narrowing to MVC + HVC with Order Again de-ranked preserved ~95% of the GMV upside while cutting CPC impact to -€580K.

**Q2 experiment (live Apr 23, 2026):** All markets except UAE. 33/33/33 split — Variant 1 fixes Campaign Carousel at top and re-ranks remaining; Variant 2 ranks all components including the Carousel. Duration: 6 weeks. Target: +€7M incremental GMV.

**Continuous learning:** Traffic splits into control, training (~10%), and rollout groups. The training group feeds ongoing model refinement — transforming Screen Ranker from a static optimization into a self-improving system.

### Supporting Initiatives

- **Coffee tile (UAE):** Replaces DineOut tile during 8–11 AM. Tests contextual placement as a demand-capture lever for a high-intent category.
- **GenAI time-context metadata:** LLM-generated time-of-day item tags (breakfast, dinner, etc.) from DH food ontology BigQuery. Feeds Screen Ranker with richer contextual signals; long-term integration via DH GMS.
- **Next Best Action (NBA) discovery:** Q2 defines the conceptual framework — what action, for which user, at what moment — as the foundation for moving from ranking to decisioning in H2.
- **Personalization Orchestrator Portal MVP:** Read-first dashboard showing live Screen Ranker experiments, section-level metrics, rollout vs. control comparison, and market/segment filtering. Goal: reduce stakeholder friction and build trust in system-driven decisions.

---

## Blitz Campaigns

### Overview

Project Blitz (Customer Lifecycle Tribe) decentralizes campaign exposure, enabling local marketing teams to independently configure the Campaign Carousel without routing through central Content Operations. Central ownership was slowing speed-to-market; Blitz shifts accountability to local teams while ContentOps moves to an enabler role.

### Campaign Carousel — What It Is

A rotating banner in position 1 on the Home Screen (boosted Bento capability). Users see a maximum of 3 relevant campaigns per day, determined by:

- **Target segment** — who the campaign is eligible for
- **Availability** — whether the campaign's offering is active for the user
- **Stack priority** — the market-set rank among competing banners

The carousel replaces the 3-slot Bento Box structure. Instead of planning per slot, local teams choose their top campaigns and Carousel handles prioritization.

### Campaign Types

| Type | Applicable To |
|---|---|
| Single Vendor (promotion, new vendor, exclusive) | Food, tMart, Grocery, Q-Commerce |
| Collection (seasonal, flash sale, local branded) | Food, Grocery, tMart item collections |
| Ecosystem Product (Pro, Rewards, PostPaid, DineOut) | Platform acquisition/engagement campaigns |

Out of scope: Donations, service delays, small-budget campaigns with no significant marketing investment.

**No fallbacks:** If no campaigns meet the criteria, the carousel does not show a fallback. Unused space should be directed to other channels (nav, CRM, collections).

---

## Blitz on Homescreen — Local Configuration

### Operating Model Shift (as of Nov 19, 2025)

Local Marketing owns end-to-end campaign performance. ContentOps is now an enabler, not a gatekeeper.

| Step | Owner | Tool | Timing |
|---|---|---|---|
| Planning | Local Marketing | Airtable | Discretionary |
| Campaign brief | Local Marketing | Airtable | 8 working days before live |
| Create & finalize content | Content Studio + Local | Airtable | 6 working days before live |
| Test & configure | Local Marketing (was: ContentOps) | Strapi | 3 working days before live |

### Configuration Steps (Strapi)

1. **Create component** — Strapi Component Builder → CampaignBanner. Fill Market, Product, Landing Page, Languages. Complete Set-up, Content, Destination, Targeting sections.
2. **Preview** — Market Folder → Homescreen Campaign Banner. Add entry, set rank/schedule, click Save → Preview. Do not publish yet.
3. **Validate** — Confirm correct content, landing experience, and targeting/deeplinks.
4. **Publish** — Only after preview validated.

### Usage Guidelines

- Only use approved campaign types (see taxonomy above)
- Avoid running the same banner for more than 3 days (banner blindness)
- All top campaigns must use Carousel; ACB reserved for Pro Days; Bento Box deprecated; NPL banner phased out
- Keeta markets configure directly; non-Keeta markets use ContentOps as facilitator (Phase 1B piloted in Kuwait)

---

## Stacked Vertical Navigation Governance

### Purpose

Govern the Stacked Vertical Navigation component on Home to enable faster local decisions while maintaining user experience quality. This is an operational framework — it does not redefine core verticals or long-term nav architecture.

### Layout Logic

8 available verticals → stacked navigation. Fewer than 8 → single row (scrollable if more than 4 tiles). A vertical shows only if it passes the visibility filter: minimum vendor density, vendors currently open, and vertical enabled for that market. Exception: Food, Pickup, and Donations always show regardless of density.

### Fixed Order Rules

The first three verticals are always locked, in this sequence:

1. Food
2. tMart
3. Groceries

Positions 4+ are market-owned and can be customized within governance rules.

### Governance Rules

- Maximum 9 verticals per market
- Maximum 3 verticals can have tags (UI clutter guardrail)
- Titles cannot change; tags can
- Slots 1–3 fixed (Food, tMart, Groceries) — no reordering
- Slots 4+ are market-owned; require local/regional stakeholder alignment
- Icon changes: case-by-case via CLT design team
- New or unlisted verticals: contact CLT (Flossie Reynolds, Emily Thomas, Laurenz Salindong) before requesting

### Change Request Process

Path: Requestor aligns stakeholders → Local POC briefs → HS Product Ops/PM reviews → HS Tech deploys. Covers: add/replace/remove vertical, title, tag, position (slots 4+), deeplink. Incomplete requests are not actioned.

### Success Metrics

Primary: stable or increasing component-level and launcher-level CTR/CVR. Guardrail: overall Homescreen CTR/CVR. Operational: one POC per market, all decisions tracked in Airtable.
