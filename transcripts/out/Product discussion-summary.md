---
title: "Unicorn Planning Poker Quest"
date: 2026-12-09T12:50:55Z
speakers: [Adam Denby, Piotr Michalak, Beata Flejszar]
---

# Unicorn Planning Poker Quest

## Vision

A unicorn-themed Planning Poker that stands out from the "thousands of planning pokers" already out there by turning estimation into a game. Players are customisable unicorns who team up to defeat monsters by estimating their complexity. Points and levels reward accurate estimates. A plain "classic" Planning Poker mode would be built from the same cards and assets.

## Users and personas

- Agile teams who run estimation sessions and want them to be more engaging.
- Players who come back across sessions and want to build up a persistent character.

## Goals and desired outcomes

- Make the product clearly different from existing Planning Poker tools.
- Give players a reason to estimate accurately, not just to agree with each other.
- Show visible progress as fast as possible.

## Proposed scope

- **Unicorn theme throughout:** every participant appears as a unicorn. Unicorns can be customised (e.g. black, yellow or pink) and each one has its own playful name.
- **Two modes:**
  - **Classic mode:** standard Planning Poker. One person hosts, everyone puts a card down, and the host reveals.
  - **Quest / story mode ("Planning Poker Quest"):** a multiplayer, turn-based game in which a monster appears, every player picks a card, and the cards are revealed together.
- **Quest mode is multiplayer only.** No solo mode is planned.
- **Good unicorns vs bad monsters:** the unicorns are the heroes and the monsters are other creatures such as gnomes or ogres. Unicorns are not the enemies.
- **Damage model (proposed, "keep it simple"):**
  - Base damage = the sum of the players' levels (e.g. levels 3 + 4 + 2 = 9).
  - Each player's distance from the average vote is subtracted from the base damage, so a closer consensus deals more damage.
  - Each monster has a hidden "correct" estimate (e.g. 5). Overestimating it (e.g. voting 13) should cost points or deal less damage; one suggestion was that the monster damages the team instead.
  - Monster difficulty is adjusted to the team's average level so that every monster can still be beaten.
- **Progression:**
  - Players earn points for estimating accurately (close to the final outcome).
  - Points raise your level, and each level needs more points than the last.
  - Levels carry over between sessions through a player profile. A profile may hold several characters that you can switch between and develop.
- **Level rewards (ideas):** bigger cards, shiny or more-starred cards from a certain level, different card backs or cosmetics, accessories bought with points, and a branching skill tree of abilities.

## Requirements and constraints

- **Fairness:** every piece of information needed to estimate a monster must be inside the game. Challenges must not require outside or specialist knowledge, and each must have exactly one correct answer.
- **Accuracy, not just agreement:** the mechanics must stop players from settling on one number and repeating it. Agreeing alone must not be enough to win.
- **Asset reuse:** classic mode should reuse the quest mode's cards and assets. The team expects to "spin out" classic mode quickly from whatever is built for quest mode.
- **Technology after features:** decide what to build first, then choose the technology to support it.

## Dependencies and assumptions

- Persistent profiles, characters and levels need storage. There is currently no database, so the storage approach is undecided.
- Quest mode assumes several players are in a session at the same time.

## Risks and open questions

- **What players judge (the key unsolved question):** what do players base a monster's complexity on? Options floated: a short riddle or sentence, a situation or story, or the monster's appearance (more dangerous-looking = more points). There was a concern that a riddle makes you judge its complexity rather than solve it.
- **Where the game fits:** should the product be a genuinely useful Planning Poker, a game, or both? The two-mode split was proposed but not formally confirmed.
- **MVP priority is unclear:**
  - Early on, the team said the MVP would ship with classic mode straight away.
  - Later, the focus moved to quest mode as "the main thing", with classic mode spun out of it.
- **Uneven levelling:** players in multiplayer level up at different rates. How does that affect balance beyond scaling monsters to the average level?
- **When levels apply:** should levelling up happen during a session, or only after it ends?
- **Exact formulas:** points and damage calculations are not finalised, including whether wrong estimates damage the team.
- **Monster visuals:** how monsters are shown in the UI has not been decided.
- **Transcript quality:** one shared microphone meant most speech was attributed to a single speaker, so individual attributions are unreliable. The recording ends at about 20 minutes as the call wrapped up.
