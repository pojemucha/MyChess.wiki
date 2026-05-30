# Core Architecture: Evaluation Weights and Machine Learning

In the early days of computer chess, developers manually guessed the value of a Knight (e.g., 300 centipawns) and blindly tweaked Piece-Square Tables (PSTs) based on intuition. Modern chess engines rely on **Data Science and Machine Learning**. 

The files `EvalWeights.h`, `WeightsIO.h`, and `Tuner.h` form a closed-loop system that allows the engine to autonomously "learn" the optimal positional values by analyzing millions of historical chess positions using calculus and statistical regression.

---

## Part 1: The Static Parameters (`EvalWeights.h`)

### What is it?
This file contains the raw, tunable data structures that define the engine's understanding of material and positional chess. It includes:
1. **Piece Values:** The raw material value of Pawns, Knights, Bishops, Rooks, and Queens.
2. **Piece-Square Tables (PSTs):** 8x8 grids mapping the positional value of a piece depending on the square it occupies.
3. **Phase Separation:** Separate PSTs for the **Midgame** and **Endgame**, allowing the engine to value a centralized King negatively in the midgame but highly positively in the endgame.

### Why is it used?
While the engine can calculate dynamic tactics via Alpha-Beta search, it needs a static baseline to evaluate the resulting leaf nodes. PSTs provide a highly computationally efficient way to understand pawn structure, center control, and piece activity in $O(1)$ time.

### How is it implemented?
The engine stores these parameters internally as double-precision floating-point numbers (`double weight[12]`, `double PST_Midgame[12][64]`). 
However, doing floating-point math during the actual Alpha-Beta search is too slow. Therefore, a synchronizer function `sync_weights()` converts the floats into integer arrays (`int_weight`, `int_PST_Midgame`). 
* **Symmetry:** Only the parameters for White are explicitly trained. The parameters for Black are programmatically mirrored (e.g., Black's E8 is White's E1) and their values are inverted (since a positive score means White is winning).

---

## Part 2: Texel's Tuning Method (`Tuner.h`)

### What is it?
`Tuner.h` implements **Texel's Tuning Method**, a variant of Batch Gradient Descent (BGD). It optimizes the engine's internal weights (768+ parameters) to minimize the difference between the engine's evaluation of a position and the actual outcome of the game played from that position.

### Why is it used?
It is humanly impossible to manually balance hundreds of interrelated parameters. If you increase the value of a Knight on F3, it mathematically shifts the relative value of every other piece. By feeding the engine millions of positions (FENs) and their known results (1.0 for White win, 0.5 for Draw, 0.0 for Black win), the Tuner mathematically finds the absolute global optimum for all weights simultaneously.

### The Mathematics & Statistical Implementation

#### 1. The Sigmoid Function (Mapping Score to Probability)
The engine outputs scores in "centipawns" (e.g., +150 means White is up 1.5 pawns). But game outcomes are probabilities [0, 1]. We bridge this gap using the Logistic Sigmoid Function:
$$P(eval) = \frac{1}{1 + 10^{\frac{-K \times eval}{400}}}$$
* **$P$** = The predicted probability that White wins.
* **$eval$** = The engine's current static evaluation.
* **$K$** = A scaling constant.

**Optimization of $K$:** Before training, the tuner performs a Grid Search (`find_best_K()`) to find the exact value of $K$ that minimizes the error of the *current* weights. It usually hovers around $K = 1.13$.

#### 2. The Loss Function (Mean Squared Error)
To know if our weights are getting better, we calculate the Mean Squared Error (MSE) across the entire dataset:
$$E = \frac{1}{N} \sum_{i=1}^{N} (Result_i - P(eval_i))^2$$
The goal of the Tuner is to find the set of weights that minimizes $E$.

#### 3. Gradient Descent (The Calculus)
To minimize the error, we calculate the partial derivative (Gradient) of the Loss Function with respect to every single parameter (e.g., Midgame Knight on F3).
Using the chain rule, the gradient is:
$$\frac{\partial E}{\partial w} = (P - Result) \times \left( P \times (1 - P) \right) \times \left( \frac{K \ln(10)}{400} \right)$$
In `train()`, this exact formula calculates the `adjustment`. 

#### 4. Phase-Scaled Backpropagation
Because our engine uses Tapered Evaluation, a single parameter (like a Knight on F3) is actually split into a Midgame weight and an Endgame weight. 
The gradient must be distributed proportionally based on the phase of the game in the training sample:
* `mg_scale = phase / 24.0`
* `eg_scale = 1.0 - mg_scale`

The gradients are accumulated across the entire dataset (Batch Gradient Descent) to prevent erratic jumps, and then multiplied by the `learning_rate` before subtracting from the current weights.

#### 5. Static Feature Isolation
**Crucial optimization:** The engine's evaluation contains both tunable weights (PSTs) and non-tunable algorithmic logic (e.g., King Safety penalties, Passed Pawn bonuses).
In `add_entry()`, we extract the non-tunable part of the evaluation and save it as `static_bonus`. During training, the fast `evaluate_entry()` calculates only the tunable weights and simply adds the `static_bonus`. This allows the tuner to evaluate millions of positions per second without running the heavy structural analysis loops, while still forcing the PSTs to adapt *around* the static logic.

---

## Part 3: Binary Serialization (`WeightsIO.h`)

### What is it?
A robust input/output module that saves the tuned double-precision arrays from memory directly into a binary file (`.bin`), and loads them upon engine boot.

### Why is it used?
1. **Precision:** Writing floats to a `.txt` file via standard streams (e.g., `std::cout`) causes truncation (loss of decimals). Binary dumping writes the exact IEEE 754 bit-patterns from RAM to the disk.
2. **Speed:** Parsing huge arrays of text strings takes time. Binary loading is an instant memory dump (`file.read`).
3. **Data Integrity:** Reading an outdated or corrupted text file can silently break the engine's evaluation.

### How is it implemented?
The module uses **Magic Signatures** and **Versioning**. 
At the beginning of every `.bin` file, `WeightsIO` writes a `FileHeader` structure:
```cpp
struct FileHeader {
    std::uint32_t magic;   // e.g., 0x4D435754 ("MCWT")
    std::uint32_t version; // e.g., 2
};
```
When booting, if `load_weights()` does not find the exact hex signature `0x4D435754`, or if the file version does not match the current engine binary, it gracefully aborts and calls `reset_to_defaults()`.

The serialization itself is achieved safely bypassing C++ types using `reinterpret_cast`:
```cpp
file.write(reinterpret_cast<const char*>(PST_Midgame), sizeof(PST_Midgame));
```
This takes the contiguous block of memory allocated for the 2D arrays and drops it directly onto the hard drive in a single ultra-fast operation.