# 06 Compliance And Trust

## Core Trust Position

The product must be able to say:

> We do not read or sell your code, prompts, terminal output, or files. The local app detects waiting. The hosted service handles rewards and sponsor inventory.

This is the main reason the desktop app should be open source.

## Data Rules

Default data sent to backend:

- user ID,
- device ID,
- integration ID,
- tool category,
- session timestamps,
- session duration,
- sponsor impression/click/save/hide/report events,
- reward ledger events,
- user-selected interests,
- coarse region.

Default data not sent:

- prompt text,
- source code,
- terminal output,
- file contents,
- repo names,
- local paths,
- full command lines,
- screenshots.

Optional context sharing:

- must be opt-in,
- must preview exact payload,
- must be revocable,
- must never include raw code or prompt content without a separate explicit future permission.

## Ad Policy Boundaries

Do not rely on Google AdSense or AdMob for the cash-reward version.

Policy issues:

- AdSense does not allow compensating users for viewing ads.
- AdSense is not appropriate for desktop app/extension popup inventory.
- AdMob rewarded policies prohibit direct monetary rewards such as cash, crypto, and gift cards.
- Paid-to-surf and self-incentivized traffic creates invalid traffic risk.

Compliant direction:

- direct-sold sponsorships,
- offerwalls where provider contract allows cash-like rewards,
- affiliate cashback with explicit user activation,
- non-cash rewarded ads only if using networks that require non-cash rewards.

## Sponsor Trust

Sponsors need confidence that:

- impressions are real,
- placements were visible,
- users are technical,
- fraud is controlled,
- reports are auditable.

Required controls:

- visible impression measurement,
- frequency caps,
- bot/device checks,
- duplicate account detection,
- region/IP anomaly detection,
- suspicious session duration detection,
- click spam detection,
- sponsor report exports.

## User Trust

Users need confidence that:

- rewards are tracked,
- pending states are clear,
- reversals are explained,
- contribution to the creator is voluntary,
- data sharing is controlled,
- they can delete their account.

Required UI:

- pending balance,
- confirmed balance,
- reversed rewards,
- payout availability,
- contribution setting,
- data controls,
- account deletion.

## Creator Contribution

Users may voluntarily contribute part of their earnings to the project creator.

Rules:

- default 0%,
- options: 0%, 1%, 10%, 50%,
- clearly optional,
- editable anytime,
- visible in ledger calculations,
- never hidden in terms only.

## Payouts

Do not enable real payouts until:

- provider approval is secured,
- fraud controls exist,
- user terms are reviewed,
- payout provider is selected,
- ledger reconciliation is tested,
- tax/KYC implications are understood.

Candidate providers:

- Stripe Connect,
- Tremendous,
- PayPal/Hyperwallet.

Recommended v1:

- track ledger,
- show pending/confirmed balances,
- do not promise withdrawal date,
- keep payouts behind feature flag.

## Legal And Policy Docs Needed Before Public Launch

- Privacy Policy.
- Terms of Service.
- Rewards Terms.
- Sponsor Terms.
- Acceptable Use Policy.
- Cookie/Tracking disclosures where applicable.
- Data deletion instructions.
- Security disclosure policy.

## Copy Rules

Avoid:

- "guaranteed $10/month",
- "passive income",
- "free money",
- "watch ads and get paid",
- "we pay you for every ad".

Prefer:

- "earn small rewards while waiting",
- "rewards vary by region, sponsors, and completed tasks",
- "discover developer tools during spare attention moments",
- "pending rewards can be reversed by providers",
- "you control what context is shared".

## Security Basics

Desktop:

- loopback-only API,
- local bearer token,
- integration approval,
- signed updates,
- no unauthenticated remote listener,
- no arbitrary command execution through local API.

Backend:

- Supabase RLS,
- admin role separation,
- audit logs,
- signed provider callbacks,
- idempotent ledger events,
- immutable ledger history where possible.

