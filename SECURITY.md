# Security Policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems. Report them privately through
GitHub: **Security → Report a vulnerability**
([new advisory](https://github.com/long-910/vscode-claude-status/security/advisories/new)).

Include the extension version, your OS and VS Code version, and the steps to reproduce.
Never include a real access token.

## Supported versions

Only the latest release on the VS Code Marketplace / Open VSX receives fixes.

## What the extension accesses

The extension handles a Claude Code access token, so here is everything it reads, writes and
sends. Implementation details are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#security).

| | What | Why |
|---|---|---|
| **Reads** | `<claudeHome>/projects/**/*.jsonl` (Claude Code transcripts, default `~/.claude`) | Cost — only token usage, model, timestamp and the project's `cwd` are read; message content is ignored |
| | `<claudeHome>/.credentials.json`, or the macOS Keychain entry `Claude Code-credentials` | OAuth access token for the rate-limit request (Claude.ai subscriptions only) |
| | `~/.claude.json`, or `<claudeHome>/.claude.json` for a custom data directory (`oauthAccount.billingType` only) | Detecting usage-based plans |
| **Writes** | `<claudeHome>/vscode-claude-status-cache.json` | The last rate-limit percentages and reset times — no token, no transcript content |
| | A file you choose in **Export Usage Data…** | Daily cost totals (CSV / JSON) |
| **Network** | `https://api.anthropic.com/v1/messages` | Rate-limit headers; ≈ 9 tokens per call, at most every 5 min, only while Claude Code is active ([docs/PLANS.md](docs/PLANS.md)) |
| | `https://cdn.jsdelivr.net` (dashboard only) | Chart.js, pinned to a fixed version |

- The token is never stored in settings, logged, or sent anywhere except `api.anthropic.com`.
- `claudeStatus.claudeHome` and `claudeStatus.credentials.path` are machine-scoped settings, so an
  opened workspace cannot redirect them.
- No telemetry or analytics. `claudeStatus.rateLimitApi.enabled: false` stops all API calls.
