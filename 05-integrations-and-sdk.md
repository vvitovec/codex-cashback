# 05 Integrations And SDK

## Integration Philosophy

Codex CashBack should not be tightly bound to Codex.

The core concept is a generic wait-session platform. Any tool should be able to tell the desktop app:

- work started,
- work is still running,
- work finished,
- work failed or was cancelled.

Codex is the first integration because the product idea came from Codex wait time and because Codex supports hooks/plugins.

## Integration Types

### 1. Codex Hooks

Use Codex hooks/plugin packaging to detect agent lifecycle.

Target events:

- `UserPromptSubmit`: start a wait session.
- `PostToolUse`: optional heartbeat/update signal.
- `Stop`: complete the wait session.

Codex integration must not modify the official Codex desktop app. It should use documented hooks/plugins only.

Payload sent to local desktop app:

```json
{
  "integrationId": "codex",
  "toolName": "Codex",
  "source": "hook",
  "event": "started",
  "contextTags": ["ai-agent", "coding"]
}
```

Do not send prompt text, code, tool output, file paths, or repo names by default.

### 2. CLI Wrapper

Command:

```bash
cashwait run -- npm test
```

Behavior:

1. Starts wait session.
2. Runs command.
3. Sends heartbeats while process runs.
4. Completes or cancels session based on process exit.
5. Returns the wrapped command exit code.

This is the easiest generic integration for developers.

### 3. Manual Timer

The desktop app includes manual session controls:

- start 5-minute session,
- start 10-minute session,
- start until stopped,
- label session.

Useful when no integration exists.

### 4. Process And Window Watcher

User can configure rules:

- process name,
- window title contains,
- command pattern,
- app bundle ID on macOS,
- executable path on Windows.

Example rules:

- when process `codex` is active for more than 15 seconds,
- when window title contains "Running tests",
- when process `xcodebuild` starts.

This should be opt-in because process/window monitoring has privacy implications.

### 5. TypeScript SDK

Package:

```bash
npm install @codex-cashback/sdk
```

Example:

```ts
import { CashWaitClient } from "@codex-cashback/sdk";

const client = new CashWaitClient();

const session = await client.startSession({
  integrationId: "my-tool",
  toolName: "My Tool",
  taskLabel: "Generating code",
  contextTags: ["ai-agent", "coding"]
});

try {
  await doLongRunningWork();
  await session.complete();
} catch (error) {
  await session.cancel({ reason: "failed" });
  throw error;
}
```

SDK should:

- discover local desktop API,
- read integration token,
- handle retries,
- send heartbeats,
- fail silently if desktop app is unavailable unless configured otherwise.

## Local API Contract

All integrations talk to local desktop API, not directly to hosted backend.

Reasons:

- central privacy control,
- consistent auth,
- local offline support,
- one place to manage focus/overlay,
- easier future permissions UI.

Required headers:

```http
Authorization: Bearer <local-device-token>
Content-Type: application/json
```

The desktop app should reject:

- missing token,
- invalid token,
- non-loopback requests,
- unknown integration unless user has approved it.

## Integration Marketplace

The hosted app should eventually list integrations:

- Codex,
- generic CLI,
- GitHub Actions local runner,
- test runners,
- build tools,
- AI IDEs,
- local automation tools.

Each integration page should include:

- install command,
- privacy behavior,
- emitted events,
- source code link,
- troubleshooting.

## Developer Experience

The integration docs should make it easy for third-party tools to add support.

Minimum external tool requirements:

1. Call local start endpoint.
2. Send heartbeat every 15-30 seconds.
3. Call complete/cancel when done.

The desktop app handles everything else.

## Failure Modes

Desktop app not running:

- SDK/CLI should show a short warning or silently no-op depending on configuration.

Session started but never completed:

- desktop heartbeat timeout marks session as stale,
- UI warns user,
- session auto-closes after timeout.

Tool finishes while user is inside offer flow:

- desktop shows completion state,
- user can return immediately,
- task flow can continue only if user chooses to keep it open.

Multiple tools running:

- support one active foreground wait session in v1,
- queue or list multiple sessions later.

