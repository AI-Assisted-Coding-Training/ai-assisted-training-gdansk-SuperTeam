# Continue the quest when players join or leave

Issue: #12 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/12

**As the** Planning Poker Player

**I want** the quest to keep going when someone joins late, refreshes their browser or the host leaves

**So that** one dropped connection never ruins the game for the rest of the team

## Acceptance Criteria
- AC01: A player who joined after the quest started saw the current monster with a "You'll join at the next monster" banner
- AC02: A late joiner started voting from the next monster onwards
- AC03: A player who refreshed their browser rejoined as a new player at level 1 and joined from the next monster
- AC04: When a player left, the others saw a short note such as "Kuba left" and the game carried on without waiting for their vote
- AC05: When the host left, another player became host automatically and everyone saw a note such as "Ola is now the host"
- AC06: The new host could carry on the run from the last revealed monster without anyone starting again
- AC07: If the host left mid-round, the round in progress was played again

## Out of Scope
- Keeping a player's level or points after a refresh
- Reconnecting a player as the same unicorn
- Any change to the backend

## Technical Notes
- Have every browser keep the latest game state from each reveal so any player can take over as referee when promoted to host
- Use the backend's automatic host promotion and the host field in its updates to detect a host change
- Detect players leaving from changes in the backend's player list
- Treat a refreshed player as a brand-new player, matching the backend's behaviour
- Make automatic reveal wait only for players who are still connected

## Testing Notes
- Join a fourth tab mid-run and check the banner appears and voting starts at the next monster
- Refresh a player's tab mid-run and check they rejoin at level 1 from the next monster
- Close a non-host tab mid-round and check the note appears and the round still completes
- Close the host's tab mid-round and check the new host is announced and the round is replayed from the last reveal
- Close the host's tab between rounds and check the new host can press Next monster

## Test Cases

**Design risks:**
1. **A late joiner can't see the current monster straight away.** A new connection receives `votes: null` and no game state until the next reveal, so it can't know the current monster (AC01) or even that a quest has started. Either show a "Quest in progress, you'll join at the next monster" waiting screen until the next reveal, or change AC01.
2. **The host must know who is a late joiner.** The automatic reveal must only wait for players who were in the room at the last reveal (or at the start of the round). Otherwise a late joiner who can't vote would block the round.
3. **Replaying a round needs a `reset`.** If the host leaves mid-round, the votes stay in the backend. The new host's browser must send a `reset`, and every browser must show the monster again from the last revealed state they kept.

### Late joiners (AC01, AC02)
| # | Test | Expected |
|---|---|---|
| TC01 | A 4th tab joins mid-round | A "You'll join at the next monster" banner shows, with the current monster or a waiting screen (see design risk 1) |
| TC02 | The late joiner tries to vote this round | Voting is disabled for them |
| TC03 | The others vote | The automatic reveal fires without waiting for the late joiner |
| TC04 | The host presses Next monster | The late joiner sees the same monster as everyone else, can vote, and starts at level 1 |
| TC05 | A player joins between rounds (after a reveal, before Next monster) | They see the revealed result or a waiting screen, and vote from the next monster |
| TC06 | A player joins during the boss fight | They join from the next boss round |
| TC07 | A player joins on the end screen | **Needs decision:** do they take part in the run started by Play again? |
| TC08 | A late joiner's effect on team health | **Needs decision:** does team health or monster health grow when players join mid-run? |
| TC09 | 10 players join at the same moment | Everyone is added correctly, and the round in progress isn't disturbed |

### Refresh (AC03)
| # | Test | Expected |
|---|---|---|
| TC10 | Refresh a player's tab mid-round | They come back as a new player at level 1 and join from the next monster |
| TC11 | Refresh after voting | The old vote is dropped. The round completes without them (the backend removes it) |
| TC12 | Refresh the host's tab | The host role passes to the next oldest player, and the refreshed player comes back as a regular player |
| TC13 | Refresh several times quickly | No stuck "ghost" players remain in other tabs |

### Players leaving (AC04)
| # | Test | Expected |
|---|---|---|
| TC14 | A non-host closes their tab mid-round | Every tab shows "<name> left", and the round completes when the remaining players vote |
| TC15 | The last player who hadn't voted leaves | The automatic reveal fires straight away |
| TC16 | Two players with the same name; one leaves | The note makes clear which one left, and the right unicorn disappears |
| TC17 | Several players leave at once | A note for each, or a combined note. Nothing gets stuck |
| TC18 | Everyone leaves except one player | **Needs decision:** can one player carry on alone? (The Epic says solo play is out of scope) |
| TC19 | Every player leaves | The room is discarded. Opening the link again starts a fresh lobby |

### Host leaving (AC05, AC06, AC07)
| # | Test | Expected |
|---|---|---|
| TC20 | Close the host's tab between rounds | "<name> is now the host" shows in every tab, and the oldest remaining player sees Next monster |
| TC21 | The new host presses Next monster | The run carries on from the last reveal, with the same team health, position and levels |
| TC22 | Close the host's tab mid-round | The new host is announced, votes are cleared and the same monster is played again |
| TC23 | Close the host's tab during the countdown | The round is played again. No half-finished reveal |
| TC24 | The host leaves at the same time as the reveal | Every tab ends up in the same state: either the result, or the replayed round |
| TC25 | The host leaves on an end screen | The new host sees Play again |
| TC26 | The host leaves during the boss fight | The boss round is played again, with team health (and the boss's damage taken so far, if it carries over) kept |
| TC27 | The promoted player joined late, before any reveal | **Needs decision:** they have no saved state, so what happens? (The backend promotes the oldest player, so this only happens when every older player has left) |
| TC28 | The host leaves twice in a row | Each new host carries on correctly |
| TC29 | Compare the replayed round in every tab | Same monster, same traits and same team health in every tab |

### Accessibility
| # | Test | Expected |
|---|---|---|
| TC30 | Use a screen reader when a player joins or leaves, or the host changes | The notes are announced, and keyboard focus doesn't jump |
| TC31 | A phone with several notes at once | The notes don't cover the vote cards or buttons |

### Decisions needed
1. **Joining on the end screen:** does the player take part in the next run? (TC07)
2. **Health for late joiners:** does team or monster health change when players join mid-run? (TC08)
3. **One player left:** can a single player carry on? (TC18)
4. **Late joiner promoted to host:** what happens if they have no saved state? (TC27)

## Dependencies
- Blocked by #9
