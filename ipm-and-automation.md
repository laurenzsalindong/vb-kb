## IPM Overview

In-Platform Marketing (IPM) refers to Talabat's in-app banner placements that drive product and commercial campaigns. Three primary placements are actively managed:

| Placement | Location | Planning Cadence | Teams |
|---|---|---|---|
| Bento Box (Carousel) | Homescreen | Bi-weekly / Weekly | PMM, CMM, Content Studio, PoPs |
| Order Tracking Page (OTP) | Post-order screen | Monthly | PMM, Reg Product Growth, Content Studio |
| Food Vendor List (VL) | HoF Position 17 | Monthly | PMM, Content Studio, PoPs |

**RACI summary**: PMM owns allocation guidelines. ConOps owns campaign creation and execution. Content Studio handles assets. PoPs covers operations and troubleshooting.

---

## Allocation Guidelines

### Bento Box

**UAE** (32 banners total):
- Position 1: Ecosystem (+ tPro) + Food/QC critical campaigns
- Position 2: tMart + tPro
- Position 3: Food/QC + Local Shops + Ecosystem (Rewards, tPro, ADCB, DineOut, PostPaid)

**tPro Markets** — KW, OM, QA, BAH, JO, EGY (28 banners):
- Position 1: Food + tPro
- Position 2: Food/QC
- Position 3: Grocery (Local Shops) + Ecosystem

**Non-Pro Markets** — IRQ, EGY (24 banners):
- Position 1: Food + Priority Campaigns
- Position 3: Ecosystem

### Seasonal Exceptions (Ramadan)

**Pre-Ramadan (Feb)**: QC slow ramp-up; reduced Ecosystem days on Pos 1.

**Ramadan UAE**: QC (tMart + Local Stores) takeover on Pos 1 and Pos 2. No DineOut in Pos 1. Ecosystem gets Ramadan-relevant messaging.

**Ramadan Other Markets**: QC (tMart) + Ecosystem in Pos 1. Reduced Ecosystem days.

### Order Tracking Page (OTP)

Segmentation levels:
- P0: Contextual priority (e.g., ADCB awareness, 21st–27th)
- P1: Calendar rotation (e.g., PostPaid eligible, 14th–27th)
- P2: Non-pro users / general rotation
- Fallback: Rewards

**UAE** (13 banners): Ecosystem > tPro > ADCB > PostPaid > DineOut > Rewards > RaF. Note: ADCB and Rewards overlap 5 days each for equal exposure.

**Other Markets** (13 banners): tPro > PostPaid > Calendar rotation.

### Vendor List

**UAE** (9 banners): Fallback + Ecosystem + tPro + ADCB. ADCB/Pro 5-day overlap.

**Other Markets** (7 banners): Fallback + tPro + Calendar rotation.

---

## Deeplink Configuration

Deeplinks are auto-filled or sourced from Airtable depending on the banner type. Key variables: `{VENDOR_ID}`, `{TMART_VENDOR_ID}`, `{DEEPLINK_COLLECTION_ID}`, country code (`c=ae`, `c=kw`, etc.).

### Carousel / Bento Box Deeplinks

| Product | Landing Page | Type | Deeplink |
|---|---|---|---|
| gmp | Grocery Home | static | `talabat://qcommerce/home?verticalTileId=1&verticalIds=1,9` |
| gmp | Local Shop (migrated) | vendorSpecific | `talabat://qcommerce/branches/{VENDOR_ID}?shopClickOrigin=deeplink&eventOrigin=deeplink` |
| gmp | Local Shop (non-migrated) | vendorSpecific | `talabat://?c=ae&s=menu&bid={VENDOR_ID}` |
| gmp | Collection of items (migrated) | vendorSpecific | `talabat://qcommerce/branches/{VENDOR_ID}?shopClickOrigin=deeplink&redirect=...swimlane%3Fid%3D{DEEPLINK_COLLECTION_ID}%26eventOrigin%3Ddeeplink` |
| gmp | Mission Control (collection of vendors) | static | `talabat://qcommerce/vendors?eventOrigin=eventOrigin&swimlaneId={DEEPLINK_COLLECTION_ID}&configId=marketing_deeplinks&verticalId=1&rankingWeightSet=` |
| Stores Home | All Shops | static | `talabat://qcommerce/home?verticalTileId=10&verticalIds=3,4,5,6,9,14&shopType=all` |
| Flowers | Stores > Flowers Tab | static | `talabat://qcommerce/home?verticalTileId=10&verticalIds=3&shopType=flowers` |
| Pharma | Health & Beauty Home | static | `talabat://qcommerce/home?verticalTileId=2&verticalIds=2,6,9` |
| tmart | tMart Vendor (darkstore) | tmart | `talabat://qcommerce/branches/{TMART_VENDOR_ID}?shopClickOrigin=deeplink&eventOrigin=deeplink` |
| tmart | Collection of items | tmart | `talabat://qcommerce/branches/{TMART_VENDOR_ID}?shopClickOrigin=deeplink&redirect=...swimlane%3Fid%3D{DEEPLINK_COLLECTION_ID}%26eventOrigin%3Ddeeplink` |
| food | Home of Food | static | `talabat://?s=/food-list-organic` |
| food | Vendor Menu | vendorSpecific | `talabat://?c=ae&s=menu&bid={VENDOR_ID}` |
| co-branded_credit_card | ADCB benefits | static | `talabat://?s=/cobranded-credit-card&source=home_page_bento_box` |
| bnpl | PostPaid benefits | static | `talabat://bnpl-campaign?eventOrigin=bentoBox` |
| rewards | Rewards catalog | loyaltyRewards | `talabat://?s=rewards/dashboard` |
| dine_out | DineOut list | dineOut | `talabat://?s=/dine-out&source=home_screen` |
| raf | Refer a Friend | raf | `talabat://?s=raf_sender` |
| tPro | Pro benefits page | static | `talabat://?c=ae&s=tpro` (change country code) |
| tPro (acquisition) | Quick subscribe | static | `talabat://?s=subscription/quick?eventOrigin=order_confirmation` |

### OTP-Specific Deeplinks

Key differences for Order Tracking Page banners:
- ADCB source param: `&source=order_tracking_banner`
- PostPaid type: `orderBnplRewind`; deeplink: `talabat://bnpl-campaign?eventOrigin=otp`
- DineOut source: `&source=order_tracking`
- tPro OTP: `talabat://?s=subscription-quick&orderId={Order_Id}&deliveryFee={Delivery_Fee}`

### tPro Targeting Rules

| Banner | `show_to_tpro_subscribed` | Segment |
|---|---|---|
| tPro acquisition | FALSE | Non-subscribers |
| tPro engagement | TRUE | Subscribers |
| Rewards (non-pro) | N/A | orderRewardsNonTpro type |
| Rewards (pro) | N/A | orderRewardsTpro type |
| DineOut (non-pro) | FALSE | — |
| DineOut (pro) | TRUE | — |
| ADCB co-branded | Segment | ADCB CoBranded Non Card Holders |

### Charity Deeplinks (market-specific)

| Market | Deeplink |
|---|---|
| AE | `talabat://?s=l&li=giveback&from=home` |
| EG | `talabat://?s=l&li=Charity&from=home` |
| JO | `talabat://?s=l&li=CSR&from=home` |
| QA | `talabat://?s=l&li=QAgiveback&from=home` |

---

## Strapi / Banner Builder Setup

### Bento Box (Carousel) — End-to-End Process

1. Go to **Banner Builder Plugin** > click **BentoBox**
2. Create a new banner or clone an existing one
3. Configure fields per the tables below
4. Go to **Content Manager > Market Folder > Market** — add banner to its designated Card with live and end dates
5. Go to **Campaign Scheduler > Market > BentoBox List View** — check the box and click **Preview BentoBox Cards** to test
6. Publish: **Content Manager > Market Folder > Market** — publish and preview

### Campaign Banner — End-to-End Process

1. Go to **Banner Builder Plugin** > click **Campaign Banner**
2. Configure fields (same structure as BentoBox above)
3. Go to **Content Manager > Market Folder > Market's Homescreen.campaignBanner** — add banner to the BAU section
4. Test: Preview > Add start and end date
5. Publish: **Publish to S3 Production > Sync**

### New Product Launch Banner

1. Go to **Banner Builder Plugin** > click **New Product Launch**
2. Configure as per BentoBox tables
3. Go to **Content Manager > Market Folder > Market's HomeScreen.newProductLaunch** — add to BAU section
4. Test: Preview > Add start and end date
5. Publish: **Publish to S3 Production > Sync**

### Banner Configuration Fields

**Step 1 — Set-Up**

| Field | Details |
|---|---|
| Product | Product vertical (food, gmp, tmart, tpro, rewards, dine_out, bnpl, raf, pharma, etc.) |
| Landing page | Autofilled based on product + destination selection |
| Type | Autofilled (vendorSpecific, static, tmart, loyaltyRewards, dineOut, raf, cobranded, tpro) |
| Banner ID | Naming convention: `Campaign-POS#_MonthYear` (e.g., `Monoprix_version2-Carousel_Nov2025`) |

**Step 2 — Content**

| Field | Details |
|---|---|
| BG Image URL | Large visual for POS1 |
| BG Image URL - Small | Small visual for POS2 and POS3 |
| BG Color | Neutral White (for collection banners) |
| Copy / Title | From Airtable (for ecosystem banners like Rewards, DineOut) |

**Step 3 — Destination**

- Deeplink: autofilled for standard landing pages; sourced from Airtable for collections
- Collection ID: Get from Airtable (must be enabled on Homescreen from Market)

**Step 4 — Targeting / Data**

| Field | Details |
|---|---|
| Choose from Chains | Vendor/chain dropdown (food and pharma vendor-specific banners) |
| Vertical ID | Set for GMP (Grocery=1, Health & Beauty=2, More=10) |
| Show to tpro subscribed | TRUE / FALSE / N/A based on targeting rule |
| Segment | Used for ADCB, PostPaid, RAF segments |

### Banner ID Naming Conventions

| Product | Convention | Example |
|---|---|---|
| Food/GMP/tMart | `Campaign-POS#_MonthYear` | `BestSellers-POS1_OCT24` |
| tPro | `Pro_Campaign-POS#_MonthYear` | `Pro_BestSellers-POS1_OCT24` |
| Remix/Automated | `[ProSub/ProUnsub]_[Market]-tpro_[campaign]_[Yearmonth]` | `ProSub_UAE_tpro_remix_eng_DEC24` |
| Market-specific | `[Market]_[Product]-[campaign]_[Yearmonth]` | `KUW_Reward-pro_DEC24` |
| tMart country-specific | `[Country]_Campaign-POS#_MonthYear` | `BAH_BestSellers-POS1_OCT24` |
