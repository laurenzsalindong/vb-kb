# PageRanker

## What is PageRanker

PageRanker is Talabat's framework for data-driven, segment-aware ranking of HomeScreen components. It is one of four experience orchestrators in the Customer Lifecycle Vision, alongside the Segmentation Framework, Content Engine, and Channel Orchestrator.

Its role: expose the right verticals, products, and tactics to the right customer at the right time — replacing one-size-fits-all HomeScreen layouts with personalized, segment-optimized configurations.

**Two core functions:**
- **Product Impact** — determine which HomeScreen component ranking best serves each customer segment's objective (acquisitions, activation, order frequency, profit)
- **Product Insights** — derive which component attributes drive performance per segment, to inform decisions across HomeScreen, campaign ops, and commercial teams

PageRanker began as a proof of concept on the HomeScreen. Success there creates the case for expansion to other screens across the user journey.

---

## Segment Strategy Map

Each customer segment has a distinct objective and corresponding HomeScreen strategy:

| Segment | Objective | Strategy | HomeScreen Bet |
|---|---|---|---|
| Prospect | First talabat order | Drive acquisition through incentives | Incentive components (GEMs, MFO) at top |
| New Customer | First 4 orders (activation) | Incentive + habit formation | Incentive components + Order Again Swimlane |
| Low Value Customer (LVC) | Increase order frequency | Incentives (test); reorder habits | Incentive discovery + Order Again Swimlane |
| Mid Value Customer (MVC) | Higher frequency | Multi-verticality + Pro adoption | QC exposure, tPro banner, Yalla Explore |
| High Value Customer (HVC) | Maximize value (profitability) | Multi-verticality + ecosystem products | QC, Bento (ecosystem), Dineout, Past Orders |

---

## How Ranking Works

PageRanker uses a **position-bias click model** trained via the Expectation-Maximization (EM) algorithm.

**Core model assumption:**

```
P(click | position, component features) = P(examine | position) × P(relevance | component features)
```

- `P(examine | position)` — probability a user sees the component at rank *k*, modeled as Bernoulli(p_k); captures position bias
- `P(relevance | component features)` — probability the user finds the component relevant, modeled as a sigmoid over a linear combination of feature weights: `σ(Aᵀ · θ)`

**Training:** EM algorithm iterates to maximize log-likelihood until convergence, jointly estimating position bias parameters and feature relevance weights.

**Output:** A **relevance score** per component per segment. Higher score = higher confidence the segment will engage. Score >0.5 is considered effective. The ranked relevance scores define the recommended HomeScreen configuration for that segment.

---

## Signals and Features

The feature set used to encode each HomeScreen component:

| Feature | Description |
|---|---|
| `food` | Component surfaces food vendors or items |
| `grocery` | Component surfaces grocery / QC content |
| `ecosystem` | Component links to broader talabat ecosystem (Dineout, tMart, etc.) |
| `vendor` | Component highlights specific vendors |
| `item` | Component highlights specific items |
| `offer` | Component contains deals, discounts, or promotions |
| `banner` | Component rendered as a banner format |
| `swimlane` | Component rendered as a horizontal scroll swimlane |

**Key insight from model output (HVCs):** High-value customers engage more with food and QC item-led components, respond to offers, and show higher engagement with swimlane format over banner format.

**Planned signal expansion:** Move beyond clicks to incorporate views and orders, with customizable weighting per engagement type (e.g., a food-order click weighted higher than a grocery click).

---

## Experiment Plan

PageRanker has run across four phases:

| Phase | Period | Scope | What Was Tested | Output |
|---|---|---|---|---|
| Phase 0 | Pre-PageRanker | All users | Single layout, no segmentation | Baseline; no segment insights |
| Phase 1: Enablement | Q2 2025 | All segments | 1 ranked configuration per segment | Confirmed segmented experiences drive orders; New Customer rollout approved |
| Phase 2: Scale | Q2 2025 | All segments | 10 HomeScreen variants per segment (20% traffic, 1 month) | Component engagement data at scale; directional acquisition uplift for Prospects |
| Phase 3: Decision Support | Q3 2025 | All segments | Framework-recommended optimal config per segment (A/B, 15%/15% split, Android + iOS, all markets) | Component engagement insights dashboard; validate framework recommendations |
| Phase 4: Automation | Q4 2025 | All segments | Continuous exploration; new/changing components auto-evaluated | Automated, continuous ranking recommendations per segment per market |

**Phase 3 experiment parameters:**
- Primary metric: HomeScreen CTR
- Guardrail metrics: Orders per user, GMV per user, eGPO, NCR, CPC revenue, GEMs revenue, Display Ads revenue
- Secondary metrics: HomeScreen CVR, HomeScreen orders per user, component CTR/CVR
- MDE: 1% | Traffic: 15%/15% | Platforms: Android + iOS | Markets: All
- Run dates: 28 Jul – 12 Aug | Experiment ID: `exp_homepage_traffic_split_prereq_3`

---

## Results and Outcomes

### Phase 1 Results (1 config per segment)

| Segment | Key Metrics | Conclusion |
|---|---|---|
| Prospects | +1.26% acquisitions, +9.22% GEMs revenue (both non-sig) | Incentive strategy promising; not yet rolled out — needs quality pairing |
| New Customers | +1.21% activations, +2.57% platform GMV (non-sig) | Strategy confirmed; rolled out |
| LVCs | -1.26% platform orders (non-sig) | Incentive strategy ineffective; pivot to MV or reorder tactics |
| MVCs | Flat orders; +1.26% non-food clicks (sig), +65% Pro banner clicks (sig) | Engagement present but not converting; content relevance gap |
| HVCs | Flat orders; +0.29% non-food clicks (sig), +0.33% QC orders (sig) | Frequency ceiling likely reached; shift focus to profitability |

### Phase 2 Results (10x variants — key findings by segment)

**Prospects**
- Affordability perception (not raw incentive exposure) drives acquisitions
- Swimlane format outperforms all others for engagement
- Bento Box on first fold consistently drops HS engagement and pushes users to HoF
- GEMs revenue did not increase despite conversion lift — deal visibility is awareness, not direct attribution

**New Customers**
- Segmented HomeScreen (control) outperformed all 10 variants
- Past Orders Swimlane elevated higher drove +10% component engagement — early habit formation signal

**HVCs**
- Past Orders Swimlane in first fold: +27% component engagement, +11% HS orders
- Bento Box at top reduces HS engagement (consistent across segments)
- QC Vendor Spotlight on first fold (Variant 1 only): positive QC engagement and acquisitions
- "Winning" Bento variant profit gain was driven by CPC revenue from HoF, not HS itself — short-term metric, churn risk

**LVCs**
- Incentive variants increased sessions but not orders — deal-seeking without conversion; offer relevance gap
- Bento Box top placement: lowest engagement across LVC variants
- QC at top reduces sessions and engagement (opposite of HVC behavior)
- Order Again Swimlane shows nascent reorder habits

**MVCs**
- All 10 variants underperformed control on order frequency
- Yalla Explore variants drove highest engagement (excluding Bento-top variants) — discovery-oriented segment behavior

### Cross-Segment Component Performance

| Component | Prospects | New Customers | LVCs | MVCs | HVCs |
|---|---|---|---|---|---|
| Swimlane (food/deals) | Best performer | Strong | Moderate | Strong (Yalla Explore) | Strong (Past Orders) |
| Bento Box | Worst (top fold) | Neutral | Worst (top fold) | Worst (top fold) | Weak (top fold) |
| GEMs / Incentives | Awareness only | Positive | Sessions up, no orders | Moderate | Flat |
| QC Vendor Spotlight | Not relevant | Moderate | Negative | Moderate | Positive (top fold) |
| Past Orders Swimlane | Not applicable | +10% engagement | +8% engagement | Neutral | +27% engagement |

---

## Decision Support Framework (Phase 3 Output)

The Phase 3 dashboard will surface:
- Optimal HomeScreen component sequence per segment
- Component CTR and CVR per segment
- Attribute-level insights explaining why components perform (or don't) for each segment
- Recommendations for component owners to improve ranking eligibility

**Conditions for Phase 4 automation:**
1. Decision framework demonstrably drives segment objectives (acquisitions, activation, orders)
2. Framework can guide component content optimization
3. Talabat-wide confidence (Product + MDs) in autonomous ranking decisions

**Risk:** Higher HomeScreen CTR may not translate to segment objective improvement — if this materializes, the model must optimize directly for the segment objective rather than clicks as a proxy.
