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

The adapted file is licensed under CC BY-SA 4.0. This license applies only to the data files in this repository, not to the ChessDissect app.
