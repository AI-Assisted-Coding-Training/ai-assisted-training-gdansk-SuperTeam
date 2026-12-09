# Contributing

How we work together on Planning Poker. Keep it simple, keep `main` always deployable.

## Golden rules

1. **Never push to `main`.** All changes go through a pull request. This is enforced by branch protection.
2. **Every PR needs one approval** from someone other than the author, and the CI check has to pass.
3. **One PR covers one story or fix.** Keep PRs small (ideally under 400 changed lines) so they can be reviewed in about 15 minutes.
4. **`main` deploys automatically** to GitHub Pages. If it's merged, it's live.

## Workflow

```
backlog story ──► branch ──► commits ──► PR ──► review + CI ──► squash merge ──► auto-deploy
```

1. **Pick a story** from the project board and assign it to yourself. Move it to *In Progress*.
2. **Branch from the latest `main`:**
   ```powershell
   git switch main
   git pull
   git switch -c feature/12-card-flip-animation
   ```
3. **Commit often** using [Conventional Commits](#commit-messages).
4. **Push and open a PR early.** Use a draft PR if the work isn't ready. Fill in the PR template and link the issue (`Closes #12`).
5. **Get it reviewed.** Address comments with new commits. Don't force-push during a review.
6. **Squash and merge** once the PR is approved and green. The branch is deleted automatically.
7. **Check the live site** after the deploy finishes.

### Keeping your branch up to date

```powershell
git fetch origin
git rebase origin/main      # preferred while the branch is only yours
git push --force-with-lease # only on your own branch, never on main
```

## Branch naming

`<type>/<issue-number>-<short-kebab-description>`

| Type | Use for | Example |
|---|---|---|
| `feature/` | New user-facing functionality | `feature/8-avatar-picker` |
| `fix/` | Bug fixes | `fix/21-reveal-button-stays-disabled` |
| `docs/` | Documentation only | `docs/project-brief` |
| `chore/` | Tooling, CI, config, refactors with no behaviour change | `chore/add-htmlhint` |
| `spike/` | Throwaway experiments (never merged) | `spike/svg-avatars` |

Lowercase letters, digits and hyphens only. Branches are short-lived: aim to merge within 1–2 days.

## Commit messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <imperative summary, max ~72 chars>

<optional body: what and why, not how>

Refs #12
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.

Examples:
- `feat(voting): raise selected card and allow re-vote before reveal`
- `fix(ws): reconnect with backoff after server_shutdown`
- `docs: add project brief`

The squash-merge commit uses the PR title, so **PR titles must follow the same format**.

## Pull requests

- Use the PR template, and include a **screenshot or GIF** for any UI change.
- Link the issue with `Closes #<n>`.
- The author resolves review threads after making the requested change. Reviewers approve once they're happy.
- Merge method: **squash only**.

### Reviewer checklist

- Does it meet the story's acceptance criteria?
- Does it follow the [coding standards](#coding-standards)?
- Is untrusted data (names, votes) rendered safely?
- Does it still work on mobile width and with the keyboard only?
- Have you pulled the branch and opened `index.html` locally to try it?

## Coding standards

### Architecture
- The whole app lives in **one file: `index.html`**, containing all HTML, CSS and JavaScript.
- **No frameworks, libraries, build tools, bundlers or preprocessors.** Use plain HTML, CSS and vanilla JS (ES2020+) only.
- Don't load external scripts or fonts from CDNs. Use system font stacks.

### File layout
Keep `index.html` organised into clearly commented sections, in this order:

```html
<!doctype html>
<html lang="en">
<head>
  <!-- meta, title -->
  <style>
    /* 1. Design tokens (custom properties)  2. Reset/base  3. Layout
       4. Components  5. Utilities  6. Media queries / reduced motion */
  </style>
</head>
<body>
  <!-- Screens: landing, join, room (only one visible at a time) -->
  <script type="module">
    // 1. Config & constants  2. State  3. WebSocket client
    // 4. Rendering  5. Event handlers  6. Init
  </script>
</body>
</html>
```

### HTML
- Use semantic elements (`<main>`, `<header>`, `<button>`, `<ul>`). Use `<button>` for actions and `<a>` for navigation.
- Every interactive element must be reachable and usable with the keyboard.
- Every image or emoji that carries meaning needs an accessible name (`aria-label`, or a visually hidden label).
- Announce live changes (votes, reveals, host changes) through a single `aria-live="polite"` region.

### CSS
- Define all colours, spacing, radii and fonts as **custom properties** in `:root`. Don't hard-code colours inside components.
- Support light and dark themes with `prefers-color-scheme`.
- Name classes in the BEM style: `.card`, `.card--selected`, `.card__face`.
- Lay out with Flexbox and Grid, mobile first.
- Wrap animations in `@media (prefers-reduced-motion: no-preference)`.
- Colour contrast must meet WCAG AA.

### JavaScript
- Use `<script type="module">`, which applies strict mode automatically.
- Use `const` by default, `let` when a value is reassigned, and never `var`.
- Naming: `camelCase` for variables and functions, `UPPER_SNAKE_CASE` for constants, and verbs for functions (`renderTable`, `sendVote`).
- Keep **a single state object**. Each server `state` message replaces it, then call one `render()` function. Don't mutate the DOM from scattered places.
- **Security:** names and vote values come from other users. Render them with `textContent` or `createElement`, **never** `innerHTML` with interpolated data.
- Keep functions small and focused (aim for 30 lines or fewer). Write comments that explain *why*, not *what*.
- Don't leave `console.log` calls in merged code (`console.error` for real errors is fine).
- Follow [docs/api-contract.md](docs/api-contract.md) exactly. Don't rely on behaviour the contract doesn't promise.

### Formatting
- Indent with 2 spaces. Use UTF-8 and LF line endings, and end every file with a newline (see `.editorconfig`).
- Use single quotes in JS, double quotes in HTML attributes, and include semicolons.

## Definition of Done

- [ ] Acceptance criteria met
- [ ] Coding standards followed; CI is green
- [ ] Tested manually in two browsers with two or more participants (open a second window)
- [ ] Keyboard-only and mobile-width checks done
- [ ] PR approved and squash-merged; story moved to *Done*
- [ ] Verified on the live GitHub Pages site

## Working with AI agents

AI assistants (Copilot and others) follow [AGENTS.md](AGENTS.md) and this guide. Agent-generated code goes through the same branch → PR → review flow, and the human who opens the PR owns it.
