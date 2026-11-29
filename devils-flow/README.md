# Devil's Flow

A heads-up Flow-style logic duel inspired by a game from *The Devil's Plan 3*.

- **Same screen**: two players on one device.
- **Online**: one player hosts and shares a 5-letter room code or an invite link; the other joins.
  Play is peer-to-peer over WebRTC using the free public PeerJS broker, so there is no server to run or pay for.

## Rules
1. Player 1 opens with one lettered dot. After that, each turn places two dots, each either completing an open pair or starting a new letter.
2. On your turn you may instead call the board **unsolvable**.
3. The player who placed last must then add the partner for every open letter and connect every pair with pipes:
   orthogonal moves only, no crossing or sharing cells, no passing holes or walls, and each pipe covers at least 6 cells including both dots.
   The board doesn't have to be filled.
4. Locked-in dots are final. During a proof the prover may take back partners they placed, until they submit.
5. Each placing turn has a 2-minute clock. Miss it and you lose the round.
6. Valid proof: the prover wins the round. Failure, timeout or giving up: the caller wins.
7. First to 3 (best of five). Every board is dealt at random. After each round the loser sees the next board and has 5 minutes to choose first or second, otherwise it is drawn at random.
8. Some boards start with house dots X and Y, placed at random. Either player may complete an open one.

## Deploy (free) on Vercel
It is a static site: just `index.html` + `vercel.json`, no build step.

- Upload these files to a new GitHub repo, then on vercel.com choose **Add New → Project**, import the repo, leave every setting at default and click **Deploy**.
- Or from this folder: `npx vercel` (then `npx vercel --prod`).

Online play needs both players on the hosted URL. A small number of strict networks (some corporate or campus Wi-Fi) block direct WebRTC connections; switching one player to mobile data usually fixes it.
