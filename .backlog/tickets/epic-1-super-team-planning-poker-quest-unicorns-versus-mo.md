# [Super Team] Planning Poker Quest: unicorns versus monsters

Epic: 1 (OPEN) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/7

**As the** Planning Poker Player

**I want** to team up with my colleagues as unicorns and defeat monsters by estimating them accurately

**So that** we practise estimation in a fun, cooperative game that rewards getting it right, not just agreeing

## Background
There are already many Planning Poker tools, so we want ours to stand out with a game first. Planning Poker Quest is a cooperative, multiplayer game for practising estimation. A team of unicorns faces a run of monsters ending in a boss. Each monster shows visible traits, and a rule card explains how those traits add up to its correct estimate. Everyone votes in secret, the cards are revealed together, and the closer the team's votes are to the correct answer, the more damage it deals.

- Quest is a game for practising estimation with made-up monsters. Estimating real backlog items is the job of a separate Classic mode, which will come later.
- Quest is built first, so this Epic includes rooms, joining and voting.
- The unicorns are the heroes; the monsters are creatures such as gnomes and ogres.
- Designed and balanced for teams of about 3 to 10 players.

## Materials
- Summary of the product discussion that defined this idea: <https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/pull/6>
- Backend contract the game must work within, unchanged: <https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/blob/main/docs/api-contract.md>

## Scope
- Players join from a shared room link, type their real name, and get a randomly picked unicorn colour and silly title
- Before joining, players can choose their own unicorn colour and title, and add an accessory from a small starter set
- A lobby shows everyone's unicorns, and the host starts the quest
- A run is a series of monsters (about five) ending in a boss
- The run plays like a dungeon crawl: each monster waits in its own room, rooms get darker deeper in, and the boss has its own lair
- Monsters and unicorns share one consistent, animated art style, and the battle screen works on laptops and phones
- Each monster shows visible traits; a rule card explains how traits add up to exactly one correct estimate
- Players vote secretly with Fibonacci cards 1, 2, 3, 5, 8, 13 and 21
- Cards are revealed automatically once everyone has voted, and the host can reveal manually if someone is not responding
- After each reveal, the correct answer is shown with a breakdown of how its traits added up
- Each monster stays until the team defeats it: damage carries over between rounds, regular monsters never hurt the team, and only the boss hits back for its remaining health each round it survives
- Team damage is the sum of the players' levels, reduced by how far each vote missed the correct answer
- The boss stays until it is defeated or the team falls, showing a new mix of traits every round
- The team shares one health bar that grows with the number of players; the team loses when it reaches zero
- Monster health grows with team size and the team's average level so every monster stays beatable
- Players earn points for accurate votes, and their levels go up during a run, with each level needing more points than the last
- The run ends with a celebration screen for a win or a defeat screen for a loss, both with a scoreboard of points and levels and a Play again option
- Players who join late or refresh catch up at the next reveal; levels are lost on refresh
- If the host leaves, the next host carries the run on from the last reveal
- Exact numbers (points, level thresholds, health values, number of monsters) are tuned through playtesting

## Out of Scope
- Classic Planning Poker mode for estimating real backlog items (separate, later Epic)
- Solo or single-player play
- Profiles, levels or characters that carry over between sessions or survive a browser refresh
- Changing your unicorn's colour, title or accessory after joining
- Cosmetic rewards earned through play, such as shiny cards, card backs or unlockable accessories
- Skill trees and special abilities
- Any change to the backend

## Dependencies
- The existing Planning Poker backend, used exactly as it is today
- Monster artwork and trait designs, which have not been created yet

