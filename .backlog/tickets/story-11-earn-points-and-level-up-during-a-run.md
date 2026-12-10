# Earn points and level up during a run

Issue: #11 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/11

**As the** Planning Poker Player

**I want** to earn points for accurate votes and level up during a run, making our team hit harder

**So that** estimating carefully is rewarded and I can see how well I did on the final scoreboard

## Acceptance Criteria
- AC01: Every player started a run at level 1 with no points
- AC02: After each reveal, an exact vote earned the most points, a vote one card away earned fewer, and votes further away earned none
- AC03: Each player's points and level were shown live on their unicorn during the run
- AC04: A player levelled up when their points reached the next threshold, and each level needed more points than the last
- AC05: A short level-up animation played on the player's unicorn when they levelled up
- AC06: The team's damage became the sum of all players' levels, reduced for each vote that missed the correct answer
- AC07: The win and defeat screens showed a scoreboard of every player's points and level
- AC08: All players saw the same points, levels and scoreboard
- AC09: Points and levels started again from scratch on Play again
- AC10: Animations were switched off for players who had asked their device to reduce motion

## Out of Scope
- Levels or points that carry over between runs or survive a browser refresh
- Cosmetic rewards, skill trees and special abilities
- Final tuning of points and level thresholds

## Technical Notes
- Have the host's browser work out points and levels after each reveal and include them in the synced game state, keeping within the 64-character vote limit
- Keep points per accuracy band and level thresholds in the same easy-to-change place as other balancing numbers
- Replace the "everyone is level 1" damage rule from the battle Story with the sum of levels

## Testing Notes
- Play several rounds with exact, one-off and far-off votes and check the points awarded
- Check a level-up happens at the threshold and later levels need more points
- Check damage uses the sum of levels after players level up
- Check every tab shows the same points, levels and scoreboard
- Check Play again resets points and levels

## Test Cases

**Design risk:** Points and levels for every player won't fit in the host's 64-character code. With 50 players, a per-player list could need hundreds of characters, which the Technical Notes would cause. A safer approach is to keep the host's code fixed-size and have every browser work out points and levels from each revealed set of votes, using the same shared rules. Another option is for each player to put their own points and level in their own vote. Late joiners would then catch up at the next reveal, which matches Story 12.

### Starting values (AC01, AC09)
| # | Test | Expected |
|---|---|---|
| TC01 | Start a run with 3 tabs | Every unicorn shows level 1 and 0 points |
| TC02 | Play some rounds, then the host presses Play again | Every player goes back to level 1 and 0 points |

### Earning points (AC02, AC03)
| # | Test | Expected |
|---|---|---|
| TC03 | Vote exactly right | The exact-vote points from the config are awarded |
| TC04 | Vote 1 card away (for example 8 when the answer is 5) | The smaller one-card-away amount is awarded |
| TC05 | Vote 2 or more cards away | 0 points |
| TC06 | Answers at the ends of the deck: vote 2 when the answer is 1, and 13 when the answer is 21 | Both count as 1 card away |
| TC07 | Don't vote (the host used "Reveal now") | 0 points |
| TC08 | Check unicorns during the run | Points and level update live on every unicorn after each reveal |
| TC09 | Play a full run with all votes exact, at maximum length | Points and levels never overflow, and the display still fits |

### Levelling up (AC04, AC05)
| # | Test | Expected |
|---|---|---|
| TC10 | Points reach exactly the next threshold | The player levels up |
| TC11 | Points are 1 below the threshold | No level-up |
| TC12 | Look at the thresholds for levels 2, 3 and 4 | Each one needs more points than the one before |
| TC13 | One reveal gives enough points to pass two thresholds | **Needs decision:** can a player gain more than one level at once? |
| TC14 | Play until a player reaches the highest configured level | **Needs decision:** is there a level cap, and what shows when it's reached? |
| TC15 | A level-up | A short animation plays on that unicorn in every tab |
| TC16 | Several players level up at the same reveal | Every unicorn's animation plays, and none are missed |

### Damage from levels (AC06)
| # | Test | Expected |
|---|---|---|
| TC17 | All votes exact at levels 1, 2 and 3 | Damage = 1 + 2 + 3 = 6 |
| TC18 | A level 3 player misses by 1 card step | Damage is reduced by the per-step amount from the config. **Needs decision:** does a miss take away a fixed amount, or a share of that player's level? |
| TC19 | A player levels up at this reveal | **Needs decision:** does this round's damage use the old level or the new level? |
| TC20 | Monster health as the team levels up | The next monster's health scales with the team's average level (from Story 10), and monster picks suit the new level |

### Scoreboard (AC07)
| # | Test | Expected |
|---|---|---|
| TC21 | Win the run | The celebration screen shows a scoreboard with every player's points and level |
| TC22 | Lose the run | The defeat screen shows the same kind of scoreboard |
| TC23 | Two players have the same points | **Needs decision:** how is the scoreboard ordered, and how are ties shown? |
| TC24 | A scoreboard with 50 players | Readable and scrollable on a phone and a laptop |
| TC25 | A player who left during the run | **Needs decision:** do they appear on the scoreboard? |

### Sync (AC08)
| # | Test | Expected |
|---|---|---|
| TC26 | Compare 3 tabs after every reveal and on the end screen | Points, levels and the scoreboard are identical |
| TC27 | Work out the worst-case code size at 50 players | Within 64 characters, and the size doesn't grow with the number of players (see the design risk) |
| TC28 | A player refreshes mid-run (Story 12) | They come back as a new player at level 1 with 0 points, and every tab agrees |
| TC29 | The host leaves mid-run (Story 12) | The new host carries on with the same points and levels for everyone |
| TC30 | Change the points or thresholds in the config | The new values are used, with no other code changes |

### Accessibility (AC10)
| # | Test | Expected |
|---|---|---|
| TC31 | Turn on reduce motion and level up | No level-up animation. The new level still shows |
| TC32 | Use a screen reader on a unicorn and the scoreboard | Points and level are read out, and level-ups are announced |

### Decisions needed
1. **Gaining several levels:** can one reveal raise a player by more than one level? (TC13)
2. **Level cap:** is there a highest level? (TC14)
3. **Miss penalty:** does a miss take away a fixed amount, or a share of that player's level? (TC18)
4. **Timing of a level-up:** does this round's damage use the level before or after the level-up? (TC19)
5. **Scoreboard order and ties:** how is the scoreboard sorted, and how are ties shown? (TC23)
6. **Players who left:** are they shown on the scoreboard? (TC25)

## Dependencies
- Blocked by #9
- Blocked by #10
