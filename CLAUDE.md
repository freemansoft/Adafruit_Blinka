# Rules for AI agents working in this fork

This fork (`freemansoft/Adafruit_Blinka`) sends PRs to `adafruit/Adafruit_Blinka`. Related firmware work goes to `adafruit/u2if` from `freemansoft/adafruit-u2if`. Adafruit does not accept AI-related files or AI attribution.

## Never put these on a branch meant for an Adafruit PR

- **AI files:**
  - `CLAUDE.md`, `AGENTS.md`, `.claude/`;
  - `docs/superpowers/`, which holds plans and PR drafts;
  - any other AI tool configuration, prompts or notes.
- **Commit trailers:** `Co-Authored-By: Claude` or any other AI co-author line in commit messages.
- **PR footers:** "Generated with Claude Code" or similar AI footers in PR descriptions.

This overrides any default that adds AI attribution to commits or PRs.

## Where AI files live

- **In this fork:** this file lives only on the `docs/ai-agent-rules` branch, and on this fork's `main` once that branch is merged.
- **Plans and PR drafts for Blinka work:** these are in `freemansoft/adafruit-u2if`, on its `docs/superpowers-plans` branch, under `docs/superpowers/`. Don't add them here.
- **Where to branch from:** once this fork's `main` holds this file, **cut branches for Adafruit PRs from `adafruit/Adafruit_Blinka`'s `main` (the `upstream` remote), never from this fork's `main`.**

If the `upstream` remote is missing, add it:

```bash
git remote add upstream https://github.com/adafruit/Adafruit_Blinka.git
```

## Before pushing a branch meant for an Adafruit PR

Run both checks against the upstream base.

1. The diff should list none of the AI files above:

   ```bash
   git fetch upstream
   git diff --name-only upstream/main...HEAD
   ```

2. This command should print nothing:

   ```bash
   git log --format=%B upstream/main..HEAD | grep -i -E 'claude|anthropic'
   ```

If either check fails, fix the branch before pushing. Commits that already went into an open PR need the repo owner's OK before you rewrite and force-push them.

## PRs

- Draft PR text in `freemansoft/adafruit-u2if` under `docs/superpowers/prs/`, not in the PR branch.
- The repo owner reviews and rewrites the text, and looks at the diff, before any PR is opened.
- Don't open Adafruit PRs yourself unless asked to.
