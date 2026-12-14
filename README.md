# `shanesalski/.github` — Plug-and-Play Repo Automation

Central hub for reusable GitHub Actions workflows and starter templates across `Slip`, `sidelineshift`, `agent-workspace`, and `agent-toolkit` (`$0`, built-in `GITHUB_TOKEN`).

## What is included

- **`.github/workflows/stale-cleanup.yml`** — Reusable `workflow_call` using official `actions/stale@v9`.
  - Labels PRs `stale` after 14 days of inactivity.
  - Defaults `days-before-pr-close: -1` (label-only) to honor `Slip/docs/worktree-cleanup-checklist.md` (closing PRs requires owner approval).
  - Exempts `keep-open`, `pinned`, `security`, `blocked`, and `waiting` labels.
- **`.github/workflows/auto-pr-on-push.yml`** — Reusable `workflow_call` that opens a PR on GitHub when an `agent/*` branch is pushed (so sandboxed agents only need `git push`, not local `gh`).
  - Skips `main`, `master`, `staging`, `sync/*`, and `backup/*`.
- **`.github/workflows/actionlint.yml`** — Reusable `workflow_call` running checksum-verified `actionlint` `v1.7.12` on `.github/workflows/**`.
- **`.github/workflows/close-merged-prs.yml`** — Reusable `workflow_call` that closes open PRs whose head commit is already in `main` (skipping `keep-open`).
- **`.github/workflow-templates/`** — Starter templates (`stale-cleanup`, `auto-pr-on-push`) that show up under **Actions -> New workflow** in GitHub for any repo under `shanesalski`.

## Publish to GitHub (one-time, from your Terminal)

```zsh
cd /Users/shanesalski/Documents/Projects/shanesalski-dot-github
git init -b main
git add .
git commit -m "chore: add reusable actions/stale@v9 PR cleanup workflow"
gh repo create shanesalski/.github --public --source=. --push
```

## Plug into any repo (10 lines)

Save as `.github/workflows/stale-cleanup.yml` in `Slip`, `sidelineshift`, `agent-workspace`, or `agent-toolkit`:

```yaml
name: Stale PR Cleanup
on:
  schedule:
    - cron: '0 9 * * 1'
  workflow_dispatch:
permissions:
  issues: write
  pull-requests: write
jobs:
  cleanup:
    uses: shanesalski/.github/.github/workflows/stale-cleanup.yml@main
```
