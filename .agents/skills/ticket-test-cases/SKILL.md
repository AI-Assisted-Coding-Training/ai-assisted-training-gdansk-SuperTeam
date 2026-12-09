---
name: ticket-test-cases
description: Derive thorough, reviewable test cases for a backlog Ticket (Story or Epic) from its Acceptance Criteria, Technical Notes, Testing Notes and the backend contract, then add them to the Ticket. Use whenever the user wants test cases, a test plan, QA scenarios or edge cases for a ticket or story, or is about to start a story and wants to know how to test it. Pass `decide` (or ask the agent to decide open questions itself) to have open questions answered automatically instead of asked.
---

# Ticket Test Cases

Turn a Ticket into a concise, numbered set of test cases that a tester or developer can run straight away, surface the open decisions that block testing, and add the result to the Ticket.

## Arguments

| Argument | Effect |
|---|---|
| *(none)* | **Ask mode (default).** Open questions are listed under **Decisions needed** for the user to answer. |
| `decide` | **Decide mode.** Answer every open question yourself instead of asking, then add the cases to the Ticket without waiting for confirmation. See [Decide mode](#decide-mode). |

Example: `/ticket-test-cases #10 decide`, or "write test cases for story 10 and decide any questions yourself".

## Core Rules

1. **Never implement code.** Only read context and edit the Ticket's local Markdown file in `.backlog/tickets/`.
2. **Never invent product rules.** If expected behaviour isn't defined by the Ticket, its dependencies or the docs, still write the test case but set Expected to the open question and end it with **Needs decision.** List every one under **Decisions needed**. In decide mode, make the decision as described in [Decide mode](#decide-mode).
3. **Challenge the Ticket, don't just transcribe it.** Look for gaps, contradictions and assumptions in the ACs and Technical Notes, especially where they meet backend limits (for example a `reset` that clears state other clients still need, or one message that could mean two different things). Raise each one as a **Design risk** or a **Decisions needed** item. Keep each item specific and answerable, and link it to the test cases it affects. Don't fill gaps quietly with your own guesses.
4. **Ground limits in real sources.** Take numbers (player caps, payload lengths, decks, error messages) from `docs/api-contract.md` and the Ticket. Never use the small numbers from example scenarios (for example "three tabs") as the limit.
5. **Ask questions directly in chat**, not through question tools, then stop and wait. In decide mode, don't ask questions about the test cases.
6. **GitHub writes need explicit `approve`.** Follow the approval gate in the `backlog-assistant` skill. Don't show raw `gh` commands in chat.

---

## Step 1 — Load Context

1. Find the Ticket:
   - Local file in `.backlog/tickets/`, or
   - a `#N` reference, fetched with the `backlog-assistant` Fetch Workflow.
2. Read the Ticket's Acceptance Criteria, Out of Scope, Technical Notes, Testing Notes and Dependencies.
3. Read `docs/api-contract.md` for server behaviour, limits, errors and the host role.
4. Skim the tickets listed under Dependencies, and any related Story the Ticket mentions, for behaviour this Ticket builds on.
5. If the Ticket already has a `## Test Cases` section, refine it. Keep the existing IDs stable, and append new cases instead of renumbering.

## Step 2 — Derive Test Cases

### 2.1 Cover every Acceptance Criterion

Group cases by area and label each group with its ACs, for example `## Voting (AC03, AC04, AC05)`. Every AC must map to at least one case. Every bullet in Testing Notes must also be covered.

### 2.2 Apply the lenses

Go through each lens below and add the cases that apply. Skip lenses that clearly don't apply.

| Lens | What to probe |
|---|---|
| **Happy path** | The main flow end to end, with every client agreeing on the result |
| **Boundaries** | Exactly at, one under and one over each threshold (for example "at least", deck ends, health, length limits) |
| **Scale** | 1 player (solo), small, typical, and the backend's maximum room size. Also one over the maximum, which should be rejected. Check layout, readability and animation performance at the maximum |
| **Roles and permissions** | Host-only and other privileged actions are hidden for everyone else. Forced attempts produce the server error, and the UI handles it gracefully |
| **Hidden information** | Nothing leaks early, in the UI or in network or WebSocket messages |
| **State changes** | Players can change their input before a lock and can't change it after. Check what happens during transitional moments such as countdowns |
| **Concurrency and races** | Many players act within the same second. Automatic and manual triggers fire together. Only one effect happens and duplicate errors are handled |
| **Presence changes** | A player joins mid-round, leaves, refreshes (which makes them a new user), goes idle, or the host leaves and someone else is promoted |
| **Sync and consistency** | Every client shows identical results. Decide who is the source of truth, and what happens if its data is missing or corrupt |
| **Payload limits** | Anything encoded into constrained fields stays within the limit in the worst case, and its size doesn't grow with the number of players |
| **Calculations** | All correct, some wrong, all wrong, and the extremes. Results never go negative or overflow. Every data item (for example each starter monster) adds up correctly |
| **Accessibility** | Reduced motion is respected per device. Keyboard use works, focus is visible, and the screen-reader text is meaningful where relevant |
| **Responsive layout** | Long names and many items on a phone and a laptop |
| **Error and fallback** | A friendly message instead of a blank screen or a stuck state |

### 2.3 Challenge the Ticket and flag design risks

Look critically at the Ticket rather than taking it at face value:

- **Technical Notes vs the contract:** can each approach work within the backend's messages, limits and host rules? If not, add a short **Design risk** callout before the tables. State the constraint and the safer approach. Example: a per-player state code won't fit in a 64-character vote when there are 50 players, so keep the code fixed-size and calculate the per-player values from the revealed votes.
- **Undefined behaviour:** for every rule an AC mentions but doesn't define (amounts, limits, what non-privileged players see, whether something repeats or carries over), write a test case that ends with **Needs decision.**
- **Missing ACs:** if a lens shows an important scenario that no AC covers, still add a test case for it and raise the missing AC as a decision.

Aim for questions that someone can answer in one line, and that would change the test's Expected result.

## Step 3 — Present in Chat

Use this format:

```markdown
**Design risk:** <only if found in 2.3>

## <Area> (AC01, AC02)
| # | Test | Expected |
|---|---|---|
| TC01 | <setup and action> | <observable expected result> |

## Decisions needed
1. **<Topic>:** <the question> (TC05, TC14)
```

Rules:
- Number cases sequentially as `TC01`, `TC02`, and so on across the whole Ticket, with no gaps.
- Keep each row short, with the setup and action in **Test** and an observable result in **Expected**.
- Put technical detail (messages, limits, DevTools steps) in brackets where it helps the tester.
- End by asking whether to add the cases to the Ticket, and invite the user to answer any Decisions needed now so those cases can get a concrete Expected result. Stop until the user replies.
- In decide mode, replace `## Decisions needed` with `## Decisions made` (see below) and go straight to Step 4 without asking.

## Decide mode

When the `decide` argument is given, settle every open question yourself so the test cases are complete and runnable:

1. **Choose the most defensible option**, in this order of evidence: the Ticket, its Dependencies and the Epic, then `docs/api-contract.md`, then the simplest behaviour that is consistent with similar rules elsewhere in the game. Prefer options that keep the game fair, keep it finishable and follow the backend's limits.
2. **Write the decided behaviour into Expected** as a concrete, observable result, and mark it with **(Decided)** so it can be told apart from rules stated in the Ticket.
3. **Record each decision** under **Decisions made**, with what you chose and a one-line reason, for example: `1. **Boss hit-back:** the boss deals its remaining health, the same as an escaping monster, to keep one rule for damage (TC25)`.
4. **Keep design risks as they are.** Decide mode answers questions; it doesn't hide risks.
5. **Don't edit other sections** of the Ticket. Decisions live only in the Test Cases section until the team accepts them through `backlog-assistant` Story refinement.
6. **GitHub writes still need `approve`.** Decide mode never skips the approval gate.

## Step 4 — Add to the Ticket

When the user confirms, or straight away in decide mode:

1. Insert or replace a `## Test Cases` section directly after `## Testing Notes` in the local Ticket file. If the Ticket has no Testing Notes, put it before `## Dependencies`. It contains the Design risk callout (if any), the grouped tables and `### Decisions needed` (or `### Decisions made` in decide mode). Group headings become `###` inside this section.
2. If the user answered any Decisions needed, replace those Expected results with the agreed behaviour and remove the answered items from **Decisions needed**. Keep test case IDs unchanged.
3. Don't change any other section. If a design risk calls for a Technical Note change, suggest it to the user and leave the edit to the `backlog-assistant` Story refinement.
4. Tell the user which file you updated. In decide mode, also give a short list of the decisions you made so the user can override any of them.
5. Offer to sync the updated body to the GitHub issue. If they say yes, show a plain-English summary and follow the `backlog-assistant` approval gate, using its "Update an existing Issue" operation once they reply `approve`.
