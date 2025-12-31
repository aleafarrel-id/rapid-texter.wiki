# 🔊 API: SFXManager

Dokumentasi lengkap untuk class `SFXManager` - manager untuk sound effects.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Class Declaration](#-class-declaration)
- [Methods](#-methods)
- [Audio Files](#-audio-files)
- [Platform Support](#-platform-support)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/SFXManager.h` |
| **Implementation** | `src/SFXManager.cpp` |
| **Type** | Static class |
| **Purpose** | Mengelola pemutaran sound effects |

**Features:**
- Toggle SFX on/off dengan shortcut 'S'
- Playback true.wav (navigasi valid)
- Playback false.wav (input invalid / pagination mentok)
- Cross-platform audio support
- Preload untuk menghilangkan delay

---

## 📖 Class Declaration

```cpp
class SFXManager {
public:
    static void playTrue();
    static void playFalse();
    static void toggle();
    static bool isEnabled();
    static void preload();

private:
    static bool sfxEnabled;
    static bool settingsLoaded;
    static std::atomic<bool> buffersLoaded;
    static std::atomic<bool> isLoading;

#ifndef _WIN32
    static std::string audioPlayer;
    static bool audioPlayerDetected;
    static std::string detectAudioPlayer();
    static void playAudioLinux(const char* filename);
#endif
};
```

---

## 📗 Methods

### `playTrue()`

Play sound untuk aksi berhasil.

```cpp
static void playTrue()
```

**Trigger Conditions:**
- User berhasil berpindah halaman/menu
- Pagination berhasil (masih ada halaman)
- Input validasi berhasil

**Audio File:** `assets/true.wav`

---

### `playFalse()`

Play sound untuk aksi gagal.

```cpp
static void playFalse()
```

**Trigger Conditions:**
- User menekan tombol yang tidak valid
- Pagination sudah mentok (tidak ada halaman lagi)
- Input invalid

**Audio File:** `assets/false.wav`

---

### `toggle()`

Toggle status SFX On/Off.

```cpp
static void toggle()
```

**Behavior:**
1. Flip `sfxEnabled` boolean
2. Save setting ke file via SettingsManager
3. User dapat toggle dengan tombol 'S'

---

### `isEnabled()`

Cek apakah SFX sedang aktif.

```cpp
static bool isEnabled()
```

**Returns:** `true` jika SFX enabled, `false` jika disabled

---

### `preload()`

Preload audio system secara **asynchronous** untuk menghilangkan delay.

```cpp
static void preload()
```

**Purpose:**
- Memuat file WAV ke memory di background thread
- Menghilangkan "UI freeze" saat aplikasi baru dibuka
- Dipanggil di awal `main()` sebelum GameEngine diinisialisasi

**Behavior:**
- Spawns `std::thread` untuk membaca file dari disk
- Uses `std::atomic` flags untuk thread safety
- Otomatis menangani state jika audio diputar saat masih loading

---

## 🎵 Audio Files

| File | Purpose | Duration |
|------|---------|----------|
| `assets/true.wav` | Success sound | ~0.2s |
| `assets/false.wav` | Error sound | ~0.2s |

**Format:** WAV (uncompressed), untuk kompatibilitas maksimum

---

## 🖥️ Platform Support

### Windows

**Implementation:**
- Windows Multimedia API (`winmm.lib`)
- `PlaySound()` dengan flag `SND_ASYNC`
- Non-blocking playback

```cpp
// Internal implementation
PlaySound(TEXT("assets\\true.wav"), NULL, SND_FILENAME | SND_ASYNC);
```

### Linux

**Implementation:**
- Auto-detect audio player:
  1. `paplay` (PulseAudio) - preferred
  2. `aplay -q` (ALSA) - fallback
- Background playback dengan fork/exec

```cpp
// Internal implementation
system("paplay assets/true.wav &");
```

---

## 💡 Usage Examples

### Basic Usage

```cpp
#include "SFXManager.h"

void handleMenuInput(char key) {
    if (key == '1') {
        SFXManager::playTrue();  // Valid input
        // navigate to next menu
    } else if (key == 'X') {
        SFXManager::playFalse(); // Invalid input
        // show error
    }
}
```

### Toggle SFX

```cpp
#include "SFXManager.h"

void handleSettingsInput(char key) {
    if (key == 'S' || key == 's') {
        SFXManager::toggle();
        
        if (SFXManager::isEnabled()) {
            std::cout << "SFX: ON\n";
        } else {
            std::cout << "SFX: OFF\n";
        }
    }
}
```

### Preload at Startup

```cpp
#include "SFXManager.h"

int main() {
    // Preload audio asynchronously at startup
    SFXManager::preload();
    
    GameEngine engine;
    engine.run();
    
    return 0;
}
```

### Pagination with SFX Feedback

```cpp
void handlePagination(char key, int& currentPage, int totalPages) {
    if (key == 'N') {  // Next page
        if (currentPage < totalPages) {
            currentPage++;
            SFXManager::playTrue();
        } else {
            SFXManager::playFalse();  // Already at last page
        }
    }
    if (key == 'P') {  // Previous page
        if (currentPage > 1) {
            currentPage--;
            SFXManager::playTrue();
        } else {
            SFXManager::playFalse();  // Already at first page
        }
    }
}
```

---

## ⚙️ Integration with SettingsManager

SFXManager bekerja sama dengan SettingsManager untuk persistence:

```cpp
// SFX setting tersimpan di settings.json
{
    "sfx_enabled": true,
    "default_duration": 30
}
```

Saat `toggle()` dipanggil:
1. Update internal state
2. Call `SettingsManager::setSfxEnabled()`
3. SettingsManager auto-save ke file

---

## 📚 Related Documentation

- [[API-Reference]] - Overview semua classes
- [[API-SettingsManager]] - Settings persistence
- [[API-GameEngine]] - Uses SFXManager

---

**Last Updated:** December 2025
