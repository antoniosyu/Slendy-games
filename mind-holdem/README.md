# Mind Hold'em

Memory poker for 2 to 8 players. Working title.

1. Everyone sees the same 4×4 grid of 16 cards for 20 seconds.
2. The cards flip face down (labelled A to P) and three house cards are dealt face up from the rest of the deck.
3. Each player secretly picks two grid positions from memory. Their hand is those two cards plus the three house cards.
4. Best five-card poker hand wins the round.

## Formats

- **Heads-up** (2 players): first to 5 round wins by default. A tied hand is replayed with a fresh grid.
- **Free for all** (3 to 8 players): the best hand scores a point, first to 5 points by default. If hands tie for best, every tied player scores. If players are level at the top once the target is reached, play goes on until one leads.

## Modes

- **Solo**: against 1 to 7 bots. A bot remembers each card with some chance (Easy 30%, Normal 50%, Hard 75%), plays the best pair it remembers, and sometimes slips to a neighbouring position. 1 bot is heads-up, 2+ is free for all.
- **Same screen**: 2 to 8 players on one device. Everyone memorises together, then picks one at a time behind a hand-off screen; the picking order rotates every round.
- **Online**: the host shares a room code or invite link with up to 7 friends.

## Defaults (changeable in the lobby)

- Memorise 20 seconds (10 / 15 / 30). When every player taps "I've got it", the cards flip early.
- Deals lean slightly toward straights and flushes: a purely random deal makes one reachable about 16% of the time; Mind Hold'em reshuffles a quarter of deals looking for one, which lifts it to about 31%.
- Pick clock 30 seconds (15 / 45 / 60). Two cards chosen but not locked lock in at the buzzer; nothing chosen is a fold.

## Tech

Single `index.html`, no build step. Cards are drawn with inline SVG suits (black spades and clubs, red hearts and diamonds) so they look the same on every device. Online play uses PeerJS over the free public broker in a star: the host runs the rules and sends each guest a redacted view (no grid while picking, no house cards while memorising, nobody else's picks before the reveal). Guests carry a client id, so a reconnecting guest gets their seat back. Rooms auto-reconnect after backgrounding and the game is kept in sessionStorage so a reloaded tab resumes. `window.MH_PEER` overrides the Peer options (used for local testing).
