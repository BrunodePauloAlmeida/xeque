# Roadmap

## Where this is going

A strong, correct engine whose strength is measured, not guessed: every feature arrives with a perft check or a statistical match result.

## Constraints

- The workspace desktop has no internet. The match runner is part of the project, and test positions are supplied by the user.
- About 4 CPU cores: the match runner plays games in parallel, so test time is a real cost to plan for.
- No neural networks and no machine-learned tuning.

## Phases

### 1. Board and move generation
- [ ] Bitboards, magic bitboards for bishops and rooks, attack tables
- [ ] Legal move generation with pins and checks; castling, en passant, promotions
- [ ] FEN in and out; make and unmake; Zobrist keys updated incrementally
- [ ] Perft and divide; the six standard positions to depth 6

### 2. Chess960
- [ ] Castling rules for any rook and king start squares; X-FEN or Shredder-FEN input
- [ ] Chess960 perft suite

### 3. UCI and a first search
- [ ] UCI protocol: uci, isready, ucinewgame, position, go (time and depth), stop, quit, options
- [ ] Alpha-beta with material only: the baseline version every later version is measured against

### 4. Match runner and SPRT
- [ ] Runs games between two engine binaries on all cores from a fixed opening set
- [ ] Adjudication, PGN output, crash and time-loss detection
- [ ] SPRT with logistic Elo bounds and stop rules; result log in `docs/tests.md`

### 5. Search
- [ ] Iterative deepening, principal variation search, aspiration windows
- [ ] Transposition table; quiescence search; check extension
- [ ] Move ordering: hash move, captures by value, killers, history
- [ ] Null-move pruning, late move reductions, futility pruning (each with its own SPRT)
- [ ] Time management

### 6. Evaluation
- [ ] Tapered evaluation; piece-square tables; mobility
- [ ] Pawn structure with a pawn hash table; passed pawns; king safety
- [ ] Each term accepted by SPRT

### 7. Parallel search
- [ ] Lazy SMP with a shared transposition table
- [ ] Thread scaling measured by SPRT and by time to depth

## Done means

- Perft equals the published values for all six standard test positions up to depth 6 (Position 5 to depth 5), and for a Chess960 suite of at least 100 positions with published values.
- Single-thread perft speed of at least 50 million nodes per second on the workspace desktop.
- 10,000 self-play games with zero illegal moves, crashes or time losses.
- Each of at least 15 search and evaluation features passes SPRT [0, 10] at α = β = 0.05 against the version before it, and the log is in `docs/tests.md`.
- The final version beats the material-only baseline by at least 800 Elo, with a 95% error margin under 30 Elo.
- At least 280 of the 300 positions of a standard tactical suite are solved at 1 second per position.

## Open decisions

- Which opening set to use for testing, and its source.
- Time controls for SPRT (fast enough to run on 4 cores, slow enough to mean something).
- Whether to support endgame tablebases later, and which format.
- Unsafe code in move generation: allowed with tests, or not at all.

## Later

- Other variants (crazyhouse, three-check).
- A small web page to play against the engine.
