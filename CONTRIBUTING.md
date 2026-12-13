# Contributing

Thanks for helping keep this list useful. The whole project is one Markdown
table in [README.md](README.md), so most contributions are a single row added,
fixed or removed.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Suggest a resource:** open a pull request (below), or a
  [resource suggestion issue](https://github.com/cdrrazan/awesome-ROR-interview-questions/issues/new/choose)
  if you'd rather not edit the file yourself.
- **Report a broken link:** open a
  [broken link issue](https://github.com/cdrrazan/awesome-ROR-interview-questions/issues/new/choose),
  or fix it directly in a pull request.
- **Correct details:** wrong publish date, answers that moved behind a paywall,
  a changed title.

## What makes a good resource

A resource is a good fit when it:

- Is mainly about Ruby or Ruby on Rails interview questions
- Is free to read, with no paywall or sign-up wall in front of the questions
- Is not a duplicate of something already listed (same page or a mirror of it)
- Loads over HTTPS where the site supports it

Answers are a plus, not a requirement. Question-only pages are welcome as long
as the **Has Answers** column says so.

## Adding a row

Add the row at the bottom of the table and give it the next number in the
**S.N** column. Use this format:

```markdown
| 18  | **[Page title](https://example.com/page)** | _Site name_ | Yes | Blog - Q/A | Mar 2025 |
```

| Column | What to put |
|---|---|
| **S.N** | Next number in sequence. If you remove a row, renumber the rows below it. |
| **Source Link** | The page title in bold, linked to the page. No spaces just inside the brackets. |
| **Source name** | Site or author name, in italics. |
| **Has Answers** | `Yes`, `Yes (in blog)`, `Expand on click` or `Can be viewed!`, as described in the README. |
| **Type / Format** | `Gist`, `Blog` or `App`, then `Questions`, `Q/A` or `Article + Q/A`. |
| **Published** | `Mon YYYY` of the latest publish or update shown on the page, else `N/A`. |

You don't need to line up the pipes. The linter doesn't require aligned
columns.

## Checking your change locally

Both checks also run in CI on every pull request.

```bash
# Lint Markdown (needs Node.js; npx downloads the tool on first run)
npx markdownlint-cli2

# Check that every link resolves (install: https://lychee.cli.rs)
lychee README.md
```

`lychee` accepts `403` and `429` responses because several listed sites block
automated checks while working fine in a browser.

## Branches, commits and pull requests

1. Fork the repo and create a branch from `master`, named
   `type/short-description`, for example `docs/add-rails-8-questions` or
   `fix/broken-toptal-link`.
2. Write commit messages using [Conventional Commits](https://www.conventionalcommits.org):
   - `docs:` add, update or remove a resource, or change other docs
   - `fix:` repair a broken or wrong link
   - `chore:` repo config and templates
   - `ci:` GitHub Actions workflows
3. Keep one concern per pull request (for example, one new resource, or one
   batch of dead-link fixes).
4. Open the pull request against `master` and fill in the template.
5. Add a line under `Unreleased` in [CHANGELOG.md](CHANGELOG.md) when you add
   or remove a resource.

## Questions

Open an issue if something here is unclear.
