# 🎨 API: GameUI

Dokumentasi lengkap untuk class `GameUI` - helper untuk rendering UI.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Class Declaration](#-class-declaration)
- [Constructor](#-constructor)
- [Methods](#-methods)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/GameUI.h` |
| **Implementation** | `src/GameUI.cpp` |
| **Dependency** | Requires Terminal reference |
| **Pattern** | Helper/Utility class |

**Purpose:**
- Abstrak UI rendering dari game logic
- Menyediakan high-level drawing functions
- Handle user input untuk string

---

## 📖 Class Declaration

```cpp
class GameUI {
public:
    explicit GameUI(Terminal& term);
    
    void drawBox(int x, int y, int w, int h, Color color = Color::WHITE);
    void printCentered(int y, std::string text, Color color = Color::DEFAULT);
    void drawStatusBar(const std::string& language, int duration, const std::string& mode, bool sfxEnabled = true);
    std::string getStringInput(bool digitsOnly = false);

private:
    Terminal& terminal;
};
```

---

## 🔧 Constructor

### `GameUI(Terminal& term)`

Initialize dengan Terminal reference.

```cpp
explicit GameUI(Terminal& term)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `term` | Terminal& | Reference ke Terminal object |

**Example:**
```cpp
Terminal terminal;
terminal.initialize();
GameUI ui(terminal);  // Pass by reference
```

> ⚠️ **Note:** GameUI tidak memiliki Terminal sendiri, hanya menyimpan reference.

---

## 📗 Methods

### `drawBox()`

Menggambar kotak/border ASCII.

```cpp
void drawBox(int x, int y, int w, int h, Color color = Color::WHITE)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `x` | int | - | Left position (column) |
| `y` | int | - | Top position (row) |
| `w` | int | - | Width |
| `h` | int | - | Height |
| `color` | Color | WHITE | Border color |

**Output:**
```
+────────────────+
│                │
│                │
+────────────────+
```

**Example:**
```cpp
// Draw centered box
int w = terminal.getWidth();
int h = terminal.getHeight();
ui.drawBox(w/2 - 25, h/2 - 5, 50, 10, Color::CYAN);
```

---

### `printCentered()`

Mencetak teks di tengah layar secara horizontal.

```cpp
void printCentered(int y, std::string text, Color color = Color::DEFAULT)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `y` | int | - | Row position |
| `text` | string | - | Text to print |
| `color` | Color | DEFAULT | Text color |

**Calculation:**
```cpp
int x = (terminal.getWidth() - text.length()) / 2;
```

**Example:**
```cpp
ui.printCentered(5, "RAPID TEXTER", Color::CYAN);
ui.printCentered(7, "Press any key to start", Color::WHITE);
```

---

### `drawStatusBar()`

Menggambar status bar di bawah layar.

```cpp
void drawStatusBar(const std::string& language, int duration, const std::string& mode, bool sfxEnabled = true)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `language` | string | - | Current language ("id", "en", "prog") |
| `duration` | int | - | Duration in seconds (-1 for unlimited) |
| `mode` | string | - | Game mode ("manual", "campaign") |
| `sfxEnabled` | bool | true | Status SFX (true = On, false = Off) |

**Output:**
```
[ID] │ 30s │ Campaign │ SFX: ON                    Status Bar
```

**Features:**
- Full-width background color
- Left-aligned info sections
- Separator characters
- SFX status indicator

**Example:**
```cpp
ui.drawStatusBar("en", 60, "manual", true);   // SFX: ON
ui.drawStatusBar("id", 30, "campaign", false); // SFX: OFF
```

---

### `getStringInput()`

Mendapatkan input string dari user.

```cpp
std::string getStringInput(bool digitsOnly = false)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `digitsOnly` | bool | false | Only accept digit characters |

**Returns:** User-entered string

**Input Handling:**
| Key | Action |
|-----|--------|
| `A-Z`, `0-9` | Add to string |
| `BACKSPACE` | Delete last char |
| `ENTER` | Confirm and return |
| `ESC` | Cancel and return empty |

**Example:**
```cpp
// Get WPM target (digits only)
ui.printCentered(10, "Enter target WPM:", Color::YELLOW);
std::string input = ui.getStringInput(true);  // Digits only

if (!input.empty()) {
    int targetWPM = std::stoi(input);
}
```

**Visual Feedback:**
- Shows cursor (`_`) at current position
- Updates display on each keystroke
- Shows entered text in real-time

---

## 💡 Usage Examples

### Complete Menu Screen

```cpp
#include "Terminal.h"
#include "GameUI.h"

void showMenu(Terminal& term, GameUI& ui) {
    term.clear();
    
    int w = term.getWidth();
    int h = term.getHeight();
    
    // Title box
    ui.drawBox(w/2 - 20, 2, 40, 5, Color::CYAN);
    ui.printCentered(4, "RAPID TEXTER", Color::WHITE);
    
    // Menu options
    ui.printCentered(10, "[1] Start Game", Color::GREEN);
    ui.printCentered(12, "[2] Settings", Color::YELLOW);
    ui.printCentered(14, "[Q] Quit", Color::RED);
    
    // Status bar
    ui.drawStatusBar("en", 30, "menu");
    
    term.flush();
}
```

### Custom Input Dialog

```cpp
int getCustomDuration(GameUI& ui, Terminal& term) {
    term.clear();
    
    ui.drawBox(term.getWidth()/2 - 15, 8, 30, 5, Color::YELLOW);
    ui.printCentered(9, "Enter duration (seconds):", Color::WHITE);
    
    term.setCursor(term.getWidth()/2 - 5, 11);
    term.flush();
    
    std::string input = ui.getStringInput(true);
    
    if (input.empty()) {
        return 30;  // Default
    }
    return std::stoi(input);
}
```

### Results Display

```cpp
void showResults(GameUI& ui, Terminal& term, const Stats& stats) {
    term.clear();
    
    // Results box
    ui.drawBox(10, 5, 60, 15, Color::GREEN);
    
    ui.printCentered(7, "=== RESULTS ===", Color::CYAN);
    
    term.setCursor(15, 10);
    term.setColor(Color::WHITE);
    term.print("WPM: ");
    term.setColor(Color::YELLOW);
    term.print(std::to_string((int)stats.wpm));
    
    term.setCursor(15, 12);
    term.setColor(Color::WHITE);
    term.print("Accuracy: ");
    term.setColor(Color::GREEN);
    term.print(std::to_string((int)stats.accuracy) + "%");
    
    term.setCursor(15, 14);
    term.setColor(Color::WHITE);
    term.print("Errors: ");
    term.setColor(Color::RED);
    term.print(std::to_string(stats.errors));
    
    term.resetColor();
    ui.printCentered(18, "Press ENTER to continue", Color::WHITE);
    
    term.flush();
}
```

---

## 🎨 Rendering Techniques

### Background Color Fill

```cpp
// Fill entire row with background
term.setCursor(1, row);
term.setBackgroundColor(Color::BLUE);
term.print(std::string(term.getWidth(), ' '));
term.resetColor();
```

### Aligned Text

```cpp
// Left aligned
term.setCursor(5, row);
term.print("Left");

// Center aligned
int cx = (term.getWidth() - text.length()) / 2;
term.setCursor(cx, row);
term.print("Center");

// Right aligned
int rx = term.getWidth() - text.length() - 5;
term.setCursor(rx, row);
term.print("Right");
```

---

## 📚 Related Documentation

- [[API-Reference]] - Overview
- [[API-Terminal]] - Low-level terminal operations
- [[API-GameEngine]] - Uses GameUI for rendering

---

**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ API Terminal|API-Terminal]] • [[API TextProvider ▶|API-TextProvider]]

</div>

