# 💾 API: ProgressManager

Dokumentasi lengkap untuk class `ProgressManager` - persistence layer untuk campaign progress.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Data Structures](#-data-structures)
- [Class Declaration](#-class-declaration)
- [Methods](#-methods)
- [JSON Format](#-json-format)
- [File Locations](#-file-locations)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/ProgressManager.h` |
| **Implementation** | `src/ProgressManager.cpp` |
| **Format** | Custom JSON parser |
| **Storage** | Per-user file |

**Features:**
- Save/Load progress ke/dari JSON file
- Tracking terpisah per bahasa (ID, EN, PROG)
- Unlock system berdasarkan achievement
- Reset progress (dengan konfirmasi)

---

## 📊 Data Structures

### LanguageProgress

Struct untuk menyimpan progress per bahasa.

```cpp
struct LanguageProgress {
    std::map<Difficulty, bool> unlocked;     // Unlock status per difficulty
    std::map<Difficulty, bool> completed;    // Completion status per difficulty
    bool hardCompletedEver;                  // Flag untuk Rick Roll logic
    
    LanguageProgress();
};
```

**Default Values:**

| Difficulty | Unlocked | Completed |
|------------|----------|-----------|
| EASY | `true` | `false` |
| MEDIUM | `false` | `false` |
| HARD | `false` | `false` |
| PROGRAMMER | `true` | `false` |

**Special Flag:**
- `hardCompletedEver`: Tracks if Hard was ever completed (for Rick Roll trigger)

---

## 📖 Class Declaration

```cpp
class ProgressManager {
public:
    ProgressManager();
    
    bool loadProgress();
    bool saveProgress();
    bool resetProgress();
    
    LanguageProgress& getLanguageProgress(const std::string& language);
    
    bool isUnlocked(const std::string& language, Difficulty difficulty);
    bool isCompleted(const std::string& language, Difficulty difficulty);
    void setUnlocked(const std::string& language, Difficulty difficulty, bool unlocked = true);
    void setCompleted(const std::string& language, Difficulty difficulty, bool completed = true);
    
    bool wasHardCompletedBefore(const std::string& language);
    void markHardCompleted(const std::string& language);

private:
    std::map<std::string, LanguageProgress> progressData;
    std::string filename;
    
    Difficulty stringToDifficulty(const std::string& diffStr);
    std::string difficultyToString(Difficulty diff);
};
```

---

## 📗 Methods

### `ProgressManager()`

**Constructor** - Load progress dari file jika ada.

```cpp
ProgressManager()
```

**Behavior:**
1. Determine file path (platform-specific)
2. Call `loadProgress()`
3. If file doesn't exist, use defaults

---

### `loadProgress()`

Load progress dari file JSON.

```cpp
bool loadProgress()
```

**Returns:**
- `true`: Load successful
- `false`: File tidak ada (will create default)

**Behavior:**
1. Open file
2. Parse JSON
3. Populate `progressData` map

---

### `saveProgress()`

Save progress ke file JSON.

```cpp
bool saveProgress()
```

**Returns:**
- `true`: Save successful
- `false`: Write failed

**Behavior:**
1. Create directory if needed
2. Serialize to JSON
3. Write to file

---

### `resetProgress()`

Reset semua progress ke default.

```cpp
bool resetProgress()
```

**Returns:** `true` if successful

**Behavior:**
1. Delete progress file
2. Reset all `LanguageProgress` to defaults
3. Save empty state

---

### `getLanguageProgress()`

Get reference ke progress data bahasa tertentu.

```cpp
LanguageProgress& getLanguageProgress(const std::string& language)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `language` | string | Language code ("id", "en") |

**Returns:** Reference ke LanguageProgress

**Note:** Creates default if language not exists.

---

### `isUnlocked()`

Check apakah difficulty sudah unlocked.

```cpp
bool isUnlocked(const std::string& language, Difficulty difficulty)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `language` | string | Language code |
| `difficulty` | Difficulty | Difficulty level |

**Returns:** `true` if unlocked

---

### `isCompleted()`

Check apakah difficulty sudah completed.

```cpp
bool isCompleted(const std::string& language, Difficulty difficulty)
```

**Returns:** `true` if completed

---

### `setUnlocked()`

Set status unlocked untuk difficulty.

```cpp
void setUnlocked(const std::string& language, Difficulty difficulty, bool unlocked = true)
```

**Behavior:**
1. Set unlock status
2. Auto-save to file

---

### `setCompleted()`

Set status completed untuk difficulty.

```cpp
void setCompleted(const std::string& language, Difficulty difficulty, bool completed = true)
```

**Behavior:**
1. Set completion status
2. Auto-save to file

---

### `wasHardCompletedBefore()`

Check apakah Hard pernah completed (untuk Rick Roll).

```cpp
bool wasHardCompletedBefore(const std::string& language)
```

**Returns:** `true` if hard was completed before

**Usage:** Determines if Rick Roll should play.

---

### `markHardCompleted()`

Mark Hard sebagai completed (untuk Rick Roll).

```cpp
void markHardCompleted(const std::string& language)
```

**Behavior:**
1. Set `hardCompletedEver = true`
2. Save to file

---

## 📄 JSON Format

### File Structure

```json
{
  "languages": {
    "id": {
      "easy_unlocked": true,
      "medium_unlocked": true,
      "hard_unlocked": false,
      "programmer_unlocked": true,
      "easy_completed": true,
      "medium_completed": false,
      "hard_completed": false,
      "programmer_completed": false,
      "hard_completed_ever": false
    },
    "en": {
      "easy_unlocked": true,
      "medium_unlocked": false,
      "hard_unlocked": false,
      "programmer_unlocked": true,
      "easy_completed": false,
      "medium_completed": false,
      "hard_completed": false,
      "programmer_completed": false,
      "hard_completed_ever": false
    }
  }
}
```

### Key Naming

| Key Pattern | Description |
|-------------|-------------|
| `{difficulty}_unlocked` | Is level accessible? |
| `{difficulty}_completed` | Was level passed? |
| `hard_completed_ever` | Rick Roll trigger flag |

---

## 📁 File Locations

| Platform | Path |
|----------|------|
| **Windows** | `%APPDATA%\RapidTexter\progress.json` |
| **Linux** | `~/.local/share/RapidTexter/progress.json` |
| **macOS** | `~/Library/Application Support/RapidTexter/progress.json` |

**Directory Creation:**
- Auto-created if doesn't exist
- Uses platform-specific API (`SHGetFolderPath` / XDG spec)

---

## 🏆 Unlock Requirements

| Level | Requirements | Unlocks |
|-------|--------------|---------|
| Easy | Default | (starting point) |
| Medium | 40 WPM + 80% accuracy on Easy | Medium difficulty |
| Hard | 60 WPM + 90% accuracy on Medium | Hard difficulty |
| Programmer | Always unlocked | (bonus mode) |

### Rick Roll Logic

```cpp
// In showResults()
if (currentDifficulty == Difficulty::HARD && 
    currentStats.wpm >= 70 && 
    currentStats.accuracy >= 90) {
    
    if (!progressManager.wasHardCompletedBefore(currentLanguage)) {
        // First time! Play Rick Roll
        playRickRoll();
        progressManager.markHardCompleted(currentLanguage);
    }
}
```

---

## 💡 Usage Examples

### Basic Usage

```cpp
#include "ProgressManager.h"

int main() {
    ProgressManager progress;
    
    // Check unlock status
    if (progress.isUnlocked("en", Difficulty::MEDIUM)) {
        std::cout << "Medium is available!\n";
    }
    
    // After completing Easy with good score
    progress.setCompleted("en", Difficulty::EASY, true);
    progress.setUnlocked("en", Difficulty::MEDIUM, true);
    
    // Progress auto-saved
    return 0;
}
```

### Achievement Check

```cpp
void checkAchievement(ProgressManager& progress, 
                      const std::string& lang,
                      Difficulty diff,
                      double wpm, 
                      double accuracy) {
    
    switch (diff) {
        case Difficulty::EASY:
            if (wpm >= 40 && accuracy >= 80) {
                progress.setCompleted(lang, Difficulty::EASY, true);
                progress.setUnlocked(lang, Difficulty::MEDIUM, true);
            }
            break;
            
        case Difficulty::MEDIUM:
            if (wpm >= 60 && accuracy >= 90) {
                progress.setCompleted(lang, Difficulty::MEDIUM, true);
                progress.setUnlocked(lang, Difficulty::HARD, true);
            }
            break;
            
        case Difficulty::HARD:
            if (wpm >= 70 && accuracy >= 90) {
                progress.setCompleted(lang, Difficulty::HARD, true);
            }
            break;
            
        case Difficulty::PROGRAMMER:
            if (wpm >= 50 && accuracy >= 90) {
                progress.setCompleted(lang, Difficulty::PROGRAMMER, true);
            }
            break;
    }
}
```

### Reset Confirmation

```cpp
bool confirmReset(ProgressManager& progress, GameUI& ui, Terminal& term) {
    ui.drawBox(10, 8, 50, 8, Color::RED);
    ui.printCentered(10, "⚠️ WARNING ⚠️", Color::RED);
    ui.printCentered(12, "This will delete ALL progress!", Color::WHITE);
    ui.printCentered(14, "[Y] Confirm  [N] Cancel", Color::YELLOW);
    term.flush();
    
    while (true) {
        if (term.hasInput()) {
            char c = std::toupper(term.getInput());
            if (c == 'Y') {
                progress.resetProgress();
                return true;
            } else if (c == 'N') {
                return false;
            }
        }
    }
}
```

---

## 🔧 Why Custom JSON Parser?

**Reasons:**
1. No external dependencies (no nlohmann/json, RapidJSON, etc.)
2. Smaller executable size
3. Simple format (no complex nesting needed)
4. Full control over parsing

**Trade-offs:**
- Limited to simple key-value pairs
- Manual parsing code maintenance

---

## 📚 Related Documentation

- [[API-Reference]] - Overview
- [[API-GameEngine]] - Uses ProgressManager
- [[Game-Mechanics]] - Campaign progression details

---

**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ API TextProvider|API-TextProvider]] • [[API HistoryManager ▶|API-HistoryManager]]

</div>

