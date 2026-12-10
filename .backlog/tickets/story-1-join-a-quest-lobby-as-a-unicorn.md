# Join a quest lobby as a unicorn

Story: #8 (CLOSED) — https://github.com/AI-Assisted-Coding-Training/ai-assisted-training-gdansk-SuperTeam/issues/8

**As the** Planning Poker Player

**I want** to join a quest lobby from a shared link and appear as a randomly assigned unicorn with my name

**So that** my team can gather, see who is playing, and the host can start the quest together

## Acceptance Criteria
- AC01: A "Start a quest" button on the landing page created a new quest room and showed a link to share with the team
- AC02: Opening a shared quest link showed the quest instead of the landing page
- AC03: Opening the site without a quest link still showed the normal landing page
- AC04: The player was asked for their name before joining, and names longer than 20 characters were not accepted
- AC05: Each player appeared in the lobby as a unicorn with a randomly assigned colour and silly title next to their real name
- AC06: Every player in the room saw the same unicorn colour and title for each player
- AC07: Players appeared in the lobby as they joined and disappeared when they left
- AC08: The first player in the room was shown as the host
- AC09: Only the host saw a "Start quest" button, and it became available once at least 2 players were in the lobby
- AC10: When the host started the quest, every player in the lobby moved on from the lobby together
- AC11: A friendly unicorn-themed message with a "Try again" button was shown when the player could not join, for example because the room was full or the server was unavailable
- AC12: Animations were switched off for players who had asked their device to reduce motion

## Out of Scope
- Choosing your own unicorn colour or title
- Remembering the player's name between visits
- Fighting monsters (covered by the next Story)
- Classic Planning Poker mode

## Technical Notes
- Keep the whole app in the existing single HTML file; show the landing page when the link has no room code and the quest when it does
- Put the room code after a hash in the link so it works on GitHub Pages without server rewrites; generate codes that match the backend's room format
- Connect to the existing backend WebSocket exactly as documented in the API contract, with no backend changes
- Pack the unicorn colour and title into the display name as a short hidden code alongside the real name, keeping the total within the backend's 32-character limit, and decode it for display
- Use the backend's host information to decide who sees the Start quest button, treating the server as the source of truth
- Have the host's browser signal "quest started" to the other players using the existing vote and reveal messages, as the backend has no custom messages
- Map backend rejections (invalid name, full room) and dropped connections to the friendly error message

## Testing Notes
- Open the quest in three or more browser tabs or devices and check every player sees the same lobby, unicorns and host
- Check a name of 20 characters is accepted and 21 is rejected, including names with emoji and Polish characters
- Check the Start quest button is hidden for non-hosts, disabled with one player and enabled with two
- Close the host's tab and check another player becomes host
- Simulate the backend being unavailable and check the error message and Try again button work
- Turn on the device's reduce-motion setting and check animations stop
- Check the landing page still looks and behaves as before when no room code is in the link

## Test Cases

**Design risks:**
1. **Name length is measured differently by the browser and the server.** The backend allows 1–32 characters for the whole display name, which here is the real name plus the hidden unicorn code. An emoji counts as one character for the player but can take up 2 or more in the stored name. So a name of 20 emoji could break the 32-character limit. Count the real name in user-visible characters (graphemes), make the hidden code a fixed size, and check the final encoded name against the server's limit before connecting.
2. **A player's name could break the hidden code.** If a player types the separator character used by the hidden code, the decoder could misread their name. Pick a separator that players can't type (or strip it from names), and always decode from a fixed position.
3. **"Quest started" uses the host's vote and a reveal.** Because the backend has no custom messages, other players can only learn that the quest has started from a revealed vote. The next Story then needs a `reset` before anyone can vote. Every browser must keep the "quest started" state after that reset (see Story 10's design risk 1).

### Creating and opening a quest (AC01, AC02, AC03)
| # | Test | Expected |
|---|---|---|
| TC01 | On the landing page, press "Start a quest" | A new quest room opens and a share link (room code after `#`) is shown |
| TC02 | Press "Start a quest" several times in new tabs | Each room code is different and matches the backend format (`^[a-z0-9]{4,32}(-[a-z0-9]{4,32})*$`) |
| TC03 | Open the share link in a new tab | The quest name prompt shows instead of the landing page |
| TC04 | Open the site with no `#` code | The normal landing page shows, unchanged |
| TC05 | Open a link with a badly formed code (for example `#AB!`, or a code over 128 characters) | A friendly error with "Try again" (or the landing page). **Needs decision:** which one? |
| TC06 | Open the share link on GitHub Pages and refresh it | It loads with no 404 (the hash routing works without server rewrites) |
| TC07 | Copy the share link | The copied link is the full room URL. **Needs decision:** should there be a "Copy link" button? |

### Name entry (AC04)
| # | Test | Expected |
|---|---|---|
| TC08 | Enter a 20-character name | Accepted |
| TC09 | Enter a 21-character name | Rejected with a clear message, and the player doesn't join |
| TC10 | Enter 20 emoji, then 20 Polish characters (`ąćęłńóśźż`) | Both accepted, both display correctly, and the server accepts the encoded name (see design risk 1) |
| TC11 | Enter an empty name and a name of only spaces | Rejected, because the name is empty once spaces are trimmed |
| TC12 | Enter a name with spaces at the start and end | The spaces are trimmed, and the trimmed length is what's checked |
| TC13 | Enter `<img src=x onerror=alert(1)>` as a name | It shows as plain text, and no script runs |
| TC14 | Enter a name containing the hidden-code separator | The name displays correctly, and the colour and title decode correctly (see design risk 2) |
| TC15 | Two players join with the same name | Both appear separately, and each one's unicorn stays tied to their own player |

### Unicorns (AC05, AC06)
| # | Test | Expected |
|---|---|---|
| TC16 | 3 tabs join | Each player shows a unicorn with a random colour and silly title next to their real name |
| TC17 | Compare every player's unicorn across all 3 tabs | The colour, title and name match in every tab |
| TC18 | Join 10 players | **Needs decision:** can two players get the same colour, or the same title? |
| TC19 | Check WebSocket frames and the lobby | The hidden code is never shown on screen, only decoded into the colour and title |
| TC20 | Decode a name with a missing or broken hidden code (for example a client that isn't the quest app) | The real name shows with a default unicorn, not a blank or a crash |

### Lobby presence and host (AC07, AC08, AC09)
| # | Test | Expected |
|---|---|---|
| TC21 | Players join one at a time | Each new player appears in every tab as they join |
| TC22 | Close a player's tab | That player disappears from the lobby in every tab |
| TC23 | Check who is marked as host | The first player to join, matching `hostId` from the server |
| TC24 | Close the host's tab | The next oldest player becomes host in every tab, and now sees "Start quest" |
| TC25 | Refresh the host's tab | They rejoin as a new player at the back of the line and aren't host |
| TC26 | Check the non-host tabs | No "Start quest" button |
| TC27 | The host is alone in the lobby | "Start quest" is visible but disabled |
| TC28 | Exactly 2 players are in the lobby | "Start quest" becomes enabled |
| TC29 | 2 players, then 1 leaves | "Start quest" goes back to disabled |
| TC30 | Fill the room with 50 players | Everyone is listed, and the lobby stays readable on a phone and a laptop |

### Starting the quest (AC10)
| # | Test | Expected |
|---|---|---|
| TC31 | The host presses "Start quest" with 3 tabs | All tabs leave the lobby together |
| TC32 | The host double-clicks "Start quest" | The quest starts once, and any duplicate error is handled quietly |
| TC33 | A non-host forces a `reveal` from DevTools | The server returns `Only the host can reveal votes` and the lobby stays |
| TC34 | A new player joins just as the host presses "Start quest" | **Needs decision:** do they join the quest or wait for the next monster (Story 12)? |

### Errors (AC11)
| # | Test | Expected |
|---|---|---|
| TC35 | Join as the 51st player | `403` is shown as a friendly "room is full" unicorn message with "Try again" |
| TC36 | Block the backend URL, or stop the network, and join | A friendly unicorn message with "Try again" |
| TC37 | Press "Try again" once the backend is available again | The player joins normally |
| TC38 | Join while the backend is spinning up (the first request after it has been idle) | A loading state, then a successful join or the friendly error. Never a blank screen |
| TC39 | The server closes the connection with `1001` | A friendly message, then an automatic or "Try again" reconnect, joining as a new player |
| TC40 | A name the server rejects (`400`) | Shown as an invalid name message, not a general failure |

### Accessibility and layout (AC12)
| # | Test | Expected |
|---|---|---|
| TC41 | Turn on reduce motion and join the lobby | Unicorn and lobby animations are off, and everything is still visible |
| TC42 | Use only the keyboard for name entry, joining and "Start quest" | Every control can be reached, shows a visible focus ring and works with Enter or Space |
| TC43 | Use a screen reader on the lobby | Each player is read as name plus unicorn description, and the host is announced |
| TC44 | A phone with 10 players with 20-character names | No overlap or cut-off names |

### Decisions needed
1. **Bad room code:** show an error or go to the landing page? (TC05)
2. **Copy link:** should there be a "Copy link" button? (TC07)
3. **Repeated unicorns:** can colours or titles repeat in a room? (TC18)
4. **Joining at the start:** what happens to someone who joins while the quest is starting? (TC34)
