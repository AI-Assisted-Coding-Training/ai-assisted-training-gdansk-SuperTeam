# Battle a monster with secret votes

Story: 2 (CLOSED) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/9

**As the** Planning Poker Player

**I want** to face a monster, judge its traits against the rule card, vote in secret and see the cards revealed together with the correct answer

**So that** I can practise estimating and see straight away whether our team defeated the monster or left it still standing

## Acceptance Criteria
- AC01: After the quest started, every player saw the same monster with its visible traits and health
- AC02: A rule card explained how each trait adds to the monster's correct estimate
- AC03: Players voted using Fibonacci cards 1, 2, 3, 5, 8, 13 and 21
- AC04: Other players could see who had voted but not what they voted
- AC05: Players could change their vote until the cards were revealed
- AC06: Once everyone had voted, a short "3, 2, 1" countdown played and then all cards flipped together
- AC07: The host could reveal the cards early with a "Reveal now" button if someone was not responding
- AC08: After the reveal, the monster's correct answer was shown with a breakdown of how its traits added up
- AC09: The team's damage was shown, counting every player as level 1 and reducing damage for each vote that missed the correct answer
- AC10: The monster was shown as defeated if the damage was at least its health, otherwise it was shown still standing
- AC11: All players saw the same correct answer, damage and outcome
- AC12: Animations were switched off for players who had asked their device to reduce motion

## Out of Scope
- Several monsters in a row, the boss and team health (covered by the next Story)
- Points and levels (covered by a later Story)
- The full set of monsters and final artwork

## Technical Notes
- Ship a small starter set of monsters and traits drawn in the same style as Uni the unicorn mascot
- Have the host's browser act as referee: pick the monster, work out damage and outcome, and attach a compact game-state code to the host's vote so every browser syncs on reveal
- Keep the game-state code within the backend's 64-character vote limit
- Have the host's browser send the reveal automatically when every connected player has voted
- Count misses in card steps along the Fibonacci deck, so voting 8 on a 5 is one step away
- Keep scoring rules in one place so later Stories can add levels and tune numbers

## Testing Notes
- Play a round with three tabs and check votes stay hidden until reveal, then all tabs show the same result
- Check a player can change their vote before reveal but not after
- Check automatic reveal fires only when everyone has voted, and Reveal now works for the host only
- Verify the trait breakdown adds up to the shown correct answer for every starter monster
- Check damage for all correct, some wrong and all wrong votes against the rule
- Check reduce-motion turns off the countdown and flip animations

## Test Cases

**Design risks:**
1. **Every browser needs to know the first monster before voting starts.** The host's game-state code only arrives with a reveal, but players must see the monster before they vote. The monster (or a seed to pick it) must be in the "quest started" reveal from Story 8, so every browser can show it after the host's `reset` opens voting.
2. **The host's code must always be in the host's current vote.** If the host changes their card, the code must be sent again with it. If the host presses "Reveal now" without having voted, the browser must send the code as a vote first, or nobody will get the result.
3. **The countdown isn't a lock.** The backend only locks votes when the reveal arrives, so players can still change their vote, or a new player can join, during "3, 2, 1". Decide whether the countdown restarts or the reveal uses the latest votes.

### Monster and rule card (AC01, AC02)
| # | Test | Expected |
|---|---|---|
| TC01 | The host starts the quest with 3 tabs | Every tab shows the same monster, with the same traits and health |
| TC02 | Read the rule card | Each trait shown on the monster has a rule explaining what it adds to the estimate |
| TC03 | For every starter monster, add up its traits using the rule card | The total matches the monster's correct answer, and it's a card in the deck |
| TC04 | Check WebSocket frames before the reveal | The correct answer isn't visible in any frame (`votes: null`) |

### Voting (AC03, AC04, AC05)
| # | Test | Expected |
|---|---|---|
| TC05 | Check the cards offered | Exactly 1, 2, 3, 5, 8, 13 and 21 |
| TC06 | A player votes | The other tabs show that player has voted, but not their value |
| TC07 | Check WebSocket frames before the reveal | Only `hasVoted` changes, and no values appear |
| TC08 | A player changes their vote from 3 to 8 before the reveal | 8 shows after the reveal |
| TC09 | After the reveal, a player tries to change their vote (including forcing a `vote` from DevTools) | The cards are locked. A forced vote gets `Voting is locked until reset` and the UI doesn't break |
| TC10 | A player clicks the same card twice | Their vote stays the same. **Needs decision:** does a second click take the vote back? |
| TC11 | A forced vote value that isn't in the deck (for example `"4"`, or a very long string) | **Needs decision:** treat it as a miss, or ignore it in damage? |

### Countdown and reveal (AC06, AC07)
| # | Test | Expected |
|---|---|---|
| TC12 | 2 of 3 players have voted | No countdown yet |
| TC13 | The last player votes | "3, 2, 1" plays in every tab, then all cards flip together |
| TC14 | A player changes their vote during the countdown | **Needs decision:** does the reveal use the new vote, or is voting locked during the countdown? |
| TC15 | A new player joins during the countdown | **Needs decision:** does the countdown cancel? (Story 12 says late joiners don't vote this round) |
| TC16 | A non-host leaves just before the last vote | The automatic reveal fires once every connected player has voted |
| TC17 | Several players vote in the same second | Only one reveal happens, and any duplicate `Votes are already revealed` error is handled quietly |
| TC18 | The host presses "Reveal now" with only some votes in | The cards flip straight away, and players who didn't vote show as not voted |
| TC19 | The host presses "Reveal now" without voting themselves | The reveal still includes the host's code, so every tab shows the result (see design risk 2) |
| TC20 | Check non-host tabs | No "Reveal now" button. A forced `reveal` gets `Only the host can reveal votes`, handled quietly |
| TC21 | The automatic reveal and "Reveal now" fire together | One reveal. The duplicate error is handled quietly |
| TC22 | The host presses "Reveal now" with 0 votes | **Needs decision:** is it allowed (damage 0), or disabled until someone votes? |

### Correct answer and damage (AC08, AC09, AC10, AC11)
| # | Test | Expected |
|---|---|---|
| TC23 | After the reveal | The correct answer shows with a breakdown of its traits, adding up to the total |
| TC24 | Every player votes exactly right | Damage = number of players (each counts as level 1) |
| TC25 | Some players are 1 card step off (for example 8 when the answer is 5) | Damage is reduced by the per-step amount from the config, for each of those votes |
| TC26 | Every player is far off (for example 21 when the answer is 1) | Damage is low or 0, never negative. **Needs decision:** can one very wrong vote cancel out others' damage, or is each player's share at least 0? |
| TC27 | A player didn't vote (after "Reveal now") | **Needs decision:** does a missing vote count as a miss, or as nothing? |
| TC28 | Answers at the ends of the deck (1 and 21) | Card steps are counted correctly at both ends (voting 1 when the answer is 2 is 1 step) |
| TC29 | Damage exactly equals the monster's health | The monster is defeated |
| TC30 | Damage is 1 less than the monster's health | The monster is still standing with 1 health left |
| TC31 | Compare the answer, damage and outcome in 3 tabs | Identical everywhere, all taken from the host's code |
| TC32 | Check the host's revealed card | Only the card value shows, never the raw code |
| TC33 | Make the host's code missing or broken (DevTools) | A friendly error, not a blank or stuck screen |
| TC34 | Work out the longest possible code | Within 64 characters, including the host's card value |

### Scale (AC01, AC04)
| # | Test | Expected |
|---|---|---|
| TC35 | A round with 2 players | Works end to end |
| TC36 | A round with 50 players | Voted indicators and revealed cards fit and stay readable, the flip animation stays smooth and damage is correct |

### Accessibility and layout (AC12)
| # | Test | Expected |
|---|---|---|
| TC37 | Turn on reduce motion and reach a reveal | No countdown animation and no card flip. The cards just show, and the result is clear |
| TC38 | Vote using only the keyboard | The cards can be reached and selected, and the selected card is announced to screen readers |
| TC39 | A phone with 10 players | The monster, rule card, deck and results fit without overlapping |

### Decisions needed
1. **Clicking the same card again:** does it take the vote back? (TC10)
2. **Values not in the deck:** how are forced votes outside the deck treated? (TC11)
3. **Changes during the countdown:** can players change their vote during the countdown? (TC14)
4. **Joining during the countdown:** does a new player cancel the countdown? (TC15)
5. **Revealing with no votes:** is "Reveal now" allowed with 0 votes? (TC22)
6. **Very wrong votes:** can one player's share of damage go below 0? (TC26)
7. **No vote:** how does a player who didn't vote affect damage? (TC27)

## Dependencies
- Blocked by #8
