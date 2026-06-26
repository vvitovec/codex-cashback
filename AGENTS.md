# AGENTS.md

You are working on Codex CashBack, an open-source wait-time rewards and developer-sponsorship platform.

## Project Intent

Build the project described in the Markdown docs in this repository. Treat the docs as the source of truth until code exists.

The product should not be tightly bound to Codex. Codex is the first integration, but the core platform is a generic wait-session system for developer tools, AI agents, long-running commands, and local workflows.

## Implementation Priorities

- Keep the desktop client privacy-first and local-first.
- Never send prompt text, code, terminal output, file contents, or project names to the backend by default.
- User-approved context sharing may be implemented later, but it must show an exact preview before upload.
- Prioritize direct-sold developer sponsorships over generic ad networks.
- Do not use Google AdSense or AdMob for cash rewards.
- Build integrations through documented APIs, hooks, SDKs, and user consent. Do not modify or reverse engineer the official Codex desktop app.

## Repo Expectations

- Prefer a TypeScript monorepo.
- Use Tauri v2 for the desktop app unless a later doc update changes that.
- Use Next.js + Supabase for the hosted app/backend unless a later doc update changes that.
- Keep public interfaces documented.
- Add tests for lifecycle, auth, privacy, ledger, and attribution behavior.

## Git

Commit messages should be short, low-effort, and not overly serious.

Examples:

- `add the map`
- `tiny plan pile`
- `wire the wait`
- `less staring`

