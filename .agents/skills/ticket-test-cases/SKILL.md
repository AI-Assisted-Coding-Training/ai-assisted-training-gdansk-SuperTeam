---
name: ticket-test-cases
description: Derive thorough, reviewable test cases for a backlog Ticket (Story or Epic) from its Acceptance Criteria, Technical Notes, Testing Notes and the backend contract, then add them to the Ticket. Use whenever the user wants test cases, a test plan, QA scenarios or edge cases for a ticket or story, or is about to start a story and wants to know how to test it.
---

# Ticket Test Cases

Turn a Ticket into a concise, numbered set of test cases that a tester or developer can run straight away, surface the open decisions that block testing, and add the result to the Ticket.

## Core Rules

1. **Never implement code.** Only read context and edit the Ticket's local Markdown file in `.backlog/tickets/`.
2. **Never invent product rules.** If expected behaviour isn't defined by the Ticket, its dependencies or the docs, still write the test case but set Expected to the open question and end it with **Needs decision.** List every one under **Decisions needed**.
3. **Ground limits in real sources.** Take numbers (player caps, payload lengths, decks, error messages) from `docs/api-contract.md` and the Ticket. Never use the small numbers from example scenarios (for example "three tabs") as the limit.
4. **Ask questions directly in chat**, not through question tools, then stop and wait.
5. **GitHub writes need explicit `approve`.** Follow the approval gate in the `backlog-assistant` skill. Don't show raw `gh` commands in chat.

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

### 2.3 Flag design risks

If a lens shows that a Technical Note can't work as written, add a short **Design risk** callout before the tables. State the constraint and the safer approach. Example: a per-player state code won't fit in a 64-character vote when there are 50 players, so keep the code fixed-size and calculate the per-player values from the revealed votes.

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
- End by asking whether to add the cases to the Ticket, and stop until the user replies.

## Step 4 — Add to the Ticket

When the user confirms:

1. Insert or replace a `## Test Cases` section directly after `## Testing Notes` in the local Ticket file. If the Ticket has no Testing Notes, put it before `## Dependencies`. It contains the Design risk callout (if any), the grouped tables and `### Decisions needed`. Group headings become `###` inside this section.
2. Don't change any other section. If a design risk calls for a Technical Note change, suggest it to the user and leave the edit to the `backlog-assistant` Story refinement.
3. Tell the user which file you updated.
4. Offer to sync the updated body to the GitHub issue. If they say yes, show a plain-English summary and follow the `backlog-assistant` approval gate, using its "Update an existing Issue" operation once they reply `approve`.
