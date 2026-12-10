---
name: implement-ticket
description: Take a backlog Ticket (Story) from GitHub through to a reviewable pull request - fetch it, prepare the repo, summarise affected code, grill the user, draft a plan, implement, deploy and test, then commit and open the PR. Use whenever the user asks to implement, build, pick up, start or work on a ticket, story or issue (e.g. "implement #8").
---

# Implement Ticket

End-to-end delivery of one Ticket. Run the steps **in order**; do not skip ahead.

## When to use

The user asks to implement, build, pick up or start a Ticket / Story / issue, usually by number (`#N`). If no ticket is given, ask which one.

## Workflow

1. **Get the ticket in context** — Fetch the Ticket (and its parent Epic) with the **`backlog-assistant`** fetch workflow. Read its Acceptance Criteria, Out of Scope, Technical Notes, Testing Notes and any Test Cases. These are the source of truth for scope.
2. **Prepare the repository** — Follow the branching rules in `AGENTS.md`: `git fetch origin`, then create a short-lived branch (e.g. `feature/<N>-<slug>`) from the latest `origin/main`. Never work on `main`. Check the working tree is clean first; if not, stop and ask.
3. **Summarise the affected code** — Find the parts of the repo the ticket touches and give a short summary: files, current behaviour, and constraints from `AGENTS.md` (single HTML file, no frameworks) and `docs/api-contract.md`.
4. **Run a grilling session** — Use the **`grilling`** skill on the ticket and the code summary to surface open questions, gaps and risky assumptions. Wait for the user's confirmation that you have reached shared understanding.
5. **Draft the plan** — Write a concise implementation plan mapped to the Acceptance Criteria, including how each will be verified. Show it and wait for the user's approval before changing code.
6. **Implement the changes** — Make focused changes that satisfy the approved plan and nothing outside the ticket's scope. If something unplanned comes up, stop and ask rather than expanding scope.
7. **Deploy and run automated tests** — Deploy or serve the change the way this repo does it (static site; GitHub Pages on merge to `main`) and run whatever automated tests exist, plus the ticket's Test Cases where they can be automated. Report results honestly; if there are no automated tests, say so instead of inventing any. Fix failures caused by your changes and re-run.
8. **Review with subagents** — Once implementation and testing are finished, and before committing, spin up reviewers as subagents (see [Review subagents](#review-subagents)). Fix the valid findings, re-run the tests from step 7, and only then continue.
9. **Commit and create the PR** — Commit on the branch, then `git fetch origin` and rebase onto `origin/main`, push the branch, and open the PR with the **`create-pull-request`** skill. Reference the ticket (`Closes #N`) in the PR description, and summarise the review outcome (what was found, fixed, and left open).

## Review subagents

Launch these **in parallel, in the background**, each with a self-contained prompt: the ticket (Acceptance Criteria, Out of Scope, Technical Notes), the plan approved in step 5, and how to see the change (`git diff origin/main`). Reviewers are **read-only**: they report findings and never edit files.

| Subagent (`agent_type`) | Focus |
|---|---|
| `code-review` | Bugs, logic errors, edge cases and regressions in the diff, including existing behaviour (for example the landing page) |
| `rubber-duck` | Gaps between the diff and the approved plan or Acceptance Criteria, risky assumptions and design flaws |
| `security-review` | Exploitable issues such as injection (XSS), unsafe handling of untrusted input and data from the backend |

Add a reviewer for any other concern the ticket raises, for example accessibility when the Acceptance Criteria mention it.

While they run, do not edit the code under review. When they finish:

1. Read each result once and collect the findings into a single list.
2. Fix findings that are valid and in scope. For each finding you do not fix (not a real problem, or outside the ticket), note why.
3. If a finding needs a decision from the user, or would widen the ticket's scope, stop and ask.
4. If you changed code, re-run the tests from step 7. Run one more review round only when the fixes were substantial; do not loop more than twice.

## Rules

- Never commit or push to `main`; never force-push.
- Never invent requirements: anything not in the ticket or confirmed in the grilling session needs a question.
- Never skip the review step, and never commit before it has finished.
- Stop and report if a step cannot be completed; do not silently continue to the next one.
