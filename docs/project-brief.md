# Project Brief — Planning Poker

## 1. Purpose

A simple, elegant planning poker app for refinement ceremonies. A Scrum Master opens a room and shares a link. The team joins with a name and an avatar and plays cards in secret. The host then reveals all the cards at once, and the team discusses and agrees on an estimate.

**Our north star:** a new participant goes from opening a link to playing a card in **under 10 seconds**, with no sign-up and no instructions needed.

## 2. Problem

Refinement sessions often turn into "the loudest or most senior voice sets the number". That person **anchors** the rest of the team, and quieter people rarely disagree. Existing tools solve this, but many of them:

- force sign-ups or show ads and upsell prompts
- bundle in retros, Jira sync and reporting, which clutters the screen
- look dated or feel heavy on a shared screen

We want the core ritual done really well, and nothing else.

## 3. Research summary

Based on a review of popular tools (PlanITpoker, Parabol Sprint Poker, Scrum Poker Online, Kollabe and others) and estimation guidance from the agile community:

| Finding | What it means for us |
|---|---|
| **Revealing everyone's card at once is the whole point.** It prevents anchoring bias (Kahneman and Tversky): the first number someone hears pulls everyone else's estimate toward it. | Votes are never shown before the reveal. Before then, the UI only shows *who* has voted. |
| **Getting in fast wins.** The best-rated tools are "share a link, you're in", with no registration. | No accounts. Join with a name and avatar, which are remembered on this device. |
| **The conversation matters more than the number.** Good practice is that the highest and lowest voters explain their reasoning, then the team votes again. | After the reveal, highlight the **outliers** and show the spread of votes, so the right conversation starts. |
| **Fibonacci shows that bigger estimates are less certain.** Standard deck: 0, 1, 2, 3, 5, 8, 13, 20, 40, 100, plus `?` ("I don't know") and ☕ ("I need a break"). T-shirt sizes are a common alternative. | Ship Fibonacci and T-shirt decks, both with `?` and ☕. |
| **Quick re-votes are normal.** Teams often vote a second time after discussion. | One-click "New round" for the host. Keep the same room and the same people. |
| **Common failures:** talking before voting, skipping the outlier discussion, endless re-voting, and treating points as hours. | Light, friendly nudges in the UI (e.g. "Big spread. Hear from the highs and lows."). No lectures. |
| **Things competitors upsell** (timers, history, Jira sync, analytics) add clutter. | Out of scope for v1. See section 7. |

## 4. Users

| Role | Who | Needs |
|---|---|---|
| **Host (Scrum Master)** | The person who creates the room. The backend makes the first person to connect the host. | Create a room, share it, see who has voted, reveal, start a new round. |
| **Participant** | Developers, testers, designers, the PO | Join instantly, pick an avatar, play a card privately, change their mind before the reveal, see the results. |

## 5. Core features (v1)

### 5.1 Create and join a room
- The landing page has a single primary action, **Start a session**, which generates a room ID that is hard to guess (e.g. `xk29-4plm`).
- The room is carried in the URL **hash** (`/#xk29-4plm`). This works on GitHub Pages without server rewrites.
- **Copy invite link** button, plus a large room code for reading out on a call.
- The host chooses the deck (Fibonacci or T-shirt) when creating the room. The deck is fixed for the life of the room (backend rule).

### 5.2 Identity and avatars
- Join form: display name (1–32 characters) plus an avatar picker. The avatars are a curated grid of friendly emoji animals (🦊 🐼 🐙 🦉 🐸 🐯 …).
- Name and avatar are saved in `localStorage`, so returning users join with a single click.
- **Implementation note:** the backend only stores a `name`. We encode the avatar as a leading emoji in the name (`"🦊 Alice"`) and parse it back out on display. If a name has no recognised emoji prefix, we show an initials avatar instead, with a colour derived from a hash of the name.
- Names are not unique, so the UI shows "(you)" next to your own seat.

### 5.3 Secret voting
- The card hand is shown along the bottom of the screen. Selecting a card raises it. Selecting it again (or another card) changes the vote. Re-voting is allowed until the reveal.
- The table shows each participant as an avatar with a **face-down card** once they have voted. Values are never visible before the reveal, and the backend never sends them early.
- A progress indicator shows how many people have voted, e.g. "5 of 7 voted".

### 5.4 Reveal (host only)
- The host sees **Reveal cards** (enabled once at least one vote exists) and **New round**. Non-hosts see neither.
- The reveal uses a short card-flip animation. All cards flip together to support the "simultaneous" moment. The animation respects `prefers-reduced-motion`.
- The results panel shows:
  - the distribution of votes (a small bar or count per card)
  - the average and median, for numeric decks only (ignoring `?` and ☕)
  - **consensus** 🎉 when all votes match, or a highlight on the **highest and lowest** voters when they don't
- **New round** clears all votes and flips the cards back.

### 5.5 Host handover
- If the host leaves, the backend promotes the person who has been in the room longest. The UI shows a toast ("Bob is now the host") and the host controls appear for the new host.

### 5.6 Resilience
- **Cold start:** the backend runs on Render and may be asleep. While connecting, show "Waking up the server…" instead of an error. Ping `/health` (with `no-cors`) as soon as the landing page loads.
- **Reconnect:** if the socket drops, automatically retry with backoff. The user rejoins as a new user (backend rule), and the UI warns them that their vote has been cleared.
- Show clear, friendly messages for a full room (403), an invalid name (400) and server errors.

## 6. Experience principles

1. **One obvious next action on every screen.** Start, join, pick a card, reveal.
2. **Calm and elegant.** Generous whitespace, one accent colour, a felt-table feel without kitsch. Light and dark themes follow the OS.
3. **Readable on a shared screen.** Large type and large cards. Works from 360 px mobile up to a projector.
4. **Accessible.** Full keyboard support: number keys select cards, and focus is always visible. Votes and reveals are announced through an `aria-live` region. Colour contrast meets WCAG AA. Meaning is never shown by colour alone.
5. **Delight in small doses.** The card flip, a confetti burst on consensus, and nothing more.

## 7. Out of scope (v1)

- Accounts, authentication, persistent history or reports
- Jira, GitHub or Azure DevOps integration
- A shared story title or description field (the backend has no message for this; reconsider if the API grows)
- Timers, custom decks, spectator mode, host transfer on demand, or kicking users (none are supported by the backend)

## 8. Constraints

- **Architecture:** a single `index.html` with inline CSS and vanilla JS. No frameworks, build tools or bundlers (see [AGENTS.md](../AGENTS.md)).
- **Backend:** an existing WebSocket service that we do not modify. See the [API contract](api-contract.md).
- **Hosting:** GitHub Pages, deployed automatically from `main`.
- **Security:** display names and vote values come from other users, so we treat them as untrusted. Always render them with `textContent`, never `innerHTML`.

## 9. Success measures

- A new participant joins and votes in under 10 seconds.
- A full round (vote → reveal → new round) needs no explanation in a live demo.
- Works in the latest Chrome, Edge, Firefox and Safari, desktop and mobile.
- Lighthouse accessibility score ≥ 95.

## 10. Open questions

- Avatars: is a curated emoji set enough, or do we want generated illustrated avatars (e.g. SVG built from a hash of the name)?
- Should the host be able to vote, or only facilitate? Proposal: the host votes by default, with an "I'm only facilitating" toggle that is not sent to the backend.
- Do we need a third deck (e.g. powers of 2)?

## 11. Next steps

1. Review this brief as a team and resolve the open questions.
2. Break section 5 into Epics and Stories in the project backlog (use the `backlog-assistant` skill).
3. Build the walking skeleton first: landing page → join → vote → reveal, unstyled. Then add polish.
