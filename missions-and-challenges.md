## What are Missions & Challenges

Missions (also referred to as Challenges) are a structured **Effort × Reward** mechanism designed to reinforce repeat behaviour — not trigger one-off actions. Unlike vouchers that reduce the price of a single transaction, Missions give users a clear, time-bound set of goals and reward them only after completing all defined steps.

**Core mechanic**: The goal-gradient effect — users accelerate their behaviour as they approach a visible reward. Reward is earned after completion, not upfront.

Missions are not a replacement for vouchers or incentives. They are a complementary lever that fills the gap between reactive discounting (short-term) and subscription programs (long-term commitment).

**Where Missions sit in the loyalty framework**:
- **Sprints (Missions/Challenges)**: Short-term, time-bound challenges to incentivise specific behaviours and create momentum
- **Marathon (Loyalty Tiers)**: Longer-term, progression-based tiered program for sustained engagement

---

## Product Mechanics

| Mechanic | How it works |
|---|---|
| Reward timing | Reward is unlocked only after all steps are completed (not during) |
| Reward scaling | Higher effort → higher expected reward |
| Progress visibility | Stamp/step UI in-app showing progress toward goal |
| Triggers | Contextual — surfaced when a user shows adjacent intent |
| Expiry | Time-bound window (e.g. 7 days); missions expire if not completed |
| Comms | Push notification on enrolment, progress reminders, reward unlock |
| Fraud / cancellations | Order cancellations revert step progress (consistent with stamp card logic) |

**Reward types**:
- Monetary: voucher (fixed amount), cashback
- Non-monetary: free tPro subscription month, badges, loyalty tier acceleration

**Reward funding sources**:
- Talabat-funded
- Vendor-funded
- Brand-funded (e.g. a Nestle branded mission on tMart)

**Mission construct example (Churn Prevention)**:
- Target: frequency dropper who placed 1 order in the last 10 days
- Goal: reach platform order target within 7 days (2 / 4 / 7 orders depending on frequency bucket)
- Reward: AED 30 voucher (AE), KWD 3 (KW) with 90% redemption rate assumption
- CPIO target: ~EUR 6 per incremental order

---

## Targeting & Eligibility

Missions are only effective when the user has demonstrated **adjacent intent**. The decision tree:

1. **Has the user shown intent for the desired behaviour?** (recent activity, prior habit, high engagement)
   - No intent → do NOT use Missions; use awareness, discovery, or trial incentives instead
2. **Is the desired behaviour adjacent to their current habit?**
   - Not adjacent → avoid Missions (leap too large, reward cost too high)
3. **What habit stage is the user in?**

| Habit Stage | Mission Type | Design |
|---|---|---|
| Almost there / has tried before | Habit Completion Mission | Single-step or low effort; completion framing |
| Recently active but inconsistent | Habit Reinforcement Mission | 2–3 repetitions required; reward after repeat |
| Recently lapsed / reactivated | Habit Reactivation Mission | Structured repeat program; prevent re-churn |

**Do NOT use Missions when**:
- The goal is a single action with no sequence to reward
- The target behaviour is already continuous and unconditional
- The user has shown no prior intent for the required behaviour

**Frequency segmentation for targeting (Mission 1 example)**:

| Segment | Weekly orders threshold | Mission goal (orders/7 days) |
|---|---|---|
| Low frequency | ≤ 1.5 orders/week | 2 orders |
| Mid frequency | ≤ 3.5 orders/week | 4 orders |
| High frequency | > 3.5 orders/week | 7 orders |

**Exclusions**: Users in the Bento campaign segment are excluded to avoid double incentivisation. Exclusion logic uses "selective exclusions" — only the most expensive/overlapping CRM flows are removed, not the full incentive environment.

---

## Use Cases & Mission Types

**Platform lifecycle use cases**:
- Churn Prevention (frequency droppers): users with dropping MoM frequency + 1 order in last 10 days — LIVE
- Reactivation: churned users following market-specific churn definition — LIVE
- Time of Day: ordering at specific meal occasions (breakfast, coffee, lunch)
- Premium Vendor: increase total spend with premium vendors
- Multivertical / Eid: cross-vertical exploration (Food + QC + Dineout)

**QC-specific use cases**:
- Fresh & UF Mission: increase QC order frequency
- Weekly Spend Mission: increase QC total spend
- Branded Missions: brand-funded (e.g. Nestle repeat purchase)

**Ecosystem / tPro use cases**:
- Benefit Adoption Mission: use all tPro benefits (FD, ED, QC exclusives)
- tPro QC Cross-sell: get Food-active tPro users to place their first QC order
- Unlock tPro Trial: drive subscription sign-up through usage milestones
- Tier Multiplier: accelerate loyalty tier progression

---

## Briefing Inputs

When briefing a Mission campaign, the following inputs are required:

| Input | Description |
|---|---|
| Objective | What behaviour change are we driving? (frequency / AOV / cross-sell / engagement) |
| Target audience | Lifecycle stage, vertical activity, subscription status, recency (e.g. 1+ order in last 10 days) |
| Adjacent behaviour | What has the user already done that makes this Mission relevant? |
| Mission construct | Steps required, sequence (parallel vs sequential), time window (e.g. 7 days) |
| Effort calibration | Steps set at baseline +20% stretch vs user's highest recent weekly frequency |
| Reward type | Monetary (voucher/cashback) or non-monetary (tPro, badges) |
| Reward value | Must scale with effort; sized relative to CPIO target |
| Reward funding | Talabat / vendor / brand |
| Exclusions | Which CRM flows to exclude to prevent double incentivisation |
| Markets | Which markets to activate (current live: KW, AE, QA, BH; pipeline: IQ, EG, JO, OM) |
| Experiment design | Control/treatment split (typically 50/50), sample size, duration, kill-switch flag |
| Primary metrics | Orders per user, GMV per user, mission completion rate, voucher redemption rate |
| Guardrails | Platform CPC, CPIO, cancellation rate, contact rate |

---

## Commercial Model

**Cost structure**:
- Missions are outcome-rewarded: cost is only incurred when a user completes all steps
- Voucher redemption rate assumption: ~90% of completed missions result in voucher use
- Partial completions generate order uplift with zero reward cost

**Market reward values (Mission 1 — Churn Prevention)**:

| Market | Reward (local currency) | MOV | EUR:LC rate |
|---|---|---|---|
| UAE | AED 30 | AED 50 | 0.233 |
| Kuwait | KWD 3 | KWD 5 | 2.776 |
| Bahrain | BHD 3 | BHD 5 | 2.261 |
| Qatar | QAR 30 | QAR 50 | 0.234 |

**GMV opportunity sizing (Mission 1 — 100% rollout simulation)**:
- Expected incremental orders: ~52K–78K orders across KW/AE/BH/QA
- Expected incremental GMV: EUR ~740K–1.2M
- Experiment cost (50% control): EUR ~115K–154K
- CPIO: EUR ~3–7 depending on market and frequency bucket

**Funding principle**: Talabat funds the base reward; vendor or brand funding is available for category-specific or brand missions, making those campaigns cost-neutral or net positive for the platform.

**Scaling constraint**: The V1 system required manual user list extraction per campaign. The V2 direction is a dynamic framework with automated targeting, mission generation, and reward optimisation — removing the manual overhead that prevented scale in the previous tRewards iteration.
