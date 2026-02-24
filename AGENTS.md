# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

C++ Algorithm Visualiser — a desktop GUI app that graphically simulates sorting algorithms (Bubble Sort, Quick Sort, Insertion Sort, Radix Sort). Uses a custom 2D engine (NSEngine) for rendering with SFML + OpenGL.

### Critical: NSEngine dependency

The original NSEngine dependency (`github.com/Nuke928/NSEngine`) no longer exists on GitHub. A minimal reimplementation lives at `/tmp/NSEngine/` (created during environment setup). It provides the engine interfaces (`IGame`, `IGraphics`, `IInput`, `ICommon`, `IFont`, `IResourceManager`) and utility types (`CVector2f`, `CRect`, `CColor`) using SFML 2.6 + OpenGL.

### Build

```bash
cd /tmp/NSEngine/build
cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ \
      -DSTANDALONE=ON -DSTANDALONE_GAME_DIR="/workspace" \
      -DSTANDALONE_GAME_NAME="Algorithm Visualiser" ..
make -j$(nproc)
```

The binary is at `/tmp/NSEngine/build/AlgorithmVisualiser`.

### Run

```bash
DISPLAY=:1 /tmp/NSEngine/build/AlgorithmVisualiser --basepath /workspace
```

- Must use `DISPLAY=:1` (TigerVNC) to render in the Desktop pane.
- `--basepath /workspace` tells the engine where to find `data/` (fonts, config).
- The "Setting vertical sync not supported" warning under VNC/Xvfb is harmless.

### System dependencies

- `g++`, `cmake`, `make` — C++ build toolchain
- `libsfml-dev` — SFML 2.6 (graphics, window, system)
- `libgl1-mesa-dev` — OpenGL headers/libraries
- `fonts-freefont-ttf` — FreeSans.ttf (referenced by `data/res/font/*.fnt`)

### Lint / static analysis

No linter or static analysis is configured in this repo. You can optionally use `cppcheck` or compiler warnings (`-Wall -Wextra`).

### Tests

No automated test suite exists. Manual testing is done by running the application and interacting with the UI (select algorithm, click Start, observe sorting visualization).

### Gotchas

- The default compiler on this VM is Clang, which fails to link due to a missing `-lstdc++`. Always pass `-DCMAKE_CXX_COMPILER=g++` to CMake.
- SFML event-based mouse click detection is needed (polling `sf::Mouse::isButtonPressed` misses fast VNC clicks).
- The game's font files (`.fnt`) reference `FreeSans.ttf` by filename only. The engine resolves it from the `.fnt` file's directory first, then falls back to `/usr/share/fonts/truetype/freefont/`.
