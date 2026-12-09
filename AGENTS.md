# AGENTS.md

Guidance for AI agents working in this repository. Read it before any implementation task. It states principles, not implementation details.

## Product

Planning Poker: a web app for agile estimation. Team members join a shared room, vote privately on a work item, reveal votes together and agree on an estimate.

## Sources of truth

- **What to build**: the project backlog (GitHub Issues / Shared Project, configured in `.backlog/config.json`). Epics, stories and acceptance criteria define features, UI and behaviour. Do not invent scope.
- **How to talk to the backend**: [docs/api-contract.md](docs/api-contract.md). Follow it exactly. If code and contract disagree, the contract wins; if the contract seems wrong or incomplete, flag it instead of working around it.
- **Project context**: [README.md](README.md).
- If requirements are ambiguous or conflict, ask rather than guess.

## Architecture

- The whole application is a single HTML file containing all HTML, CSS and JavaScript.
- Plain HTML, CSS and vanilla JavaScript only. No frameworks (such as React), no build systems, bundlers, transpilers or preprocessors, no package-manager dependencies.
- The frontend is a static site deployed to GitHub Pages. It must work with no server-side logic or URL rewrites, and must not require a build step to run or deploy.
- The backend is a separate, existing service. It is not part of this repository and must not be modified or reimplemented here.
- No runtime dependency on third-party CDNs or external assets unless explicitly approved.



## Quality principles

- **Simplicity first.** Implement what the story asks for, nothing more. Prefer the simplest approach that fits the single-file, no-dependency constraint.
- **Keep the single file maintainable.** Organise it into clearly separated HTML, CSS and JavaScript sections with consistent naming, so it stays readable as it grows.
- **Usable by everyone.** Responsive layout from phone to desktop, keyboard operable, semantic HTML, sufficient contrast, and no information conveyed by colour alone.
- **Works in any modern browser** without polyfills or special setup.
- **Fail visibly and gracefully.** Show clear, human-readable messages for invalid input, rejected actions and connection problems. Never fail silently.

## Working in this repository

- Work story by story, tracing each change back to a backlog item and its acceptance criteria.
- Keep changes small and focused. Do not refactor or restyle unrelated code.
- Read existing code before changing it, and follow its established conventions.
- Do not commit secrets, tokens or local ticket files from `.backlog/`; GitHub Issues is the source of truth for tickets.
- Keep docs (`README.md`, this file) in sync when a principle or constraint changes.
- Perform destructive or shared-system actions (force pushes, deleting branches, publishing, GitHub writes) only with explicit user approval.
