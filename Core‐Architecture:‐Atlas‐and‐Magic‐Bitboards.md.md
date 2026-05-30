# Core Architecture: Atlas and Magic Bitboards

In chess programming, the speed of the engine is heavily bound by how fast it can generate legal moves and evaluate attacks. To achieve maximum performance, our engine relies on massive precomputation and bitwise arithmetic. 

The `Atlas.h` and `MagicNumbers.h` files form the foundational "brain" of the engine, providing $O(1)$ (constant time) lookups for almost all move generation tasks.

---

## 1. The Bitboard Concept

### What is it?
A Bitboard is a 64-bit unsigned integer (`std::uint64_t`). Since a chessboard has exactly 64 squares, each bit (0 or 1) maps directly to a specific square on the board (from A1 to H8). 

### Why is it used?
Traditional array-based boards (like `int board[64]`) require loops to check squares. Bitboards allow us to query, move, and combine pieces using lightning-fast CPU bitwise operations (AND `&`, OR `|`, XOR `^`, and Bit Shifts `<<`, `>>`). For example, finding where two different attacks intersect takes just one CPU cycle using bitwise AND.

### How is it implemented here?
In `Atlas.h`, the core type is defined as:
```cpp
using Board = std::uint64_t;
using Square = unsigned short;
```
All attack masks, piece placements, and occupancy maps are strictly handled using these 64-bit integers. We utilize hardware-accelerated intrinsic functions (like `__popcnt64` or `__builtin_popcountll`) via `Math::count_bits()` to instantly count how many pieces are on a bitboard.

---

## 2. Leaper Attacks (Pawns, Knights, Kings)

### What is it?
Leaping pieces (Knights, Kings, and Pawns) have a fixed attack pattern that depends *only* on the square they are standing on. They cannot be blocked by other pieces.

### Why is it used?
Because their attacks are not hindered by blocking pieces, we can precalculate their entire attack pattern for all 64 squares before the game even starts.

### How is it implemented here?
Inside the `Atlas` constructor, we populate lookup tables (`pawn_attacks`, `knight_attacks`, `king_attacks`). 
We use bit shifts combined with file-masks (to prevent pieces from "wrapping around" the edges of the board). 

For example, a Knight moving 2 squares right and 1 square up is a bit shift of `+10`. To prevent a Knight on the H-file from wrapping around to the A-file, we bitwise AND the result with `not_ab_file`:
```cpp
knight_attacks[cell] |= ((1ULL << cell) << 10) & not_ab_file;
```
To get a Knight's attacks during a game, the engine simply does a constant-time array lookup: `atlas.get_knight_attacks(square)`.

---

## 3. Sliding Attacks and Magic Bitboards

### What is it?
Unlike leaping pieces, sliding pieces (Rooks, Bishops, and Queens) emit "rays" that *stop* when they hit another piece. Generating these rays on the fly using loops is far too slow. **Magic Bitboards** are a perfect hashing technique that translates the current board blockers into a unique index for a precomputed attack table.

### Why is it used?
To achieve $O(1)$ lookup times for sliding pieces. Without Magic Bitboards, the engine would have to loop outward from the piece in 4 to 8 directions until it hits an edge or another piece, wasting hundreds of CPU cycles per node.

### How is it implemented here?
This is where `MagicNumbers.h` and the `Atlas` arrays come into play. The process is split into two phases: Finding the Magic Numbers, and Using them.

#### Step 1: The Magic Formula
The attack of a sliding piece is determined by:
1. The square the piece is on.
2. The pieces blocking its path.

The formula to find the precomputed attack is:
```cpp
Square index = ((occupancy & occupancy_mask) * magic_number) >> shift;
return precomputed_attacks[index];
```

#### Step 2: The Mask and The Shift
We don't care about all 64 squares on the board—we only care about the squares on the specific rank/file/diagonal of our sliding piece. 
Furthermore, **we exclude the edges of the board** in our occupancy masks (notice the loops in `Atlas.h` use `< 7` and `> 0`). Why? Because a piece on the edge of the board stops our ray, but the edge *also* stops our ray. Whether the edge square is occupied or empty, our attack stops there regardless. This significantly reduces the number of possible blocker combinations.
The `shift` is simply `64 - bits_in_mask`.

#### Step 3: Finding the Magic Numbers (`find_magic` in `MagicNumbers.h`)
A "Magic Number" is a carefully chosen 64-bit integer that multiplies with the blocker bitboard to shift all relevant blocker bits into the upper bits of a 64-bit register, creating a perfect array index without collisions.
Since math is too complex to deduce these numbers analytically, we use a **brute-force trial and error algorithm** (`find_magic`):
1. We generate all possible blocker combinations for a square.
2. We calculate the *actual* attacks using a slow loop-based function (`slow_rook_attacks`).
3. We generate random 64-bit numbers (using fewer set bits by bitwise ANDing random numbers: `next_random(seed) & next_random(seed)`).
4. We test if this random number maps every blocker combination to a valid array index without conflicting with a different attack mask.
5. If it works, it's a Magic Number!

#### Step 4: The Compile-Time Atlas
Instead of searching for Magic Numbers every time the engine boots, we generated them once using `MagicNumberGenerator.cpp` and hardcoded them into `Atlas.h` as `static constexpr Board bishop_magic_numbers[64]` and `rook_magic_numbers[64]`.

During the `constexpr Atlas()` initialization, the engine populates the `bishop_attacks[64][512]` and `rook_attacks[64][4096]` tables. Since the constructor is `constexpr`, modern C++ compilers (like GCC or Clang) will compute the entire table during the compilation phase. **The runtime initialization cost is zero.**

To query a Queen's attack during the search, the engine simply combines the Rook and Bishop lookups:
```cpp
inline Board get_queen_attacks(const Square cell, const Board occupancy) const noexcept {
    return get_rook_attacks(cell, occupancy) | get_bishop_attacks(cell, occupancy);
}
```

---

## 4. Zobrist Hashing

### What is it?
Zobrist Hashing is a technique used to convert an entire chess board state into a single, nearly unique 64-bit integer.

### Why is it used?
1. **Transposition Tables:** Chess games often transpose (reach the exact same position via a different move order). The 64-bit hash is used as an index to cache evaluations and best moves, preventing the engine from recalculating positions it has already seen.
2. **Repetition Detection:** To claim a draw by threefold repetition, we simply check if the current 64-bit hash exists previously in the game history.

### How is it implemented here?
Inside `Atlas.h`, we generate pseudo-random 64-bit numbers for every possible state feature using a custom `Xorshift` PRNG (`Math::next_random`):
* `z_pieces[PIECE_NB][CELL_NB]`: 12 piece types $\times$ 64 squares.
* `z_side`: 1 number to toggle whose turn it is.
* `z_castling[32]`: 32 numbers for all combinations of castling rights.
* `z_ep[8]`: 8 numbers for the en passant file.

During the game (`Position::make_move`), we do not recalculate the hash from scratch. We incrementally update it using the bitwise XOR (`^`) operator. XOR has the mathematical property that applying it twice reverses the action. 
If a White Knight moves from G1 to F3, the engine does:
```cpp
hash ^= atlas.z_pieces[WHITE_KNIGHT][G1]; // Remove knight from G1
hash ^= atlas.z_pieces[WHITE_KNIGHT][F3]; // Place knight on F3
```
This incremental update happens in nanoseconds, keeping the search algorithm incredibly fast.