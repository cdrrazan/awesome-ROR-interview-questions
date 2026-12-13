# CLAUDE.md

Project instructions for Claude Code. Follow everything here unless Rajan says otherwise in the session.

> Keep this file short and current. When a command or convention changes, update this file in the same commit. Personal, uncommitted overrides go in `CLAUDE.local.md` (gitignored).
>
> *Template source: `~/.claude/templates/CLAUDE.md`. Its rules mirror `~/.claude/rules/dev.md`; change both together.*

## Project

- **Name:** Awesome Ruby on Rails Interview Questions
- **What it is:** a curated list of websites with Ruby and Ruby on Rails interview questions, for developers preparing for interviews and people hiring them
- **Repo:** `cdrrazan/awesome-ROR-interview-questions` · **Visibility:** public
- **Stack:** Markdown only (the list is one table in `README.md`) · markdownlint-cli2 · lychee · GitHub Actions
- **Live / demo:** none (read on GitHub)
- **Author:** Rajan Bhattarai (@cdrrazan) · <github@rajan.dev>

## Where planning lives

- **Tickets:** GitHub issues (issue forms: broken link, resource suggestion)

## Commands

```bash
npx markdownlint-cli2   # lint all Markdown (config: .markdownlint-cli2.yaml)
lychee README.md        # check every listed link (config: lychee.toml)
```

There are no tests or build. CI (`.github/workflows/ci.yml`) runs both commands on push, pull request and weekly. The link check job is `continue-on-error`, so dead third-party links show in the log without blocking PRs.

## How to work in this repo

1. **The table is the product.** Rows follow the format in `CONTRIBUTING.md`: `S.N` in sequence (renumber after removals), bold linked title, italic source name, and the fixed **Has Answers** / **Type / Format** / **Published** values. Never invent a publish date; use `N/A` when the page doesn't show one.
2. **Verify before listing.** Open the page: it must be about Ruby/Rails interview questions, free to read, and not a duplicate. Don't add or remove resources unless Rajan asks.
3. **Before finishing any task:** `npx markdownlint-cli2` is clean, `lychee README.md` shows no new failures, and `CHANGELOG.md` `Unreleased` is updated for added or removed resources.
4. **Commit only when Rajan asks** ("commit", "commit this"; an approved `/rsynk-dev-ship` plan counts), then in small, atomic commits. If Rajan says "don't commit", "I'll commit" or "review only", leave changes unstaged and hand back suggested commit messages instead. One concern per commit, using Conventional Commits:
   `docs:` (resources, docs) `fix:` (broken links) `chore:` `build:` `ci:`
   Example: `docs: add Rails 8 interview questions from example.com`
5. **Branches:**
   - **Base branch:** `develop` if it exists on origin, else the default branch. This repo's default branch is `master`, so PRs go into `master`.
     `BASE=$(git ls-remote --exit-code --heads origin develop >/dev/null 2>&1 && echo develop || echo master)`
   - **Never commit directly to `develop` or `master`.** Always: create branch → commit → push → open a PR into `$BASE`. Only exception: Rajan explicitly says "commit to main/master" (or "straight to main"); then commit and push to it that one time.
   - **Branch name:** `type/TICKET-desc`, or `type/desc` when there's no ticket. `type` is the Conventional Commit type.
   - **Push and PRs need Rajan's OK.** Never force-push, never merge a PR. The `origin` remote is SSH; push over HTTPS if SSH keys aren't available.
6. **Ask before:** adding a dependency or tool, changing table columns, or changing the lint/link-check rules.
7. **Lead with one recommendation** and its reason; Rajan confirms decisions that shape scope or structure.
8. **Don't guess.** If context is missing, ask. Never invent URLs, dates, version history or resources.

## Required repo files

Keep all of these present and accurate.

| File | Purpose |
|---|---|
| `README.md` | Title, badges (real ones only), intro, resource table, column guide, contributing, license, author |
| `LICENSE` | MIT |
| `CONTRIBUTING.md` | Row format, quality bar, local checks, branching, commit style |
| `CODE_OF_CONDUCT.md` | Contributor Covenant v2.1, contact <github@rajan.dev> |
| `SECURITY.md` | Private reporting of hijacked or harmful links |
| `CHANGELOG.md` | Keep a Changelog. Add entries under `Unreleased` as you go. |
| `.github/PULL_REQUEST_TEMPLATE.md` | Summary, type, checklist |
| `.github/ISSUE_TEMPLATE/` | Broken link and resource suggestion forms |
| `.github/CODEOWNERS` | `* @cdrrazan` |
| `.github/workflows/ci.yml` | Markdown lint + link check |
| `.github/dependabot.yml` | Weekly GitHub Actions updates, grouped minor/patch, limit 5 |
| `.editorconfig`, `.gitignore`, `.gitattributes` | Consistent formatting and line endings |
| `.markdownlint-cli2.yaml`, `lychee.toml` | Lint and link-check config |

Not fundable (a link list, not a library, tool or theme), so no `FUNDING.yml`.

## Definition of done

- [ ] `npx markdownlint-cli2` clean
- [ ] `lychee README.md`: no new failures
- [ ] `CHANGELOG.md` `Unreleased` entry for added or removed resources
- [ ] Atomic Conventional Commits, no secrets committed
- [ ] CI green

## Never

- Commit secrets or `.env` files
- Force-push, or commit directly to `develop` / `master` (unless Rajan explicitly says so)
- Mix unrelated changes in one commit
- Add dependencies or tools without asking
- Add placeholder images, fake badges, invented dates or invented resources
- Start, stop or restart apps, servers, Docker or background processes unless asked
