# 📁 Project Structure

Dokumentasi struktur folder dan file dari project **Rapid Texter** secara mendetail.

---

## 📋 Daftar Isi

- [Tree Structure](#-tree-structure)
- [Root Configuration Files](#-root-configuration-files)
- [Assets Folder](#-assets-folder)
- [Resources Folder](#-resources-folder)
- [Roll Folder (Easter Egg)](#-roll-folder-easter-egg)
- [Include Folder (Headers)](#-include-folder-headers)
- [Src Folder (Implementation)](#-src-folder-implementation)
- [Build System Architecture](#-build-system-architecture)
- [Design Principles](#-design-principles)

---

## 🌲 Tree Structure

```
rapid-texter/
│
├── 📄 .gitignore                 # Git ignore configuration
├── 📄 CMakeLists.txt             # CMake build configuration
├── 📄 LICENSE                    # MIT License file
├── 📄 README.md                  # Project documentation
├── 📄 create_appimage.sh         # Linux AppImage builder script
├── 📄 make_installer.nsi         # Windows NSIS installer script
│
├── 📂 assets/                    # Word database & sound effects
│   ├── en.txt                    # English word dictionary (1000+ words)
│   ├── id.txt                    # Indonesian word dictionary (1000+ words)
│   ├── prog.txt                  # Programming syntax database (C++ keywords)
│   ├── true.wav                  # SFX untuk aksi berhasil
│   └── false.wav                 # SFX untuk aksi gagal/invalid
│
├── 📂 resources/                 # Windows resource files
│   ├── app.rc                    # Windows resource script (icon + metadata)
│   ├── app_icon.ico              # Windows executable icon
│   └── app_icon.png              # PNG icon for AppImage
│
├── 📂 roll/                      # Easter egg assets
│   ├── roll.wav                  # Rick Astley audio file
│   ├── astley.txt                # ASCII art animation frames
│   ├── roll.ps1                  # PowerShell Rick Roll player (Windows)
│   └── roll.sh                   # Bash Rick Roll player (Linux)
│
├── 📂 include/                   # C++ Header files
│   ├── GameEngine.h              # Main game engine and state machine
│   ├── GameUI.h                  # UI rendering utilities
│   ├── HistoryManager.h          # Game history persistence
│   ├── ProgressManager.h         # Campaign progress persistence
│   ├── SFXManager.h              # Sound effects manager
│   ├── SettingsManager.h         # User settings persistence
│   ├── Stats.h                   # Statistics calculation struct
│   ├── Terminal.h                # Cross-platform terminal wrapper
│   └── TextProvider.h            # Word database provider
│
└── 📂 src/                       # C++ Implementation files
    ├── GameEngine.cpp            # Game logic implementation
    ├── GameUI.cpp                # UI rendering implementation
    ├── HistoryManager.cpp        # History save/load implementation
    ├── ProgressManager.cpp       # Progress save/load implementation
    ├── SFXManager.cpp            # Sound effects implementation
    ├── SettingsManager.cpp       # Settings save/load implementation
    ├── Terminal.cpp              # Terminal API implementation
    ├── TextProvider.cpp          # Word filtering and selection
    └── main.cpp                  # Application entry point
```

---

## 🔧 Root Configuration Files

### `.gitignore`

**Purpose:** Menentukan file/folder yang diabaikan oleh Git.

**Contents:**
- Build artifacts (`.ninja`, `CMakeFiles/`, `*.o`, `*.obj`)
- IDE configurations (`.vscode/`, `.vs/`)
- Compiled executables (`RapidTexter.exe`)
- Progress data (`progress.json`)
- Distribution files (`*.AppImage`, `build_linux/`, `AppDir/`)

---

### `CMakeLists.txt`

**Purpose:** Konfigurasi build system untuk CMake.

**Key Features:**
| Feature | Description |
|---------|-------------|
| Cross-platform | Windows (MSVC, MinGW) dan Linux (GCC, Clang) |
| Resource embedding | Auto-embed icon di Windows executable |
| Static linking | Portable executable (Windows) |
| Asset copying | Auto-copy `assets/`, `roll/`, `resources/` |
| Library linking | `winmm`, `Shell32` (Windows) atau `Threads` (Linux) |

**Build Process:**
```bash
cmake CMakeLists.txt
cmake --build .
```

---

### `LICENSE`

**Type:** MIT License  
**Author:** Alea Farrel  
**Year:** 2025  
**Permissions:** Open source, bebas digunakan, dimodifikasi, dan didistribusikan.

---

### `create_appimage.sh`

**Purpose:** Script untuk membuat distribusi AppImage di Linux.

**Process:**
1. Download `appimagetool` (jika belum ada)
2. Compile project dengan CMake
3. Setup struktur `AppDir/`
4. Copy executable dan assets
5. Setup icon dan `.desktop` file
6. Package menjadi `RapidTexter-x86_64.AppImage`

**Smart Launcher:**
- Dari terminal → langsung run game
- Double-click dari GUI → auto-open terminal dulu

---

### `make_installer.nsi`

**Purpose:** Script untuk membuat installer Windows menggunakan NSIS.

**Features:**
| Feature | Description |
|---------|-------------|
| Modern UI | Wizard interface |
| License agreement | MIT License display |
| Custom location | User-selectable install path |
| Shortcuts | Start Menu + Desktop |
| Uninstaller | Auto-generated |
| Registry | Add/Remove Programs integration |

---

## 📦 Assets Folder

### `assets/en.txt`

**Purpose:** Database kata Bahasa Inggris

| Aspect | Detail |
|--------|--------|
| Total words | 1000+ common English words |
| Range | 2-9 characters per word |
| Format | Plain text, satu kata per baris |

**Sample:**
```
as
that
have
with
from
```

---

### `assets/id.txt`

**Purpose:** Database kata Bahasa Indonesia

| Aspect | Detail |
|--------|--------|
| Total words | 1000+ kata umum |
| Range | 2-12 karakter per kata |
| Format | Plain text, satu kata per baris |

**Sample:**
```
sebagai
saya
bahwa
adalah
untuk
```

---

### `assets/prog.txt`

**Purpose:** Database sintaks programming (C++)

| Content Type | Examples |
|--------------|----------|
| Keywords | `int`, `return`, `class`, `public` |
| Standard library | `std::vector`, `std::cout` |
| Syntax patterns | `#include <iostream>` |
| Operators | `++`, `--`, `+=`, `==` |
| Control structures | `if`, `else`, `for`, `while` |

**Special:** Tidak ada filter panjang kata.

---

### `assets/true.wav`

**Purpose:** Sound effect untuk aksi berhasil

| Aspect | Detail |
|--------|--------|
| Format | WAV (uncompressed) |
| Duration | ~0.2 seconds |
| Trigger | Navigasi berhasil, input valid |

---

### `assets/false.wav`

**Purpose:** Sound effect untuk aksi gagal

| Aspect | Detail |
|--------|--------|
| Format | WAV (uncompressed) |
| Duration | ~0.2 seconds |
| Trigger | Input invalid, pagination mentok |

---

## 🎨 Resources Folder

### `resources/app.rc`

**Purpose:** Windows Resource Script untuk embed metadata dan icon.

**Components:**
1. **Icon Resource:** `IDI_ICON1` → `app_icon.ico`
2. **Version Information:**
   - File Version: `1.0.0.0`
   - Company: `Alea Farrel`
   - Description: `Rapid Texter - Terminal Typing Game`
   - Copyright: `2025 Alea Farrel`

---

### `resources/app_icon.ico`

**Purpose:** Windows icon file (multi-resolution)

| Aspect | Detail |
|--------|--------|
| Format | ICO |
| Resolutions | 16×16, 32×32, 48×48, 256×256 |
| Bit depth | 32-bit (transparency) |

**Usage:** Embedded ke executable, File Explorer, taskbar, installer.

---

### `resources/app_icon.png`

**Purpose:** PNG icon untuk Linux AppImage

| Aspect | Detail |
|--------|--------|
| Format | PNG |
| Resolution | 256×256 |
| Transparency | Yes |

**Usage:** `.DirIcon`, `hicolor/256x256/apps/`, application menu.

---

## 🎭 Roll Folder (Easter Egg)

### `roll/roll.wav`

**Purpose:** Audio file untuk Rick Roll easter egg

| Aspect | Detail |
|--------|--------|
| Song | "Never Gonna Give You Up" |
| Format | WAV (uncompressed) |
| Duration | ~30 seconds |
| Trigger | Complete Hard difficulty first time |

---

### `roll/astley.txt`

**Purpose:** ASCII art animation frames

| Aspect | Detail |
|--------|--------|
| Format | Plain text |
| Lines per frame | 32 |
| Total lines | ~3000 |
| Content | ASCII art dari video Rick Astley |

---

### `roll/roll.ps1`

**Purpose:** PowerShell script untuk Rick Roll di Windows

**Features:**
- ANSI Support via Virtual Terminal Processing
- Audio Playback via `System.Media.SoundPlayer`
- Frame Rate: ~30 FPS (33ms per frame)
- Interrupt Support: tekan tombol untuk skip
- Window Sizing: auto-resize ke 85×34

---

### `roll/roll.sh`

**Purpose:** Bash script untuk Rick Roll di Linux/macOS

**Features:**
- Audio via `paplay` (PulseAudio) atau `aplay` (ALSA)
- Non-blocking keyboard check
- Signal handling (SIGINT/SIGTERM)
- Compatible: Bash 4.0+, zsh

---

## 🔷 Include Folder (Headers)

### `include/GameEngine.h`

**Purpose:** Class utama yang mengelola seluruh aplikasi

**Key Components:**
| Component | Description |
|-----------|-------------|
| `GameState` enum | State Machine states |
| `GameEngine` class | Main controller |

**Responsibilities:**
- State Machine management
- User input handling
- UI/gameplay rendering
- Statistics calculation
- Campaign progression
- Easter egg logic

**Key Methods:**
- `run()` - Main loop
- `handleMenuMain()` - Main menu (Start, History, Quit)
- `handleMenuLanguage()` - Language selection
- `handleMenuDuration()` - Duration selection
- `handleMenuMode()` - Mode selection
- `handleMenuDifficulty()` - Difficulty selection
- `handleMenuHistory()` - History dengan pagination
- `gameLoop()` - Gameplay loop
- `showResults()` - Results screen
- `playRickRoll()` - Easter egg

📚 **Lihat [[API-GameEngine]] untuk dokumentasi lengkap**

---

### `include/GameUI.h`

**Purpose:** Helper class untuk rendering UI

**Key Methods:**
- `drawBox()` - Menggambar ASCII border box
- `printCentered()` - Print text di tengah
- `drawStatusBar()` - Status bar di bawah
- `getStringInput()` - Read user input

📚 **Lihat [[API-GameUI]] untuk dokumentasi lengkap**

---

### `include/Terminal.h`

**Purpose:** Cross-platform abstraksi untuk operasi terminal

**Key Components:**
| Component | Description |
|-----------|-------------|
| `Color` enum | ANSI terminal colors |
| `Terminal` class | Platform abstraction |

**Features:**
- Raw mode input
- ANSI color support
- Cursor control
- Terminal size detection
- Output buffering (optimization)

📚 **Lihat [[API-Terminal]] untuk dokumentasi lengkap**

---

### `include/TextProvider.h`

**Purpose:** Provider untuk word database

**Key Components:**
| Component | Description |
|-----------|-------------|
| `Difficulty` enum | EASY, MEDIUM, HARD, PROGRAMMER |
| `TextProvider` class | Word filtering/selection |

**Difficulty Filters:**
| Difficulty | Max Length |
|------------|------------|
| EASY | ≤6 chars |
| MEDIUM | ≤10 chars |
| HARD | ≤14 chars |
| PROGRAMMER | No filter |

📚 **Lihat [[API-TextProvider]] untuk dokumentasi lengkap**

---

### `include/ProgressManager.h`

**Purpose:** Progress persistence system

**Key Components:**
| Component | Description |
|-----------|-------------|
| `LanguageProgress` struct | Progress per bahasa |
| `ProgressManager` class | Save/load manager |

**Features:**
- Save/Load ke JSON
- Per-language tracking
- Unlock system
- Reset option

📚 **Lihat [[API-ProgressManager]] untuk dokumentasi lengkap**

---

### `include/Stats.h`

**Purpose:** Struktur data untuk statistik gameplay

**Data Members:**
| Member | Type | Description |
|--------|------|-------------|
| `wpm` | double | Words Per Minute |
| `accuracy` | double | Percentage (0-100) |
| `timeTaken` | double | Seconds |
| `totalKeystrokes` | int | All keys pressed |
| `correctKeystrokes` | int | Correct keys |
| `errors` | int | Error count |

📚 **Lihat [[API-Stats]] untuk dokumentasi lengkap**

---

### `include/HistoryManager.h`

**Purpose:** Manager untuk menyimpan history permainan

**Key Components:**
| Component | Description |
|-----------|-------------|
| `HistoryEntry` struct | Data satu entry history |
| `HistoryManager` class | Save/load history manager |

**Features:**
- Save/Load ke JSON
- Pagination support
- Auto-save setiap entry baru
- Clear history option

📚 **Lihat [[API-HistoryManager]] untuk dokumentasi lengkap**

---

### `include/SFXManager.h`

**Purpose:** Manager untuk sound effects

**Key Methods:**
- `playTrue()` - Play sound aksi berhasil
- `playFalse()` - Play sound aksi gagal
- `toggle()` - Toggle SFX on/off
- `isEnabled()` - Check status SFX
- `preload()` - Warm up audio subsystem

📚 **Lihat [[API-SFXManager]] untuk dokumentasi lengkap**

---

### `include/SettingsManager.h`

**Purpose:** Manager untuk pengaturan user persisten

**Features:**
- Save/Load settings ke JSON
- SFX toggle persistence
- Default duration persistence
- Cross-platform file paths

**File Locations:**
| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\RapidTexter\settings.json` |
| Linux | `~/.local/share/RapidTexter/settings.json` |

📚 **Lihat [[API-SettingsManager]] untuk dokumentasi lengkap**

---

## 💻 Src Folder (Implementation)

### `src/GameEngine.cpp`

**Size:** ~1200 lines (largest file)

**Implementations:**
- State Machine Loop
- Menu Rendering
- Gameplay Loop
- Statistics Calculation
- Campaign Logic
- Rick Roll Integration

---

### `src/GameUI.cpp`

**Implementations:**
- Box Drawing (ASCII art border)
- Centered Text (auto horizontal centering)
- Status Bar (bottom info bar)
- String Input (with validation)

---

### `src/ProgressManager.cpp`

**Implementations:**
- Simple JSON Parser (custom, no external deps)
- Cross-platform File Paths
- Directory Creation
- Default Values

**File Locations:**
| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\RapidTexter\progress.json` |
| Linux | `~/.local/share/RapidTexter/progress.json` |

---

### `src/Terminal.cpp`

**Implementations:**

**Windows:**
- `GetStdHandle()` - Console handles
- `SetConsoleMode()` - Raw mode + VT processing
- `GetConsoleScreenBufferInfo()` - Terminal size
- `_kbhit()` / `_getch()` - Input

**Linux/macOS:**
- `tcgetattr()` / `tcsetattr()` - Terminal attributes
- `ioctl(TIOCGWINSZ)` - Window size
- `select()` - Non-blocking input

---

### `src/TextProvider.cpp`

**Implementations:**
- File Loading (line-by-line)
- Word Sanitization (remove non-ASCII)
- Difficulty Filtering (length constraints)
- Random Selection (`std::rand()`)

---

### `src/HistoryManager.cpp`

**Implementations:**
- JSON Parser untuk history entries
- Timestamp generation
- Pagination logic
- Cross-platform file paths

**File Locations:**
| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\RapidTexter\history.json` |
| Linux | `~/.local/share/RapidTexter/history.json` |

---

### `src/SFXManager.cpp`

**Implementations:**

**Windows:**
- `PlaySound()` dari Windows Multimedia API (winmm)
- Asynchronous playback dengan `SND_ASYNC`

**Linux:**
- Auto-detect audio player (`paplay` atau `aplay`)
- Background playback dengan fork/exec

---

### `src/SettingsManager.cpp`

**Implementations:**
- Simple JSON Parser
- Auto-create directory dan file
- Platform-specific file paths
- Default values (sfx: true, duration: 30s)

---

### `src/main.cpp`

**Size:** ~10 lines

```cpp
int main() {
    GameEngine engine;
    engine.run();
    return 0;
}
```

---

## 🏗️ Build System Architecture

```
CMakeLists.txt → CMake → Platform Detection
                   ↓
        ┌──────────┴──────────┐
        ↓                     ↓
    Windows               Linux
        ↓                     ↓
   Resource               Pure C++
   Compilation            Compilation
   (app.rc)                  ↓
        ↓                 Threading
   Static Linking         Library
   (MinGW)                   ↓
        ↓                     ↓
   Link winmm,           Link pthread
   Shell32                   ↓
        ↓                     ↓
        └──────────┬──────────┘
                   ↓
            Copy Assets
         (assets/, roll/,
          resources/)
                   ↓
            Final Binary
        (RapidTexter.exe /
         RapidTexter)
```

---

## 📊 File Statistics

| Category | Count | Lines |
|----------|-------|-------|
| Headers | 9 | ~900 |
| Implementation | 9 | ~3500 |
| Assets | 5 | 2000+ words + 2 WAV |
| Scripts | 4 | ~500 |
| Config | 5 | ~300 |
| **Total** | **32 files** | **~5200 lines** |

---

## 🎯 Design Principles

### 1. Separation of Concerns
- Game logic (`GameEngine`) ↔ UI (`GameUI`)
- Terminal API abstracts platform differences
- Data persistence (`ProgressManager`) independent

### 2. Cross-Platform Compatibility
- Conditional compilation (`#ifdef _WIN32`)
- Platform code isolated in `Terminal.cpp`
- Consistent API across platforms

### 3. No External Dependencies
- Pure C++17 standard library
- No Boost, SDL, ncurses
- Custom JSON parser
- Self-contained executable

### 4. Optimization Focus
- Output buffer batching
- Conditional rendering (resize detection)
- Minimal system calls

### 5. User Experience
- Responsive design
- Visual feedback (colors)
- Easter eggs
- Progress persistence

---

## 🔄 Data Flow Diagram

```
User Input
    ↓
Terminal.getInput()
    ↓
GameEngine.processInput()
    ↓
Stats.update()
    ↓
GameEngine.renderGame()
    ↓
GameUI.drawBox/printCentered
    ↓
Terminal.print/setColor
    ↓
Terminal.flush() (buffered)
    ↓
Screen Output
```

---

## 📝 Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Files | PascalCase | `GameEngine.h` |
| Classes | PascalCase | `GameEngine` |
| Functions | camelCase | `handleMenuLanguage()` |
| Variables | camelCase | `currentState` |
| Constants/Enum | UPPER_CASE | `Color::RED` |

---

## 📚 Related Documentation

- [[Build-Guide]] - Cara compile
- [[API-Reference]] - Detail setiap class
- [[Contributing-Guide]] - Cara berkontribusi

---

**Last Updated:** December 2025  
**Maintained By:** Alea Farrel & Team

---

## 🔗 Navigasi

<div align="center">

[[◀ API Stats|API-Stats]] • [[Contributing Guide ▶|Contributing-Guide]]

</div>

