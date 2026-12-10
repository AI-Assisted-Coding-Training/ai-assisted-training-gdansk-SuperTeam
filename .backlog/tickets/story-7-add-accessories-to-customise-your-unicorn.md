# Add accessories to customise your unicorn

Issue: #19 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/19

**As the** Planning Poker Player

**I want** to give my unicorn an accessory, such as a hat, before I join the quest

**So that** I have more ways to make my unicorn stand out and show some personality

## Acceptance Criteria
- AC01: The name screen offered a small set of accessories to choose from, alongside the colour and title choices
- AC02: "No accessory" was selected by default
- AC03: The unicorn preview on the name screen showed the chosen accessory
- AC04: Every player in the room saw each player's accessory on their unicorn in the lobby and during the quest
- AC05: Accessories looked right on every unicorn colour
- AC06: Accessories stayed in place on the unicorn during its animations
- AC07: More than one player could choose the same accessory
- AC08: The chosen accessory could not be changed after joining the quest
- AC09: The accessory choice could be made using a keyboard alone

## Out of Scope
- Accessories earned as rewards or unlocked through play
- Wearing more than one accessory at once
- Changing an accessory after joining the lobby
- Remembering a player's accessory between visits
- Adding more accessories beyond the starter set (each new one is a separate ticket)

## Technical Notes
- Add an accessory picker next to the colour and title pickers on the name screen
- Draw accessories as inline SVG layers on the unicorn, anchored to its head so they follow its animations
- Add one more hidden character to the display name code for the accessory, and reduce the name's character budget so the total stays within the backend's 32-character limit
- Decode names with no accessory character as "no accessory" so older clients and players still display correctly
- Depends on the colour and title Story for the picker and preview

## Testing Notes
- Pick each accessory in one tab, join, and check two other tabs show it in the lobby and in battle
- Check every accessory on every unicorn colour
- Check the 20-character name limit still works with an accessory chosen, including names with emoji and Polish characters
- Check a player with no accessory displays correctly
- Play a round and check accessories stay attached during unicorn animations
- Make the accessory choice using only the keyboard

## Test Cases

**Design risks:**
1. **Name budget.** Today the name allows 30 UTF-16 units plus a 2-unit code. A third hidden unit means the real name drops to 29 units, and emoji names shrink again. The limit should be a fixed value, checked before connecting (TC10–TC13).
2. **Old format, new format.** The decoder reads the last two units as colour and title. A name with a 3-unit code, read by a 2-unit decoder, would show the title as the colour and the accessory as the title. The decoder must tell the two formats apart, not just "decode from the end" (TC15).
3. **How many accessories.** The ticket says "a small set" without a number, so "each accessory" tests can't be fixed until the set is decided (TC03, TC06).

### Picker and preview (AC01, AC02, AC03)
| # | Test | Expected |
|---|---|---|
| TC01 | Open the name screen | An accessory picker sits with the colour and title pickers, and "No accessory" is selected |
| TC02 | Join without touching the accessory picker | No accessory shows on the unicorn anywhere |
| TC03 | Select each accessory in turn, then "No accessory" | The preview shows each one, and "No accessory" removes it |
| TC04 | Press the random button from #18 | **Needs decision:** does random also choose an accessory? |

### Everyone sees it (AC04, AC05, AC06, AC07)
| # | Test | Expected |
|---|---|---|
| TC05 | In tab A choose an accessory and join, then look at tabs B and C | A's accessory shows in the lobby and in battle in every tab |
| TC06 | Every accessory on every colour (8), at preview, lobby and battle sizes | Each looks right, is anchored to the head, and isn't clipped |
| TC07 | Watch the lobby bob, and the attack and hit animations from #20 | The accessory stays attached to the head and moves with it |
| TC08 | Two players pick the same accessory | Both are allowed |
| TC09 | A late joiner or refreshed tab looks at existing players | All accessories show correctly |

### Name budget and compatibility (design risks 1 and 2)
| # | Test | Expected |
|---|---|---|
| TC10 | Choose an accessory, then enter a 20-character Polish name | Accepted, and the encoded name is within 32 UTF-16 units |
| TC11 | Enter the longest emoji name that fits, then one emoji more | The first is accepted, the second is rejected with a clear message |
| TC12 | Script every accessory × colour × title with the maximum name | The encoded name never exceeds 32 units |
| TC13 | Change the accessory while typing a name near the limit | **Needs decision:** does the limit change with the choice, or stay a fixed value? |
| TC14 | Inspect the WebSocket `name` | Hidden code at a fixed position, never shown on screen, and no extra data per player |
| TC15 | A player joins with an old 2-unit code (colour and title only) | The right colour and title show with no accessory, and the title isn't read as the colour |
| TC16 | A name with no code, then one with an out-of-range accessory | The default unicorn shows, then the right colour and title with no accessory. No crash |
| TC17 | Type a hidden-code character into the name field | It is stripped and does not change the unicorn |

### Locked, keyboard and access (AC08, AC09)
| # | Test | Expected |
|---|---|---|
| TC18 | After joining, look for an accessory picker | None is offered |
| TC19 | Choose colour, title and accessory using only the keyboard | Works with visible focus |
| TC20 | Use a screen reader on the picker and the roster | Options are named, and the roster reads like "Mint unicorn wearing a top hat" |
| TC21 | Open on a 375 px phone | The three pickers fit with no horizontal scroll |

### Decisions needed
1. **Accessory set:** how many accessories, and which ones? (TC03, TC06)
2. **Random button:** does it include the accessory? (TC04)
3. **Name limit:** fixed, or dependent on whether an accessory is chosen? (TC13)

## Dependencies
- Blocked by #18

