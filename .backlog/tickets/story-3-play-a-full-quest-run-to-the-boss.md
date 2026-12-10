# Play a full quest run to the boss

Story: 3 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/10

**As the** Planning Poker Player

**I want** to fight through a run of monsters to a boss while our team shares one health bar

**So that** the quest has real stakes and ends in a victory or a defeat we can play again

## Acceptance Criteria
- AC01: A run was made up of a series of monsters followed by a boss
- AC02: Monsters appeared in a different random order each run, each one chosen to suit the team's current level so they got tougher as the team grew stronger
- AC03: The boss always appeared last
- AC04: The team had one shared health bar, which started higher for larger teams
- AC05: A monster that survived a round stayed for another round with the health it had left, and only the boss hurt the team
- AC06: The host moved the team on to the next monster with a "Next monster" button, giving everyone time to discuss the reveal
- AC07: The boss stayed until it was defeated or the team fell, showing a new mix of traits every round and hitting back each round it survived
- AC08: The team lost the run when its health reached zero (only the boss can do this)
- AC09: Defeating the boss showed a celebration screen with confetti and the boss falling over
- AC10: Losing the run showed a "the gnomes win" defeat screen
- AC11: The end screens offered the host a "Play again" button that started a new run with the same players
- AC12: All players saw the same monster, team health and end screen at the same time
- AC13: Animations were switched off for players who had asked their device to reduce motion

## Out of Scope
- Points, levels and the scoreboard (covered by the next Story)
- Final tuning of the number of monsters and health values
- Progress that carries over between runs

## Technical Notes
- Extend the host's game-state code to include the run position, team health and boss phase, still within the 64-character vote limit
- Have the host's browser pick each monster at random from those suited to the team's current level, and keep the boss for the end
- Scale team starting health with the number of players and monster health with team size and level
- Keep the number of monsters, health values and scaling rules in one easy-to-change place for playtesting
- Expand the starter monster set so a run has enough variety

## Testing Notes
- Play a full run with three tabs to a win and to a loss and check both end screens appear for everyone
- Check monster order differs between runs and the boss is always last
- Check only the host sees Next monster and Play again
- Check team health only drops when the boss survives a round, by the boss's remaining health
- Compare starting health and monster health for 2, 3 and 10 players
- Check reduce-motion turns off the confetti and boss animations

## Test Cases

**Design risks:**
1. **Next monster has to be known before anyone votes.** The game-state code only reaches other browsers when the cards are revealed. Pressing "Next monster" sends a `reset`, which clears all votes, including the host's code. So when the reset arrives, every browser has to work out the next monster and its traits (including the boss's new traits each round) from the last code it saw. The fix is to put a fixed-size random seed or a "next monster" ID in each revealed code. The host shouldn't decide the next monster after the reset.
2. **A `reset` can mean "next monster" or "play again".** The backend has only one `reset` message. Browsers need to tell the two apart using the last revealed state: if that state was an end screen, the reset starts a new run.
3. **The host must always vote, even if they press Reveal now early.** If the host hasn't voted, nobody gets the code and the run can't continue. The host's browser should send its code as a vote just before an early reveal.

### Run structure (AC01, AC02, AC03)
| # | Test | Expected |
|---|---|---|
| TC01 | 3 tabs: start the quest and play every round to the end | A set number of regular monsters, then the boss (count matches the config value, about 5) |
| TC02 | Play 3 runs in the same room and record the monster order each time | The order differs between runs |
| TC03 | In every run in TC02, note when the boss appears | The boss is always last and never appears as a regular monster |
| TC04 | Within one run, check whether any regular monster repeats | **Needs decision:** can the same monster appear twice in one run? |
| TC05 | Check the starter monster set size against the run length | There are at least as many suitable monsters as regular rounds, so the run never runs out or stalls |
| TC06 | Team at level 1 (levels arrive in Story 11): check every monster picked | Each one is from the level 1 group. Monster health matches the config for the team size and level |
| TC07 | Change the monster count in the single config place and play a run | The run length follows the new value and nothing else needs changing |

### Team health (AC04, AC05, AC08)
| # | Test | Expected |
|---|---|---|
| TC08 | Start runs with 2, 3 and 10 players | Starting health and monster health match the config formula, and both go up as the team grows |
| TC09 | Start a run with the maximum room size (50 players) | Health values are correct, with no overflow, and the health bar still fits on screen |
| TC10 | A regular monster survives with X health left | It stays for another round with X health, team health is unchanged, and every tab shows the same values |
| TC11 | The monster's damage equals its health exactly | Defeated, and team health doesn't change |
| TC12 | Damage is one short of the monster's health | The monster stays with 1 health left and the team loses no health |
| TC13 | All votes are wrong, so damage is 0 | A regular monster stays with full health and the team loses nothing; the boss hits the team for its full health |
| TC14 | A surviving boss's remaining health exactly matches the team's health | Team health reaches 0 and the defeat screen shows |
| TC15 | A surviving boss's remaining health is greater than the team's health | Health shows 0 (never negative) and the defeat screen shows |
| TC16 | The team has 1 health left and the monster is defeated | The run continues with the next monster |
| TC17 | All votes are wrong on a regular monster several times | The team never loses health, and the monster stays until it is defeated |

### Next monster (AC06)
| # | Test | Expected |
|---|---|---|
| TC18 | After a reveal, check the host's and the other players' screens | Only the host sees "Next monster". The reveal stays on screen until the host presses it |
| TC19 | Check before the reveal and during the "3, 2, 1" countdown | "Next monster" isn't shown |
| TC20 | Host presses Next monster | Every tab shows the same new monster, with votes cleared and voting open |
| TC21 | Host double-clicks Next monster quickly | Only one new monster appears. Any `Votes are already reset` error is handled quietly, with no visible error |
| TC22 | A non-host forces a `reset` from DevTools | The server returns `Only the host can reset votes`, the game doesn't change and the UI doesn't break |
| TC23 | On the last regular monster, the host presses Next monster | The boss appears |

### Boss (AC07)
| # | Test | Expected |
|---|---|---|
| TC24 | The boss survives a round | It stays for another round with a new mix of traits, and the correct answer is recalculated from those traits |
| TC25 | The boss survives a round, then check team health | The team loses health equal to the boss's remaining health, and the boss keeps its damage for the next round |
| TC26 | Deal partial damage to the boss over 2 rounds | Damage carries over: the boss's health after round 1 is its starting health minus round 1's damage |
| TC27 | The team takes repeated boss hits until it falls | The defeat screen shows after the round that brings health to 0 |
| TC28 | The boss is defeated in its first round | The victory screen shows straight away and the boss doesn't hit back |
| TC29 | Check the boss's traits from every round against the rule card | The trait breakdown always adds up to the correct answer it shows |
| TC30 | The boss lasts many rounds (10 or more) | No limit. **Needs decision:** should there be a round limit to avoid an endless fight? |

### End screens and Play again (AC09, AC10, AC11)
| # | Test | Expected |
|---|---|---|
| TC31 | Defeat the boss with 3 tabs | Every tab shows the celebration screen with confetti and the boss falling over |
| TC32 | Lose the run with 3 tabs | Every tab shows the "the gnomes win" defeat screen |
| TC33 | On each end screen, check the host's and the other players' screens | Only the host sees Play again. **Needs decision:** what do other players see instead (for example "Waiting for the host")? |
| TC34 | Host presses Play again | Every tab starts a new run at full health with a new monster order. No previous run data carries over |
| TC35 | One player leaves, then the host presses Play again | The new run's starting health is based on the current number of players |
| TC36 | Host double-clicks Play again | Only one new run starts and any duplicate error is handled quietly |
| TC37 | A non-host forces a `reset` on an end screen | The server returns `Only the host can reset votes` and the end screen stays |

### Sync and game-state code (AC12)
| # | Test | Expected |
|---|---|---|
| TC38 | Watch the monster, health and end screen in 3 tabs throughout a run | All tabs show the same values at the same time. The host's revealed code is the single source of truth |
| TC39 | Work out the longest possible code: maximum health at 50 players, the last run position, the boss phase and the card value "21" | Under 64 characters, and its size doesn't grow with player count |
| TC40 | The host presses Reveal now before voting | The host's code is still sent and every tab moves forward (see design risk 3) |
| TC41 | Make the host's code missing or broken (edit the vote in DevTools) | Other tabs show a friendly error instead of a blank or stuck screen |
| TC42 | Check WebSocket frames before the reveal | No health, monster or code data is visible early (`votes: null`) |
| TC43 | Check the host's revealed card on other tabs | Only the card value shows, never the raw code |

### Accessibility and layout (AC13)
| # | Test | Expected |
|---|---|---|
| TC44 | Turn on reduce motion and reach both end screens | No confetti and no boss fall animation, but the static outcome is still clear |
| TC45 | Turn on reduce motion and watch the health bar change | It changes instantly, without animation |
| TC46 | Use only the keyboard for Next monster and Play again | Both can be reached, show visible focus and work with Enter/Space |
| TC47 | Use a screen reader on the health bar and end screens | The health is read as text (for example "Team health 12 of 30") and the outcome is announced |
| TC48 | Check a phone and a laptop with 10 players and long names | The health bar, monster and end screen fit without overlapping |

### Decisions needed
1. **Repeat monsters:** can the same monster appear twice in one run? (TC04)
2. **Boss hit-back:** how much damage does the boss deal each round it survives? (TC25)
3. **Boss health:** does damage carry over between boss rounds? (TC26)
4. **Boss round cap:** is there a limit on how many rounds the boss fight can last? (TC30)
5. **Non-host end screen:** what do other players see in place of Play again? (TC33)

## Dependencies
- Blocked by #9
