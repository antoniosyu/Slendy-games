# Midnight Ball

A hidden-role party game for a group in the same place, split across two rooms. Every phone holds one secret role; the host's phone runs the clock. 4 to 30 players (6 or more is best).

## The night

1. Each player gets a secret role and a starting hall: **Ivy Hall** or **Raven Hall**. Go to that room.
2. **Team Dawn** protects **the Duchess**. **Team Dusk** serves **the Vampire**. When midnight strikes, if the Vampire is in the same hall as the Duchess, Dusk wins; otherwise Dawn wins.
3. While the hour's clock runs, talk to anyone in your hall. Words can lie. To prove something, show one person your phone: **Show my colour** (team only) or **Unmask** (whole role).
4. Each hall has a **keyholder**. Players back someone in their hall in the app; the most backing holds the key (ties keep the current one).
5. When the bell rings, each keyholder picks guests from their hall to send across. Keyholders can't send themselves. If a keyholder takes more than a minute, the game picks at random.
6. After the last hour's swap, the host strikes midnight and every role is revealed.

Default: 3 hours of 3, 2 and 1 minutes (quick and long paces, and 5 hours, in the lobby).

Guests swapped at each bell (3 hours / 5 hours): up to 10 players 1·1·1 / 1 each; 11 to 17 players 2·1·1 / 2·2·1·1·1; 18 or more 3·2·1 / 3·3·2·2·1. The lobby can also fix it at 1.

## Extra roles (lobby toggles)

- **The Seer** (Dawn) starts knowing the team colours of two other guests. **The Thrall** (Dusk) knows who the Vampire is. Both join from 7 players.
- **The Wanderer** (neutral) joins when the count is odd, and wins if they end the night in the other hall from where they started.

## Tech

Single `index.html`, no build step. PeerJS over the free public broker in a star: the host is authoritative, runs a pure reducer (`apply`) and the clock, and sends each guest a redacted view (only their own role, and only their own hall's pending picks while a keyholder chooses). Guests carry a client id in localStorage, so a reloaded or reopened page gets its seat back; a guest who lost it can retake a disconnected seat by joining with the same name. Rooms auto-reconnect after switching apps, and the host's night is kept in sessionStorage so a reloaded tab reopens the same room. The screen is kept awake during a night (Wake Lock), and phones buzz at the bell and when you're sent across. `window.MB_PEER` overrides the Peer options (used for local testing).

This is an original game. It borrows the general shape of two-room hidden-role party games, with its own theme, roles and rules.
