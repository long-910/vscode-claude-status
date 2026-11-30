# Changelog

All notable changes to **vscode-claude-status** are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added

- **SECURITY.md** — how to report a vulnerability privately, and everything the extension reads,
  writes and sends (files, Keychain, network hosts).
- **Issue templates** for bug reports (plan, versions, status bar text, settings) and feature requests.
- **README: "What is measured"** — why the rate-limit % (whole account, all devices and Claude apps)
  and the cost (this machine's Claude Code transcripts) can disagree, with a matching troubleshooting entry.

### Changed

- **README (English / 日本語 / 中文) reorganized** — highlights and a quick start up front, a
  dashboard card table, a *Privacy & Network Usage* section, examples, and troubleshooting.
  New screenshots of the status bar, tooltip, sidebar and dashboard, localized for each README.
- **Screenshots are generated** by `npm run screenshots` from the extension's own UI code — see
  [CONTRIBUTING.md](CONTRIBUTING.md#screenshots).
  With `sharp` installed they are palette-compressed (≈ 550 KB for all six instead of ≈ 2 MB).
- **Specs slimmed down** — pasted implementation code in `docs/features/` and `docs/DATA.md`
  replaced by tables, short descriptions and links to the source, so the specs no longer go stale.
- **Marketplace page** gets a dark gallery banner and a homepage link.
- **Pull request template** with the documentation / changelog / translation / screenshot checklist.

### Fixed

- **Japanese / Chinese dashboard showed a doubled bracket** in the 5h limit prediction
  (`約1時間35分 (（ 15:55)`); it now reads `(到達予定 15:55)` / `(预计于 15:55)`.

---

## [0.9.0] — 2026-11-23

> 0.8.0 was never published; its changes ship in 0.9.0 (upgrading from 0.7.0).

### Added

**Pricing** — see [docs/PRICING.md](docs/PRICING.md)

- **Model-aware pricing** (`claudeStatus.pricing.useModelPricing`, default `true`). Each entry is
  priced by its model with built-in rates checked against Anthropic's official price list
  (2026-10-31): Fable / Mythos 5 – 5.1, Opus 3 – 5.5, Sonnet 3 – 5.5, Haiku 3 – 5.5 (including
  the Haiku 5.5 rate card for prompts over 100K tokens), with model-specific cache-hit rates.
  - Bedrock / Vertex ids and snapshot dates are recognized.
  - A model newer than the table is priced at its family's latest rate and marked `≈`.
  - Unknown models keep the manual `claudeStatus.pricing.*` rates.
- **`claudeStatus.pricing.modelOverrides`** — exact per-model rates for new models or price
  changes, without waiting for an extension update.
- **Pricing modifiers** recorded in the transcript are applied: fast mode (2x) and US-only
  inference (1.1x on Claude 4.6+).
- **Per-model cost breakdown** for the 5-hour window in the dashboard.

**Plans** — see [docs/PLANS.md](docs/PLANS.md)

- **Usage-based Claude.ai plans** (e.g. usage-based Enterprise: seat fee plus all usage at API
  rates, no per-seat 5-hour / weekly limits) are detected from Claude Code's account info
  (`oauthAccount.billingType: "usage_based"` in `~/.claude.json`) as the new provider
  `claude-ai-usage`. They show cost only and never call the rate-limit API — previously they
  showed a meaningless `5h:0%`. Selectable manually via `claudeStatus.claudeProvider`.
- **`claudeStatus.payAsYouGo.showTimeWindows`** (default `true`) — on pay-as-you-go plans (API
  key, Bedrock, usage-based Claude.ai), turn off the 5-hour / 7-day figures and show today's
  cost instead in the status bar, sidebar and dashboard.

**Rate limits**

- **`claudeStatus.realtime.enabled` now works.** The setting existed since 0.1.0 but had no effect.
  When on, the rate-limit % (Claude.ai subscriptions) is also refreshed while Claude Code is
  idle — every `cache.ttlSeconds`, but never more often than every 5 minutes (≈ 12 small API
  calls per idle hour). Off by default; behaviour with it off is unchanged.
- **Reset countdowns in custom formats** — `claudeStatus.statusBar.format` gains `${reset5h}` /
  `${reset7d}`: the time until the 5h / 7d window resets (e.g. `1h 23m`), as in the tooltip
  ([#58](https://github.com/long-910/vscode-claude-status/pull/58)).

**Budgets**

- **Monthly budget** (`claudeStatus.budget.monthlyUsd`) and **this month's cost**, shown in the
  dashboard, sidebar and tooltip, with a progress bar and a once-a-month warning — e.g. for an
  Enterprise spend limit. Custom status bar formats gain `${costMonth}`.

**New views and commands**

- **Sidebar** — an Activity Bar *Usage Overview* with rate-limit windows, costs (5h / today /
  7d / this month), per-project costs and quick actions. Adds no file reads or API calls.
- **Status bar meter** (`claudeStatus.statusBar.showSparkline`) — `▰▰▰▱▱` next to the 5h
  percentage; custom formats gain `${bar5h}` / `${bar7d}`.
- **Export Usage Data** command — the daily history (date, cost, messages, tokens) as CSV or
  JSON.
- **Punch card** — weekday × hour cost matrix (last 30 days) in the Usage History card.

**Documentation**

- New [docs/README.md](docs/README.md) index, [PLANS.md](docs/PLANS.md) and
  [PRICING.md](docs/PRICING.md); `docs/SETTINGS.md` is now a grouped reference generated from
  `package.json`; the READMEs group settings by topic. A test keeps settings, commands and doc
  links in sync.
- Docs pass for the release: architecture diagram includes the sidebar, specs updated for the
  API-call rule (`rateLimitCallDue()`), the dashboard message protocol (`monthEstimate`,
  `setFormat`) and the punch card; CONTRIBUTING describes the PR-based release flow and Open VSX
  publishing; *Build from Source* now uses `npx @vscode/vsce package`.

### Changed

- **Minimum VS Code version raised from 1.73 to 1.82.** The rate-limit % is fetched with the
  global `fetch` API, which the extension host only provides from VS Code 1.82 (Electron 25 /
  Node.js 18). On 1.73 – 1.81 (Node.js 16) it was never available: subscribers saw
  `Not logged in` or an old cached % instead of their usage. Users of VS Code 1.81 or older
  can stay on 0.7.0.
- **Displayed costs change** for anyone using models other than Sonnet 4.x — they become more
  accurate. Set `claudeStatus.pricing.useModelPricing: false` to get the previous flat rates.
- Burn-rate prediction and the heatmap now honour the pricing settings (they always used the
  Sonnet defaults before).
- Changing a `claudeStatus.pricing.*` setting recomputes costs immediately (a normal refresh,
  under the usual API-call rules).
- Setting descriptions updated: `rateLimitApi.enabled` (cached % stays visible when off), the
  manual pricing rates (now a fallback), `statusBar.format` (all placeholders), `realtime.enabled`.
- Development dependencies updated (minor / patch); release workflow uses
  `softprops/action-gh-release@v3`.
- Test timeout raised to 10 s: tests that write settings timed out on CI macOS runners.
- The `.vsix` no longer ships repository-only files (`.github/`, `CLAUDE.md`, local
  `.claude/` settings).

### Fixed

- **Heatmap over-counted streaming responses** 2–4× in agentic sessions — it was the last
  reader without `requestId` / `message.id` deduplication. All readers now share one parser.
- The heatmap skipped a whole project when a transcript older than the heatmap window was
  still being appended to (it filtered by the directory's mtime).
- A failed rate-limit request without rate-limit headers (e.g. an expired token) was shown as
  live `0%`; the cached value is now kept.
- The daily budget warning never re-armed for pay-as-you-go users after the first day of a VS
  Code session (it waited for a 5-hour window reset); it now re-arms every calendar day.
- Tooltip and sidebar countdowns showed `60m` / `24h` (e.g. `2d 24h` is now `3d`).
- The heatmap unit test failed when run between 00:00 and 03:00 local time.
- The status bar format field's example placeholder was untranslated in Japanese / Chinese.
- The dashboard's **Month (est.)** was today's cost × 30, so one busy day could project far more
  than the month's actual cost (e.g. $2,255 on the 31st with $177 spent). It now spreads this
  month's cost so far over the days elapsed.
- The `claudeStatus.statusBar.format` setting description in Japanese / Chinese did not list
  `${reset5h}` / `${reset7d}`.
- The usage history heading read `Usage History (90 7 days)`; it now reads
  `Usage History (90 days)`.

---

## [0.7.0] — 2026-10-26

### Added

- `claudeStatus.claudeHome` setting to configure the Claude Code data directory (default `.claude`, resolved against the home directory). Projects, credentials, and cache paths all follow it; changes apply without reload.

### Changed

- `claudeStatus.claudeHome` and `claudeStatus.credentials.path` are now `machine`-scoped, so a
  workspace's `.vscode/settings.json` can no longer redirect where credentials are read from or
  where the cache is written.
- Project cost and prediction now deduplicate streaming entries by `requestId` /
  `message.id`, like the status bar totals already did since 0.5.x
  ([#31](https://github.com/long-910/vscode-claude-status/issues/31)). Their values may be
  lower than before (previously over-counted).

### Fixed

- The usage heatmap now switches to the new data directory immediately when
  `claudeStatus.claudeHome` changes, instead of showing the old directory's data for up to
  5 minutes.
- **Extension host crashes (out of memory) while Claude Code is streaming** — every append
  to a transcript fired a full rescan, with no debounce, and overlapping rescans stacked up.
  Each rescan read every `.jsonl` file whole into memory, several times over (usage, project
  cost, prediction, heatmap). With large transcripts (~100 MB) the extension host hit its
  heap limit and was killed. The fix:
  - JSONL files are now streamed line by line instead of read whole.
  - Watcher events are coalesced (at most one refresh per 5 s), and refreshes never overlap.
  - Files not modified within the relevant window (7 / 30 days) are skipped without reading.
  - Heatmap file reads are capped at 4 concurrent.
  - Transcripts are read incrementally: per file, the byte offset already consumed is
    remembered, and each refresh reads only the appended bytes. Usage, project cost and
    prediction share one in-memory index instead of each re-reading every file.
  - The heatmap is computed only while the dashboard is open.
  ([#48](https://github.com/long-910/vscode-claude-status/issues/48),
  [#47](https://github.com/long-910/vscode-claude-status/issues/47))

---

## [0.6.3] — 2026-07-28

### Fixed

- **Cache-creation cost understated for 1-hour TTL cache writes** — every cache-creation
  token was priced at the 5-minute rate (1.25x input). Anthropic bills a 1-hour TTL cache
  write at 2x input, and Claude Code writes most of its cache with the 1-hour TTL, so
  reported cost came out low. `calculateCost` now reads the per-TTL breakdown from
  `usage.cache_creation` and prices each portion at its own rate. Entries without the
  breakdown keep the whole bucket on the 5-minute rate.
  ([#44](https://github.com/long-910/vscode-claude-status/issues/44))

---

## [0.6.2] — 2026-06-13

### Added

- **Configurable status bar format** (`claudeStatus.statusBar.format`) — define a custom
  template string using placeholders: `${usage5h}`, `${usage7d}`, `${cost5h}`, `${cost7d}`,
  `${costDay}`. When `null` (default), the existing auto-generated label is used.
  ([#35](https://github.com/long-910/vscode-claude-status/issues/35))
- **Format editor in dashboard** — the Pricing & Settings card now includes an inline
  text field to set or reset `claudeStatus.statusBar.format` without opening VS Code settings.

### Fixed

- **Empty `credentials.path` setting restores % display** — when `claudeStatus.credentials.path`
  is set to `""` (empty string) via the VS Code Settings UI instead of `null`, the extension
  now correctly falls back to the default credentials path and macOS Keychain lookup, restoring
  rate-limit utilization (5h/7d %) in the status bar.

---

## [0.6.1] — 2026-05-28

### Added

- **Open VSX Registry** — the extension is now published to [Open VSX](https://open-vsx.org/extension/long-kudo/vscode-claude-status)
  in addition to the VS Code Marketplace, making it available for VSCodium, Gitpod, and
  other Eclipse Theia-based editors.
- **Open VSX badge** — README (EN / JA / ZH) now shows an Open VSX version badge.

### Changed

- **CI release workflow** — `release.yml` now publishes to both VS Marketplace and
  Open VSX Registry in a single `git tag` push via `HaaLeo/publish-vscode-extension@v2`.

---

## [0.6.0] — 2026-05-10

### Fixed

- **macOS Keychain credential lookup** — Claude Code v2.x on macOS stores OAuth credentials
  in the system Keychain under `"Claude Code-credentials"` instead of
  `~/.claude/.credentials.json`. The extension now falls back to the Keychain when the
  credentials file is absent, restoring 5h/7d utilization display on Mac.

---

## [0.5.1] — 2026-05-01

### Fixed

- **Cost deduplication** — Claude Code writes one JSONL entry per content block in a
  streaming response (thinking, text, each tool-use call), all sharing the same
  `requestId` and identical usage counts. The reader was summing every entry, inflating
  costs by 2–4× in agentic sessions. Entries are now deduplicated by `requestId`
  (falling back to `message.id`) so each API call is counted exactly once.
  Resolves [#31](https://github.com/long-910/vscode-claude-status/issues/31).

---

## [0.5.0] — 2026-04-30

### Performance

- **Lazy-load dashboard panel** — `src/webview/panel.ts` (50 KiB) is now split into
  a separate webpack chunk (`dist/panel.js`) and loaded on demand when the user first
  opens the dashboard. The startup bundle (`dist/extension.js`) shrinks from **118 KiB
  to 73 KiB** (−38%), reducing V8 parse time and improving the extension activation time.
  The status bar always appears immediately; only the dashboard itself loads on first use.

### Fixed

- **Minimum VS Code version** — lowered the engine requirement from `^1.109.0` to
  `^1.73.0`. The extension uses no API newer than `vscode.l10n` (added in 1.73), so
  the previous floor was unnecessarily high and blocked installation on VS Code
  1.73–1.108. Resolves [#28](https://github.com/long-910/vscode-claude-status/issues/28).

---

## [0.4.3] — 2026-04-26

### Fixed

- **Duration rollover** — the WebView "resets in" formatter no longer renders impossible
  values like `"1h 60m"` or `"1d 24h"`. After rounding, sub-units that reach their
  maximum (minutes → 60, hours → 24) are now normalised upward: `60m` promotes to `1h`,
  a `60`-minute overshoot in the hours branch promotes the hour count (and a resulting
  `24h` promotes to `1d`), and a `24h` overshoot in the days branch promotes the day
  count. Extracted into a testable `src/webview/formatDuration.ts` module with boundary
  tests covering all rollover edges.

---

## [0.4.2] — 2026-03-15

### Changed

- **Status bar time format** — duration values (stale-cache age, reset countdowns) now display
  days (`d`) and hours (`h`) in addition to minutes (`m`), so long durations like
  "1440m ago" are shown as "1d ago" and "120m ago" as "2h ago".
- **Social preview image** — updated OGP/social-preview image URL across all README files
  (EN / JA / ZH-CN).

### Fixed

- **i18n completeness (JA / ZH-CN)** — all previously untranslated UI strings are now
  registered in the runtime l10n bundle files and fully translated:
  - `formatDuration` uses `vscode.l10n.t` for time units, so durations appear in the
    active locale (e.g. "2時間30分前" in Japanese, "2小时30分钟前" in Chinese).
  - Dashboard (`panel.ts`): 60 + strings covering card titles, buttons, alerts, and
    status labels added to `bundle.l10n.{ja,zh-cn}.json`.
  - WebView `fmt()` helper updated to use i18n unit strings and now also supports days.
  - Removed dead keys `{0}m ago` / `__N__m ago` from both bundle files.

---

## [0.4.1] — 2026-03-09

### Added

- **Internationalization (i18n)** — the extension UI now supports English, Japanese (日本語),
  and Simplified Chinese (简体中文):
  - `package.nls.json` / `package.nls.ja.json` / `package.nls.zh-cn.json` — command titles
    and all VS Code Settings descriptions are translated via the standard `%key%` NLS mechanism.
  - `l10n/bundle.l10n.ja.json` / `l10n/bundle.l10n.zh-cn.json` — runtime strings
    (status bar labels, notifications, tooltips, input prompts) translated using
    `vscode.l10n.t()`.
  - Dashboard WebView — translated via an `i18n` object built on the extension host
    (using `vscode.l10n.t()`) and injected as `window.i18n` into the WebView at creation
    time; all card titles, labels, alerts, and chart tooltips are localized.
  - `package.json` gains `"l10n": "./l10n"` field to register the bundle directory.

- **Chinese README** (`README.zh.md`) — full Simplified Chinese translation of the README,
  added to the language switcher in `README.md` and `README.ja.md`.

### Fixed

- **Dashboard screenshot not shown on VS Code Marketplace** — the screenshot was hosted
  on `github.com/user-attachments/`, which is not in the Marketplace's image allowlist.
  Moved the image reference to `docs/screenshots/dashboard.png` (served via
  `raw.githubusercontent.com`) and excluded `docs/**` from the `.vsix` via `.vscodeignore`
  so the package size is unaffected.

---

## [0.4.0] — 2026-03-08

### Added

- **Rate Limit Timeline chart** — Chart.js line chart in the Prediction card showing
  projected 5h utilization from now to the next window reset. Includes:
  - Solid fill line from current utilization to predicted exhaustion point (100 %)
  - Linear projection continues flat at 100 % through to reset if exhaustion is predicted
  - Orange dashed reference line at 75 % (warning threshold)
  - Red dashed reference line at 100 % (hard limit)
  - Line colour adapts to severity: blue → orange (≥ 75 %) → red (≥ 90 %)
  - Tooltip shows utilization % at each time point
  - Chart hidden automatically for non-claude-ai providers and when no utilization
    data is available

- **Token breakdown** — collapsible section inside the Token Cost card (▶ toggle):
  - Per-type token counts and individual costs for the 5 h window:
    Input tokens (`$X.XX/M`), Output tokens, Cache read, Cache create
  - **Cache hit ratio** — percentage of input tokens served from cache (`cache_read /
(input + cache_read)`); shows "Good! Cache is saving cost." when ≥ 50 %
  - All costs use the currently configured `claudeStatus.pricing.*` rates

- **Monthly cost projection** — "Month (est.)" row in the Token Cost card:
  - Derived from today's JSONL cost × 30 (falls back to 7-day average if today = $0)
  - Hidden when no cost data is available yet

- **Weekly budget progress bar** — shown in the Prediction card when
  `claudeStatus.budget.weeklyUsd` is set:
  - Progress bar, spent / total / percentage display
  - Warning alert at ≥ 80 % of weekly budget

- **Pricing & Settings card** — always-visible card above the Usage History section:
  - Token pricing grid: Input / Output / Cache read / Cache create (per 1M tokens)
  - Status badges: provider type, API enabled/disabled state, cache TTL
  - "⚙ Edit pricing & settings" button opens VSCode settings filtered to `claudeStatus`
  - Collapsible via "▲ Hide" / "▼ Show" toggle (default: expanded)

### Fixed

- **CSP: inline `onclick` attributes blocked** — all `onclick="fn()"` HTML attributes
  have been replaced with `addEventListener` calls (for static buttons) and a single
  document-level event delegation handler (for dynamically generated buttons).
  This fixes Token breakdown, Pricing & Settings toggle, budget configure / save /
  disable buttons, and the "Edit pricing & settings" link — all of which were silently
  blocked by the `script-src 'nonce-...'` Content Security Policy.

### Changed

- `DashboardMessage` now includes `pricing: TokenPricing` and
  `settings: { provider, apiEnabled, cacheTtlSeconds, weeklyBudget }` so the WebView
  can render the Pricing & Settings card and token breakdown without extra round-trips.
- Pricing & Settings card re-renders on every data update to stay in sync when settings
  change while the dashboard is open.

---

## [0.3.3] — 2026-03-05

### Added

- **Multi-provider support** — the extension now handles AWS Bedrock and direct
  API key users in addition to Claude.ai subscriptions:
  - **Auto-detection** (`claudeStatus.claudeProvider: "auto"`, default) — checks
    for an OAuth credentials file first; if absent, inspects environment variables
    (`ANTHROPIC_BEDROCK_BASE_URL`, `AWS_BEDROCK_RUNTIME_URL`, `CLAUDE_AWS_REGION`
    for Bedrock; `ANTHROPIC_API_KEY` for API key); falls back to cost-only display
    when local JSONL data is available, or `Not logged in` when no data exists.
  - **Explicit provider setting** (`claudeStatus.claudeProvider`) — can be set to
    `"claude-ai"`, `"aws-bedrock"`, or `"api-key"` to skip auto-detection.
  - AWS Bedrock / API key users: rate-limit percentages are hidden; status bar
    always shows token cost (`5h:$0.15 7d:$0.42`) computed from local JSONL.
- **`has7dLimit` detection** — the 7 d utilization window is now detected at
  runtime from the presence of `anthropic-ratelimit-unified-7d-reset` response
  header. Plans that only expose a 5 h window (e.g. certain Claude.ai tiers)
  will show only `5h:X%` without a 7 d column.
- **`claudeStatus.claudeProvider`** setting added to `package.json` contributes
  (enum: `"auto"` | `"claude-ai"` | `"aws-bedrock"` | `"api-key"`, default `"auto"`).

### Changed

- **`src/data/apiClient.ts`** — `RateLimitData` gains `has7dLimit: boolean`;
  `fetchRateLimitData` sets it from header presence; `allowed_warning` no longer
  triggers on 7 d utilization when `has7dLimit` is false; new exported
  `detectProvider()` performs credential + env-var probing.
- **`src/data/dataManager.ts`** — `ClaudeUsageData` gains `has7dLimit` and
  `providerType`; `dataSource` union extended with `'local-only'`; `getUsageData`
  skips API rate-limit call for non-claude-ai providers.
- **`src/statusBar.ts`** — `buildLabel` forces cost mode for non-claude-ai
  providers and omits 7 d column when `has7dLimit` is false; `buildTooltip`
  shows rate-limit bars only for claude-ai and adapts header for other providers;
  `applyColor` skips warning/error colours for non-claude-ai providers.
- **`src/config.ts`** — added `claudeProvider` getter.
- **`src/test/suite/statusBar.test.ts`** — `makeData` helper updated with
  `has7dLimit: true` and `providerType: 'claude-ai'` defaults.

---

## [0.3.2] — 2026-03-01

### Added

- **`CONTRIBUTING.md`** (new) — consolidated developer guide replacing
  `DEVELOPMENT.md`; covers local setup, project structure, architecture,
  data flow, JSONL format, token cost formula, CI/CD workflows, release
  procedure, and feature spec index.
- **`.github/dependabot.yml`** (new) — Dependabot configuration for automatic
  dependency updates: npm (weekly, Monday 03:00 JST) and GitHub Actions (weekly,
  Monday 03:00 JST); minor/patch updates grouped; `@types/vscode` major bumps
  ignored; PRs assigned to `long-910` with `dependencies` labels.
- **`package.json`** — Added `sponsor.url` (`https://github.com/sponsors/long-910`)
  and `bugs.url` fields for VS Code Marketplace display.

### Changed

- **`README.md`** / **`README.ja.md`** — Added GitHub Sponsors badge; Contributing
  section now links to `CONTRIBUTING.md`.
- **`package.json`** — Formatted `enum` arrays to multi-line JSON style
  (cosmetic; no functional change).
- **`.gitignore`** — Added `*Zone.Identifier` to suppress Windows/WSL
  alternate data stream files from being tracked.

### Removed

- **`DEVELOPMENT.md`** — content fully migrated to `CONTRIBUTING.md`.
- **`vsc-extension-quickstart.md`** — VS Code scaffold template, superseded
  by project-specific documentation.

---

## [0.3.1] — 2026-02-28

### Changed

- **`README.md`** — split into user-facing content only; removed How It Works,
  CI/CD, and Development sections; fixed Marketplace install section
  (removed "coming soon" label)
- **`README.ja.md`** — full sync with English README in the same structure
- **`DEVELOPMENT.md`** (new) — dedicated developer guide containing:
  data flow, JSONL format, project path mapping, token cost formula,
  CI/CD workflows, release procedure, local setup, project structure,
  and architecture diagram
- **`CLAUDE.md`** — added rule: never push directly to `main`; always open a PR

---

## [0.3.0] — 2026-02-28

### Added

#### Session History Heatmap — Feature 05

- **`src/webview/heatmap.ts`** (new) — Data aggregation engine:
  - `getHeatmapData(days)` — reads all projects' JSONL in parallel
    (`Promise.all`); skips directories/files with `mtime < cutoff` for
    performance; returns `HeatmapData { daily, hourly, generatedAt }`.
  - `aggregateByDay(entries, days)` — groups entries by local date key
    (`YYYY-MM-DD`), fills every day in the window with zeroes for gaps,
    returns array in ascending date order.
  - `aggregateByHour(entries, days)` — buckets entries into 24 local-hour
    slots for the last 30 days, computes `avgCost` and `count` per hour.
  - Helper functions exported for unit testing.
- **`src/data/dataManager.ts`** — Added `getHeatmapData()` with a 5-minute
  in-memory TTL cache and `getLastHeatmapData()` (synchronous).
  `refresh()` / `forceRefresh()` fire `onDidUpdate` twice: once immediately
  (fast; usage + prediction), then again when the heatmap finishes in the
  background (`refreshHeatmapBackground()`). A `heatmapPending` guard
  prevents concurrent recomputes.
- **`src/webview/panel.ts`** — Full heatmap section in the dashboard:
  - **Daily heatmap** — CSS grid (`grid-template-rows: repeat(7, 12px);
grid-auto-flow: column`) with day-of-week padding for correct alignment,
    month labels, five green intensity levels (l0–l4) based on cost relative
    to the window maximum, hover tooltip showing date + cost + message count.
  - **Hourly bar chart** — `<canvas id="hourlyChart">` rendered by
    Chart.js 4.4.0 loaded from `cdn.jsdelivr.net`; respects VS Code CSS
    variables for foreground and progress-bar colours; previous chart
    instance is destroyed before re-render to prevent leaks.
  - Chart.js CDN script tag added (nonce-gated, allowed by existing CSP).
  - `HeatmapData` placeholder type replaced with real import from
    `dataManager`; `sendUpdate()` passes `getLastHeatmapData()`.
  - On WebView `ready`, a background heatmap load is triggered if no cached
    data is available, followed by a second `sendUpdate` when complete.
- **`src/test/suite/heatmap.test.ts`** (new) — Unit tests for pure functions:
  `aggregateByDay` (length, zero-fill, cost accumulation, date format, sort
  order) and `aggregateByHour` (length, hour indices, avg computation, window
  cutoff).

---

## [0.2.0] — 2026-02-28

### Added

#### Usage Prediction & Budget Alerts — Feature 04

- **`src/data/prediction.ts`** (new) — Prediction engine with three exported
  pure functions (`calculateBurnRate`, `buildRecommendation`) and a main async
  entry point (`computePrediction`):
  - Reads the last 30-minute JSONL window to compute a burn rate in USD/hour.
  - Estimates time until the 5 h rate-limit window is exhausted:
    derives total capacity from `cost5h / utilization5h`, then divides
    remaining capacity by current burn rate; result is capped at `resetIn5h`
    so the prediction is never beyond the next window reset.
  - Returns `safeToStartHeavyTask: true` when > 30 minutes remain.
  - Optional daily budget: computes `budgetRemaining` and `budgetExhaustionTime`
    from `costToday` and burn rate.
- **`src/data/dataManager.ts`** — Added `getPrediction()` (computes fresh,
  caches result) and `getLastPrediction()` (returns cached value synchronously).
  `refresh()` / `forceRefresh()` now call `getPrediction()` before firing
  `onDidUpdate`, so notification listeners always see an up-to-date prediction.
- **`src/config.ts`** — Added `setDailyBudget(value: number | null)` method.
- **`src/webview/panel.ts`** — Replaced placeholder `PredictionData` type with
  the real import from `dataManager`. `sendUpdate()` is now `async` and calls
  `getPrediction()` on each update. The Prediction card in the dashboard now
  shows:
  - Burn rate row (`$X.XX/hr`)
  - Rate-limit exhaustion alert (info / warning / error styling by severity)
  - Daily budget progress bar + exhaustion time (when budget is set)
  - Collapsible budget input form ("⚙ Set daily budget" / "⚙ Configure budget")
  - Recommendation text
    The `setBudget` message handler now calls `config.setDailyBudget()` and
    triggers `forceRefresh()` instead of a no-op placeholder.
- **`src/extension.ts`** — Notification system:
  - `notifiedKeys` `Set<string>` deduplicates alerts within a session window.
  - `checkWindowReset()` clears keys when `resetIn5h` jumps by > 1 h (window
    reset detected).
  - `checkAndNotify()` fires `showWarningMessage` at ≤ threshold minutes,
    `showErrorMessage` with "Open Dashboard" action at ≤ 10 min; marks key
    **before** `await` to prevent duplicate dialogs.
  - Budget warning fires once when `budgetRemaining / dailyBudget` falls below
    `(100 − alertThresholdPercent) %`.
  - `vscode-claude-status.setBudget` command now opens an `InputBox` with
    validation; empty input disables the budget, a number saves it.
- **`src/test/suite/prediction.test.ts`** (new) — Unit tests for pure functions:
  `calculateBurnRate` (zero-entry edge case, positive rate) and
  `buildRecommendation` (all four severity levels).

---

## [0.1.0] — 2026-02-28

Initial release implementing the full data layer, status bar, WebView dashboard,
and project-level cost tracking.

### Added

#### Data Layer (`src/data/`)

- **`jsonlReader.ts`** — Parses `~/.claude/projects/**/*.jsonl` locally (no network);
  aggregates `input_tokens`, `output_tokens`, `cache_read_input_tokens`,
  `cache_creation_input_tokens` for the last 5 h, today, and 7 d windows.
  Calculates USD cost using Claude Sonnet 4.x pricing
  ($3.00 / $15.00 / $0.30 / $3.75 per 1 M tokens).
- **`apiClient.ts`** — Fetches Anthropic rate-limit utilization headers
  (`anthropic-ratelimit-unified-5h-utilization`, `7d-utilization`, reset times)
  with a minimum 5-minute call interval when Claude Code is idle.
  Reads OAuth token from `~/.claude/.credentials.json`.
- **`cache.ts`** — Disk-backed JSON cache at `~/.claude/vscode-claude-status-cache.json`
  (version 1). Stores API response only; JSONL costs are always read fresh.
  Exposes `readCache()`, `writeCache()`, `isCacheValid()`, `getCacheAge()`.
- **`dataManager.ts`** — Singleton data orchestrator. Owns a
  `vscode.EventEmitter<ClaudeUsageData>` that fires on every refresh.
  Starts a `FileSystemWatcher` on `~/.claude/projects/**/*.jsonl` so the
  extension reacts within seconds of any Claude Code activity.
  Exposes `getUsageData()`, `forceRefresh()`, `refreshProjectCosts()`.
- **`projectCost.ts`** — Maps open VS Code workspace folders to their Claude Code
  session directories using two strategies:
  1. Hash: replace every non-alphanumeric character with `-`
     (`/home/user/my-app` → `-home-user-my-app`).
  2. Fallback: scan JSONL `cwd` fields for exact path match.
     Aggregates `costToday`, `cost7d`, `cost30d`, `sessionCount`, `lastActive`
     per project. Multi-root workspaces are each tracked independently.

#### Status Bar (`src/statusBar.ts`)

- Persistent status bar item (left-aligned, priority 10).
- **Percent mode** (default): `🤖 5h:45% 7d:62%`
- **Cost mode**: `🤖 5h:$14.21 7d:$53.17`
- Warning indicator `⚠` when utilisation ≥ 75 %.
- Denied indicator `✗` when rate limit is hit.
- Stale cache suffix `[10m ago]` when cached data is more than 5 minutes old.
- Project cost suffix `| my-app:$3.21` (single workspace) or
  `| PJ:$5.43` (multi-root aggregate).
- Rich hover tooltip with full token breakdown, reset countdown, and project
  cost table.

#### WebView Dashboard (`src/webview/panel.ts`)

- `DashboardPanel` singleton — opens a side panel with live usage data.
- HTML/CSS/JS embedded as a TypeScript template literal (no separate HTML
  file required; compatible with webpack bundling and `.vscodeignore`).
- Content Security Policy with per-session nonce; Chart.js loaded from CDN.
- Sections: Current Usage (colour-coded progress bars), Token Cost (5 h /
  today / 7 d), Project Cost (today / 7 d / 30 d per workspace folder).
- Responds to `vscode.postMessage` protocol: `ready`, `refresh`,
  `toggleMode`, `setBudget` from panel → extension; `update`,
  `setDisplayMode` from extension → panel.
- Supports VS Code light, dark, and high-contrast themes via CSS variables.

#### Extension Entry Point (`src/extension.ts`)

- Activation event: `onStartupFinished`.
- Commands registered:
  - `vscode-claude-status.openDashboard` — open / reveal dashboard panel.
  - `vscode-claude-status.refresh` — force immediate API + JSONL refresh.
  - `vscode-claude-status.toggleDisplayMode` — toggle `%` ↔ `$` mode.
  - `vscode-claude-status.setBudget` — set or disable daily budget via InputBox.
- Keyboard shortcut: `Ctrl+Shift+Alt+C` (`⌘⇧⌥C` on macOS) for toggle.
- 60-second render timer for stale-age display even when JSONL is unchanged.
- Workspace folder change listener re-fetches project costs automatically.

#### Configuration (`package.json` contributes)

- `claudeStatus.displayMode` (`"percent"` | `"cost"`, default `"percent"`)
- `claudeStatus.statusBar.alignment` (`"left"` | `"right"`, default `"left"`)
- `claudeStatus.statusBar.showProjectCost` (boolean, default `true`)
- `claudeStatus.cache.ttlSeconds` (60–3600, default `300`)
- `claudeStatus.realtime.enabled` (boolean, default `false`)
- `claudeStatus.budget.dailyUsd` (number | null, default `null`)
- `claudeStatus.budget.weeklyUsd` (number | null, default `null`)
- `claudeStatus.budget.alertThresholdPercent` (1–100, default `80`)
- `claudeStatus.notifications.rateLimitWarning` (boolean, default `true`)
- `claudeStatus.notifications.rateLimitWarningThresholdMinutes` (5–120, default `30`)
- `claudeStatus.notifications.budgetWarning` (boolean, default `true`)
- `claudeStatus.heatmap.days` (30 | 60 | 90, default `90`)
- `claudeStatus.credentials.path` (string | null, default `null`)

#### Tests (`src/test/suite/`)

- `jsonlReader.test.ts` — unit tests for `calculateCost()` pricing formula.
- `cache.test.ts` — unit tests for `isCacheValid()` and `getCacheAge()`.
- `statusBar.test.ts` — label / tooltip builder tests covering all display
  states (not-logged-in, no-data, denied, warning, stale, project costs,
  multi-root aggregate).
- `projectCost.test.ts` — unit tests for `workspacePathToHash()` including
  the real-world `sb_git` path verified against live Claude Code data.

### Technical Notes

- JSONL entries are read from `entry.message.usage` (not `entry.usage` as
  some older docs suggest); the `costUSD` field is not present in current
  Claude Code output and is therefore always computed client-side.
- Project directory hash uses `replace(/[^a-zA-Z0-9]/g, '-')` — verified
  against real `~/.claude/projects/` directory names.

---

[Unreleased]: https://github.com/long-910/vscode-claude-status/compare/v0.9.0...HEAD
[0.9.0]: https://github.com/long-910/vscode-claude-status/compare/v0.7.0...v0.9.0
[0.7.0]: https://github.com/long-910/vscode-claude-status/compare/v0.6.3...v0.7.0
[0.6.3]: https://github.com/long-910/vscode-claude-status/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/long-910/vscode-claude-status/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/long-910/vscode-claude-status/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/long-910/vscode-claude-status/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/long-910/vscode-claude-status/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/long-910/vscode-claude-status/compare/v0.4.3...v0.5.0
[0.4.3]: https://github.com/long-910/vscode-claude-status/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/long-910/vscode-claude-status/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/long-910/vscode-claude-status/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/long-910/vscode-claude-status/compare/v0.3.3...v0.4.0
[0.3.3]: https://github.com/long-910/vscode-claude-status/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/long-910/vscode-claude-status/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/long-910/vscode-claude-status/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/long-910/vscode-claude-status/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/long-910/vscode-claude-status/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/long-910/vscode-claude-status/releases/tag/v0.1.0
