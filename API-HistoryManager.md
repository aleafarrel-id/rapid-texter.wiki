# 📜 API: HistoryManager

Dokumentasi lengkap untuk class `HistoryManager` - manager untuk menyimpan history permainan.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Data Structures](#-data-structures)
- [Class Declaration](#-class-declaration)
- [Constructor](#-constructor)
- [Methods](#-methods)
- [File Format](#-file-format)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/HistoryManager.h` |
| **Implementation** | `src/HistoryManager.cpp` |
| **Purpose** | Menyimpan dan mengelola history permainan |
| **Format** | JSON file |

**Features:**
- Save entry baru ke history
- Load history dari file JSON
- Pagination support (untuk tampilan terminal)
- Auto-save setiap kali ada entry baru
- Clear history option

---

## 📊 Data Structures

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
    double timeElapsed;       // Waktu sesi dalam detik
    
    HistoryEntry() : wpm(0), accuracy(0), targetWPM(0), errors(0), timeElapsed(0.0) {}
};
```

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `wpm` | double | Words Per Minute hasil |
| `accuracy` | double | Persentase akurasi (0-100) |
| `targetWPM` | int | Target WPM untuk pass level |
| `errors` | int | Jumlah kesalahan |
| `difficulty` | string | Level kesulitan |
| `language` | string | Bahasa yang digunakan |
| `mode` | string | Mode permainan |
| `timestamp` | string | Waktu permainan |
| `timeElapsed` | double | Durasi sesi dalam detik |

---

## 📖 Class Declaration

```cpp
class HistoryManager {
public:
    HistoryManager();
    
    void saveEntry(const HistoryEntry& entry);
    bool loadHistory();
    bool saveHistory();
    std::vector<HistoryEntry> getPage(int pageNumber, int pageSize = 5);
    int getTotalPages(int pageSize = 5);
    int getTotalEntries();
    void clearHistory();

private:
    std::vector<HistoryEntry> entries;
    std::string filename;
    
    std::string getCurrentTimestamp();
};
```

---

## 🔧 Constructor

### `HistoryManager()`

Initialize dan load existing history.

```cpp
HistoryManager()
```

**Behavior:**
1. Set filename ke path platform-specific
2. Call `loadHistory()` untuk load data existing
3. Jika file tidak ada, start dengan empty list

**File Locations:**

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\RapidTexter\history.json` |
| Linux | `~/.local/share/RapidTexter/history.json` |

---

## 📗 Methods

### `saveEntry()`

Menyimpan entry baru ke history.

```cpp
void saveEntry(const HistoryEntry& entry)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `entry` | HistoryEntry | Entry yang akan disimpan |

**Behavior:**
1. Tambah timestamp ke entry (jika kosong)
2. Insert entry ke awal list (terbaru di atas)
3. Auto-save ke file

---

### `loadHistory()`

Load history dari file JSON.

```cpp
bool loadHistory()
```

**Returns:** `true` jika berhasil, `false` jika file tidak ada atau error

**Behavior:**
- Parse JSON file
- Populate `entries` vector
- Return false jika file tidak ditemukan (bukan error)

---

### `saveHistory()`

Save history ke file JSON.

```cpp
bool saveHistory()
```

**Returns:** `true` jika berhasil, `false` jika gagal write

---

### `getPage()`

Mendapatkan entries untuk halaman tertentu.

```cpp
std::vector<HistoryEntry> getPage(int pageNumber, int pageSize = 5)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pageNumber` | int | - | Nomor halaman (1-based) |
| `pageSize` | int | 5 | Jumlah entry per halaman |

**Returns:** Vector berisi entries untuk halaman tersebut

**Notes:**
- Halaman 1 = entry paling baru
- Pagination membantu menampilkan history secara bertahap di terminal

---

### `getTotalPages()`

Menghitung total halaman yang tersedia.

```cpp
int getTotalPages(int pageSize = 5)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pageSize` | int | 5 | Jumlah entry per halaman |

**Returns:** Jumlah total halaman

---

### `getTotalEntries()`

Mendapatkan total jumlah entry.

```cpp
int getTotalEntries()
```

**Returns:** Jumlah total entry

---

### `clearHistory()`

Menghapus semua history.

```cpp
void clearHistory()
```

**Behavior:**
1. Clear `entries` vector
2. Save file kosong

---

## 📄 File Format

History disimpan dalam format JSON:

```json
{
    "entries": [
        {
            "wpm": 55.5,
            "accuracy": 92.3,
            "targetWPM": 60,
            "errors": 3,
            "difficulty": "Medium",
            "language": "EN",
            "mode": "Campaign",
            "timestamp": "31/12/2025 19:30:00",
            "timeElapsed": 45.2
        },
        {
            "wpm": 42.0,
            "accuracy": 85.0,
            "targetWPM": 40,
            "errors": 7,
            "difficulty": "Easy",
            "language": "ID",
            "mode": "Manual",
            "timestamp": "31/12/2025 18:45:00",
            "timeElapsed": 28.7
        }
    ]
}
```

---

## 💡 Usage Examples

### Saving a New Entry

```cpp
#include "HistoryManager.h"

void saveGameResult(double wpm, double accuracy, int errors, double timeElapsed) {
    HistoryManager history;
    
    HistoryEntry entry;
    entry.wpm = wpm;
    entry.accuracy = accuracy;
    entry.errors = errors;
    entry.timeElapsed = timeElapsed;  // Waktu sesi dalam detik
    entry.difficulty = "Medium";
    entry.language = "EN";
    entry.mode = "Campaign";
    // timestamp akan di-generate otomatis
    
    history.saveEntry(entry);
}
```

### Displaying History with Pagination

```cpp
#include "HistoryManager.h"

void displayHistory(int page) {
    HistoryManager history;
    
    int totalPages = history.getTotalPages(5);
    auto entries = history.getPage(page, 5);
    
    std::cout << "=== History Page " << page << "/" << totalPages << " ===\n";
    
    for (const auto& entry : entries) {
        std::cout << entry.timestamp << " - "
                  << entry.wpm << " WPM, "
                  << entry.accuracy << "% accuracy\n";
    }
}
```

---

## 📚 Related Documentation

- [[API-Reference]] - Overview semua classes
- [[API-GameEngine]] - Uses HistoryManager
- [[API-SettingsManager]] - Settings persistence

---

**Last Updated:** January 2026

---

## 🔗 Navigasi

<div align="center">

[[◀ API ProgressManager|API-ProgressManager]] • [[API SFXManager ▶|API-SFXManager]]

</div>

