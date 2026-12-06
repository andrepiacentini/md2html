# AGENTS.md — md2html

This file is **self-contained**: md2html is public open source, and contributors' agents do not have the
maintainer's private rules. If your setup also loads `~/.claude/AGENTS.md` (the maintainer's machine), this
file wins wherever they differ. Human contributors follow [CONTRIBUTING.md](CONTRIBUTING.md); an agent follows
that file too. The agent proposes and implements; a human reviews every change before it is committed and merged.

## Project

- **What it is:** a Python CLI that renders a Markdown file as a faithful, self-contained HTML page and opens
  it in the browser. Open source (MIT), published on PyPI as `md2html-cli`. Alpha.
- **Sources of truth, in order:** ADRs in `docs/adr/` → [docs/architecture.md](docs/architecture.md) →
  code. Read the architecture guide before changing code: it explains the pipeline (parse → rewrite URLs →
  render → wrap in page → write/open) and which module owns each step. Roadmap in `docs/roadmap.md`, linked
  to GitHub issues.
- **Repository:** `andrepiacentini/md2html`. **Board:** not declared (issues and the roadmap).

## Working rules

### Language

Everything in the repository is in **English**: identifiers, comments, docstrings, docs, commit messages, PR
descriptions and CLI messages. This keeps the project open to contributors anywhere.

### Workflow

- Each change starts from a GitHub issue and lives in its own branch, created from an up-to-date `main`
  (trunk-based: there is no `develop`): `feat/<issue>-<short-slug>`, `fix/<issue>-<short-slug>` or
  `docs/<issue>-<short-slug>`.
- **No commit, push, PR, tag or release without explicit authorization.** The agent edits files, runs the
  checks, shows the change and waits for review. Each authorization covers that one time.
- **Test-driven development.** Every new or changed behavior starts with a test.
  1. **Red:** write the tests for the requested behavior and run them, confirming they fail for the right
     reason (not an import error or a typo).
  2. **Green:** write only the code needed to make them pass.
  3. **Refactor** with the tests green.
  - A bug fix starts with a test that reproduces the bug.
  - Changes with no behavior to test (docs, CSS only) say so in the PR.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`,
  `test:`, `refactor:`, `chore:`, `ci:`), with `Closes #<issue>` in the commit that completes the issue.
  PRs are squash-merged, so the PR title becomes the commit message and must be a good Conventional Commit.
- **No mention of AI tools** in commits, PR titles or PR bodies (no "Generated with…", no "Co-Authored-By").
- **Small PRs: at most 20 changed files**, so a review fits in one sitting. `uv.lock` does not count. Bigger
  work is split into sequential PRs, each complete and green; the intermediate ones use `Refs #<issue>`, only
  the last one `Closes #<issue>`.
- Before committing, `make lint` and `make test` pass and pre-commit reports nothing.
- Never commit secrets. Releases use PyPI Trusted Publishing; no tokens live in the repo.

### Maintainer commands

- **"push it" / "open the PR"** ("suba para o repo"): commit the pending changes of the current issue; check
  the 20-file limit against `main` (split first if over); push the branch and open a PR to `main` with the PR
  template (what changes, how to test, what was verified: the tests written first and the failure seen before
  the implementation, `Closes #<issue>`). **Stop and wait for the review.** Never merge.
- **"merged":** check `gh pr view <n> --json state -q .state` prints `MERGED`; check out `main` and
  `git pull --ff-only`; delete the branch locally (`git branch -d`) and on `origin` if it still exists;
  confirm the issue was closed.

### Design

- **No speculative abstraction.** Add a Protocol or a class hierarchy only when a second real implementation
  (or a test fake) needs it.
- Full type hints; `mypy --strict` must pass.
- Significant decisions (new dependency, new output format, JavaScript in the page) get an ADR in `docs/adr/`,
  numbered with four digits (`0001-…`).

## Stack

- Python ≥ 3.11 (`.python-version` pins the local one), hatchling build, `uv`.
- Runtime: `markdown-it-py`, `mdit-py-plugins`, `linkify-it-py`, `pygments`. Keep runtime dependencies few
  and pure Python; a new runtime dependency needs an ADR.
- Tooling: Ruff, `mypy --strict`, pytest, pre-commit. CI on Linux, macOS and Windows with every supported
  Python; Dependabot monthly grouped updates.

## Commands

| Task | Command |
| --- | --- |
| Setup | `make install` (`uv sync`); optional `uv tool install pre-commit && pre-commit install` |
| Lint, format check, types | `make lint` |
| Auto-fix and format | `make format` |
| Tests | `make test`; coverage: `make coverage` |
| Try it | `make demo` or `uv run md2html examples/sample.md` |
| Build | `make build` |
| Update emoji data | `uv run python scripts/update_emoji.py <gemoji-commit>` |
| Before opening a PR | `make lint` and `make test` pass and pre-commit reports nothing |

Use `uv` for everything; never `pip install` into the environment. Add dependencies with `uv add <pkg>`
(runtime) or `uv add --group dev <pkg>` (tooling), and commit `uv.lock`.

## Architecture

```text
src/md2html/
  cli.py         argument parsing and orchestration (no conversion logic)
  converter.py   markdown-it parser setup, URL rewriting walk, title detection
  alerts.py      markdown-it plugin: GitHub alerts (> [!NOTE]…)
  toc.py         markdown-it plugin: table of contents (--toc)
  emoji.py       markdown-it plugin: emoji shortcodes (data in assets/emoji.json)
  permalinks.py  markdown-it plugin: heading permalinks (link icon on hover)
  tokens.py      helpers shared by the plugins
  links.py       LinkResolver: relative URL → URL valid from the output location
  highlight.py   Pygments code highlighting and its CSS
  page.py        final page from assets/page.html + assets/style.css
  output.py      writing files (temporary or permanent) and opening the browser
tests/           pytest, one test module per source module
docs/            user and contributor documentation, ADRs in docs/adr/
scripts/         maintenance scripts (not shipped), e.g. update_emoji.py
```

- **Module boundaries:** `cli.py` only parses arguments and wires the other modules; conversion rules live in
  `converter.py` and `links.py`; I/O lives in `output.py`. A module that starts doing two jobs is split.
- **Open for extension:** new Markdown features enter as markdown-it plugins registered in
  `create_parser()`, not as string post-processing of the rendered HTML.
- **Pure core, I/O at the edges:** `converter`, `links`, `highlight` and `page` take values and return
  strings; only `cli` and `output` touch stdin, the filesystem and the browser. The one exception,
  `--embed-images` reading image files, stays inside `LinkResolver`.
- Prefer functions and frozen dataclasses. Public functions get a docstring.

## Domain rules

- **Fidelity first.** The reference for "correct" rendering is how GitHub renders the same Markdown. When in
  doubt, compare with GitHub and add a test.
- **Self-contained output.** The generated page works offline: inline CSS, no CDN, no web fonts, no
  external requests, and no JavaScript unless an ADR justifies it.
- **Images and links keep working** wherever the HTML is written. Any change to URL handling goes through
  `LinkResolver` and is covered in `tests/test_links.py`.
- **Cross-platform.** Use `pathlib`, `Path.as_uri()` and `encoding="utf-8"` explicitly; never build paths or
  `file://` URLs by string concatenation.
- ADR for: new dependency, new output format, JavaScript in the page.
- **Security:** raw HTML embedded in Markdown is rendered by design (GitHub does too). Do not add features
  that fetch remote content or execute code at conversion time.
- User-visible changes get a line in `CHANGELOG.md` under **Unreleased**.

## Environments and deploy

| Environment | Branch | URL | How it deploys |
| --- | --- | --- | --- |
| PyPI (`md2html-cli`) | `main` + tag `v*` | PyPI project `md2html-cli` | `.github/workflows/release.yml` on a pushed `v*` tag, Trusted Publishing (environment `pypi`, no token) |

Release steps (only with an explicit order): `uv version --bump minor|patch|major`; in `CHANGELOG.md` rename
**Unreleased** to the version with today's date and add a fresh **Unreleased**; commit
`chore: release vX.Y.Z`, merge to `main`, then `git tag vX.Y.Z && git push origin vX.Y.Z`. The workflow checks
the tag matches the version.

## Board

Not declared. Work starts from a GitHub issue; templates in `.github/ISSUE_TEMPLATE/` and
`.github/PULL_REQUEST_TEMPLATE.md`.

## Gotchas

- Tests never touch the network or open a real browser: monkeypatch `md2html.cli.open_in_browser` (the
  `opened` fixture in `tests/test_cli.py`) and use `tmp_path` for files.
- Rendering changes (CSS, new Markdown features) are checked in a browser in both themes
  (`uv run md2html examples/sample.md --theme light|dark`), compared with GitHub, with before/after
  screenshots in the PR.
- Emoji data is vendored from gemoji (`src/md2html/assets/emoji.json`, ADR 0002): regenerate it with the
  script, never edit by hand.
- On Windows there is no `make`: run the Makefile commands directly (e.g. `uv run pytest`).
