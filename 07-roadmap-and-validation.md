# 07 Roadmap And Validation

## Stage 0: Planning Complete

Current stage.

Deliverables:

- business docs,
- monetization strategy,
- product spec,
- implementation plan,
- integration plan,
- compliance/trust notes,
- handoff prompt.

## Stage 1: Local Wait Session MVP

Goal:

Prove that the desktop app can reliably open during waiting and return the user when work finishes.

Build:

- Tauri desktop shell,
- manual wait sessions,
- local API,
- heartbeat,
- timeout,
- simple session UI,
- CLI wrapper.

Validation:

- Can the user start/stop sessions without bugs?
- Does the app feel useful even without rewards?
- Does it avoid being annoying?

Go/no-go:

- If automatic return is unreliable, fix before adding monetization.

## Stage 2: Codex Integration MVP

Goal:

Prove the original Codex use case.

Build:

- Codex hook/plugin package,
- installation docs,
- hook-driven start/stop,
- local privacy controls,
- session history.

Validation:

- Does a real Codex run trigger the app?
- Does the session close when Codex finishes?
- Does the integration avoid sending sensitive content?

Go/no-go:

- If Codex integration is brittle, keep the product generic but do not market it as Codex-first until stable.

## Stage 3: Sponsored Discovery Prototype

Goal:

Prove that developer-tool discovery is useful during wait time.

Build:

- seeded sponsor cards,
- save/hide/report,
- visible impression tracking,
- click tracking,
- basic feed ranking,
- user interests.

Validation:

- Do users save or click useful tools?
- Do users hide/report low-quality cards?
- How many sponsor impressions happen per active wait hour?

Target signals:

- meaningful save/click rate,
- low hide/report rate,
- users voluntarily return to saved tools.

## Stage 4: Hosted Backend And Ledger

Goal:

Create the account and reward foundation without enabling real payouts yet.

Build:

- Supabase auth,
- device registration,
- session sync,
- ledger,
- contribution setting,
- dashboard,
- admin review.

Validation:

- Are ledger events understandable?
- Do users trust pending vs confirmed rewards?
- Do users understand creator contribution?

## Stage 5: Sponsor Sales Pilot

Goal:

Get direct-sold sponsor demand.

Build:

- sponsor landing page,
- simple campaign admin,
- reporting export,
- manual billing if needed.

Sales test:

- reach out to dev-tool companies,
- pitch "developer attention while AI agents run",
- offer fixed pilot package,
- collect feedback on targeting/reporting.

Go/no-go:

- If sponsors do not understand the inventory, refine positioning.
- If they like the audience but need proof, grow user base and collect engagement metrics.

## Stage 6: Offerwall And Affiliate Pilot

Goal:

Increase user earning potential.

Build:

- fake provider first,
- then one real offerwall provider if approved,
- one affiliate network or manual affiliate deals,
- pending/reversal ledger.

Validation:

- Do users complete tasks?
- Are rewards credited reliably?
- Are disputes manageable?
- Does the product still feel high-quality?

Go/no-go:

- If offerwalls make the product feel spammy, de-emphasize them and keep sponsor discovery primary.

## Stage 7: Payout Readiness

Goal:

Prepare for real withdrawals.

Build:

- payout provider integration behind feature flag,
- KYC/tax flow if needed,
- fraud review,
- payout threshold,
- support workflow,
- reward terms.

Validation:

- ledger balances reconcile,
- fraud controls catch obvious abuse,
- provider terms allow the model,
- user terms are clear.

Do not launch payouts before this stage is complete.

## Key Metrics

User metrics:

- active wait sessions per user per week,
- average wait session duration,
- return-to-tool success rate,
- sponsor saves/clicks,
- earn-task starts/completions,
- cashback activations,
- user retention,
- complaint/report rate.

Sponsor metrics:

- visible impressions,
- clicks,
- saves,
- conversion events if available,
- cost per qualified visit,
- repeat sponsor purchases.

Reward metrics:

- pending rewards,
- confirmed rewards,
- reversals,
- average earnings per active user,
- payout threshold reach rate.

Trust metrics:

- privacy setting changes,
- account deletion requests,
- reward disputes,
- reported sponsors,
- support tickets.

## Biggest Risks

- The app feels distracting rather than useful.
- Monetization partners reject the model.
- Earnings are too low to matter.
- Offerwalls lower perceived quality.
- Sponsor sales require more scale than expected.
- Codex hook behavior changes over time.
- Focus restore is unreliable across OSes.

## Risk Mitigations

- Make the product useful as sponsor discovery even without earnings.
- Keep direct sponsorships primary.
- Keep offerwalls optional and separated.
- Build generic integrations beyond Codex.
- Avoid policy-hostile ad networks.
- Keep reward estimates conservative.
- Use open-source local code for trust.

