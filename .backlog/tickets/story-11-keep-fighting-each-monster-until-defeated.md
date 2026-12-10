# Keep fighting each monster until it is defeated

Story: 11 (DRAFT) — not yet created in GitHub

**As the** Planning Poker Player

**I want** each monster to stay in the battle until our team defeats it

**So that** every monster is a real fight we have to finish, and only the boss can actually hurt the team

## Acceptance Criteria
- AC01: A monster that survived a round stayed in the battle for another round instead of escaping
- AC02: The damage from each round carried over, so the monster started the next round with the health it had left
- AC03: A regular monster that survived a round did not hurt the team
- AC04: The boss hit the team for the health it had left each round it survived, and its damage carried over between rounds
- AC05: The team could only lose a run during the boss fight
- AC06: After a round the monster survived, the host saw an "Attack again" button and everyone else saw a message saying they were waiting for the host
- AC07: The "Next monster" button only appeared after a monster was defeated
- AC08: A surviving regular monster showed a "still standing" reaction instead of an escape
- AC09: There was no limit on how many rounds a monster could last
- AC10: All players saw the same monster health and buttons at the same time

## Out of Scope
- Changing how much damage each vote deals
- Tuning monster or team health numbers
- Monsters attacking the team between rounds

## Technical Notes
- Add the monster's remaining health to the host's game-state code as a new code version, still within the 64-character vote limit
- Keep the same monster position after a surviving round, and only move on after a defeat; the boss still rotates its trait mix each round
- Only reduce team health when the boss survives a round
- Remove the escape wording and the team-hit animation for regular monsters; keep the hit animation for boss hits
- Update the existing tickets and issues that describe escaping monsters (#7, #9, #10, #20) to match

## Testing Notes
- Play with three tabs: let a regular monster survive, press Attack again, and check it returns with the same reduced health and the team bar unchanged
- Defeat a monster over several rounds and check Next monster appears only after the defeat
- Let the boss survive a round and check the team loses the boss's remaining health and the boss keeps its damage
- Lose a run during the boss fight and check the defeat screen
- Check non-hosts see the waiting message and no buttons
- Check a player who joins between rounds sees the monster's carried-over health
- Check reduce-motion turns off the still-standing animation
