<!-- markdownlint-disable MD041 -->

[![CI](https://github.com/colenio/jira-cli/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/colenio/jira-cli/actions/workflows/ci.yml)
[![PyPI version](https://img.shields.io/pypi/v/colenio-jira-cli.svg)](https://pypi.org/project/colenio-jira-cli/)

# Jira CLI

**Think github-cli but for Jira.**

> Modular, class-based Jira command-line tool for issue listing, searching, and management.

There's a CLI (`jira issue ...`) and an interactive TUI (`jira tui --project PROJ`). Both are self-explanatory via `--help` / the in-app `?` help — see **[docs/features.md](docs/features.md)** for the full feature overview and TUI keyboard shortcuts.

## Why?

Jira CLI started as a way to bootstrap projects with issues, epics, and milestones from
the terminal. It combines a scriptable Jira CLI with a keyboard-driven TUI for daily work.
The TUI also supports GitHub Issues, GitHub Projects, and GitLab Issues through provider
adapters. A timeline view brings Jira epics and GitHub or GitLab milestones into the same
planning interface. Features and supported actions vary by provider.

### Similar tools

- [JiraTUI](https://github.com/whyisdifficult/jiratui) also uses Python, Click, and Textual
  and offers both a CLI and a TUI. It focuses on Jira, including Jira Data Center, and
  supports features such as attachments and worklogs. Jira CLI instead focuses on a shared
  interface across trackers and a timeline for planning; it does not yet cover all of
  JiraTUI's Jira-specific features.

## Installation

```powershell
# Editable install for local development
uv tool install --editable .
jira --help
```

```bash
# Remote/published, via uvx
uvx --from colenio-jira-cli jira-cli issue list --project PROJ
```

The PyPI/package name is `colenio-jira-cli`; the installed commands are `jira` and `jira-cli` (both run the same CLI). See [docs/distribution.md](docs/distribution.md) for other install options (pip, venv).

For screenshots, screencasts, or trying the TUI without Jira credentials, use synthetic demo data:

```bash
jira tui --demo
```

GitHub Issues can be browsed and managed in the TUI. Authentication uses `GH_TOKEN`
or your existing `gh auth login` session, and `-R` works like `gh -R owner/name`:

```bash
jira tui --provider github -R colenio/jira-cli
```

## Screenshots

The default issue table is optimized for quick triage: type, key, summary, status, assignee,
and priority stay visible while the detail pane follows the current selection.

![Jira CLI demo issue table](docs/img/tui/01-issues-table.png)

The board view groups the same issue source by workflow status, with Backlog on the left and
done states on the right.

![Jira CLI demo board view](docs/img/tui/02-issues-board.png)

## Setup

Start with the tracked [local.env.example](local.env.example): copy it to `local.env` or `.env`,
then replace the placeholder values. Never commit the copied file because it contains credentials.

The CLI searches the current directory and up to three parent directories. In each directory it
checks `local.env` before `.env` and loads the first matching file. Existing process environment
variables are used when no file is found.

```bash
# Required
JIRA_URL=https://company.atlassian.net
JIRA_EMAIL=user@example.com
JIRA_API_TOKEN=your_api_token_here

# Optional
JIRA_PROJECT=PROJ      # Default project for list/find/tui
```

Get your API token from Jira Cloud: Account Settings → Security → Create API Token.

For GitHub, set `GH_TOKEN`, configure `GH_REPO` or `GH_PROJECT` as needed, or use an existing
`gh auth login` session. Validate configured contexts before starting the TUI with:

```powershell
jira validate
jira validate --provider jira --project PROJ
jira validate --provider github --repo owner/repository
```

For GitLab, set `GITLAB_TOKEN` to a personal, project, or group access token with the `api` scope,
and set `GITLAB_PROJECT` to a project path or numeric ID. `GITLAB_URL` is optional and defaults to
`https://gitlab.com`. Start the TUI with `jira tui --provider gitlab --project group/project`.
The `api` scope is sufficient; no additional user scope is required.

The TUI can display the authenticated user's email from GitLab's `GET /user` response. Other
project members expose only their public email addresses to regular users; private member emails
are not made visible by adding ordinary token scopes. On self-managed instances, an administrator
can optionally set `GITLAB_ADMIN_TOKEN` to a separate admin PAT; the provider then reads private
member emails through the admin Users API and falls back to public emails if that lookup is denied.
The admin token must belong to an administrator. Current GitLab documentation calls the additional
self-managed scope `admin_mode` (alongside `api`); some older self-managed versions may expose the
legacy `admin_api` scope instead. Admin Mode must also be enabled where required. See the
[GitLab access token scopes](https://docs.gitlab.com/security/tokens/access_token_scopes/) and
[Users API](https://docs.gitlab.com/api/users/) documentation.

Use `jira tui --demo` for a credential-free local run.

## Development

```bash
uv sync --extra dev --extra local-dev
uv run pytest
uv run black jira_cli
uv run ruff check jira_cli
uv run jira-cli-qa   # runs ruff + radon + pylint
```

## Documentation Site

```bash
uv sync --extra docs
uv run jira-cli-docs        # strict MkDocs build
uv run jira-cli-docs-serve  # local preview
```

The docs are built with MkDocs Material and mkdocstrings. API pages render Python docstrings directly from `jira_cli`.

## Additional Docs

- [docs/features.md](docs/features.md) — feature overview + TUI keyboard shortcuts
- [docs/explanation/architecture.md](docs/explanation/architecture.md)
- [docs/distribution.md](docs/distribution.md)

## License

MIT
