# Core Architecture: Universal Chess Interface (UCI) & Time Management

A chess engine is mathematically useless if it cannot communicate its findings. Modern chess engines do not have built-in graphical boards; they are "console applications" that act as servers. A GUI (like Lichess, CuteChess, or Arena) acts as the client. 

The `uci_main.cpp` file implements the **Universal Chess Interface (UCI)**, the global standard protocol for engine-GUI communication. It is responsible for text translation, asynchronous thread management, and time allocation.

---

## Part 1: The Protocol & Asynchronous I/O

### What is it?
The main loop of `uci_main.cpp` endlessly listens to standard input (`std::cin`) for commands from the GUI (e.g., `isready`, `position`, `go`, `stop`) and replies via standard output (`std::cout`).

### Why is it used?
Following the UCI standard allows our engine to be plugged into any modern chess software, participate in computer chess tournaments, and play against human players over the internet.

### How is it implemented?

#### 1. Unbuffered I/O
At the very beginning of `main()`, you will see:
```cpp
std::setbuf(stdin, NULL);
std::setbuf(stdout, NULL);
```
**Why?** Operating systems naturally "buffer" output to improve performance (waiting until a certain amount of data is gathered before sending it). In a rapid chess game, a 10-millisecond buffer delay can cause the GUI to think the engine crashed, or cause the engine to lose on time. Disabling the buffer ensures instantaneous, raw data transmission.

#### 2. Thread Separation
When the GUI sends the `go` command, the engine might need to search for 10 seconds. If we run `engine_search.get_best_move()` in the main thread, the engine will freeze. If the GUI sends a `stop` command (because the user aborted the game), the engine wouldn't read it until the 10 seconds were up.
**Solution:** The search is dispatched to a background worker thread (`search_thread = std::make_unique<std::thread>`). The main thread instantly goes back to listening to `std::cin`. If it reads `stop`, it sets `abort_search = true`, the background thread safely collapses the search tree, returns the best move found so far, and terminates.

---

## Part 2: The Translation Layer

### What is it?
The GUI sends and receives moves in standard Long Algebraic Notation (e.g., `"e2e4"`, `"e7e8q"`). The engine internalizes moves as highly optimized 16-bit integers. 

### Why is it used?
The search algorithm cannot waste CPU cycles parsing strings. Text must be parsed into 16-bit `Move` integers once at the root, so the engine can process millions of them per second during the search.

### How is it implemented?

#### 1. `parse_uci_move` (Input to Engine)
When the GUI says the opponent played `"e7e8q"` (Pawn to e8, promote to Queen):
1. The engine extracts the `from` square (e7) and `to` square (e8).
2. It calls `generate_all_moves()` on the current position.
3. It iterates through its own pseudo-legal move list.
4. If it finds a 16-bit move whose `from` and `to` bits match, **and** whose promotion flag matches the requested piece (`q`), it returns that 16-bit integer.
**Security benefit:** This implicitly validates the GUI's input. If the GUI sends an illegal move, it won't match any move in our generated list, and the engine safely rejects it by returning `0`.

#### 2. `format_uci_move` (Engine to Output)
When the search thread finishes, it takes the optimal 16-bit `best_move`. Using bitwise shifts (`move & 0x3F`, `(move >> 6) & 0x3F`), it extracts the coordinates, converts the integers back to ASCII characters (e.g., `(char)('a' + file)`), checks the 4-bit flag for promotions, and prints `bestmove e2e4` to `std::cout`.

---

## Part 3: Time Management (Clock Calculus)

### What is it?
When the GUI sends `go wtime 60000 btime 60000 winc 1000 binc 1000`, it is telling the engine: *"You have 60 seconds left, and you gain 1 second per move."* The engine must calculate exactly how many milliseconds it is allowed to spend on the current move.

### Why is it used?
Time allocation in chess is a complex risk-reward optimization problem. 
* **Spend too much time:** You play a brilliant move, but lose the game on time (Flagging).
* **Spend too little time:** You save time on the clock, but blunder the game away due to a shallow search depth.

### How is it implemented?

The `calculate_time()` function acts as the risk manager.
$$Time\_For\_Move = \left( \frac{Time\_Left}{Moves\_To\_Go} \right) + \frac{Increment}{2}$$

#### 1. The "Moves To Go" Heuristic
If the GUI specifies `movestogo` (e.g., in a 40-move time control), we divide the time evenly. If the game is Sudden Death (no moves to go), the engine mathematically assumes the game will last **40 more moves**. Statistically, an average chess game lasts around 40-50 moves. Dividing by 40 ensures a smooth time distribution without burning the clock early.

#### 2. Increment Smoothing
We add $\frac{Increment}{2}$ to the allocated time. 
* *Why not the full increment?* If we add the full 1 second increment to a move that took 0.1 seconds to search, we slowly accumulate too much unused time, causing erratic time spikes later. Half the increment provides a stable mathematical buffer.

#### 3. Safety Margins (Network Latency)
```cpp
if (time_for_move >= time_left) time_for_move = time_left - 500;
if (time_for_move < 50) time_for_move = 50;
```
If we have 2 seconds left, and the math says we should spend 2 seconds, we will lose on time because transferring the text `"bestmove..."` over the OS pipeline to the GUI takes 10-30 milliseconds. We subtract a **500 ms safety buffer** to guarantee we never flag. Conversely, a hard minimum of **50 ms** is enforced so the engine always completes at least a depth 1 or 2 search to avoid random, uncalculated blunders in extreme time scrambles.

---

## Part 4: Perft (Performance Test)

### What is it?
When the command `perft [depth]` is received, the engine completely bypasses the evaluation and search modules. It simply walks the game tree to the specified depth and counts the exact number of leaf nodes.

### Why is it used?
It is a **mathematical verification tool** for the Move Generator (`Position.h` and `Atlas.h`). 
Because the branching factor of chess is complex, the number of possible positions at depth 5 from the starting board is exactly `4,865,609`. 
If our `perft 5` outputs `4,865,608`, we know with absolute certainty that our move generator has a bug (e.g., missing a rare en passant edge case or illegal castling). 

### How is it implemented?
It uses a recursive Depth-First Search (DFS) strictly for node counting:
```cpp
uint64_t perft(Position& pos, int depth) {
    if (depth == 0) return 1ULL; // We reached a leaf node!
    // ... generate moves, make_move, recurse, unmake_move ...
}
```
This is computationally expensive $O(b^d)$, but because it skips the heavy `evaluate()` function, a highly optimized engine can process over 100 million `perft` nodes per second.