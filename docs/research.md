# Research notes

Facts checked on 30 November 2026.

## Perft reference values

Perft counts the leaf nodes of the legal move tree to a given depth. These values come from the Chess Programming Wiki's "Perft Results" page.

| Position (FEN) | d1 | d2 | d3 | d4 | d5 | d6 |
| --- | --- | --- | --- | --- | --- | --- |
| Initial: `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1` | 20 | 400 | 8,902 | 197,281 | 4,865,609 | 119,060,324 |
| 2 (Kiwipete): `r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq -` | 48 | 2,039 | 97,862 | 4,085,603 | 193,690,690 | 8,031,647,685 |
| 3: `8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - - 0 1` | 14 | 191 | 2,812 | 43,238 | 674,624 | 11,030,083 |
| 4: `r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq - 0 1` | 6 | 264 | 9,467 | 422,333 | 15,833,292 | 706,045,033 |
| 5: `rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ - 1 8` | 44 | 1,486 | 62,379 | 2,103,487 | 89,941,194 | — |
| 6: `r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - - 0 10` | 46 | 2,079 | 89,890 | 3,894,594 | 164,075,551 | 6,923,051,137 |

- Kiwipete perft(7) = 374,190,009,323, computed independently by several programmers on TalkChess.
- Programmers have reported disagreements with the wiki in sub-counts (such as checks and mates). The node totals above are the reference; sub-counts are not used as gates.

Sources: Chess Programming Wiki, "Perft Results"; TalkChess threads "The Grand Chess Tree", "Perft statistics - chessprogrammingwiki", "Are the perft results wrong on the CPW?".

## Testing strength

- Engines are tested by playing the new version against the old one. The engine must play complete games without crashes or illegal moves.
- UCI is the standard protocol between engines and GUIs. A testing subset needs at least `uci`, `isready`, `ucinewgame`, `position startpos`, `position fen`, `go wtime btime winc binc`, `stop` and `quit`.
- A sequential probability ratio test (SPRT) decides between two Elo hypotheses (elo0 and elo1). Bounds with elo0 + elo1 < 0 are "non-regression" tests for changes that should not lose strength. Common non-regression bounds are [-10, 0] for engines under about 2500 Elo and [-5, 0] for stronger ones.
- fastchess and cutechess-cli run SPRT matches from the command line; fastchess also checks UCI compliance. OpenBench is a distributed framework for the same tests. Stockfish's Fishtest uses a pentanomial model and normalised Elo for its bounds.
- On the offline desktop these tools are not available unless supplied, so Xeque includes its own runner.

Sources: Danny Hammer, "Proper Engine Testing" guide (SPRT and UCI chapters); github.com/Disservin/fastchess; Chess Programming Wiki, "Engine Testing"; Stockfish documentation, "Fishtest Mathematics"; OpenBench wiki, "SPRT and Fixed-Game Workloads".
