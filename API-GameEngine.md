# 🎮 API: GameEngine

Dokumentasi lengkap untuk class `GameEngine` - controller utama aplikasi Rapid Texter.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Class Declaration](#-class-declaration)
- [Public Methods](#-public-methods)
- [Private Methods](#-private-methods)
- [State Machine](#-state-machine)
- [Usage Example](#-usage-example)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/GameEngine.h` |
| **Implementation** | `src/GameEngine.cpp` |
| **Lines** | ~1200 |
| **Role** | Main application controller |

**Responsibilities:**
- Mengelola State Machine (perpindahan antar menu/screen)
- Menangani input user
- Me-render UI dan gameplay
- Menghitung statistik (WPM, accuracy, dll)
- Mengelola campaign progression (unlock system)
- Easter egg logic (Rick Roll trigger)

---

## 📖 Class Declaration

```cpp
class GameEngine {
public:
    GameEngine();
    void run();

private:
    // Components
    Terminal terminal;
    GameUI gameUI;
    TextProvider textProvider;
    ProgressManager progressManager;
    HistoryManager historyManager;    // NEW: History persistence
    
    // State Management
    GameState currentState;
    GameState previousState;
    
    // User Settings
    std::string currentLanguage;
    std::string originalLanguage;
    std::string currentMode;
    Difficulty currentDifficulty;
    int targetWPM;
    int selectedDuration;
    
    // Game Session Data
    std::vector<std::string> targetWords;
    std::string flatTargetString;
    std::string typedString;
    int cursorPosition;
    std::chrono::steady_clock::time_point startTime;
    Stats currentStats;
    int timeLimitSeconds;
    bool isGameStarted;
    bool rickRollAlreadyShown;
    
    // Private Methods - State Handlers
    void handleMenuMain();        // NEW: Main menu (Start, History, Quit)
    void handleMenuHistory();     // NEW: History dengan pagination
    void handleMenuLanguage();
    void handleMenuDuration();
    void handleMenuMode();
    void handleMenuDifficulty();
    void gameLoop();
    void showResults();
    void showCredits();
    
    // Private Methods - Game Logic
    void renderGame();
    void processInput(char c);
    void resetSession();
    void playRickRoll();
    void restoreLanguageFromProgrammerMode();
    bool showResetConfirmation();
    bool showClearHistoryConfirmation();  // NEW: Clear history dialog
};
```

---

## 📗 Public Methods

### `GameEngine()`

**Constructor** - Menginisialisasi game engine.

```cpp
GameEngine()
```

**Behavior:**
1. Initialize terminal dengan `terminal.initialize()`
2. Load word databases dari `assets/` folder
3. Set default values (duration: 30s, state: MENU_LANGUAGE)
4. Initialize gameUI dengan terminal reference

**Example:**
```cpp
GameEngine engine;  // Ready to run
```

---

### `run()`

**Main Loop** - Menjalankan State Machine utama aplikasi.

```cpp
void run()
```

**Behavior:**
1. Loop indefinitely hingga `currentState == GameState::EXIT`
2. Switch-case dispatch berdasarkan current state
3. Call handler untuk setiap state
4. Automatic terminal cleanup saat exit

**Example:**
```cpp
GameEngine engine;
engine.run();  // Blocks until user exits
```

---

## 📕 Private Methods

### State Handlers

#### `handleMenuMain()`

Handle main menu (Start, History, Quit).

```cpp
void handleMenuMain()
```

**Input Options:**
| Key | Action |
|-----|--------|
| `1` | Start Game → MENU_LANGUAGE |
| `2` | View History → MENU_HISTORY |
| `Q` | Quit application |
| `S` | Toggle SFX on/off |

**Transition:** `MENU_MAIN` → `MENU_LANGUAGE` atau `MENU_HISTORY`

---

#### `handleMenuHistory()`

Handle history menu dengan pagination.

```cpp
void handleMenuHistory()
```

**Input Options:**
| Key | Action |
|-----|--------|
| `N` | Next page |
| `P` | Previous page |
| `C` | Clear history (dengan konfirmasi) |
| `B` / `ESC` | Back to main menu |

**Display:**
- Shows 5 entries per page
- Each entry: WPM, Accuracy, Errors, Difficulty, Language, Mode, Timestamp
- Page navigation indicator

**Transition:** `MENU_HISTORY` → `MENU_MAIN`

---

#### `handleMenuLanguage()`

Handle language selection menu (ID/EN).

```cpp
void handleMenuLanguage()
```

**Input Options:**
| Key | Action |
|-----|--------|
| `1` | Select Indonesian (ID) |
| `2` | Select English (EN) |
| `B` | Back to main menu |
| `S` | Toggle SFX |

**Transition:** `MENU_LANGUAGE` → `MENU_DURATION`

---

#### `handleMenuDuration()`

Handle duration selection menu.

```cpp
void handleMenuDuration()
```

**Input Options:**
| Key | Duration |
|-----|----------|
| `1` | 15 seconds |
| `2` | 30 seconds |
| `3` | 60 seconds |
| `4` | Custom (prompt input) |
| `5` | Unlimited (-1) |
| `B` | Back to language menu |

**Transition:** `MENU_DURATION` → `MENU_MODE`

---

#### `handleMenuMode()`

Handle mode selection (Manual/Campaign).

```cpp
void handleMenuMode()
```

**Input Options:**
| Key | Action |
|-----|--------|
| `1` | Manual Mode |
| `2` | Campaign Mode |
| `B` | Back |

**Transition:** `MENU_MODE` → `MENU_DIFFICULTY`

---

#### `handleMenuDifficulty()`

Handle difficulty selection atau manual setup.

```cpp
void handleMenuDifficulty()
```

**Manual Mode:**
- Prompt user untuk target WPM
- Accept digits only
- ENTER: Confirm, ESC: Cancel

**Campaign Mode:**
- Show difficulty list dengan unlock status
- Display completion status (PASSED/LOCKED)
- Show unlock requirements

**Input Options:**
| Key | Action |
|-----|--------|
| `1` | Easy (default unlocked) |
| `2` | Medium (40 WPM + 80% acc) |
| `3` | Hard (60 WPM + 90% acc) |
| `4` | Programmer Mode (always unlocked) |
| `C` | Credits shortcut |
| `R` | Reset progress (if available) |
| `B` | Back |

---

#### `gameLoop()`

Main gameplay loop.

```cpp
void gameLoop()
```

**Behavior:**
1. Loop while `currentState == PLAYING`
2. Detect terminal resize → redraw
3. Timer management:
   - Start timer on first keystroke
   - Count down (limited) / Count up (unlimited)
4. Call `renderGame()` setiap frame
5. Call `processInput()` saat input available
6. Transition to `RESULTS` saat:
   - Time expired (limited mode)
   - All words typed (completion)

**Frame Rate:** ~33ms per frame (~30 FPS)

---

#### `showResults()`

Display hasil permainan dan handle achievement logic.

```cpp
void showResults()
```

**Statistics Display:**
- WPM
- Accuracy
- Time
- Errors

**Campaign Mode Logic:**
| Difficulty | Pass Requirements | Reward |
|------------|-------------------|--------|
| Easy | 40 WPM + 80% | Unlock Medium |
| Medium | 60 WPM + 90% | Unlock Hard |
| Hard | 70 WPM + 90% | Complete + Rick Roll |
| Programmer | 50 WPM + 90% | Certification |

**Input Options:**
| Key | Action |
|-----|--------|
| `ENTER` | Continue to menu |
| `C` | Go to Credits |

---

#### `showCredits()`

Display credits screen dengan easter egg.

```cpp
void showCredits()
```

**Behavior:**
1. Check `rickRollAlreadyShown` flag
2. If false (called from menu): Play Rick Roll
3. Display developer names
4. Reset `rickRollAlreadyShown` untuk next session

---

### Game Logic Helpers

#### `renderGame()`

Render gameplay screen dengan word highlighting.

```cpp
void renderGame()
```

**Rendering Features:**
| Feature | Description |
|---------|-------------|
| Word-aware wrapping | Kata tidak pernah terpotong |
| Color coding | White=untyped, Green=correct, Red=error |
| Cursor indicator | Yellow `^` di bawah current position |
| Header info | Mode, time remaining/elapsed |
| Footer controls | TAB (Restart), ESC (Exit) |

**Algorithm:**
```
For each word:
    Check if word fits in current line
    If not, move to next line
    For each character in word:
        Determine color based on typed status
        Render character with color
        Show cursor indicator if at position
    Add space after word (except last)
```

---

#### `processInput(char c)`

Process single character input selama gameplay.

```cpp
void processInput(char c)
```

**Input Handling:**

| Key | Action |
|-----|--------|
| `ESC` (27) | Restore language, go to menu |
| `TAB` (9) | Call `resetSession()`, restart |
| `BACKSPACE` | Smart delete (respect checkpoints) |
| Regular char | Type, compare, update stats |

**Smart Backspace:**
- Tidak bisa hapus kata yang sudah benar
- Find checkpoint (last correct space)
- Only delete characters after checkpoint

---

#### `resetSession()`

Reset semua data game session.

```cpp
void resetSession()
```

**Actions:**
1. Call `textProvider.getWords()` untuk kata baru
2. Join words dengan spasi → `flatTargetString`
3. Clear `typedString` dan reset `cursorPosition`
4. Reset statistics via `currentStats.reset()`
5. Reset timer variables
6. Clear screen

---

#### `playRickRoll()`

Execute Rick Roll easter egg.

```cpp
void playRickRoll()
```

**Terminal State Management:**
1. Disable raw mode (untuk script interactivity)
2. Show cursor
3. Clear screen (stay in alternate buffer)

**Script Execution:**
| Platform | Command |
|----------|---------|
| Windows | `powershell -ExecutionPolicy Bypass -File roll/roll.ps1` |
| Linux | `bash roll/roll.sh` |

**Cleanup After:**
1. Reset ALL SGR attributes (`\033[0m`)
2. Reset scroll region (`\033[r`)
3. Reset character set (`\033(B`)
4. Clear screen, home position
5. Hide cursor
6. Re-enable raw mode

---

#### `restoreLanguageFromProgrammerMode()`

Restore bahasa ke pilihan asli setelah Programmer Mode.

```cpp
void restoreLanguageFromProgrammerMode()
```

**Logic:**
```cpp
if (currentDifficulty == Difficulty::PROGRAMMER && !originalLanguage.empty()) {
    currentLanguage = originalLanguage;
}
```

---

#### `showResetConfirmation()`

Display confirmation dialog untuk reset progress.

```cpp
bool showResetConfirmation()
```

**Returns:**
- `true`: User confirmed reset
- `false`: User cancelled

**Input:**
| Key | Action |
|-----|--------|
| `Y` | Reset progress, return true |
| `N` | Cancel, return false |

---

#### `showClearHistoryConfirmation()`

Display confirmation dialog untuk clear history.

```cpp
bool showClearHistoryConfirmation()
```

**Returns:**
- `true`: User confirmed clear
- `false`: User cancelled

**Input:**
| Key | Action |
|-----|--------|
| `Y` | Clear history, return true |
| `N` | Cancel, return false |

---

## 🔄 State Machine

```
              Start
                ↓
           MENU_MAIN
          [1] Start  [2] History  [Q] Quit  [S] SFX
                ↓                      ↓
         MENU_LANGUAGE           MENU_HISTORY
           [1] ID  [2] EN          [N/P] Page  [C] Clear
                ↓                      ↑
         MENU_DURATION    ────────────┘
           [1-5] Duration  [B] Back
                ↓
            MENU_MODE
           [1] Manual  [2] Campaign  [B] Back
                ↓
       MENU_DIFFICULTY
           [1-4] Difficulty  [C] Credits  [B] Back
                ↓
            PLAYING
           Type words | [TAB] Restart | [ESC] Exit
                ↓
            RESULTS
           Stats display | [ENTER] Menu | [C] Credits
                ↓
            CREDITS
           Developer names | [ENTER] Return
                ↓
              EXIT
```

---

## 💡 Usage Example

```cpp
#include "GameEngine.h"

int main() {
    // Create engine (auto-initialize)
    GameEngine engine;
    
    // Run game loop (blocks until exit)
    engine.run();
    
    // Automatic cleanup by destructor
    return 0;
}
```

---

## 📚 Related Documentation

- [[API-Reference]] - Overview semua classes
- [[API-Terminal]] - Terminal operations
- [[API-GameUI]] - UI rendering
- [[API-TextProvider]] - Word databases
- [[API-ProgressManager]] - Progress persistence

---

**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ API Reference|API-Reference]] • [[API Terminal ▶|API-Terminal]]

</div>

