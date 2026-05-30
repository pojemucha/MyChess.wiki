# Core Architecture: Position, Evaluation, and Search

The `Position.h` file represents the heart and brain of the chess engine. It is responsible for three monumental tasks:
1. **State Management**: Keeping track of where pieces are and how they move.
2. **Static Evaluation**: Guessing who is winning in a specific position without looking ahead.
3. **Search & Pruning**: Navigating the game tree of millions of future possibilities to find the mathematically optimal move.

Below is a deep dive into the technologies and algorithms implemented in this file, the statistical mathematics behind why they work, and their inherent flaws.

---

## Part 1: State Management & Move Execution

### 1. Hybrid Bitboard/Mailbox Representation
**What is it?** 
The engine uses both Bitboards (`Board boards[PIECE_NB]`) and a Mailbox array (`Piece piece_on_square[CELL_NB]`) simultaneously to track the board state.

**Why is it used?** 
Bitboards are incredibly fast for asking *"Where are all the White Knights?"* or *"What squares are attacked?"*. However, they are slow at answering *"What piece is standing on E4?"* (you would have to check up to 12 different bitboards). The Mailbox array answers this in $O(1)$ time. 

**How is it implemented?** 
Whenever a piece is moved in `make_move()`, both the bitboards and the `piece_on_square` array are updated. 

**Drawbacks:** Maintaining two board representations uses slightly more memory and adds a few extra CPU instructions during `make_move`, but the speedup in move generation and evaluation heavily outweighs this cost.

### 2. Incremental State Updates & The Undo Stack
**What is it?** 
Instead of copying the entire board state to evaluate the next move, the engine applies the move, evaluates, and then *reverses* the move using `unmake_move()`.

**Why is it used?** 
Copying a board takes hundreds of operations. Applying a differential update (adding/removing specific pieces) takes only a few. 

**How is it implemented?** 
Irreversible information (castling rights, en passant squares, captured pieces, and the halfmove clock) is pushed onto a stack called `UndoInfo undo_history`. For metrics like material score (`mg_score`, `eg_score`) and the Zobrist Hash (`internal_hash`), we use basic arithmetic ($+$ and $-$) and bitwise XOR ($\oplus$) to incrementally update the values.

**Math/Stat Perspective:** Operations like XOR are their own inverse ($A \oplus B \oplus B = A$). Statistically, moving down a game tree involves changing less than 3% of the board's data per ply. Incremental updates mathematically isolate and process only that 3%.

---

## Part 2: The Evaluation Function

### 1. Tapered Evaluation (Game Phases)
**What is it?** 
The engine blends two different evaluations (Midgame and Endgame) based on the amount of material left on the board.

**Why is it used?** 
The value of pieces and squares changes drastically as the game progresses. A King in the midgame must hide in the corner (negative score for center squares). A King in the endgame must aggressively control the center (positive score for center squares). 

**How is it implemented?** 
A `current_phase` variable tracks material (0 = pure endgame, 24 = full midgame). The final score is a linear interpolation:
$$Score = \frac{(Midgame \times Phase) + (Endgame \times (24 - Phase))}{24}$$

**Math/Stat Perspective:** Piece values are not discrete integers; they are continuous variables dependent on the game state. Tapered evaluation prevents "evaluation discontinuities"—sudden, massive jumps in the evaluation score when a piece is traded, which would cause the search tree to behave erratically.
**Drawbacks:** Linear interpolation assumes the transition between midgame and endgame is smooth and proportional strictly to material. In reality, a locked pawn structure can create "endgame-like" conditions even with all pieces on the board.

### 2. Static Exchange Evaluation (SEE)
**What is it?** 
`see_capture(Move move)` simulates a sequence of captures on a single square to determine if a capture wins or loses material.

**Why is it used?** 
To prune bad captures quickly. If evaluating a move reveals it loses a Queen for a Pawn, the engine shouldn't waste time searching it.

**How is it implemented?** 
It iteratively finds the least valuable attacker for alternating colors, playing out the captures on a single square, and returns the expected material gain.

**Math/Stat Perspective:** It is a greedy algorithm calculating the Expected Value ($EV$) of an exchange. 
**Drawbacks:** SEE is perfectly static. It does not understand pins, overloaded defenders, or discovered attacks. It assumes every piece *can* and *will* recapture, which occasionally leads to pruning a brilliant tactical sacrifice.

---

## Part 3: Search Architecture

### 1. Alpha-Beta Pruning & Principal Variation Search (PVS)
**What is it?** 
A Minimax search algorithm optimized by tracking the minimum guaranteed score (`alpha`) and the maximum possible score (`beta`). PVS extends this by assuming the *first* move searched is the absolute best, searching subsequent moves with a "zero-window" ($\alpha$ and $\alpha + 1$) to merely prove they are worse.

**Why is it used?** 
Standard Minimax searches $O(b^d)$ nodes ($b$ = branching factor, $d$ = depth). Alpha-Beta reduces this to roughly $O(b^{d/2})$. PVS squeezes this even further by forcing faster cutoffs.

**How is it implemented?** 
In `search()`, the first legal move is searched with the full window `[-beta, -alpha]`. Every subsequent move is searched with a null window `[-alpha - 1, -alpha]`. If a move surprisingly beats alpha, it is re-searched with the full window.

**Math/Stat Perspective:** PVS works on the statistical premise that our Move Ordering (see Part 4) is highly accurate. If we can correctly guess the best move >80% of the time, the cheap zero-window searches will almost always fail low, proving our first choice was right. 
**Drawbacks:** If move ordering is poor, the zero-window search will fail high, forcing a costly re-search. In positions with many equally good moves, PVS can actually be slower than pure Alpha-Beta.

### 2. Transposition Table (TT)
**What is it?** 
A giant hash map `std::vector<TTEntry> transposition_table` that caches the results of previously searched positions.

**Why is it used?** 
Chess is a graph, not a tree. Different move orders can reach the exact same position (a transposition). Caching prevents the engine from recalculating identical positions.

**How is it implemented?** 
We use the Zobrist Hash (`internal_hash`) as the key. We store the best move, the depth searched, and the exact evaluation (or the bound if it was a cutoff).

**Math/Stat Perspective (The Birthday Paradox):** We use a 64-bit hash for $10^{43}$ possible chess positions. By the Birthday Paradox, hash collisions (two different positions generating the same hash) *will* happen. However, because we mask the hash to the TT size (e.g., $2^{22}$ entries) and double-check `transposition_table[index].key == hash`, the probability of a catastrophic collision causing a blunder is statistically negligible (less than $10^{-9}$ per search).

---

## Part 4: Move Ordering Heuristics

To maximize Alpha-Beta cutoffs, the engine assigns an integer score to every generated move via `score_moves()`. Instead of doing a costly `std::sort` on the entire move list, the engine uses `pick_move()`, which implements a **Lazy Selection Sort**. It only extracts the absolute best move on demand. If a beta-cutoff occurs on move 1, the engine saves the CPU time it would have spent sorting the remaining 30 moves.

Here is the exact hierarchy of how moves are ordered, from highest priority to lowest:

### 1. The Hash Move (Transposition Table)
* **What is it?** The move retrieved from the Transposition Table (TT), which was proven to be the best move during a previous, shallower search of this exact position.
* **Score:** `5,000,000` (Absolute highest priority).
* **Why it works:** In Iterative Deepening, the engine searches depth 1, then depth 2, etc. The best move at depth 5 is statistically $>85\%$ likely to still be the best move at depth 6. Searching it first yields an immediate beta-cutoff in the vast majority of nodes.

### 2. Winning & Equal Captures (SEE)
* **What is it?** Captures are evaluated using Static Exchange Evaluation (`see_capture()`). Winning or equal captures (where the engine gains material or breaks even) are prioritized.
* **Score:** `1,000,000 + (SEE * 10)`.
* **Mathematical Perspective:** The base score guarantees they are searched right after the TT move. The `SEE * 10` factor implicitly implements **MVV/LVA** (Most Valuable Victim / Least Valuable Attacker). $P \times Q$ (Pawn takes Queen) yields a massive SEE score, pushing it to the very top.

### 3. Killer Moves (Sibling Heuristic)
* **What is it?** Two slots per search depth (`killer_moves[ply][2]`) store quiet (non-capturing) moves that successfully caused a beta-cutoff in a different branch of the game tree *at the exact same depth*.
* **Score:** `900,000` (Slot 1) and `800,000` (Slot 2).
* **Statistical Perspective:** If moving `Nf5` is a deadly threat that refuted the opponent's strategy in Variation A, it is highly probable that `Nf5` will also refute the opponent's strategy in Variation B, because the structural conditions of the board are almost identical at the same search ply.

### 4. Losing Captures
* **What is it?** Captures that SEE determines will lose material (e.g., $Q \times P$ protected by a Pawn).
* **Score:** `750,000 + SEE_Value`. 
* **Why it works:** Even though they appear to lose material, they are still tactical moves that alter the board state drastically. They are searched before normal quiet moves just in case the "loss" is actually a brilliant tactical sacrifice that SEE failed to understand.

### 5. The History Heuristic (Global Quiet Stats)
* **What is it?** A 3D array `history[color][from][to]` tracking how often a specific quiet move causes a cutoff across the *entire* search tree.
* **Score:** The raw integer from the history table (bounded between `-700,000` and `+700,000`).
* **Implementation & "Gravity":** When a quiet move causes a cutoff, its score is increased by a bonus proportional to $depth^2$. Simultaneously, all other quiet moves searched in that node are heavily penalized. To prevent integer overflow and keep the data relevant to the current branch, we apply **Gravity** (a decay mechanism):
  $$History \mathrel{+}= Bonus - \left( History \times \frac{|Bonus|}{16384} \right)$$
* **Statistical Perspective:** This is a localized Reinforcement Learning mechanism. Moves that consistently prove useful globally bubble up to the top of the ordering list, ensuring the engine "learns" what positional maneuvers are effective in the current game phase.

---

## Part 5: Pruning, Reductions, and Extensions

If move ordering is the shield, pruning is the sword. The engine uses highly aggressive heuristics to trim the search tree. 

### A. Pre-Move Pruning (Skipping the Node Entirely)
These techniques attempt to return an evaluation before even generating the move list.

#### 1. Mate Distance Pruning
* **Implementation:** If we have already found a mate-in-3 elsewhere, and we are currently at `ply = 4`, we stop searching. Mathematically, we constrain the $\alpha$ and $\beta$ bounds against `VALUE_MATE - ply`.
* **Purpose:** Prevents the engine from wasting millions of nodes trying to find a mate-in-5 when it already knows a mate-in-3 is guaranteed.

#### 2. Reverse Futility Pruning (Static NMP)
* **Implementation:** `depth <= 5`. If the static evaluation is so vastly superior to $\beta$ (`eval - 100 * depth >= beta`), we return the static evaluation immediately.
* **Statistical Perspective:** If we are up a full Queen (+900) and the opponent needs us to fall below +100 ($\beta$), it is statistically impossible for the opponent to inflict 800 points of damage in just 5 plies without us making a catastrophic blunder.
* **Flaws:** Can fail in extreme tactical positions involving heavy sacrifices. Disabled if the King is in check.

#### 3. Razoring
* **Implementation:** `depth <= 2`. If `static_eval + 300 + 100 * depth <= alpha`, the position is so terrible that we immediately drop into Quiescence Search.
* **Why it works:** If we are completely losing, we assume no quiet move can save us. We only check tactical captures (via QS) to see if there is a miracle tactical escape.

#### 4. Null Move Pruning (NMP)
* **Implementation:** `depth >= 3`. We skip our turn (`make_null_move()`). If the opponent still cannot beat $\beta$ even after getting two turns in a row, we prune the branch. Search is reduced by $R = 2 + depth / 4$.
* **Flaws:** Fails critically in **Zugzwang** positions where passing the turn is actually the best move. It is explicitly disabled in late endgames (`phase < 3`).

### B. Move-Loop Pruning (Skipping Specific Moves)
These techniques occur inside the `for` loop, dynamically skipping specific moves based on parameters.

#### 1. SEE Pruning (Main Search)
* **Implementation:** `depth <= 3`. If a capture loses more material than `-200 * depth`, it is skipped using `continue`.
* **Why it works:** At shallow depths, the engine doesn't have enough plies to recover from a massive material deficit.

#### 2. Futility Pruning (Quiet Moves)
* **Implementation:** `depth <= 3`. If `static_eval + 150 * depth <= alpha`, all non-tactical moves are pruned.
* **Why it works:** If we are down by a Knight (-300), a quiet maneuver (like moving a King one square) is mathematically incapable of recovering 300 points of value.

#### 3. History Pruning
* **Implementation:** `depth <= 3`. If a quiet move has a global History score less than `-4000 * depth`, it is skipped.
* **Why it works:** The engine has already proven millions of times elsewhere in the tree that this specific quiet move is garbage. We trust the statistics and ignore it here.

#### 4. Late Move Pruning (LMP)
* **Implementation:** `depth <= 4`. If we have already searched a certain number of legal moves (`> 3 + 2 * depth^2`), we prune all remaining quiet moves.
* **Why it works:** If the first 10 moves failed to improve the position, the 11th quiet move is statistically virtually guaranteed to also fail.

### C. Search Depth Alterations (Reductions & Extensions)
Instead of hard-pruning, we can dynamically change how deep we look.

#### 1. Internal Iterative Deepening (IID)
* **Implementation:** If `depth >= 5` and there is no TT move, we launch a rapid, shallow search (`depth - 2`) just to find a good move, which we then use as the TT move for the real search.
* **Purpose:** Ensures the expensive deep search has optimal move ordering, even in unseen positions.

#### 2. Late Move Reductions (LMR)
* **Implementation:** Moves deep in the list (e.g., move #5 or later) at `depth >= 3` are searched at a reduced depth. The base reduction is pulled from a precomputed logarithmic table:
  $$LMR\_Table[d][m] = 1 + \frac{\ln(depth) \times \ln(move\_index)}{2}$$
  The reduction is dynamically modified:
  * $-1$ if the move has a great History score.
  * $+1$ if the move has a terrible History score.
  * $-1$ if we are in a Principal Variation (PV) node.
* **Why it works:** Zipf's Law dictates that the probability of finding the absolute best move deep in a sorted list is exponentially small. We search them shallowly; if they surprisingly return a high score, we re-search them at full depth.

#### 3. Search Extensions (Check & Singular)
* **Implementation (Check/Gives Check):** If we are currently in check, or if the move we are evaluating *gives* check, we extend the depth by $+1$ (up to a limit of 8 extensions per branch). This prevents the engine from blundering forced mating sequences due to the depth horizon.
* **Implementation (Singular Extensions):** If the TT move is drastically better than all other moves (`score > singular_beta`), we reduce the depth by half, *exclude* the TT move, and search again. If no other move can match the score, it means the TT move is a **forced, unique response**. We extend the depth of the TT move by $+1$ to heavily analyze this critical path.

### D. Quiescence Search (QS) & Delta Pruning
When `depth` hits 0, static evaluation is dangerously inaccurate due to unresolved captures (e.g., we just captured a Queen, but the opponent is about to recapture).

* **Quiescence Search:** Continues the search recursively, but *only* generates and evaluates captures (and check evasions).
* **Delta Pruning:** Inside QS, if `static_eval + Piece_Value + 200 < alpha`, the capture is skipped. 
  * *Statistical Perspective:* If we are losing by a Rook (-500) and we evaluate capturing a Pawn (+100), even with a generous 200-point positional buffer, we are still losing by -200. The capture cannot salvage the branch, so evaluating the subsequent QS tree is mathematically pointless.