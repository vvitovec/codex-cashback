# Handoff Prompt For Remote Codex

Use this prompt in a blank project that contains only the Markdown files from this repo.

```text
You are Codex working in a blank project containing only Markdown planning files for "Codex CashBack".

Your job is to turn the documented plan into a real implementation. Read every `.md` file in the project before making decisions. Treat the docs as the source of truth.

Project summary:

Codex CashBack is an open-source, cross-platform wait-time rewards and developer discovery platform. It should detect when Codex or another developer tool is running, open a focused wait session, show sponsored developer-tool discovery plus optional earning tasks and cashback deals, then return the user when the original tool finishes.

Non-negotiable product decisions:

- The product must not be tightly bound to Codex. Codex is the first integration, but the platform is generic.
- Build a desktop companion plus hosted web/backend.
- Desktop stack: Tauri v2.
- Web/backend stack: Next.js + Supabase.
- Use a TypeScript monorepo.
- Direct-sold developer sponsorships are the long-term monetization priority.
- Offerwalls and affiliate cashback are secondary monetization surfaces.
- Do not build cash rewards around Google AdSense or AdMob.
- Do not modify or reverse engineer the official Codex desktop app.
- Use Codex hooks/plugins for Codex integration.
- Prompts, code, terminal output, file contents, repo names, and local paths must not leave the machine by default.
- Optional context sharing must be opt-in and must preview the exact payload before upload.
- Real payouts should not be enabled in the first implementation. Build the ledger first and keep payouts behind a feature flag.

Initial implementation target:

1. Initialize the monorepo.
2. Add `apps/desktop` as a Tauri v2 app.
3. Add `apps/web` as a Next.js app.
4. Add `packages/shared`, `packages/sdk`, and `packages/integrations`.
5. Add Supabase schema/migrations for the core tables described in the docs.
6. Implement local wait sessions in the desktop app:
   - manual start/stop,
   - local API on `127.0.0.1`,
   - local bearer token,
   - session start/heartbeat/complete/cancel,
   - heartbeat timeout,
   - wait screen UI.
7. Implement the CLI wrapper:
   - `cashwait run -- <command>`,
   - start session,
   - heartbeat while command runs,
   - complete/cancel on exit,
   - preserve wrapped command exit code.
8. Implement a Codex integration package using documented hooks:
   - start on prompt submission,
   - heartbeat/update while active if possible,
   - complete on stop,
   - never send sensitive content by default.
9. Implement hosted web skeleton:
   - landing page,
   - auth,
   - user dashboard,
   - sponsor landing page,
   - admin stub,
   - ledger stub.
10. Add tests for:
   - local API auth,
   - session lifecycle,
   - heartbeat timeout,
   - CLI wrapper lifecycle,
   - Supabase RLS/ledger basics where practical.

Before coding:

- Inspect the repository.
- Confirm there is no existing code.
- Create a concise implementation plan based on the docs.

While coding:

- Keep code simple and shippable.
- Prefer documented framework patterns.
- Keep public interfaces typed and documented.
- Do not add real ad network integrations yet.
- Use seeded/demo sponsor content for local development.
- Keep payout functionality disabled behind a feature flag or absent.

After coding:

- Run install/build/test checks that are practical in the environment.
- Commit changes with a short low-effort commit message.
- Push to GitHub if a remote is configured or create one only if explicitly allowed by the user/environment instructions.

First useful milestone:

A developer can run the desktop app, start a manual wait session, see a wait screen with seeded sponsor cards, stop the session, and see the session in local/history state. A wrapped CLI command should open and close the same wait session automatically.
```
