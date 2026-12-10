# Let players choose their unicorn colour and title

Issue: #18 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/18

**As the** Planning Poker Player

**I want** to choose my unicorn's colour and silly title before I join the quest

**So that** my unicorn feels like mine and my team can recognise me in the game

## Acceptance Criteria
- AC01: The name screen showed a preview of the player's unicorn next to their name
- AC02: The player could choose their unicorn's colour from the available colours
- AC03: The player could choose their silly title from the available titles
- AC04: A random colour and title were already picked when the name screen opened, so players could join without choosing
- AC05: The player could ask for another random colour and title with a single button
- AC06: More than one player could choose the same colour or title
- AC07: Every player in the room saw each player's chosen colour and title in the lobby and during the quest
- AC08: The chosen colour and title could not be changed after joining the quest
- AC09: The colour and title choices could be made using a keyboard alone
- AC10: Animations were switched off for players who had asked their device to reduce motion

## Out of Scope
- Changing colour or title after joining the lobby
- Typing a custom title
- Accessories (covered by the accessories Story)
- Remembering a player's choices between visits
- Stopping players from picking a colour someone else already has

## Technical Notes
- Add colour and title pickers to the existing name screen, defaulting to the current random pick
- Keep sending the chosen colour and title through the existing hidden code in the display name, so no backend change is needed
- Lock the choice at join time, because the backend fixes the display name when a player connects and has no rename
- Reuse the existing colour and title lists so all browsers decode the same choice

## Testing Notes
- Pick a colour and title in one tab, join, and check two other tabs show exactly that choice in the lobby and in battle
- Join without changing anything and check the random default is used
- Pick the same colour as another player and check both are allowed
- Check the 20-character name limit still works with every colour and title, including names with emoji and Polish characters
- Make every choice using only the keyboard

## Test Cases

**Design risks:**
1. **Colour as the only difference.** The pickers must be usable without seeing colour, because AC09 only covers the keyboard. Colours need names in the picker and for screen readers (TC20, TC22).
2. **Retry vs refresh.** A dropped join followed by "Try again" is a new connection, and a refresh starts a new random pick. The ticket doesn't say which choice survives (TC15, TC16).

### Preview and defaults (AC01, AC04, AC05)
| # | Test | Expected |
|---|---|---|
| TC01 | Open the name screen | A unicorn preview with a colour and title shows next to the name field, and the pickers show the same choice |
| TC02 | Type a name | The name appears next to the preview as plain text, with no HTML run |
| TC03 | Reload the name screen 10 times | Colour and title vary between loads and always come from the lists (8 colours, 16 titles) |
| TC04 | Join without touching the pickers | Every tab shows the previewed colour and title in the lobby |
| TC05 | Press the random button | Preview and pickers change together to a new pair |
| TC06 | Type a name, then press random | The name text stays, and only colour and title change |

### Choosing and sharing (AC02, AC03, AC06, AC07)
| # | Test | Expected |
|---|---|---|
| TC07 | Select each of the 8 colours in turn | The preview updates each time, and the selected one is clearly marked |
| TC08 | Select each of the 16 titles in turn | Same as TC07 |
| TC09 | In tab A pick colour X and title Y, join, then look at tabs B and C | A's unicorn shows exactly X and Y in the lobby and in battle in all tabs |
| TC10 | Two players pick the same colour and the same title | Both join, and both are shown. With equal names they are told apart by the `(2)` suffix |
| TC11 | Join with every colour and title pair (128), using a 20-character Polish name and the longest emoji name that fits | All accepted, and the encoded name stays within 32 UTF-16 units [check the `name` parameter in the WebSocket URL] |
| TC12 | Inspect the WebSocket `name` | The real name plus a hidden code of fixed length at the end. The code is never visible on screen |
| TC13 | A client joins with an out-of-range code (not the quest app) | The default grey "Mystery Unicorn" shows, with no crash |

### Locked after joining (AC08)
| # | Test | Expected |
|---|---|---|
| TC14 | After joining, look in the lobby and in battle | No colour or title picker is offered |
| TC15 | Refresh after joining | The name screen shows a new random pick, and the player rejoins as a new player |
| TC16 | Join while offline, restore the connection, then press "Try again" | **Needs decision:** same choice kept, or a new random one? |
| TC17 | Press Join, then try to change a picker during "Waking the unicorns" | No pickers are available, and the choice made at Join is used |

### Keyboard, access and layout (AC09, AC10)
| # | Test | Expected |
|---|---|---|
| TC18 | Tab through the name screen | Order is name, colour, title, random, Join, and each has a visible focus ring |
| TC19 | Choose colour and title using only the keyboard, then join | Works the same as with the mouse |
| TC20 | Use a screen reader on the pickers | Each option is read by name (for example "Mint"), the selected state is announced, and the preview reads "Mint unicorn, Lady Moonbeam" |
| TC21 | Turn on reduce motion | Preview and picker animations stop, and the selection is still obvious |
| TC22 | View the pickers in a colour-blindness simulator | **Needs decision:** are text labels on every colour required? |
| TC23 | Open on a 375 px wide phone, with a 20-character name | No horizontal scroll and no overlap |
| TC24 | Check light and dark mode | The selected option and the preview are readable in both |
| TC25 | Press Enter in the name field | Joins with the current choice |

### Decisions needed
1. **Random button:** must it always give a different pair than the current one? (TC05)
2. **Try again:** keep the same choice, or pick a new random one? (TC16)
3. **Colour labels:** is a text label on every colour required for colour-blind players? (TC22)

## Dependencies
- None (builds on #8, which is done)

