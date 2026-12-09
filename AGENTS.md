## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.

## Context

- Product vision and v1 scope: [docs/project-brief.md](docs/project-brief.md)
- Backend protocol (do not deviate from it): [docs/api-contract.md](docs/api-contract.md)

## Workflow and standards

- Follow [CONTRIBUTING.md](CONTRIBUTING.md) for branch naming, Conventional Commits, PRs and coding standards.
- Never commit or push to `main`. Work on a `feature/`, `fix/`, `docs/` or `chore/` branch and open a PR.
- Render user-supplied data (names, votes) with `textContent`, never `innerHTML`.
