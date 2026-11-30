# Contributing to vscode-claude-status

Thank you for your interest in contributing!
This document covers everything you need to set up a local development environment,
understand the codebase internals, and submit a pull request.

For user-facing documentation see [README.md](README.md).

---

## How to Contribute

Bugs and ideas: open an [issue](https://github.com/long-910/vscode-claude-status/issues/new/choose) —
the templates ask for your plan, versions and the status bar text. Security problems: please report
them privately as described in [SECURITY.md](SECURITY.md).

1. **Fork** the repository and create a branch:
   ```bash
   git checkout -b feat/my-feature
   ```
2. Read [CLAUDE.md](CLAUDE.md) for coding conventions, non-negotiable rules, and
   implementation order.
3. Make your changes, then run the quality checks:
   ```bash
   npm run lint && npm test
   ```
   Both must be clean before committing.
4. Open a **pull request** against `main` — direct pushes to `main` are not allowed.

---

## Local Development

### Setup

```bash
git clone https://github.com/long-910/vscode-claude-status.git
cd vscode-claude-status
npm install
```

Press **F5** in VS Code to launch the Extension Development Host.

### Commands

```bash
npm run compile        # webpack bundle (development)
npm run watch          # watch mode
npm run compile-tests  # compile test files to out/
npm run lint           # ESLint
npm test               # full test suite
npm run package        # production webpack bundle (dist/)
npx @vscode/vsce package  # installable .vsix (runs `npm run package` first)
```

### Project Structure & How It Works

The module map, data flow and specs are in [docs/](docs/README.md) — start with
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). In one paragraph:

> Claude Code appends to `~/.claude/projects/<project>/<session>.jsonl`. A file watcher
> triggers `DataManager.refresh()`, which reads only the appended bytes (`usageIndex.ts`),
> prices each entry by its model (`pricing.ts`, see [docs/PRICING.md](docs/PRICING.md)) and,
> for Claude.ai subscriptions only, refreshes the rate-limit % at most once per 5 minutes
> while Claude Code is active ([docs/PLANS.md](docs/PLANS.md)). The status bar, sidebar and
> dashboard all render the same `DataManager` data.

Tests live in `src/test/suite/` and run inside VS Code via `npm test`. Pure modules (pricing,
budgets, export, heatmap aggregation) have no `vscode` dependency. `docs.test.ts` checks that
every setting and command is documented and that doc links resolve.

### Screenshots

The images in [docs/screenshots/](docs/screenshots/) are generated, not captured by hand.
`scripts/screenshots.js` loads the compiled dashboard, status bar and sidebar code with a stubbed
`vscode` module, feeds it fixed sample data, and renders it with Playwright in the VS Code
Dark Modern colours — so the pictures always match the current UI, in every README language.
With `sharp` installed the PNGs are palette-compressed to about a quarter of their size.

```bash
npm install --no-save playwright sharp && npx playwright install chromium   # once
npm run screenshots   # → docs/screenshots/{overview,dashboard}{,.ja,.zh}.png
```

Regenerate them whenever a UI surface or a translation changes. The sample data lives at the
top of the script.

---

## CI / CD

### CI (`ci.yml`) — Lint, Build & Test

Triggered on every **push** and **pull request** to `main`.

```
push / pull_request → main
  └── matrix: ubuntu-latest / macos-latest / windows-latest
        ├── npm ci
        ├── npm run lint
        ├── npm run compile
        └── npm test  (Linux: xvfb-run for headless VSCode)
```

All three platforms must pass before a PR can be merged.

### Release (`release.yml`) — Package & Publish

Triggered when a **version tag** (`v*`) is pushed
(e.g. `git tag v0.9.0 && git push origin v0.9.0`).

```
push tag v*
  ├── npm ci
  ├── npm run lint
  ├── npm run compile
  ├── npm test  (xvfb-run)
  ├── vsce package  →  *.vsix
  ├── Extract release notes from CHANGELOG.md
  ├── Create GitHub Release  (attaches .vsix, marks pre-release if tag contains "-")
  ├── Publish to VS Marketplace  (requires VSCE_PAT secret)
  └── Publish to Open VSX        (requires OVSX_PAT secret)
```

#### Required Secrets

| Secret | Description |
|--------|-------------|
| `VSCE_PAT` | Personal Access Token for [VS Marketplace](https://marketplace.visualstudio.com/) publishing |
| `OVSX_PAT` | Access token for [Open VSX](https://open-vsx.org/) publishing |

`GITHUB_TOKEN` is provided automatically by GitHub Actions and needs no configuration.

#### Release Flow (step by step)

1. Merge all changes to `main` and make sure CI is green.
2. On a release branch (`chore/release-vX.Y.Z`):
   - Update `CHANGELOG.md` — move `[Unreleased]` content into a new
     `## [X.Y.Z] — YYYY-MM-DD` section, restore an empty `## [Unreleased]` above it, and add
     the `[X.Y.Z]` compare link at the bottom.
   - Bump `"version"` in `package.json` and `package-lock.json`
     (`npm version X.Y.Z --no-git-tag-version`).
   - If a UI surface changed, regenerate the screenshots (`npm run screenshots`, see [Screenshots](#screenshots)).
   - Optionally check the package locally: `npx @vscode/vsce package` → `vscode-claude-status-X.Y.Z.vsix`.
3. Open a PR `chore: release vX.Y.Z` and merge it once CI is green.
4. Tag the merged commit on `main` and push the tag:
   ```bash
   git checkout main && git pull
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```
5. The Release workflow runs automatically — the GitHub Release is created (with the
   `.vsix` attached) and the extension is published to the Marketplace and Open VSX within
   a few minutes.

> **Pre-release**: Tags containing `-` (e.g. `v0.9.0-beta.1`) are automatically
> marked as pre-release on GitHub and published with `--pre-release` to the Marketplace.

---

## Feature Specifications & Architecture

See the documentation index: [docs/README.md](docs/README.md).

