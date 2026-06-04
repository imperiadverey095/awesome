# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

This is the [Awesome](https://github.com/sindresorhus/awesome) meta-list: a curated Markdown catalog (`readme.md`) of links to topic-specific awesome lists. There is no application server, database, or committed Node dependencies. The public site is [awesome.re](https://awesome.re).

## Cursor Cloud specific instructions

### What runs locally

| Concern | Details |
|--------|---------|
| **Primary artifact** | `readme.md` — edit per `contributing.md`, `awesome.md`, and `pull_request_template.md` |
| **CI validation** | GitHub Actions (`.github/workflows/main.yml`) runs `.github/workflows/repo_linter.sh` on PRs that change `readme.md` |
| **Lint tool** | `npx awesome-lint` (fetched on demand; not pinned in this repo) |

### Prerequisites

- **Git** — required for diffs and cloning added list repos in CI
- **Node.js + npm** — required only when reproducing `awesome-lint` locally or when CI clones a newly added list URL

No `npm install` or lockfile exists in this repository.

### Reproduce CI locally

From the repo root, with `origin/main` available (full history helps for `git diff`):

```bash
git fetch origin main
./.github/workflows/repo_linter.sh
```

The script extracts new `https://...#readme` links from `git diff origin/main -- readme.md`, clones each added repo under `cloned/`, and runs `npx awesome-lint` there.

**Gotcha:** If the diff has no new `#readme` links, the inner `grep` pipeline can exit non-zero because of `set -o pipefail`, so the script may return exit code `1` even though there is nothing to lint. That matches current upstream behavior; PRs that only edit `readme.md` without adding a new list link may hit the same case in CI.

To lint a specific awesome list manually:

```bash
git clone --depth 1 <list-repo-url> /tmp/list && cd /tmp/list && npx --yes awesome-lint
```

### Lint / test / build

| Task | Command | Notes |
|------|---------|--------|
| Lint (CI parity) | `./.github/workflows/repo_linter.sh` | Only lints **newly added** list URLs in the PR diff |
| Lint (single list) | `npx --yes awesome-lint` | Run inside a cloned awesome-list repository |
| Unit/integration tests | N/A | None in this repo |
| Build / dev server | N/A | Static Markdown only |

### Services and ports

No long-running services or ports are used for development. Optional: open `readme.md` in a Markdown preview or visit https://awesome.re in a browser to sanity-check rendering.
