# Polish the battle screen layout and cards

Issue: #21 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/21

**As the** Planning Poker Player

**I want** a clear, good-looking battle screen with satisfying voting cards that works on any device

**So that** I can see everything I need to estimate at once and enjoy playing on my laptop or phone

## Acceptance Criteria
- AC01: The monster, rule card, unicorns and health bars all fitted on one screen without scrolling on a laptop
- AC02: The rule card was easy to read next to the monster while voting
- AC03: The health bars clearly showed how much health was left
- AC04: The voting cards were restyled to look like playing cards in the same style as the rest of the game
- AC05: The selected voting card stood out clearly from the others
- AC06: The battle screen worked on phones and small screens, with the monster, rule card and voting cards all reachable and readable
- AC07: The voting cards were large enough to tap easily on a phone
- AC08: Everything could still be used with a keyboard alone
- AC09: Animations were switched off for players who had asked their device to reduce motion

## Out of Scope
- Monster artwork and battle animations (covered by the monster redesign Story)
- Dungeon room backgrounds (covered by the dungeon rooms Story)
- The lobby, win and defeat screens
- Any change to the game rules or scoring
- Further layout ideas that come up while building this Story (capture them as new tickets)

## Technical Notes
- Rework the battle screen's CSS layout in the single HTML file using responsive grid or flex layouts and a phone breakpoint
- Restyle the voting cards and selected state without changing how votes are sent
- Keep focus styles and keyboard access for the cards and host buttons
- Keep the existing reduced-motion handling for card hover and flip effects
- Depends on #9 being merged

## Testing Notes
- Check the battle screen on a laptop, a tablet and a phone-sized window, in portrait and landscape
- Check nothing needs scrolling on a typical laptop screen
- Vote using only the keyboard and check the focus is always visible
- Play a full round with three tabs and check the layout holds up with 3 and 10 players
- Turn on the device's reduce-motion setting and check card effects stop

## Test Cases

**Design risks:**
1. **"A laptop" isn't defined.** The no-scrolling rule needs a stated minimum screen, otherwise any result can be argued (TC01, TC04).
2. **Scale.** A room holds up to 50 players, so 50 unicorns can't all fit on one screen the way 10 do (TC03).

### Layout (AC01, AC02, AC03)
| # | Test | Expected |
|---|---|---|
| TC01 | Battle screen at 1280×720, 1366×768 and 1440×900 with 3 players | The monster, rule card, unicorns, health bars and cards are all visible, and the page doesn't scroll |
| TC02 | Same sizes with 10 players | Same result, with the unicorn strip compacting |
| TC03 | Same sizes with 50 players | **Needs decision:** may the unicorn list scroll inside its own area? |
| TC04 | Browser zoom at 125% and 150% | **Needs decision:** is page scroll allowed? |
| TC05 | Troll with 4 traits, longest rule card | The rule card is fully readable next to the monster, and nothing overlaps |
| TC06 | Health bars at full, half, 1 left and 0 | The fill matches the numbers, and low health is clear by more than colour |
| TC07 | Players with 20-character names and emoji | Names wrap or truncate cleanly with no overflow |

### Cards (AC04, AC05)
| # | Test | Expected |
|---|---|---|
| TC08 | View all seven cards: 1, 2, 3, 5, 8, 13, 21 | They look like playing cards, and values such as 13 and 21 don't overflow |
| TC09 | Select a card | The selected card clearly stands out by more than colour, and is different from hover and focus |
| TC10 | Change the vote | The selection moves, and only one card is selected |
| TC11 | After the reveal | The cards show a clear locked state and can't be used |
| TC12 | Vote, and watch the WebSocket frames | The `vote` format is the same as before the restyle |
| TC13 | Auto-reveal and "Reveal now" | Both still work |

### Phones and tablets (AC06, AC07)
| # | Test | Expected |
|---|---|---|
| TC14 | Phone portrait at 320, 360, 375 and 390 px wide | The monster, rule card and cards are reachable and readable. **Needs decision:** is vertical scrolling allowed? |
| TC15 | Phone landscape (for example 667×375) | Everything is reachable and nothing overlaps |
| TC16 | Tablet, portrait and landscape (768×1024) | The layout adapts, with no wasted space and no overflow |
| TC17 | Measure the card size on a phone | **Needs decision:** minimum tap size, for example 44×44 px, with enough spacing |
| TC18 | Tap to vote, and double-tap | The vote works, there is no page zoom, and hover effects aren't stuck |
| TC19 | Rotate the phone during a round | The layout reflows and the selected vote is kept |
| TC20 | Resize a window from laptop to phone width | No broken layout at the breakpoint |

### Keyboard and motion (AC08, AC09)
| # | Test | Expected |
|---|---|---|
| TC21 | Tab through cards, "Reveal now" (host) and "Next monster" | A logical order, visible focus, and Enter or Space works |
| TC22 | Play a whole round using only the keyboard | Vote, reveal and next monster all work |
| TC23 | Turn on reduce motion | Card hover and flip effects stop, and the selection is still clear |
| TC24 | Use a screen reader on the cards | Each is read like "5, selected" or "5, disabled" |
| TC25 | Check light and dark mode | Text and cards have enough contrast |
| TC26 | Play with the same votes as before | The rules and scoring are unchanged |

### Decisions needed
1. **Minimum screen:** what is the smallest laptop size that must fit without scrolling? (TC01, TC04)
2. **50 players:** may the unicorn list scroll within its own area? (TC03)
3. **Phone scroll:** is vertical page scroll allowed on phones? (TC14)
4. **Tap target:** what is the minimum card size? (TC17)

## Dependencies
- Blocked by #9

