# 02 Monetization Strategy

## Overview

The product should combine:

1. Direct-sold developer sponsorships.
2. Offerwalls and incentive CPA tasks.
3. Affiliate cashback deals.

Direct sponsorships are the long-term emphasis. Offerwalls and cashback increase user earning potential but should not dominate the product experience.

The main mistake to avoid is building a generic "watch ads for money" app. That market is low-trust, fraud-heavy, and restricted by many ad networks. The product should instead be a developer discovery and rewards platform.

## 1. Direct-Sold Developer Sponsorships

This is the best long-term business model.

### Sponsor Inventory

Sponsors buy placements shown during active wait sessions:

- sponsored product cards,
- short product demos,
- launch offers,
- developer tool comparisons,
- "save for later" cards,
- trial or credit offers,
- optional video placements.

Placements must be clearly labeled as sponsored.

### Why This Can Work

The audience is valuable:

- technical,
- tool-buying,
- AI-agent-aware,
- likely to evaluate developer products,
- reachable during idle but attentive moments.

Developer advertisers already pay for niche attention through newsletters, communities, content sponsorships, Carbon-style ad networks, daily.dev-style placements, and podcast sponsorships.

### Pricing Model

Start with simple CPM sponsorship packages.

Recommended v1 packages:

- Starter: fixed campaign fee, limited impressions, simple targeting.
- Growth: higher impression cap, more targeting, reporting.
- Launch: short-term burst placement for product launches.

Later add:

- CPC,
- CPA,
- saved-product leads,
- newsletter-style sponsored deep dives,
- sponsored "task" flows.

### User Revenue Share

For direct sponsorships, the app can credit a share of sponsored attention revenue into the user's ledger.

Suggested default split for modeling:

- 70% user pool,
- 30% platform,
- optional user-selected creator contribution taken from the user's side.

This should be configurable and transparent. Do not imply every impression has a fixed cash value until real sponsor economics prove it.

### Required Sponsor Features

Sponsor/admin dashboard:

- create campaign,
- upload creative,
- pick targeting,
- set budget,
- set frequency caps,
- preview placement,
- submit for review,
- see impressions, clicks, saves, and conversions.

Admin review:

- approve/reject creative,
- block low-quality products,
- pause campaigns,
- export reports.

### Key Metrics

- sponsor CPM,
- visible impressions,
- click-through rate,
- saves per impression,
- sponsor qualified visits,
- repeat sponsor purchases,
- user hide/report rate,
- revenue per active wait hour.

## 2. Offerwalls And Incentive CPA

Offerwalls are the best path for users who want real cash-like earnings.

### What Users Do

Users complete tasks such as:

- surveys,
- app installs,
- signups,
- product trials,
- demos,
- account creation,
- newsletter subscriptions,
- paid purchases.

### Why This Can Work

Offerwalls pay for outcomes, not passive ad views. This means potential user earnings can be higher than display/video ads.

Rough payout examples:

- watch a video: `$0.01-$0.04`,
- survey: `$0.25-$3`,
- app install/open: `$0.20-$5`,
- lead/signup: `$1-$20`,
- trial/purchase: `$10-$100+`.

These numbers are directional. Real payouts depend on geography, provider, advertiser, task quality, reversals, and fraud checks.

### UX Requirements

The "Earn Tasks" tab must show:

- task title,
- provider,
- estimated time,
- estimated reward,
- requirements,
- pending time,
- reversal risk,
- clear "start task" button,
- status after completion.

Never hide requirements behind vague copy. Reward disputes are one of the biggest trust risks.

### Ledger Flow

Offerwall rewards should not become instantly withdrawable.

Flow:

1. User starts offer.
2. Provider callback arrives.
3. Ledger entry is created as `pending`.
4. Fraud/reversal window passes.
5. Entry becomes `confirmed`.
6. Confirmed balance can be paid once payout support launches.

Statuses:

- `pending`,
- `confirmed`,
- `reversed`,
- `paid`,
- `expired`,
- `manual_review`.

### Risks

- Offer reversals.
- Users not getting credited.
- Fraud from VPNs/bots/multiple accounts.
- Low-quality offers hurting brand.
- Poor availability outside high-value countries.

Offerwalls should be optional and secondary to sponsored discovery.

## 3. Affiliate Cashback

Affiliate cashback is useful when users intentionally activate an offer and buy a developer product.

### What Users See

The "Cashback Deals" tab shows:

- product/vendor,
- cashback estimate,
- coupon or trial offer,
- terms/exclusions,
- pending time,
- activation button,
- saved deals.

Activation must be explicit. Do not silently rewrite links or inject affiliate codes.

### Best Categories

- hosting,
- domains,
- VPNs,
- SaaS tools,
- developer courses,
- AI tools,
- design/dev tools,
- database/platform credits,
- software subscriptions.

### Economics

Affiliate offers can outperform ads when a user actually buys.

Examples:

- SaaS commission: 15-30%,
- hosting CPA: `$20-$100+`,
- software trial CPA: `$5-$50`,
- ecommerce-style commission: 5-15%.

The downside is low frequency. Most users will not buy something every day.

### Rules

- User must click "activate cashback".
- Show that this is an affiliate/cashback offer.
- Show estimate, not guaranteed payout.
- Keep pending state until network confirmation.
- Make exclusions visible.

## Why Not Google Cash Rewarded Ads

Do not build the cash product around AdSense or AdMob.

Reasons:

- AdSense bans compensating users for viewing ads.
- AdSense does not fit desktop app/extension popup usage.
- AdMob rewarded policies prohibit direct monetary rewards such as cash, crypto, or gift cards.
- Self-incentivized or paid-to-surf traffic creates invalid-traffic risk.

Google-style rewarded ads may be useful later only for non-cash in-app perks, not the core product.

## Monetization UX Recommendation

Use one unified wait session with three internal areas:

1. Sponsored Discovery: default primary feed.
2. Earn Tasks: optional offerwall/CPA tasks.
3. Cashback Deals: explicit affiliate activations.

The default should not feel like a casino or click farm. It should feel like:

- "Here are relevant developer tools while you wait."
- "Want to earn more? Complete a task."
- "Buying a tool anyway? Activate cashback."

## Earning Estimates

Do not promise `$10/month` until proven.

Safe copy:

- "Earn small rewards while waiting."
- "Rewards vary by region, sponsor inventory, and completed tasks."
- "No guaranteed monthly earnings."
- "Pending rewards may be reversed by providers."

Internal target:

- Heavy users in high-value regions should be able to reach `$5-$20/month` only if offerwalls/direct sponsorship inventory performs well.

