# 📚 API Reference

Referensi teknis lengkap untuk semua classes, methods, dan interfaces di **Rapid Texter**.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Architecture Diagram](#-architecture-diagram)
- [Core Classes](#-core-classes)
- [Data Structures](#-data-structures)
- [Enumerations](#-enumerations)
- [Quick Examples](#-quick-examples)

---

## 🎯 Overview

Rapid Texter menggunakan **object-oriented architecture** dengan clear separation of concerns:

| Class | Responsibility |
|-------|---------------|
| **GameEngine** | Orchestrator utama (State Machine) |
| **Terminal** | Platform abstraction layer |
| **TextProvider** | Data provider untuk word banks |
| **ProgressManager** | Progress persistence layer |
| **HistoryManager** | Game history persistence |
| **SFXManager** | Sound effects management |
| **SettingsManager** | User settings persistence |
| **GameUI** | Rendering utility functions |
| **Stats** | Statistics calculation |

### Design Principles
- Single Responsibility
- Dependency Injection (GameUI receives Terminal reference)
- Platform Independence (via conditional compilation)
- No External Dependencies

---

## 🏗️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        GameEngine                           │
│                    (State Machine)                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │  Terminal   │  │ TextProvider│  │   ProgressManager    │ │
│  │ (I/O, UI)   │  │   (Words)   │  │   (Persistence)      │ │
│  └──────┬──────┘  └─────────────┘  └──────────────────────┘ │
│         │                                                   │
│  ┌──────┴──────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │   GameUI    │  │    Stats    │  │   HistoryManager     │ │
│  │ (Rendering) │  │ (Metrics)   │  │   (History)          │ │
│  └─────────────┘  └─────────────┘  └──────────────────────┘ │
│                                                             │
│  ┌─────────────┐  ┌─────────────────────────────────────┐ │
│  │ SFXManager  │  │         SettingsManager             │ │
│  │   (Audio)   │  │       (User Preferences)            │ │
│  └─────────────┘  └─────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 🏗️ Core Classes

### GameEngine

Main controller aplikasi yang mengelola State Machine, game logic, dan koordinasi antar components.

| Aspect | Detail |
|--------|--------|
| Header | `include/GameEngine.h` |
| Implementation | `src/GameEngine.cpp` |
| Lines | ~1200 (largest file) |

**Public Methods:**

| Method | Description |
|--------|-------------|
| `GameEngine()` | Constructor - initialize components |
| `run()` | Main loop (State Machine executor) |

📚 **[[API-GameEngine|Full Documentation →]]**

---

### Terminal

Cross-platform abstraction untuk terminal operations.

| Aspect | Detail |
|--------|--------|
| Header | `include/Terminal.h` |
| Implementation | `src/Terminal.cpp` |
| Platform | Windows + Linux/macOS |

**Key Methods:**

| Category | Methods |
|----------|---------|
| Initialization | `initialize()`, `cleanup()` |
| Drawing | `clear()`, `setCursor()`, `setColor()`, `print()` |
| Input | `hasInput()`, `getInput()`, `enableRawMode()` |
| Info | `getWidth()`, `getHeight()` |

📚 **[[API-Terminal|Full Documentation →]]**

---

### GameUI

Helper class untuk rendering UI.

| Aspect | Detail |
|--------|--------|
| Header | `include/GameUI.h` |
| Implementation | `src/GameUI.cpp` |
| Dependency | Requires Terminal reference |

**Methods:**

| Method | Description |
|--------|-------------|
| `drawBox()` | Menggambar ASCII border box |
| `printCentered()` | Print text di tengah layar |
| `drawStatusBar()` | Render status bar di bawah |
| `getStringInput()` | Read string dari user |

📚 **[[API-GameUI|Full Documentation →]]**

---

### TextProvider

Data provider untuk word databases.

| Aspect | Detail |
|--------|--------|
| Header | `include/TextProvider.h` |
| Implementation | `src/TextProvider.cpp` |
| Languages | ID, EN, PROG |

**Methods:**

| Method | Description |
|--------|-------------|
| `loadWords()` | Load kata dari file |
| `getWords()` | Get random words sesuai kriteria |

📚 **[[API-TextProvider|Full Documentation →]]**

---

### ProgressManager

Persistence layer untuk campaign progress.

| Aspect | Detail |
|--------|--------|
| Header | `include/ProgressManager.h` |
| Implementation | `src/ProgressManager.cpp` |
| Format | JSON file |

**Methods:**

| Method | Description |
|--------|-------------|
| `loadProgress()` | Load dari file |
| `saveProgress()` | Save ke file |
| `resetProgress()` | Reset semua data |
| `isUnlocked()` | Check unlock status |
| `isCompleted()` | Check completion status |

📚 **[[API-ProgressManager|Full Documentation →]]**

---

### HistoryManager

Persistence layer untuk game history.

| Aspect | Detail |
|--------|--------|
| Header | `include/HistoryManager.h` |
| Implementation | `src/HistoryManager.cpp` |
| Format | JSON file |

**Methods:**

| Method | Description |
|--------|-------------|
| `saveEntry()` | Simpan entry baru |
| `loadHistory()` | Load dari file |
| `getPage()` | Get entries per halaman |
| `clearHistory()` | Hapus semua history |

📚 **[[API-HistoryManager|Full Documentation →]]**

---

### SFXManager

Sound effects management.

| Aspect | Detail |
|--------|--------|
| Header | `include/SFXManager.h` |
| Implementation | `src/SFXManager.cpp` |
| Type | Static class |

**Methods:**

| Method | Description |
|--------|-------------|
| `playTrue()` | Play success sound |
| `playFalse()` | Play error sound |
| `toggle()` | Toggle SFX on/off |
| `isEnabled()` | Check SFX status |
| `preload()` | Warm up audio |

📚 **[[API-SFXManager|Full Documentation →]]**

---

### SettingsManager

User settings persistence.

| Aspect | Detail |
|--------|--------|
| Header | `include/SettingsManager.h` |
| Implementation | `src/SettingsManager.cpp` |
| Type | Static class |

**Methods:**

| Method | Description |
|--------|-------------|
| `load()` | Load settings |
| `save()` | Save settings |
| `getSfxEnabled()` | Get SFX status |
| `getDefaultDuration()` | Get default duration |

📚 **[[API-SettingsManager|Full Documentation →]]**

---

### Stats

Struktur data untuk statistik gameplay.

| Aspect | Detail |
|--------|--------|
| Header | `include/Stats.h` |
| Type | struct |

**Members:**

| Field | Type | Description |
|-------|------|-------------|
| `wpm` | double | Words Per Minute |
| `accuracy` | double | Percentage (0-100) |
| `timeTaken` | double | Seconds |
| `totalKeystrokes` | int | All keys pressed |
| `correctKeystrokes` | int | Correct keys |
| `errors` | int | Error count |

📚 **[[API-Stats|Full Documentation →]]**

---

## 📊 Data Structures

### LanguageProgress

Struct untuk menyimpan progress per bahasa.

```cpp
struct LanguageProgress {
    std::map<Difficulty, bool> unlocked;     // Unlock status per difficulty
    std::map<Difficulty, bool> completed;    // Completion status per difficulty
    bool hardCompletedEver;                  // Flag untuk Rick Roll
};
```

**Default Values:**
- Easy: unlocked = true
- Medium: unlocked = false
- Hard: unlocked = false
- Programmer: unlocked = true (bonus mode)

---

### HistoryEntry

Struct untuk menyimpan satu entry history permainan.
```cpp
struct HistoryEntry {
    double wpm;               // Words Per Minute
    double accuracy;          // Accuracy percentage (0-100)
    int targetWPM;            // Target WPM untuk pass level
    int errors;               // Jumlah kesalahan
    std::string difficulty;   // "Easy", "Medium", "Hard", "Programmer"
    std::string language;     // "ID", "EN", "PROG"
    std::string mode;         // "Manual", "Campaign"
    std::string timestamp;    // DD/MM/YYYY HH:MM:SS
    double timeElapsed;       // Durasi sesi dalam detik
};
```

---

## 🔢 Enumerations

### GameState

```cpp
enum class GameState {
    MENU_MAIN,          // Menu utama (Start, History, Quit)
    MENU_LANGUAGE,      // Menu pemilihan bahasa
    MENU_DURATION,      // Menu pemilihan durasi
    MENU_MODE,          // Menu pemilihan mode
    MENU_DIFFICULTY,    // Menu kesulitan
    MENU_HISTORY,       // Menu history dengan pagination
    PLAYING,            // Game berlangsung
    RESULTS,            // Layar hasil
    CREDITS,            // Layar credits
    EXIT                // Keluar
};
```

### Difficulty

```cpp
enum class Difficulty {
    EASY,           // ≤6 chars
    MEDIUM,         // ≤10 chars
    HARD,           // ≤14 chars
    PROGRAMMER      // No filter
};
```

### Color

```cpp
enum class Color {
    DEFAULT,    // Default terminal
    RED,        // Error/salah
    GREEN,      // Benar/sukses
    YELLOW,     // Warning/cursor
    BLUE,       // Header/accent
    CYAN,       // Highlight
    MAGENTA,    // Accent
    WHITE,      // Normal text
    BLACK       // Background
};
```

---

## 💡 Quick Examples

### Basic Terminal Usage

```cpp
#include "Terminal.h"

int main() {
    Terminal term;
    term.initialize();
    
    term.clear();
    term.setCursor(10, 5);
    term.setColor(Color::GREEN);
    term.print("Hello, World!");
    term.resetColor();
    term.flush();
    
    while (!term.hasInput()) {}
    char c = term.getInput();
    
    term.cleanup();
    return 0;
}
```

### Word Provider Usage

```cpp
#include "TextProvider.h"

int main() {
    TextProvider provider;
    provider.loadWords("en", "assets/en.txt");
    
    auto words = provider.getWords("en", Difficulty::EASY, 30);
    
    for (const auto& word : words) {
        std::cout << word << " ";
    }
    return 0;
}
```

### Progress Management

```cpp
#include "ProgressManager.h"

int main() {
    ProgressManager progress;
    
    if (progress.isUnlocked("en", Difficulty::EASY)) {
        std::cout << "Easy is unlocked!\n";
    }
    
    progress.setUnlocked("en", Difficulty::MEDIUM, true);
    progress.setCompleted("en", Difficulty::EASY, true);
    progress.saveProgress();
    
    return 0;
}
```

### Drawing UI

```cpp
#include "Terminal.h"
#include "GameUI.h"

int main() {
    Terminal term;
    term.initialize();
    GameUI ui(term);
    
    int w = term.getWidth();
    int h = term.getHeight();
    
    ui.drawBox(w/2 - 25, h/2 - 5, 50, 10, Color::CYAN);
    ui.printCentered(h/2, "RAPID TEXTER", Color::WHITE);
    ui.drawStatusBar("en", 30, "campaign");
    
    term.flush();
    while (!term.hasInput()) {}
    term.cleanup();
    return 0;
}
```

### Complete Mini-Game

```cpp
#include "GameEngine.h"

int main() {
    GameEngine engine;  // Initialize
    engine.run();       // Run (blocks until exit)
    return 0;           // Automatic cleanup
}
```

---

## 🔄 State Machine Flow

```
              Start
                ↓
         MENU_LANGUAGE ←──────────┐
                ↓                 │
         MENU_DURATION ←──────┐   │
                ↓             │   │
            MENU_MODE ←────┐  │   │
                ↓          │  │   │
       MENU_DIFFICULTY ────┤  │   │
                ↓          │  │   │
            PLAYING        │  │   │
                ↓          │  │   │
            RESULTS ───────┴──┘   │
                ↓                 │
            CREDITS ──────────────┘
                ↓
              EXIT
```

---

## 🎯 Best Practices

### Terminal Usage

```cpp
// ✓ Good - Flush after rendering
terminal.print("Hello");
terminal.flush();  // Output muncul

// ✗ Bad - No flush
terminal.print("Hello");
// Output tidak muncul
```

### Error Handling

```cpp
// ✓ Good - Check return values
if (!textProvider.loadWords("en", "assets/en.txt")) {
    std::cerr << "Failed to load words\n";
    return 1;
}

// ✗ Bad - Ignore errors
textProvider.loadWords("en", "nonexistent.txt");
```

---

## 📚 Detailed Documentation

| Class | Link |
|-------|------|
| GameEngine | [[API-GameEngine]] |
| Terminal | [[API-Terminal]] |
| GameUI | [[API-GameUI]] |
| TextProvider | [[API-TextProvider]] |
| ProgressManager | [[API-ProgressManager]] |
| HistoryManager | [[API-HistoryManager]] |
| SFXManager | [[API-SFXManager]] |
| SettingsManager | [[API-SettingsManager]] |
| Stats | [[API-Stats]] |

---

**Last Updated:** January 2026  
**API Version:** 1.0.0

---

## 🔗 Navigasi

<div align="center">

[[◀ Build Guide|Build-Guide]] • [[API GameEngine ▶|API-GameEngine]]

</div>
