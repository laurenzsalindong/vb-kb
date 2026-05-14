# Markets

Talabat operates across 9 MENA markets. This file documents per-market rules, component availability, seasonal campaign specs (Ramadan, Eid, Valentine's Day, Mother's Day), and governance responsibilities.

---

## Market Overview

| Market | Code | Currency | Notes |
|--------|------|----------|-------|
| UAE | UAE | AED | Default market; English primary; DineOut removed during Ramadan/Pre-Ramadan |
| Saudi Arabia | KSA | SAR | Arabic primary; Vision 2030 sensitivity |
| Kuwait | KUW | KWD | Recycled MFG as 'Ramadan Meals' swimlane; conservative consumer norms |
| Bahrain | BAH | BHD | Bilingual; fintech-forward |
| Qatar | QAT | QAR | Premium positioning |
| Oman | OM | OMR | Price-sensitive |
| Egypt | EGY | EGP | High volume; Arabic primary; Mother's Day not applicable |
| Jordan | JOR | JOD | Arabic primary |
| Iraq | IRQ | IQD | Emerging market; Arabic primary |

---

## Per-Market Rules

### UAE-Specific
- DineOut launcher is **removed** during Pre-Ramadan and Ramadan phases
- Yalla Explore is removed to reduce clutter during Ramadan
- Ramadan food swimlane combines savoury items into a single **Ramadan Items** swimlane (not split Iftar/Suhoor)
- Additionally runs a **Gathering Items** swimlane during Ramadan
- Desserts swimlane only shows between Iftar start and end of Suhoor hours

### Kuwait-Specific
- MFG (Meals For Gatherings) is **recycled and rebranded** as 'Ramadan Meals' — serves as both Iftar and Suhoor swimlane
- During fasting hours: MFG is boosted
- During non-fasting hours: MFG is deranked
- MFG sticks to weekly rotations at price point of **3.5 KWD**

### Egypt, Kuwait, Iraq — Mother's Day
- Mother's Day home segments and headers are **not applicable** for EGY, KUW, and IRQ
- No Mother's Day components are deployed to these three markets

---

## Ramadan Campaign — Component Availability by Market

### Home Segments (Eid Phase)
Pre-configured markets: UAE, KUW, IRQ, OM, EGY, BAH, QAT, JOR

### Seasonal Headers (Eid Phase)
Pre-configured markets: UAE, KUW, IRQ, OM, EGY, BAH, QAT
- Total headers per market for full Ramadan season: **4**
  - 1 for Pre-Ramadan
  - 2 for Ramadan (Iftar & Suhoor variants)
  - 1 for Eid

### Vertical Navigation
- Pre-configured for **all markets** across all phases
- 1 set of verticals per phase (3 sets total per market for entire Ramadan)
- Local team selects which verticals; Regional Design leads visual direction

### Splash Screens
- 1 splash per phase per market (3 total for full Ramadan season)
- Targets all users; not segmented
- Regional content and design leads; local teams sense-check copy

### Mother's Day — Home Segments
Pre-configured markets: UAE, OM, BAH, QAT, JOR
Not needed: KUW, IRQ, EGY

### Mother's Day — Seasonal Headers
Pre-configured markets: UAE, OM, BAH, QAT
Not needed: KUW, IRQ, EGY; QAT uses "With You Scenario"

---

## Ramadan Campaigns

### Phase Structure

| Phase | Approximate Timing (2026) |
|-------|--------------------------|
| Pre-Ramadan | Jan 26 |
| Ramadan | Feb 16 |
| Eid | Mar 19–21 |

### Swimlane Hours — Market-Specific Peak Windows

Each market defines its own Iftar and Suhoor peak windows. The following defaults apply:

- **Iftar swimlane activates at 06:00 AM** across all markets
- Iftar peak hours: market-defined (e.g. afternoon cutoff ~3 PM)
- Suhoor peak hours: market-defined start and end times
- **Suhoor concludes at 05:59 AM** across all markets (immediately before 06:00 Iftar activation)
- UAE and Oman run a **Gathering** swimlane alongside Iftar/Suhoor
- Qatar, Bahrain, Kuwait, Egypt, Jordan, Iraq use standard Iftar and Suhoor split

### Desserts Swimlane Logic (All Markets)
- Iftar Peak: Desserts boosted, ranked 2nd behind Iftar swimlane
- Gap period (Iftar peak end → Suhoor peak start): Desserts are the only boosted swimlane
- Suhoor Peak: Desserts boosted, ranked 2nd behind Suhoor swimlane
- All other times: Desserts active at standard ranking (2nd position)
- **UAE exception**: Desserts only show between Iftar start and end of Suhoor

### Segmentation Logic
Ramadan components are segmented across 4 user profiles:

| Segment | Pro Status | QC Status | Key Difference |
|---------|-----------|-----------|----------------|
| A | Not on Pro | Not on QC | Flash sales for new-to-QC; no pro boosters on food |
| B | Not on Pro | On QC | Categories per vendor; no pro boosters |
| C | On Pro | Not using QC | Pro boosters on food; QC exposure prioritised |
| D | On Pro | Already using QC | Pro exclusive deals on gHome; pro boosters on food |

### Fasting vs. Non-Fasting Hours Strategy
- **During fasting hours**: QC leads; food swimlanes shift to Iftar Meals/Desserts
- **After fasting cutoff** (market-defined, e.g. ~3 PM): Food strategies take priority over QC to drive a balanced marketplace

### Pro Days During Ramadan
- Number of Pro Days is locally driven (varies by market)
- All Pro Days follow the same QC ↔ Pro segmentation as the Ramadan phase
- Pro customers: purple takeover with Ramadan messaging + food menu deals with pro-exclusive discount
- Non-Pro customers: purple takeover with Ramadan messaging + food swimlane showing "price if you were Pro"
- tMart not shown on Pro Days (capability not available)

---

## Seasonal Exceptions

### Valentine's Day (overlaps Pre-Ramadan or Ramadan)
- **Under Pre-Ramadan**: Retain Pre-Ramadan splash and header; add Valentine's vertical launcher (flowers deep link); hero flowers in campaign carousel; retheme Meals For One
- **Full Valentine's takeover**: Valentine's splash + orange hearts header on tHome, HOF, gHome; ACB recycled as fixed slots (no CPC) sold to flower vendors; retheme Meals For One

### Eid Phase
- 3-day window with minimal scheduling flexibility
- Food prioritised above QC on all screens
- 2 hero food swimlanes on homescreen: **Gathering Meals** and **Sweets/Desserts**
- Minimum 5 unique vendors required per swimlane for it to be visible to users
- QC: continues same commercial levers — Flash Sales, tPro, Shop in Shop, Flyers deals
- tMart: Snacking and Gifting focus
- Local Shops: Sweets, Cakes, and Flowers
- No TOD (time-of-day) segmentation during Eid

### Mother's Day (follows Eid)
- **Under Eid theming**: Add flowers vertical launcher; use carousel to hero flowers; retheme Meals For One; QC follows Eid segments
- **Full Mother's Day takeover**: Mother's Day splash + orange hearts header; ACB recycled as fixed slots for vendors; theme must say "Mother's Day" not just "Flowers"
- Markets not participating: KUW, IRQ, EGY

---

## Governance

### Regional Responsibilities
- Propose commercial big bets (QC, Food, tPro) and monitor execution
- Own app experience integration across tHome, gHome, Home of Food
- Lead splash screen, seasonal header, and vertical navigation design
- Extend commercial plan to regional CRM and PM marketing channels

### Local Market Responsibilities
- Own and execute commercial plans
- Define brand messaging and deliver final creative assets
- Manage locally owned components: Bento banners, campaign carousels, collections, Ramadan Shop, ad-hoc slots
- Coordinate and confirm vendor Ramadan operating hours (minimum 45 days before Ramadan start)
- Confirm and manage Ramadan/Eid start and end dates; manage timing transitions throughout the period
- Local POCs review per-market component lists and flag gaps before go-live
- Source Eid commercial items between March 2–18; go-live March 19–21

### Communication Channels
Market-specific homescreen coordination happens in **#homescreen-[market]** Slack channels.
