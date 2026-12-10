# Redesign and animate the quest monsters

Story: 8 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/20

**As the** Planning Poker Player

**I want** the monsters to look great, have traits I can read at a glance and come alive during the battle

**So that** fighting them feels like a real game and judging their traits against the rule card is easy and fun

## Acceptance Criteria
- AC01: Every starter monster and the boss were redrawn in one consistent style that matched Uni the unicorn
- AC02: Every trait was easy to spot and tell apart from the others on every monster it could appear on
- AC03: Each trait looked the same on every monster, so players could match it to the rule card straight away
- AC04: The trait breakdown after each reveal still added up to the correct answer for every redesigned monster
- AC05: Monsters gently moved while waiting so they felt alive
- AC06: A monster flinched when the team's damage hit it on reveal
- AC07: A defeated monster played a defeat animation before disappearing
- AC08: A monster that survived a round played a "still standing" animation and stayed for another round
- AC09: The unicorns played a short attack animation when the cards were revealed
- AC10: The unicorns played a short hit animation when the boss hit back and hurt the team
- AC11: All players saw the same animations at the same moments
- AC12: Animations were switched off for players who had asked their device to reduce motion, and the outcome was still clear without them

## Out of Scope
- New monster types beyond the current starter set and the boss (each new one is a separate ticket)
- Battle screen layout, voting cards and phone layout (covered by the battle screen polish Story)
- Dungeon room backgrounds (covered by the dungeon rooms Story)
- Unicorn colour, title and accessory choices
- Sound effects
- Further art or animation ideas that come up while building this Story (capture them as new tickets)

## Technical Notes
- Redraw the existing starter monsters and boss as inline SVG in the single HTML file, reusing Uni's shapes, outlines and palette
- Keep the per-monster trait anchors so any trait can still be placed on any monster; give each trait one shared look across monsters
- Build animations with CSS keyframes and toggle them from the existing reveal and outcome flow, without changing the game rules or synced game state
- Trigger animations from the synced reveal result so every browser plays them at the same moment
- Respect the existing reduced-motion handling: swap movement for instant state changes
- Depends on #9 being merged

## Testing Notes
- Check every starter monster and the boss with every trait they can carry, and confirm each trait is clearly visible and matches the rule card
- Play rounds with three tabs that end in a defeat and in a surviving monster, and check every tab plays the same animations
- Verify the trait breakdown still adds up for every redesigned monster
- Turn on the device's reduce-motion setting and check no movement plays and the outcome is still obvious
- Check the monsters look right on a phone-sized screen and a desktop

## Test Cases

**Design risks:**
1. **The boss.** AC01 includes the boss, but the ticket is only blocked by #9. The boss comes from #10, which isn't built yet. Boss tests (TC02) wait for #10, or the boss is removed from this story.
2. **Same moment.** "Same moment in every browser" can only be true within network delay. Without a stated tolerance the test can't pass or fail (TC14).
3. **Pending decisions.** What should the monster do when the team deals some damage but not enough, or no damage at all? (TC11, TC12)

### Redesign (AC01–AC04)
| # | Test | Expected |
|---|---|---|
| TC01 | View gnome, ogre and troll with no traits, next to Uni | One consistent style (outline, palette) that matches Uni |
| TC02 | View the boss | Same style, clearly different from the starter monsters [needs #10] |
| TC03 | Show each of the 5 traits on each of the 3 monsters (15 combinations) | Every trait is clearly visible, sits at its anchor and isn't clipped. The loot sack is behind the monster |
| TC04 | Compare each trait across the monsters | The same look on every monster, matching the rule card |
| TC05 | Show the heaviest combinations (troll with hat, club, eyes and sack) | All traits are visible and none hides another |
| TC06 | Play every encounter | The breakdown adds up to the correct answer, which is one of the deck cards |
| TC07 | Check traits at phone size and at 200% zoom | Each is recognisable at a glance. **Needs decision:** minimum size? |
| TC08 | View traits with colour-blindness simulation | Traits can be told apart by shape, not only colour |

### Animations (AC05–AC11)
| # | Test | Expected |
|---|---|---|
| TC09 | Wait on the battle screen | The monster moves gently, and voting isn't affected |
| TC10 | Reveal where damage is at least the monster's health | The unicorns attack, the monster flinches, plays the defeat animation, then disappears |
| TC11 | Reveal where damage is more than 0 but less than the monster's health | The monster flinches, then plays the "still standing" animation and stays; the unicorns only play the hit animation if it is the boss |
| TC12 | Reveal with 0 damage (every vote far off) | **Needs decision:** flinch or no flinch? The "still standing" animation still plays |
| TC13 | A regular monster survives a round | It plays the "still standing" animation and stays, and team health is unchanged |
| TC14 | Three tabs, one defeat round and one surviving round | Every tab plays the same animations. **Needs decision:** how close in time counts as the same moment? |
| TC15 | Join late, or refresh, in the middle of an animation | The tab shows the settled state with no half-played animation or stuck classes |
| TC16 | The host presses "Next monster" during an animation | The animation ends cleanly and the next monster appears fresh |
| TC17 | Auto-reveal and "Reveal now" fire together | The animations play once |
| TC18 | 10 players, then 50 players | The animations stay smooth with no dropped frames |
| TC19 | Switch to another tab during the reveal, then come back | The state is correct, with no stuck monster |

### Reduced motion (AC12)
| # | Test | Expected |
|---|---|---|
| TC20 | Reduce motion on: idle, flinch, defeat, still standing, attack and hit | No movement, and the outcome is still obvious (for example "Defeated" or "Still standing" text) |
| TC21 | One tab with reduce motion, another without | Each follows its own setting, and both show the same outcome |

### Layout and regression
| # | Test | Expected |
|---|---|---|
| TC22 | Phone and desktop | Monsters scale, and nothing overlaps the rule card or the voting cards |
| TC23 | Play rounds with the same votes before and after the redesign | Damage, outcome, health and the game-state code are identical |
| TC24 | Before the reveal, inspect the page and WebSocket frames | The correct answer isn't shown or sent early |
| TC25 | During an animation | The "Next monster" and vote controls are never blocked by an overlay |

### Decisions needed
1. **Boss:** include it here, or only after #10? (TC02)
2. **Flinch rules:** flinch when damage is greater than 0 but below the health, and when damage is 0? (TC11, TC12)
3. **"Same moment":** what tolerance, for example within 1 second? (TC14)
4. **Trait size:** what is the smallest size at which a trait must stay recognisable? (TC07)

## Dependencies
- Blocked by #9

