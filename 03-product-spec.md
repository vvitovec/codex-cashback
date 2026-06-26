# 03 Product Spec

## Product Shape

Codex CashBack has two main surfaces:

1. Desktop companion app.
2. Hosted web app.

The desktop app detects wait sessions and owns the interruption/return experience. The hosted app owns accounts, sponsor inventory, tasks, cashback deals, ledger, admin dashboards, and future payouts.

## Core Flow

1. User starts a Codex run, long command, or supported tool workflow.
2. Integration starts a wait session through the local desktop app.
3. Desktop app opens a wait window or overlay.
4. User sees:
   - active tool status,
   - elapsed wait time,
   - sponsored discovery feed,
   - earn tasks,
   - cashback deals,
   - reward ledger preview.
5. Original tool sends heartbeats or is watched by the desktop app.
6. Original tool finishes.
7. Desktop app closes the wait session and returns focus to the original tool.
8. Any eligible impressions, clicks, tasks, or cashback events are recorded.

## User Modes

### Passive Discovery

The user browses sponsor cards and saves useful tools.

This mode should be useful even without cash rewards.

### Earning Mode

The user opens "Earn Tasks" and completes higher-value tasks.

This should be clearly optional and should never be presented as guaranteed income.

### Cashback Mode

The user activates deals for products they might buy anyway.

No hidden affiliate rewriting.

### Manual Wait Mode

The user starts a wait session manually even if no integration exists.

Useful for:

- uploads,
- builds,
- exports,
- AI runs in unsupported tools,
- meetings starting soon,
- any "I have 5 minutes" moment.

## Wait Session UI

Recommended layout:

- Top bar:
  - active tool name,
  - session timer,
  - heartbeat/status indicator,
  - current confirmed/pending reward preview,
  - "return now" button.
- Main default tab:
  - sponsored discovery feed.
- Secondary tabs:
  - earn tasks,
  - cashback deals,
  - saved tools,
  - ledger.

The app must make it impossible to forget that the original tool is still running.

## Sponsored Discovery Feed

Each sponsor card should include:

- sponsor label,
- product name,
- short plain-language value proposition,
- category tags,
- primary action,
- save/hide/report controls,
- why shown,
- optional reward indicator if applicable.

Actions:

- visit,
- save for later,
- hide this sponsor,
- not relevant,
- report.

Sponsor content quality matters. Low-quality ads will damage the product faster than low earnings.

## Earn Tasks Tab

Each task card should include:

- provider,
- expected time,
- estimated reward,
- exact requirements,
- pending/reversal window,
- start button,
- status.

Task statuses:

- available,
- started,
- pending,
- confirmed,
- rejected,
- manual review.

## Cashback Deals Tab

Each deal should include:

- merchant,
- category,
- cashback estimate,
- explicit activation button,
- terms and exclusions,
- expected pending time,
- saved state.

Affiliate/cashback should never be automatic without user action.

## Rewards Ledger

The user ledger shows:

- pending balance,
- confirmed balance,
- reversed entries,
- paid entries,
- contribution setting,
- payout availability status.

Creator contribution:

- default: 0%,
- options: 0%, 1%, 10%, 50%,
- user can change anytime,
- must be clearly voluntary.

## Sponsor Experience

Sponsors need:

- landing page explaining audience,
- self-serve application,
- campaign creation,
- creative upload,
- preview,
- targeting,
- budget caps,
- reporting.

Targeting options for v1:

- country/region,
- user-selected interests,
- coarse integration type,
- coarse stack tags if user opted into context sharing,
- frequency caps.

Do not target based on raw prompts, source code, terminal output, or file contents.

## Admin Experience

Admins need:

- campaign review,
- creative review,
- user reports,
- fraud flags,
- ledger inspection,
- provider callback inspection,
- manual adjustments with audit log,
- sponsor reporting exports.

## Onboarding

User onboarding should explain:

- what the app does,
- what data stays local,
- how wait detection works,
- how rewards work,
- that earnings are not guaranteed,
- how to install the Codex integration,
- how to use manual/CLI integrations.

First-run flow:

1. Create/sign in.
2. Choose interests.
3. Choose privacy level.
4. Install Codex integration or skip.
5. Run a demo wait session.

## Privacy Levels

### Default

Send only:

- user account ID,
- device ID,
- integration type,
- session start/end time,
- coarse duration,
- sponsor impressions/clicks,
- reward events,
- user-selected interests.

Do not send:

- prompts,
- code,
- terminal output,
- file contents,
- repo names,
- project paths.

### Optional Context Sharing

User can choose to share limited context for better recommendations.

Before upload, show exact payload preview.

Allowed optional context examples:

- "using Codex",
- "running tests",
- "JavaScript project",
- "Supabase selected interest",
- "web development interest".

Do not upload raw files or command output.

