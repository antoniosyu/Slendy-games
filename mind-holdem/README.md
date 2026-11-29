# Mind Hold'em

Heads-up memory poker. Working title.

1. Both players see the same 4×4 grid of 16 cards, labelled A to P, for 20 seconds.
2. The cards flip face down and three house cards are dealt face up (from the rest of the deck).
3. Each player secretly picks two grid positions from memory. Their hand is those two cards plus the three house cards.
4. Best five-card poker hand wins the round. Equal hands split and nobody scores.
5. First to 5 round wins takes the match. A new grid is dealt every round.

## Modes

- **Solo**: play against a bot. It memorises imperfectly: each card is remembered with some chance (Easy 30%, Normal 50%, Hard 75%), it picks the best pair it remembers, and it sometimes slips to a neighbouring position. In testing it found the best possible hand about 6% / 24% / 57% of the time.
- **Same screen**, **Host online**, **Join online**: two players.

## Defaults (changeable in the lobby)

- Match: first to 5 (3 or 7)
- Memorise: 20 seconds (10 / 15 / 30), or both tap "I've got it" to flip early
- Pick clock: 30 seconds (15 / 45 / 60). Two cards chosen but not locked lock in automatically at the buzzer; nothing chosen means a fold.
- Same screen: memorise together, then pick one at a time with a hand-off screen. Who picks first alternates each round, and the second picker's clock starts when they tap.

## Tech

Single `index.html`, no build step. Online play uses PeerJS over the free public broker, the same way as Devil's Flow: the host is authoritative and runs the rules, the guest gets a redacted view (no grid while picking, no house cards while memorising, no opponent picks before the reveal). Rooms auto-reconnect after backgrounding and the match is kept in sessionStorage so a reloaded tab resumes. `window.MH_PEER` overrides the Peer options (used for local testing).
