## Overview

Talabat's Homescreen Operating Model (HS OM), signed off Q1 2025 and owned by the Customer Lifecycle Tribe (CLT), governs how the homescreen is prioritized and operated across P&T and business teams in 9 MENA markets. Three focus areas: clearer standards for HS initiatives, clearer ownership across P&T and business, and clearer decision-making through data.

---

## Governance & Ownership

### Decision-Making Body: HomeCo

**Homescreen Co (HomeCo)** runs **bi-weekly**. Decision makers: CPO, COO, CBO. Inform tier: ExCo N-1s. CLT drives the narrative. Decisions are published via `#tlb_homescreen_public` and email. Any ACB or HS placement requests outside the standard process must go through HomeCo.

### P&T Ownership Matrix

| Domain | Owns on Homescreen |
|---|---|
| CLT (Homescreen) | Segments, show/hide components, ranking, orchestration |
| Food F&D | Food Discovery, Meals for One (MFO) |
| Groceries | Grocery Discovery |
| AdEx | Display Ads |
| FinTech & Growth | GEMs / VFD exposure |
| Marketing | Boosted Bento, Bento Box, campaign exposure |
| Growth | NBA Customers |

CLT owns **orchestration** (segments, show/hide, ranking) for all components. Domain teams own component-level design, tech, experimentation, alignment, and rollout.

---

## Traffic Split & Experimentation Structure

The homescreen traffic is structured in a **70 / 20 / 10** split:

| Bucket | Share | Purpose |
|---|---|---|
| BAU | 70% | Supports immediate business decisions; all experiments run here |
| Playground | 20% | Lifecycle targeting and ranking experiments; segmentation unlocks |
| Holdout | 10% | Measures long-term incremental GMV impact; assessed quarterly |

Within the 30% non-BAU traffic, a portion runs **segmented / randomized rank experiments** per user segment. CLT determines which segment and rank a component occupies in the 30% zone.

**Measurement cadence**: Playground = 4–6 weeks; Experiments = 2–3 weeks; Holdout = quarterly. **Success metrics**: HS incremental orders (primary), CTR/CVR (leading indicators), NCR (guardrail). Attribution: last-click.

---

## Initiative Process & Standards

### Initiative Lifecycle

| Stage | Action | Owner | Cadence / Deadline |
|---|---|---|---|
| Proposal | Submit/update HS initiative brief in tracker | Initiative owner | 2 weeks before launch |
| Review | Signed off by HS Data, Design, Tech | Homescreen team | Every mid-week |
| Qualify for Tradeoff | Initiative is HS sign-off ready + rollout ready | Initiative owner | 2 weeks before launch week |
| Tradeoff Decision | HomeCo decides; HS recommends; owner clarifies | HomeCo, HS, Initiative owner | Weekly |
| Run & Analyze | Initiative runs; mitigation plan ready | Initiative owner | Per experiment plan |
| Rollout | Final decision: extend, mitigate, full rollout, or rollback | Initiative owner | Rollout date |

### Tradeoff Framework

Triggered when >1 HS initiatives in the same market have overlapping start/end periods. Assessment criteria: same user segment, same position/rank, competing objectives, readiness to launch, expected impact. Recourse: sequence initiatives, run in parallel, adjust segments/periods, or full go/no-go.

### Requirements to Get on Homescreen

All P&T teams must submit a complete brief covering: problem statement, ABC alignment, audience strategy (segment + size), expected incremental impact, ads revenue guardrail plan, experiment plan (dates, markets, sample size), tracking specs (impressions, clicks, orders), and HS dashboard instrumentation before deployment.

---

## Homescreen Layout & Slot Structure

### Default Slot Order (as of Nov 2025)

| Position | Component |
|---|---|
| 1 (first fold) | Boosted Banner or ACB (top priority campaign) |
| 2 | HVA Component |
| 3 | GEMS, Yalla Explore, QC Spotlight, MFO, MFG, Rewards & Pro |
| 4 | Bento Box |
| 5 | Display Ads |

- **UAE, KUW, QAT**: Keeta markets — layout may vary based on HomeCo decisions as of Nov 2025
- **Prospects segment** (0 platform orders in last 365 days): Sandboxed via Activation domain; may see a separate Prospect ACB and different experiences
- Seasonal headers, vertical navigation, and animated search are placed based on Regional Brand's campaign tier guidance

---

## ACB (Actionable Campaign Banner)

### What It Is

The ACB (also called Automated/Algorithm-based Content Banner) promotes vendor campaigns on the homescreen through three elements: a **content header**, a **vendor swimlane**, and a **collection deeplink**. It lives at **Position 1** of the homescreen (first fold, between HVA and Meals for One).

Performance benchmark vs. Boosted Bento (UAE Food Flash Sale / KUW KPP A/B test, May 2025):
- HS CVR: **+3.7%**
- HS Orders: **+3.3%**
- HS CPC Revenue: **+90.1%**

ACB outperforms Boosted Bento on conversions; Boosted Bento drives stronger click engagement.

### ACB Types

| Type | Use Case | Configuration Tool |
|---|---|---|
| Incentivized ACB (`home-campaign-spotlight`) | tPro Days, campaigns with dynamic offers | Market swimlane portal > Others > home-campaign-spotlight |
| Static ACB (`Food ACB`) | Ramadan, non-incentivized campaigns | Swimlane portal > home-config-remix |

All users receive **only one** of Incentivized ACB or Static ACB at a time, per allocation guidelines.

### When to Use the ACB

Top priority campaign criteria (all must apply):
- Best offers during the campaign period
- Vendors have high area coverage
- Significant marketing budget relative to market peers
- Multi-channel: CRM, off-app, in-app

**Allocation rule**: ACB + Boosted Bento combined = **max 3 times per month**. Campaigns must be planned and signed off before the month starts.

Priority campaign types eligible for ACB:
- Seasonal: Ramadan, Back-to-School
- Regional: Pro Days
- Local: Best Seller, Flash Sale

If a top priority campaign doesn't match viable ACB campaign types, **Boosted Bento is used as fallback**.

---

## ACB Configuration (Content Ops)

### Configuration Process

| Step | Action | Owner | Deadline |
|---|---|---|---|
| Planning | Align on top campaign allocation for the month | Local & Regional marketing | 2 weeks before month starts |
| Brief | Submit complete brief via Airtable | Local marketing | 8 working days before live |
| Create & Finalize Content | Draft/revise header content, vendors, deeplink | Content Studio + Local marketing | 6 working days before live |
| Test & Configure | Test deeplink; configure in Screen Ops portal | Content Operations | 3 working days before live |

### Complete Brief Checklist

A brief is only valid if it:
- Is submitted in Airtable (Bento Box and ACB briefs live in the same form)
- Includes complete assets: HD key visuals, champion SKUs, graphics (no GDrive links — local files only)
- Has a correctly configured deeplink, tested before submission
- Contains campaign context and references
- Is submitted 8 working days before the live date (late = fallback applies)
- Has no dummy values

### Key Configuration Fields

**Incentivized ACB fields** (in swimlane portal):
- Background Color
- Background Image
- Custom Field1 — collection name
- Custom Field2 — collection deeplink with tracking syntax
- Custom Field3 — collection ID

**Static ACB fields** (in swimlane portal):
- Additional filters > id (uses chain id)
- Background Image
- Custom Field2 — collection deeplink with tracking syntax + other functions

**Vendor requirements**: Collection must include **at least 4 vendors** with high area coverage. Deeplink must be live on the campaign date.

**Vendor sequence for Static ACB**: Vendors are sequenced first downward then rightward in the swimlane grid.

### Image URL Syntax (Locale & Country Codes)

| Parameter | Values |
|---|---|
| Locale | `en` (English), `ar` (Arabic), `ku` (Kurdish) |
| Country | `are` (UAE), `kwt` (KUW), `qat` (QAT), `bhr` (BAH), `omn` (OM), `jor` (JOR), `egy` (EGY), `irq` (IRQ) |

### Testing Protocol

Before going live:
1. Enter an active **experiment preview flag** in Screen Ops
2. Set live date to current date (test only; no real traffic)
3. Verify: no broken collection, correct vendors, correct offers, content displays correctly, works in all languages

After successful test:
1. Revert live date to intended date
2. Remove test experiment flag
3. Confirm intended segments and rank
4. Publish

### Responsibility Split

| Element | Owner |
|---|---|
| Campaign brief | Local marketing |
| Header content creation | Content Studio |
| Collection deeplink | Local marketing |
| Component configuration + live/re-rank | Content Operations |
