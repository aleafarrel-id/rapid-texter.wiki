# 📊 API: Stats

Dokumentasi lengkap untuk struct `Stats` - data structure untuk statistik gameplay.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Struct Declaration](#-struct-declaration)
- [Data Members](#-data-members)
- [Methods](#-methods)
- [Formulas](#-formulas)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/Stats.h` |
| **Type** | struct (data container) |
| **Role** | Statistics calculation and storage |

**Purpose:**
- Menyimpan statistik permainan
- Menghitung WPM dan accuracy
- Reset untuk sesi baru

---

## 📖 Struct Declaration

```cpp
struct Stats {
    // Data Members
    double wpm = 0.0;
    double accuracy = 0.0;
    double timeTaken = 0.0;
    int totalKeystrokes = 0;
    int correctKeystrokes = 0;
    int errors = 0;
    
    // Methods
    void calculate(int totalMappedChars);
    void reset();
};
```

---

## 📊 Data Members

| Member | Type | Default | Description |
|--------|------|---------|-------------|
| `wpm` | double | 0.0 | Words Per Minute (calculated) |
| `accuracy` | double | 0.0 | Percentage 0-100 (calculated) |
| `timeTaken` | double | 0.0 | Seconds elapsed |
| `totalKeystrokes` | int | 0 | All keys pressed |
| `correctKeystrokes` | int | 0 | Correctly matched keys |
| `errors` | int | 0 | Wrong key count |

### Member Details

#### `wpm`
**Words Per Minute** - The primary speed metric.

- Calculated from correct keystrokes
- Industry standard formula
- Updated by `calculate()`

#### `accuracy`
**Accuracy Percentage** - Precision metric.

- Range: 0.0 to 100.0
- Calculated from correct/total ratio
- Updated by `calculate()`

#### `timeTaken`
**Time in Seconds** - Duration of typing session.

- Measured from first keystroke
- Precision: floating-point (sub-second)
- Set externally before `calculate()`

#### `totalKeystrokes`
**Total Keys Pressed** - All input count.

- Incremented on every key press
- Includes errors
- Does NOT include backspace

#### `correctKeystrokes`
**Correct Matches** - Successful input count.

- Incremented when key matches target
- Used for both WPM and accuracy

#### `errors`
**Error Count** - Wrong input count.

- Incremented when key doesn't match
- `errors = totalKeystrokes - correctKeystrokes`

---

## 📗 Methods

### `calculate()`

Menghitung WPM dan Accuracy dari raw data.

```cpp
void calculate(int totalMappedChars)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `totalMappedChars` | int | Total chars in target text |

**Implementation:**

```cpp
void calculate(int totalMappedChars) {
    // Calculate WPM
    double minutes = timeTaken / 60.0;
    if (minutes > 0) {
        wpm = (correctKeystrokes / 5.0) / minutes;
    } else {
        wpm = 0;
    }
    
    // Calculate Accuracy
    if (totalKeystrokes > 0) {
        accuracy = (static_cast<double>(correctKeystrokes) / totalKeystrokes) * 100.0;
    } else {
        accuracy = 0.0;
    }
}
```

---

### `reset()`

Reset semua statistik ke nilai awal.

```cpp
void reset()
```

**Implementation:**

```cpp
void reset() {
    wpm = 0;
    accuracy = 0;
    timeTaken = 0;
    totalKeystrokes = 0;
    correctKeystrokes = 0;
    errors = 0;
}
```

**Usage:** Called at start of new game session.

---

## 📐 Formulas

### WPM Formula

```
WPM = (Correct Keystrokes / 5) / Minutes
```

**Why divide by 5?**
- Industry standard: 1 word = 5 characters
- Accounts for average word length + space
- Comparable across different languages
- Used by Typing.com, MonkeyType, etc.

**Example:**
```
Correct Keystrokes: 250
Time: 60 seconds (1 minute)

WPM = (250 / 5) / 1
WPM = 50 / 1
WPM = 50
```

---

### Accuracy Formula

```
Accuracy = (Correct Keystrokes / Total Keystrokes) × 100%
```

**Components:**
- **Correct Keystrokes:** Keys that matched target
- **Total Keystrokes:** All keys pressed (includes errors)

**Example:**
```
Total Keystrokes: 260
Correct Keystrokes: 250

Accuracy = (250 / 260) × 100
Accuracy = 0.9615 × 100
Accuracy = 96.15%
```

---

### WPM Ranges

| WPM | Classification | Badge |
|-----|---------------|-------|
| 0-20 | Beginner | 🌱 |
| 21-40 | Intermediate | 📝 |
| 41-60 | Advanced | ⭐ |
| 61-80 | Expert | 🔥 |
| 81-100 | Professional | 💎 |
| 100+ | Elite | 🏆 |

### Accuracy Grades

| Accuracy | Grade | Description |
|----------|-------|-------------|
| 95-100% | Perfect | Nearly flawless |
| 90-94% | Excellent | Very accurate |
| 85-89% | Good | Above average |
| 80-84% | Fair | Acceptable |
| 75-79% | Needs Work | Below average |
| <75% | Practice | Needs improvement |

---

## 💡 Usage Examples

### Basic Usage

```cpp
#include "Stats.h"

int main() {
    Stats stats;
    
    // Simulate typing
    stats.totalKeystrokes = 260;
    stats.correctKeystrokes = 250;
    stats.errors = 10;
    stats.timeTaken = 60.0;  // 1 minute
    
    // Calculate
    stats.calculate(250);
    
    // Display
    std::cout << "WPM: " << stats.wpm << std::endl;          // ~50
    std::cout << "Accuracy: " << stats.accuracy << "%" << std::endl;  // ~96.15%
    std::cout << "Errors: " << stats.errors << std::endl;    // 10
    
    return 0;
}
```

### In Game Loop

```cpp
void processInput(char c, Stats& stats, const std::string& target, int& cursor) {
    // Check if correct
    if (cursor < target.length()) {
        stats.totalKeystrokes++;
        
        if (c == target[cursor]) {
            stats.correctKeystrokes++;
            cursor++;
        } else {
            stats.errors++;
        }
    }
}
```

### Results Display

```cpp
void showResults(const Stats& stats, GameUI& ui, Terminal& term) {
    term.clear();
    
    ui.drawBox(15, 5, 50, 12, Color::CYAN);
    ui.printCentered(7, "=== RESULTS ===", Color::WHITE);
    
    // WPM with color based on performance
    Color wpmColor = stats.wpm >= 60 ? Color::GREEN : 
                     stats.wpm >= 40 ? Color::YELLOW : Color::RED;
    term.setCursor(20, 9);
    term.print("WPM: ");
    term.setColor(wpmColor);
    term.print(std::to_string((int)stats.wpm));
    term.resetColor();
    
    // Accuracy
    Color accColor = stats.accuracy >= 90 ? Color::GREEN :
                     stats.accuracy >= 80 ? Color::YELLOW : Color::RED;
    term.setCursor(20, 11);
    term.print("Accuracy: ");
    term.setColor(accColor);
    term.print(std::to_string((int)stats.accuracy) + "%");
    term.resetColor();
    
    // Time
    term.setCursor(20, 13);
    term.print("Time: ");
    term.print(std::to_string((int)stats.timeTaken) + "s");
    
    term.flush();
}
```

### Achievement Check

```cpp
bool checkPass(const Stats& stats, Difficulty diff) {
    switch (diff) {
        case Difficulty::EASY:
            return stats.wpm >= 40 && stats.accuracy >= 80;
            
        case Difficulty::MEDIUM:
            return stats.wpm >= 60 && stats.accuracy >= 90;
            
        case Difficulty::HARD:
            return stats.wpm >= 70 && stats.accuracy >= 90;
            
        case Difficulty::PROGRAMMER:
            return stats.wpm >= 50 && stats.accuracy >= 90;
            
        default:
            return false;
    }
}
```

---

## 🔧 Implementation Notes

### Why Struct Instead of Class?

- All members are data (no complex behavior)
- Direct member access is appropriate
- Simple initialization with defaults
- Lightweight and transparent

### Precision Considerations

```cpp
// Use double for calculations
double minutes = timeTaken / 60.0;  // Not 60

// Cast for division
double acc = static_cast<double>(correct) / total;

// Avoid division by zero
if (totalKeystrokes > 0) {
    accuracy = ...;
}
```

### Thread Safety

Stats is **not thread-safe**. If used in multi-threaded context:
- Use mutex for access
- Or create separate Stats per thread
- Merge results at end

---

## 📚 Related Documentation

- [[API-Reference]] - Overview
- [[API-GameEngine]] - Uses Stats for scoring
- [[Game-Mechanics]] - Scoring details

---

**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ API SettingsManager|API-SettingsManager]] • [[Project Structure ▶|Project-Structure]]

</div>

