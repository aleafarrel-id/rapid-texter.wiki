# 📝 API: TextProvider

Dokumentasi lengkap untuk class `TextProvider` - provider untuk word databases.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Enumerations](#-enumerations)
- [Class Declaration](#-class-declaration)
- [Methods](#-methods)
- [Word Database Format](#-word-database-format)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/TextProvider.h` |
| **Implementation** | `src/TextProvider.cpp` |
| **Languages** | ID, EN, PROG |

**Features:**
- Load kata dari file teks
- Filter kata berdasarkan kesulitan
- Random selection
- Multi-language support

---

## 🔢 Enumerations

### Difficulty

```cpp
enum class Difficulty {
    EASY,           // Kata pendek (≤6 chars)
    MEDIUM,         // Kata sedang (≤10 chars)
    HARD,           // Kata panjang (≤14 chars)
    PROGRAMMER      // Semua syntax (no filter)
};
```

**Difficulty Filters:**

| Difficulty | Max Length | Description |
|------------|------------|-------------|
| EASY | ≤6 | Kata pendek untuk pemula |
| MEDIUM | ≤10 | Kata sedang untuk intermediate |
| HARD | ≤14 | Kata panjang untuk advanced |
| PROGRAMMER | No limit | Sintaks coding (C++) |

---

## 📖 Class Declaration

```cpp
class TextProvider {
public:
    TextProvider();
    
    bool loadWords(const std::string& language, const std::string& filename);
    std::vector<std::string> getWords(
        const std::string& language, 
        Difficulty difficulty, 
        int count
    );

private:
    std::map<std::string, std::vector<std::string>> wordBanks;
    bool isWordValidForDifficulty(const std::string& word, Difficulty difficulty);
};
```

---

## 📗 Methods

### `TextProvider()`

**Constructor** - Initialize random seed.

```cpp
TextProvider()
```

**Behavior:**
```cpp
std::srand(std::time(nullptr));
```

---

### `loadWords()`

Load kata-kata dari file ke dalam memory.

```cpp
bool loadWords(const std::string& language, const std::string& filename)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `language` | string | Language code ("id", "en", "prog") |
| `filename` | string | Path to word file |

**Returns:**
- `true`: Load berhasil
- `false`: File tidak ditemukan

**Behavior:**
1. Open file
2. Read line by line
3. Sanitize each word (remove non-ASCII)
4. Store in `wordBanks[language]`

**Example:**
```cpp
TextProvider provider;
if (!provider.loadWords("en", "assets/en.txt")) {
    std::cerr << "Failed to load English words\n";
    return 1;
}
```

---

### `getWords()`

Mendapatkan list kata acak sesuai kriteria.

```cpp
std::vector<std::string> getWords(
    const std::string& language, 
    Difficulty difficulty, 
    int count
)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `language` | string | Language code |
| `difficulty` | Difficulty | Filter level |
| `count` | int | Number of words |

**Returns:** Vector of random, filtered words

**Algorithm:**
```
1. Get word bank for language
2. Filter words by difficulty
3. Shuffle filtered list
4. Take first 'count' words
5. Return result
```

**Example:**
```cpp
// Get 30 easy English words
auto words = provider.getWords("en", Difficulty::EASY, 30);

// Join to string
std::string targetString;
for (const auto& word : words) {
    targetString += word + " ";
}
```

---

### `isWordValidForDifficulty()` (Private)

Validate word untuk difficulty tertentu.

```cpp
bool isWordValidForDifficulty(const std::string& word, Difficulty difficulty)
```

| Difficulty | Validation |
|------------|------------|
| EASY | `word.length() <= 6` |
| MEDIUM | `word.length() <= 10` |
| HARD | `word.length() <= 14` |
| PROGRAMMER | Always `true` |

---

## 📄 Word Database Format

### File Format

- Plain text file
- One word per line
- UTF-8 encoding recommended
- Non-ASCII characters are sanitized

### Example: `assets/en.txt`

```
as
that
have
with
from
what
about
which
```

### Example: `assets/id.txt`

```
sebagai
saya
bahwa
adalah
untuk
dengan
mereka
```

### Example: `assets/prog.txt`

```
int
return
#include <iostream>
std::vector<int>
if (condition)
for (int i=0; i<10; i++)
using namespace std;
```

---

## 💡 Usage Examples

### Basic Usage

```cpp
#include "TextProvider.h"
#include <iostream>

int main() {
    TextProvider provider;
    
    // Load all languages
    provider.loadWords("en", "assets/en.txt");
    provider.loadWords("id", "assets/id.txt");
    provider.loadWords("prog", "assets/prog.txt");
    
    // Get words for game
    auto words = provider.getWords("en", Difficulty::EASY, 20);
    
    // Display
    for (const auto& word : words) {
        std::cout << word << " ";
    }
    std::cout << std::endl;
    
    return 0;
}
```

### With Difficulty Selection

```cpp
std::vector<std::string> getGameWords(
    TextProvider& provider,
    const std::string& language,
    Difficulty diff,
    int duration
) {
    // Estimate word count based on duration
    int avgWPM = 40;  // Assumed average
    int wordCount = (avgWPM * duration) / 60;
    wordCount = std::max(20, wordCount);  // Minimum 20 words
    
    return provider.getWords(language, diff, wordCount);
}

// Usage
auto words = getGameWords(provider, "en", Difficulty::MEDIUM, 60);
```

### Programmer Mode

```cpp
// Programmer mode has no length filter
auto syntaxPatterns = provider.getWords("prog", Difficulty::PROGRAMMER, 50);

// May include long patterns like:
// "std::map<std::string, std::vector<int>>"
// "#include <algorithm>"
// "for (auto it = vec.begin(); it != vec.end(); ++it)"
```

---

## 🔧 Word Sanitization

Words are sanitized during loading:

```cpp
std::string sanitize(const std::string& word) {
    std::string result;
    for (char c : word) {
        // Only keep printable ASCII
        if (c >= 32 && c <= 126) {
            result += c;
        }
    }
    return result;
}
```

**Removes:**
- BOM (Byte Order Mark)
- Non-printable characters
- Extended Unicode (keeps ASCII only)

**Why?**
- Prevent terminal corruption
- Ensure consistent display
- Keyboard-typeable characters only

---

## 📊 Statistics

| Database | Words | Avg Length |
|----------|-------|------------|
| `en.txt` | 1000+ | 4-6 chars |
| `id.txt` | 1000+ | 6-8 chars |
| `prog.txt` | 200+ | Variable |

---

## 📚 Related Documentation

- [[API-Reference]] - Overview
- [[API-GameEngine]] - Uses TextProvider for words
- [[Game-Mechanics]] - Difficulty explanations

---

**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ API GameUI|API-GameUI]] • [[API ProgressManager ▶|API-ProgressManager]]

</div>

