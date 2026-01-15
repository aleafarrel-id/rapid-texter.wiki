# ⚙️ API: SettingsManager

Dokumentasi lengkap untuk class `SettingsManager` - manager untuk pengaturan user persisten.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Class Declaration](#-class-declaration)
- [Methods](#-methods)
- [Settings](#-settings)
- [File Format](#-file-format)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/SettingsManager.h` |
| **Implementation** | `src/SettingsManager.cpp` |
| **Type** | Static class |
| **Purpose** | Menyimpan pengaturan user yang persisten |

**Features:**
- Load/save settings dari/ke file JSON
- Getter/setter untuk setiap setting
- Auto-create file jika tidak ada
- Cross-platform file paths

---

## 📖 Class Declaration

```cpp
class SettingsManager {
public:
    static bool load();
    static bool save();
    
    static bool getSfxEnabled();
    static void setSfxEnabled(bool enabled);
    
    static int getDefaultDuration();
    static void setDefaultDuration(int duration);

private:
    static bool sfxEnabled;
    static int defaultDuration;
    static bool isLoaded;
    static std::string filename;
    
    static std::string getDataDirectory();
};
```

---

## 📗 Methods

### `load()`

Memuat settings dari file JSON.

```cpp
static bool load()
```

**Returns:** 
- `true` jika berhasil load dari file
- `false` jika file tidak ada (menggunakan default)

**Default Values:**
| Setting | Default |
|---------|---------|
| `sfx_enabled` | `true` |
| `default_duration` | `30` |

---

### `save()`

Menyimpan settings ke file JSON.

```cpp
static bool save()
```

**Returns:**
- `true` jika berhasil menyimpan
- `false` jika gagal membuka file

---

### `getSfxEnabled()`

Mendapatkan status SFX.

```cpp
static bool getSfxEnabled()
```

**Returns:** `true` jika SFX enabled

---

### `setSfxEnabled()`

Mengatur status SFX dan langsung menyimpan ke file.

```cpp
static void setSfxEnabled(bool enabled)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `enabled` | bool | Status SFX yang baru |

**Behavior:**
1. Update internal state
2. Auto-save ke file

---

### `getDefaultDuration()`

Mendapatkan durasi default.

```cpp
static int getDefaultDuration()
```

**Returns:** Durasi dalam detik (-1 untuk unlimited)

---

### `setDefaultDuration()`

Mengatur durasi default dan langsung menyimpan ke file.

```cpp
static void setDefaultDuration(int duration)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `duration` | int | Durasi dalam detik (-1 untuk unlimited) |

**Valid Values:**
- `15`, `30`, `60` - Preset durations
- `-1` - Unlimited
- Any positive integer - Custom duration

---

## ⚙️ Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `sfx_enabled` | bool | `true` | Sound effects on/off |
| `default_duration` | int | `30` | Default game duration (seconds) |

---

## 📁 File Locations

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\RapidTexter\settings.json` |
| Linux | `~/.local/share/RapidTexter/settings.json` |

**Directory Creation:**
- SettingsManager akan auto-create directory jika tidak ada
- Parent directories juga akan dibuat otomatis

---

## 📄 File Format

Settings disimpan dalam format JSON:

```json
{
    "sfx_enabled": true,
    "default_duration": 30
}
```

---

## 💡 Usage Examples

### Loading Settings at Startup

```cpp
#include "SettingsManager.h"

int main() {
    // Load settings (or use defaults if file doesn't exist)
    SettingsManager::load();
    
    // Check if SFX is enabled
    if (SettingsManager::getSfxEnabled()) {
        SFXManager::preload();
    }
    
    GameEngine engine;
    engine.run();
    
    return 0;
}
```

### Toggling SFX

```cpp
#include "SettingsManager.h"

void toggleSFX() {
    bool current = SettingsManager::getSfxEnabled();
    SettingsManager::setSfxEnabled(!current);  // Auto-saves
    
    std::cout << "SFX is now " << (!current ? "ON" : "OFF") << "\n";
}
```

### Getting Default Duration

```cpp
#include "SettingsManager.h"

int getGameDuration() {
    int duration = SettingsManager::getDefaultDuration();
    
    if (duration == -1) {
        std::cout << "Duration: Unlimited\n";
    } else {
        std::cout << "Duration: " << duration << " seconds\n";
    }
    
    return duration;
}
```

### Complete Settings Menu

```cpp
void showSettingsMenu() {
    SettingsManager::load();
    
    std::cout << "=== SETTINGS ===\n";
    std::cout << "[S] Sound Effects: " 
              << (SettingsManager::getSfxEnabled() ? "ON" : "OFF") << "\n";
    std::cout << "[D] Default Duration: ";
    
    int dur = SettingsManager::getDefaultDuration();
    if (dur == -1) {
        std::cout << "Unlimited\n";
    } else {
        std::cout << dur << "s\n";
    }
    
    std::cout << "\nPress key to toggle setting...\n";
}
```

---

## 🔄 Integration Flow

```
User toggles SFX
      ↓
SFXManager::toggle()
      ↓
SettingsManager::setSfxEnabled()
      ↓
SettingsManager::save()
      ↓
settings.json updated
```

---

## 📚 Related Documentation

- [[API-Reference]] - Overview semua classes
- [[API-SFXManager]] - Sound effects manager
- [[API-ProgressManager]] - Progress persistence

---

**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ API SFXManager|API-SFXManager]] • [[API Stats ▶|API-Stats]]

</div>

