# 04 Implementation Plan

## Recommended Stack

Use a TypeScript monorepo.

Apps:

- `apps/desktop`: Tauri v2 desktop app.
- `apps/web`: Next.js hosted web app and admin dashboard.

Packages:

- `packages/shared`: shared types, schemas, constants.
- `packages/sdk`: integration SDK for tools.
- `packages/integrations`: Codex hooks, CLI wrapper, process watcher helpers.

Backend:

- Supabase Postgres.
- Supabase Auth.
- Supabase Row Level Security.
- Supabase Storage for approved sponsor creatives if needed.
- Vercel for Next.js deployment.

## Why Tauri v2

Tauri is the best fit for the desktop app because it is:

- lighter than Electron,
- open-source-friendly,
- cross-platform,
- good for tray apps,
- good for local APIs and sidecars,
- good for autostart/updater patterns,
- suitable for macOS and Windows.

Electron is easier for fully web-based UI, but heavier. Native per OS is too slow for a first open-source product.

## Desktop Responsibilities

The desktop app should own:

- local session lifecycle,
- local authenticated API,
- overlay/window UI,
- tray menu,
- notifications,
- autostart,
- focus restore,
- heartbeat/watchdog,
- integration management,
- local privacy controls,
- sync to hosted backend.

It should not own:

- sponsor billing,
- offerwall callbacks,
- affiliate reconciliation,
- payout provider logic.

## Hosted Web Responsibilities

The hosted app should own:

- account creation,
- sponsor inventory,
- campaign management,
- task catalog,
- cashback catalog,
- ledger,
- admin review,
- reporting,
- privacy settings,
- future payout flows.

## Local API

The desktop app exposes a loopback-only API on `127.0.0.1`.

Authentication:

- per-device token,
- stored locally,
- required on all local API calls,
- regenerated on user request.

Endpoints:

- `POST /v1/sessions/start`
- `POST /v1/sessions/:id/heartbeat`
- `POST /v1/sessions/:id/complete`
- `POST /v1/sessions/:id/cancel`
- `GET /v1/status`

Session start payload:

```json
{
  "integrationId": "codex",
  "toolName": "Codex",
  "taskLabel": "Agent run",
  "source": "hook",
  "contextTags": ["ai-agent", "coding"],
  "expectedDurationSeconds": null
}
```

Session completion payload:

```json
{
  "status": "completed",
  "endedAt": "2026-06-26T00:00:00.000Z"
}
```

## Supabase Data Model

Core tables:

- `profiles`
- `devices`
- `integrations`
- `wait_sessions`
- `sponsor_campaigns`
- `sponsor_creatives`
- `sponsor_impressions`
- `sponsor_clicks`
- `saved_tools`
- `offer_providers`
- `offer_tasks`
- `offer_events`
- `affiliate_merchants`
- `affiliate_clicks`
- `ledger_entries`
- `creator_contribution_settings`
- `admin_audit_log`

Important ledger fields:

- user ID,
- source type: sponsor, offerwall, affiliate, manual_adjustment,
- amount,
- currency,
- status,
- pending until,
- external provider reference,
- audit metadata.

## Phase 1: Documentation To Running Skeleton

Goals:

- initialize monorepo,
- create Tauri desktop app,
- create Next.js web app,
- create shared package,
- create initial Supabase schema,
- add lint/test/build commands,
- add CI.

Desktop skeleton:

- tray icon,
- main wait window,
- manual start/stop session,
- local session store,
- local API stub,
- heartbeat timeout.

Web skeleton:

- landing page,
- auth,
- user dashboard stub,
- sponsor landing stub,
- admin route stub.

## Phase 2: Wait Sessions And Integrations

Implement:

- local API auth,
- session start/heartbeat/complete,
- Codex hook scripts,
- CLI wrapper,
- process/window watcher,
- integration settings UI,
- session sync to Supabase.

Acceptance:

- Codex hook mock can open a session.
- CLI command wrapper opens and closes a session.
- Manual session works without any integration.
- Heartbeat timeout closes or warns correctly.

## Phase 3: Sponsored Discovery

Implement:

- campaign tables,
- creative review state,
- feed selection,
- visible impression tracking,
- click tracking,
- save/hide/report,
- sponsor admin dashboard,
- admin approval flow.

Acceptance:

- admin can create and approve a test sponsor campaign,
- user sees sponsor cards during a wait session,
- visible impressions and clicks are recorded,
- frequency caps work.

## Phase 4: Ledger

Implement:

- pending/confirmed/reversed/paid statuses,
- sponsor-derived demo ledger entries,
- voluntary creator contribution setting,
- ledger dashboard,
- admin ledger audit.

Acceptance:

- reward entries show correctly,
- contribution setting is voluntary and defaults to 0%,
- ledger changes are auditable.

## Phase 5: Offerwalls And Affiliate Pilots

Implement:

- provider abstraction,
- signed callback verification,
- task status flow,
- affiliate activation,
- pending/reversal windows,
- admin reconciliation tools.

Acceptance:

- fake provider can create pending offer reward,
- fake affiliate event can create pending reward,
- invalid callback signatures are rejected.

## Phase 6: Production Hardening

Implement:

- signed macOS build,
- signed Windows build if available,
- updater,
- crash/error reporting with privacy controls,
- fraud scoring,
- account deletion,
- privacy export,
- sponsor billing workflow,
- payout provider investigation behind feature flag.

## Testing

Desktop tests:

- lifecycle start/complete/cancel,
- heartbeat timeout,
- local API auth,
- focus fallback,
- integration config.

Backend tests:

- RLS policies,
- campaign targeting,
- impression counting,
- ledger transitions,
- callback signatures,
- admin audit trail.

End-to-end tests:

- manual session -> sponsor impression -> ledger preview,
- CLI wrapped command -> wait window -> complete,
- mocked Codex hook -> wait window -> complete,
- offer callback -> pending ledger,
- affiliate activation -> pending ledger.
