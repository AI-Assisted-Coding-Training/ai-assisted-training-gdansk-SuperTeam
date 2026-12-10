## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.

## Project Overview (High Level)

- This repository contains the **frontend** for Planning Poker and is deployed as a static site.
- The backend is maintained separately; frontend-backend communication contract lives in `docs/api-contract.md`.
- Backlog and delivery scope are driven by Epic/Story definitions rather than ad-hoc feature additions.

## Where Things Are

- `AGENTS.md` — top-level rules for AI agents in this repository.
- `README.md` — onboarding context and high-level project shape.
- `docs/` — project documentation, including backend contract and shared conventions.
- `.github/workflows/` — GitHub Actions; `deploy.yml` publishes the app to GitHub Pages on merge to `main`.
- `.agents/skills/` — repository-specific skills and their guidance:
  - `backlog-assistant/` — backlog creation/refinement/fetch workflows.
  - `process-transcripts/` — transcript-to-summary workflow.
  - `grilling/` — structured decision stress-testing workflow.
  - `create-pull-request/` — preparing and opening review-ready pull requests.
  - `ticket-test-cases/` — deriving test cases for a Ticket and adding them to it.
  - `implement-ticket/` — delivering a Ticket end to end, from fetching it to subagent code review and opening the PR.
- `.backlog/` — backlog configuration and ticket files (`.backlog/tickets/`) used by backlog workflows. Ticket files are tracked in git so everyone can read them, but GitHub Issues stays the source of truth.
- `transcripts/` — transcript processing flow:
  - `in/` input files
  - `out/` generated summaries
  - `archive/` processed originals

## Skill Usage Rules (High Level)

- Use **`backlog-assistant`** for backlog/ticket work (creating, refining, decomposing, or fetching Epics/Stories).
- Use **`process-transcripts`** whenever transcript/meeting-note processing is requested.
- Use **`grilling`** when the user asks to challenge, pressure-test, or rigorously question a plan or decision.
- Use **`create-pull-request`** whenever the user asks to create/open/raise a PR or pull request.
- Use **`ticket-test-cases`** whenever the user wants test cases, a test plan, or edge cases for a Ticket.
- Use **`implement-ticket`** whenever the user wants to implement, build, or pick up a Ticket.
- Keep skill usage aligned with each skill’s `SKILL.md`; avoid bypassing those workflows with ad-hoc behavior.

## Branching and Pushing

- Never commit or push directly to `main`, even when asked to "push" — `main` is protected and only changes via reviewed pull requests.
- Do all work on a short-lived branch (e.g. `feature/...`, `fix/...`, `docs/...`, `chore/...`), push that branch, and open a PR with the **`create-pull-request`** skill.
- Never force-push to `main` or bypass branch protection.
- Always pull the latest `main` before pushing (`git fetch origin` then `git rebase origin/main` on your branch), so work stays current and conflicts are resolved locally.

## Change Discipline

- Keep all guidance at a **high level** here; do not put implementation details in this file.
- When repository structure, workflow, or skill behavior changes in an important way, **update this file in the same change** so future agents get accurate orientation.
