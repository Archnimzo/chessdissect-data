# ChessDissect data

Data files distributed with the [ChessDissect](https://play.google.com/store/apps/details?id=com.archnimzo.chessdissect) Android app, published here so that anyone can get them under the terms of their license.

## model-games.json

Classical games of model players used by the SCAN trainer ("Consider it" module) in ChessDissect.

- **Source:** games from the official Lichess broadcasts (lichess.org), taken from the Lichess broadcast database: https://database.lichess.org/#broadcasts
- **License:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/ — the same license under which Lichess publishes the broadcast games. The full legal code is in [LICENSE](LICENSE).
- **Attribution:** Games from the official Lichess broadcasts (lichess.org), CC BY-SA 4.0. Each game in the file keeps its source URL (`url`, the Lichess `GameURL`).
- **Changes made:** the monthly broadcast dumps from 2024-01 to 2026-11 were filtered and converted to JSON. Only classical, finished, standard games of 12 model players are kept, with both players rated FIDE 2550 or higher and at least 30 plies; duplicates were removed. For each game only some headers (event, round, date, players, FIDE IDs, Elo ratings, result, source URL) and the moves in SAN are kept; Lichess comments, engine evaluations and clocks were removed. The file's `source` field lists the exact filter and the SHA256 of every monthly dump used.
- **How it was made:** with a script of the ChessDissect app that downloads the monthly dumps, checks their SHA256 against the list published by Lichess and applies the filter above. No game was written by hand.

Each version is attached to a release of this repository:

| Release | Games | SHA256 of model-games.json |
|---|---:|---|
| model-games-2026-12 | 1250 | `52b0b8da1451faed56a588f6835064fc1e56d641bc5964476f60232248a3f507` |

## eval-positions.json

Quiet chess positions used by the SCAN trainer ("Understand it" module) in ChessDissect, where the user judges who is better and by how much.

- **Source:** positions taken from the games in `model-games.json` (release model-games-2026-12 above), that is, from the official Lichess broadcasts (lichess.org).
- **License:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/, the same license as the games they come from. The full legal code is in [LICENSE](LICENSE).
- **Attribution:** Positions from the official Lichess broadcasts (lichess.org), evaluated with Stockfish, CC BY-SA 4.0. Each position keeps the source URL of its game (`game.url`).
- **Changes made:** positions were chosen from those games (after the opening book, after an exchange, every 10 moves of the middlegame and up to 3 in the endgame) and only quiet ones were kept: side to move not in check; the best move is not a capture (except a recapture completing an exchange), promotion or check; the best move is less than 12 win-probability points ahead of the second best; and the main line does not change material by 2 pawns or more in its first 4 plies. Each position was evaluated with Stockfish 19 (official build) at 30 million nodes, MultiPV 2, 14 threads, 1024 MB hash, cleared before each position, and stores its evaluation, level and an 8-ply main line. The file's `source` field lists the exact engine settings, filter, level thresholds and counts.
- **Contents:** 558 positions: 200 equal, 120 clear advantage and 80 decisive for White, 78 clear advantage and 80 decisive for Black.

| Release | Positions | SHA256 of eval-positions.json |
|---|---:|---|
| eval-positions-2026-12 | 558 | `fbe1ca7ccdb70e46845610bec063feed0df7cad163a9c778d2a80c6033ddc9e4` |

The adapted files are licensed under CC BY-SA 4.0. This license applies only to the data files in this repository, not to the ChessDissect app.
