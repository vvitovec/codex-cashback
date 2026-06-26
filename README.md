# Codex CashBack

Codex CashBack is an open-source product concept for turning AI-agent wait time into useful discovery and optional rewards.

The product is a cross-platform desktop companion plus hosted marketplace. It detects when Codex or another long-running developer tool is working, opens a focused wait session, shows relevant developer tools, paid tasks, and cashback deals, then automatically returns the user when their original tool finishes.

Core user promise:

> Find new useful tools and complete small earning tasks while waiting for agents to finish. Do not just stare at the wall while your AI tools work.

Core sponsor promise:

> Reach technical users during spare attention windows while they are waiting for coding agents and developer workflows to complete.

## Documentation Set

- [01 Business Brief](01-business-brief.md): product thesis, audience, value proposition, and positioning.
- [02 Monetization Strategy](02-monetization-strategy.md): direct sponsorships, offerwalls, affiliate cashback, economics, and risks.
- [03 Product Spec](03-product-spec.md): user experience, wait sessions, tabs, rewards, and sponsor/admin flows.
- [04 Implementation Plan](04-implementation-plan.md): architecture, monorepo, desktop app, web app, backend, phases, and tests.
- [05 Integrations And SDK](05-integrations-and-sdk.md): Codex hooks, generic local API, CLI wrapper, process watcher, and third-party tool support.
- [06 Compliance And Trust](06-compliance-and-trust.md): privacy, ad policy constraints, fraud controls, payouts, and legal boundaries.
- [07 Roadmap And Validation](07-roadmap-and-validation.md): staged rollout, validation metrics, and go/no-go criteria.
- [HANDOFF_PROMPT](HANDOFF_PROMPT.md): prompt for a remote Codex agent starting from only these Markdown files.
- [AGENTS](AGENTS.md): repo instructions for future Codex agents.

## Current State

This repository currently contains planning and handoff documentation only. No application code has been implemented yet.

The intended first implementation is:

- Desktop: Tauri v2 for macOS and Windows.
- Web/backend: Next.js + Supabase.
- Deployment: Vercel for web, Supabase for database/auth/storage/functions.
- First integration: Codex hooks/plugin.
- Broader integration model: local API, CLI wrapper, process/window watcher, and TypeScript SDK.

