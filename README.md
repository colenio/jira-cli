<!-- markdownlint-disable MD041 -->

[![CI](https://github.com/colenio/jira-cli/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/colenio/jira-cli/actions/workflows/ci.yml)
[![PyPI version](https://img.shields.io/pypi/v/colenio-jira-cli.svg)](https://pypi.org/project/colenio-jira-cli/)

# Jira CLI

**Think github-cli but for Jira.**

> Modular, class-based Jira command-line tool for issue listing, searching, and management.

There's a CLI (`jira issue ...`) and an interactive TUI (`jira tui --project PROJ`). Both are self-explanatory via `--help` / the in-app `?` help — see **[docs/features.md](docs/features.md)** for the full feature overview and TUI keyboard shortcuts.

## Why?

Jira CLI started as a way to bootstrap projects with issues, epics, and milestones from the terminal. Its goal is to make it easier to work across projects that use different trackers, without learning a separate interface for each one.

- **Work in context:** start the CLI or TUI from a project directory and load its `local.env` or `.env` settings automatically. See [Setup](#setup) for the search rules.
- **Navigate and act:** use the keyboard to browse issues, filter by labels and other fields, move between parents and children, comment, assign, and change status. Suggestions use available project data and the currently loaded issues.
- **Plan across trackers:** the TUI supports Jira, GitHub Issues and Projects, and GitLab Issues. Its timeline shows Jira epics and GitHub or GitLab milestones.

The CLI commands are Jira-focused. TUI features and actions vary by provider; in particular, parent/child navigation is not complete across all providers.

### Similar tools

[JiraTUI](https://github.com/whyisdifficult/jiratui) also uses Python, Click, and Textual and offers a CLI and a TUI. It is worth considering if Jira is your main focus: it supports Jira Cloud and, with limits, Data Center, as well as features such as attachments and worklogs that Jira CLI does not have.

| | Jira CLI | JiraTUI |
| --- | --- | --- |
| Trackers | Jira, GitHub, and GitLab in the TUI; capabilities vary | Jira Cloud and limited Data Center support |
| Context | Environment or a `local.env`/`.env` file found from the working directory | YAML configuration; an alternate file can be selected with `JIRA_TUI_CONFIG_FILE` |
| Navigation | Parent/child shortcuts and quick filters, including labels; support varies by provider | Go-to view for parent, subtasks, and related items; JQL search |
| Suggestions | Command-bar suggestions from loaded issues and users; suggestions for assignments and available transitions | Autocomplete in several places, including assignees and parent keys; searchable selection fields |
| Planning | Timeline for epics and milestones | Jira issue-focused views |

These are different navigation approaches, not a claim that one is easier for everyone. JiraTUI already covers much of the Jira-specific workflow; the shared tracker experience and timeline are the areas Jira CLI explores.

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

GitHub Issues can be browsed and managed in the TUI. Authentication uses `GH_TOKEN` or your existing `gh auth login` session, and `-R` works like `gh -R owner/name`:

```bash
jira tui --provider github -R colenio/jira-cli
```

## Screenshots

The default issue table is optimized for quick triage: type, key, summary, status, assignee, and priority stay visible while the detail pane follows the current selection.

![Jira CLI demo issue table](docs/img/tui/01-issues-table.png)

The board view groups the same issue source by workflow status, with Backlog on the left and done states on the right.

![Jira CLI demo board view](docs/img/tui/02-issues-board.png)

## Setup

Start with the tracked [local.env.example](local.env.example): copy it to `local.env` or `.env`, then replace the placeholder values. Never commit the copied file because it contains credentials.

The CLI searches the current directory and up to three parent directories. In each directory it checks `local.env` before `.env` and loads the first matching file. Existing process environment variables are used when no file is found.

```bash
# Required
JIRA_URL=https://company.atlassian.net
JIRA_EMAIL=user@example.com
JIRA_API_TOKEN=your_api_token_here

# Optional
JIRA_PROJECT=PROJ      # Default project for list/find/tui
```

Get your API token from Jira Cloud: Account Settings → Security → Create API Token.

For GitHub, set `GH_TOKEN`, configure `GH_REPO` or `GH_PROJECT` as needed, or use an existing `gh auth login` session. Validate configured contexts before starting the TUI with:

```powershell
jira validate
jira validate --provider jira --project PROJ
jira validate --provider github --repo owner/repository
```

For GitLab, set `GITLAB_TOKEN` to a personal, project, or group access token with the `api` scope, and set `GITLAB_PROJECT` to a project path or numeric ID. `GITLAB_URL` is optional and defaults to `https://gitlab.com`. Start the TUI with `jira tui --provider gitlab --project group/project`. The `api` scope is sufficient; no additional user scope is required.

The TUI can display the authenticated user's email from GitLab's `GET /user` response. Other project members expose only their public email addresses to regular users; private member emails are not made visible by adding ordinary token scopes. On self-managed instances, an administrator can optionally set `GITLAB_ADMIN_TOKEN` to a separate admin PAT; the provider then reads private member emails through the admin Users API and falls back to public emails if that lookup is denied. The admin token must belong to an administrator. Current GitLab documentation calls the additional self-managed scope `admin_mode` (alongside `api`); some older self-managed versions may expose the legacy `admin_api` scope instead. Admin Mode must also be enabled where required. See the [GitLab access token scopes](https://docs.gitlab.com/security/tokens/access_token_scopes/) and [Users API](https://docs.gitlab.com/api/users/) documentation.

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
uv run jira-cli-docs        # strict Zensical build
uv run jira-cli-docs-serve  # local preview
```

The docs are built with Zensical and mkdocstrings using `zensical.toml`. API pages render Python docstrings directly from `jira_cli`.

## Additional Docs

- [docs/features.md](docs/features.md) — feature overview + TUI keyboard shortcuts
- [docs/explanation/architecture.md](docs/explanation/architecture.md)
- [docs/distribution.md](docs/distribution.md)

## License

MIT
