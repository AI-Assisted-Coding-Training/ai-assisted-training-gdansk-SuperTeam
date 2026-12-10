# Add dungeon rooms as the team progresses

Issue: #22 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/22

**As the** Planning Poker Player

**I want** each monster to wait in its own dungeon room, getting deeper and darker as we go, with the boss in its lair at the bottom

**So that** the run feels like a dungeon crawl and the team can feel itself getting closer to the boss

## Acceptance Criteria
- AC01: The lobby was shown as the entrance to the dungeon
- AC02: Each monster in the run was fought in its own dungeon room
- AC03: The rooms looked darker and more dangerous the deeper the team went into the run
- AC04: The boss was always fought in its own lair, which looked different from every other room
- AC05: When the host pressed "Next monster", a short transition showed the unicorns walking into the next room
- AC06: All players saw the same room and the same transition at the same time
- AC07: Players who joined late or refreshed saw the room the team was currently in
- AC08: Play again took the team back to the start of the dungeon
- AC09: The backgrounds never made the monster, traits, rule card or cards harder to read
- AC10: For players who had asked their device to reduce motion, the walk-in transition was replaced by a simple fade

## Out of Scope
- A map or progress tracker showing how deep the team is
- Different dungeon themes partway through the run
- Sound effects or music
- Monster artwork and battle animations (covered by the monster redesign Story)

## Technical Notes
- Draw the room backgrounds as inline SVG or CSS in the single HTML file, with one entrance, a series of rooms that get darker with depth, and a boss lair
- Choose the room from the run position already in the synced game state, so no extra data is needed in the 64-character vote limit
- Play the walk-in transition when the run moves to the next monster, and use a fade when reduce-motion is on
- Keep text and cards readable over every background, for example with a soft overlay behind the play area
- Depends on #10 for the run of monsters and the boss

## Testing Notes
- Play a full run with three tabs and check every tab shows the same room for each monster and the boss lair at the end
- Check the rooms get darker as the run goes deeper
- Join a fourth tab mid-run and check it shows the current room
- Press Play again and check the team returns to the dungeon entrance
- Check the monster, traits, rule card and cards are readable over every background
- Turn on the device's reduce-motion setting and check the transition becomes a fade

## Test Cases

**Design risks:**
1. **Depends on #10.** There is no run of monsters or boss yet, so TC03, TC05, TC06 and TC17–TC19 need #10 first.
2. **Boss rounds and run length.** The boss stays for several rounds, but "Next monster" moves between monsters. And the run length is "about five" and will be tuned, so the number of rooms and darkness steps can't be hard-wired to five (TC03, TC06).
3. **Where "start of the dungeon" is.** AC01 makes the lobby the entrance, but AC08 says "Play again" goes to the "start of the dungeon". Is that the entrance or room one? (TC19)

### Rooms (AC01–AC04)
| # | Test | Expected |
|---|---|---|
| TC01 | Open the lobby | The dungeon entrance look, with the roster, share link and "Start quest" readable |
| TC02 | Start the quest | The first monster is in room 1, which is different from the entrance |
| TC03 | Play a full run with three tabs | Every monster has its own room. **Needs decision:** what if a run has more monsters than distinct rooms? |
| TC04 | Compare the rooms in order | Each is darker or more dangerous than the one before |
| TC05 | Reach the boss | The boss is in its own lair, unlike any other room |
| TC06 | The boss survives several rounds | **Needs decision:** does the lair stay unchanged between boss rounds? |

### Transition and sync (AC05, AC06, AC10)
| # | Test | Expected |
|---|---|---|
| TC07 | The host presses "Next monster" with three tabs | Every tab shows the unicorns walking into the same next room at the same moment |
| TC08 | The host double-clicks "Next monster" | One transition, and no room is skipped |
| TC09 | A non-host looks for "Next monster", then forces it | There is no button, and the server error is handled quietly |
| TC10 | Move on from the last monster | The transition leads into the boss's lair |
| TC11 | Press a card during the transition | **Needs decision:** is voting blocked until the new room settles? |
| TC12 | Reduce motion on | The walk-in is replaced by a simple fade, and the room change is still clear |

### Late join, refresh and host change (AC07)
| # | Test | Expected |
|---|---|---|
| TC13 | Join a fourth tab mid-run | It shows the current room straight away |
| TC14 | Refresh a tab mid-run | The tab rejoins as a new player and shows the current room |
| TC15 | The host leaves mid-run | The room stays the same, and the new host's "Next monster" works |
| TC16 | Join during the transition | The new tab shows the new room once the transition is over |

### End and restart (AC08)
| # | Test | Expected |
|---|---|---|
| TC17 | Win the run | **Needs decision:** which background does the celebration screen use? |
| TC18 | Lose the run, at several depths | **Needs decision:** which background does the defeat screen use? |
| TC19 | Press "Play again" | **Needs decision:** back to the entrance look, or to room 1? |

### Readability and performance (AC09)
| # | Test | Expected |
|---|---|---|
| TC20 | Check the monster, traits, rule card, cards and health bars over every room and the lair | The text stays readable. **Needs decision:** contrast threshold, for example 4.5:1? |
| TC21 | Check the darkest room in light and dark mode | Everything is still readable |
| TC22 | Phone and laptop | The backgrounds scale with no layout shift |
| TC23 | 50 players going through the rooms | The transitions are smooth, and the page isn't noticeably slower to load |
| TC24 | Compare WebSocket frames before and after | The vote is the same size, with no extra data (the room comes from the run position) |
| TC25 | Make the run position missing or invalid | A safe fallback room is shown, not a blank screen or a crash |

### Decisions needed
1. **More monsters than rooms:** what happens if a run is longer than the room set? (TC03)
2. **Boss rounds:** does the lair stay unchanged between boss rounds? (TC06)
3. **Voting during the transition:** blocked, or allowed? (TC11)
4. **End screens:** which background do the win and defeat screens use? (TC17, TC18)
5. **Play again:** back to the entrance or to room 1? (TC19)
6. **Readability:** what contrast threshold counts as "readable"? (TC20)

## Dependencies
- Blocked by #10

