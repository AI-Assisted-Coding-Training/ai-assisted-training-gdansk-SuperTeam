# Planning Poker

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — the [project brief](docs/project-brief.md) sets the vision and v1 features. The project backlog holds the epics, stories and acceptance criteria, and is the source of truth for what the application does.

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Getting started

1. Clone the repository.
2. Open it in VS Code.
3. Open Copilot Chat and start working with the agent.

## Project structure

| Path | Contents |
|---|---|
| `index.html` | The entire application (HTML, CSS and JS) |
| `docs/` | Project documentation: the [project brief](docs/project-brief.md) and the [API contract](docs/api-contract.md) |
| `.github/` | CI and deploy workflows, PR and issue templates |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |
| `CONTRIBUTING.md` | Branching, commits, PRs, coding standards and Definition of Done |

## Deployment

Every merge to `main` deploys `index.html` to GitHub Pages automatically: <https://ai-assisted-coding-training.github.io/ai-assisted-training-gdansk-SuperTeam/>

## How we work

See **[CONTRIBUTING.md](CONTRIBUTING.md)**. In short:

- `main` is protected. Every change goes through a pull request with one approval and a green CI run.
- Branches are named `feature/<issue>-<desc>`, `fix/…`, `docs/…` or `chore/…`. Commits and PR titles use Conventional Commits. PRs are squash-merged.
- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
