# Core Architecture: Graphical User Interface (GUI) & SFML Integration

While the UCI protocol (`uci_main.cpp`) allows the engine to talk to external software, `main.cpp` provides a built-in, standalone visual interface. Built using the **Simple and Fast Multimedia Library (SFML)**, this module is responsible for rendering the chessboard, managing user interactions, and executing the engine's search tree asynchronously.

Because SFML is a low-level graphics API (it provides windows and shapes, but no buttons or sliders), the entire UI widget system is custom-built from scratch.

---

## Part 1: Resource Management & The Rendering Loop

### 1. Sprite Caching (`SpriteCache`)
**What is it?** 
A centralized memory manager (`std::map<std::string, sf::Texture>`) that loads all piece PNG images into the GPU's VRAM exactly once at startup.

**Why is it used?** 
In graphics programming, reading an image from the hard drive (`loadFromFile`) is astronomically slow compared to reading from RAM. If we loaded the textures from the disk every frame (60 times a second $\times$ 32 pieces), the application's framerate would drop to zero.

**How is it implemented?** 
When `draw_pieces()` is called, it queries the `SpriteCache` using the internal `Piece` enum. The cache passes a memory pointer to the texture, which is applied to an `sf::Sprite` and pushed to the GPU.

### 2. Framerate and The Main Loop
**What is it?** 
The core of the GUI is the `while (window.isOpen())` loop, constrained by `window.setFramerateLimit(60)`. 

**Why is it used?** 
Without a framerate limit, the `while` loop would execute thousands of times per second. This would consume 100% of the CPU/GPU, starving the background engine thread of processing power and causing laptops to overheat. Capping the GUI at 60 FPS leaves the remaining CPU cycles entirely dedicated to the chess search tree.

---

## Part 2: Multithreading & Concurrency (Preventing Freezes)

### What is it?
The GUI operates on the **Main Thread**, while the chess engine runs on a dynamically spawned **Worker Thread**. They share data using synchronization primitives: `std::atomic<bool>` and `std::mutex`.

### Why is it used?
The engine's `get_best_move()` is a blocking function. It runs a massive mathematical `while` loop for several seconds. If this function was called on the Main Thread, the `while (const std::optional event = window.pollEvent())` loop would stop processing OS events. The operating system would assume the program crashed and display a "Not Responding" prompt.

### How is it implemented?
When it is the computer's turn to move, the GUI executes the `start_engine()` lambda.
1. It spawns a background thread: `engine_thread = std::make_unique<std::thread>(...)`.
2. The UI sets `std::atomic<bool> engine_thinking = true`. An `atomic` variable guarantees that both threads can read/write to it simultaneously without corrupting the CPU cache.
3. **Data Races & Mutexes:** If the GUI tries to read the `board` to draw the pieces at the exact millisecond the engine is executing `make_move()` during its search, the program will crash via a Segmentation Fault. To prevent this, a **Mutex (Mutual Exclusion)** is used. Whenever the GUI wants to draw the board, it temporarily locks the mutex: `std::lock_guard<std::mutex> lock(engine_mutex);`. If the engine is currently writing to the visual board, the GUI waits.

**Drawbacks (Lock Contention):** If the GUI locks the mutex 60 times a second to draw the "Engine Thinking Animation", it forces the engine thread to pause repeatedly. This slightly reduces the engine's Nodes Per Second (NPS).

---

## Part 3: Coordinate Mathematics & Visual Mapping

### What is it?
The engine's brain processes the board as a 1-Dimensional array (indices 0 to 63). The GUI must translate this into 2-Dimensional screen pixels (X and Y coordinates).

### How is it implemented?
The function `square_to_screen()` performs this translation using basic Cartesian mapping.
* **File (X-axis):** `square % 8` gives a number from 0 to 7. We multiply this by `CELL_SIZE` (100 pixels).
* **Rank (Y-axis):** `square / 8` gives a number from 0 to 7. Because screen coordinates start with (0,0) at the *top-left*, but chess rank 1 is at the *bottom*, we must invert the Y-axis: `7 - (square / 8)`.

```cpp
int rank = 7 - square / 8;
int file = square % 8;
return { board_offset_x + file * CELL_SIZE, rank * CELL_SIZE };
```

### The Kinematics of UI Animation
When the user opens the settings sidebar, the chessboard slides smoothly to the right. This is achieved using **Linear Interpolation (Lerp)** without complex animation timers.
```cpp
ui.board_offset_x += (ui.target_offset_x - ui.board_offset_x) * 0.15f;
```
**Mathematical Perspective:** This creates an asymptotic curve (Zeno's paradox). The board moves 15% of the remaining distance every frame. As it gets closer to the target, the distance decreases, causing the velocity to naturally decelerate, creating a buttery-smooth "ease-out" physics effect.

---

## Part 4: The Custom UI Architecture & State Machine

### 1. The State Machine (`GameState`)
The application is governed by an Enum-based Finite State Machine (`MENU`, `SETTINGS`, `FEN_INPUT`, `PLAYING`, `PROMOTION_DIALOG`). 
* **Why it works:** It prevents "Ghost Clicks". Without states, clicking pixel (100, 100) might simultaneously move a chess piece and toggle a hidden settings button. The state machine strictly isolates render logic and event handling.

### 2. Immediate-Mode UI Logic
Instead of using a heavyweight retained-mode GUI library (like Qt or ImGui), the widgets (`Button`, `Slider`, `Toggle`) are evaluated top-to-bottom every frame.

**The Mathematics of Sliders:**
To convert the physical pixel position of a slider knob into an engine parameter (e.g., mapping a 350-pixel slider to an engine search time of 500ms to 30,000ms), we use mathematical **Normalization and Scaling**:

1. Calculate the percentage (progress) of the mouse relative to the slider's width:
   $$Progress = \frac{Mouse_X - Slider\_Start_X}{Slider\_Width}$$
2. Clamp the progress between $[0.0, 1.0]$ to prevent the knob from leaving the bar.
3. Map the percentage back to the target parameter range:
   $$Value = Min + Progress \times (Max - Min)$$

This exact equation is generalized in the custom `Slider`, `SliderAlpha`, and `SliderFloat` structs, allowing the user to seamlessly tweak complex Alpha-Beta window bounds and Neural Network Learning Rates directly from the visual interface.