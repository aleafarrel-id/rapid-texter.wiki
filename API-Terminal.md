# 🖥️ API: Terminal

Dokumentasi lengkap untuk class `Terminal` - cross-platform abstraction untuk operasi terminal.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Class Declaration](#-class-declaration)
- [Initialization Methods](#-initialization-methods)
- [Drawing Methods](#-drawing-methods)
- [Input Methods](#-input-methods)
- [Info Methods](#-info-methods)
- [Color Reference](#-color-reference)
- [Platform Details](#-platform-details)
- [Usage Examples](#-usage-examples)

---

## 🎯 Overview

| Aspect | Detail |
|--------|--------|
| **Header** | `include/Terminal.h` |
| **Implementation** | `src/Terminal.cpp` |
| **Platform** | Windows + Linux/macOS |

**Features:**
- Raw mode input (non-blocking, no echo)
- ANSI color support
- Cursor control (hide/show/move)
- Terminal size detection
- Clear screen
- Internal output buffering (optimization)

---

## 📖 Class Declaration

```cpp
class Terminal {
public:
    Terminal();
    ~Terminal();
    
    // Initialization
    void initialize();
    void cleanup();
    
    // Drawing & Rendering
    void clear();
    void setCursor(int x, int y);
    void setColor(Color color);
    void setBackgroundColor(Color color);
    void resetColor();
    void beep();
    void print(const std::string& text);
    void printAt(int x, int y, const std::string& text);
    void hideCursor();
    void showCursor();
    void flush();
    
    // Input Handling
    bool hasInput();
    char getInput();
    void enableRawMode();
    void disableRawMode();
    bool isCapsLockOn();
    
    // Terminal Info
    int getWidth();
    int getHeight();

private:
    std::ostringstream outputBuffer;
    
#ifdef _WIN32
    void* hStdin;
    void* hStdout;
    unsigned long originalMode;
#endif
};
```

---

## 🔧 Initialization Methods

### `Terminal()`

**Constructor** - Initialize member variables.

```cpp
Terminal()
```

**Behavior:**
- Initialize platform-specific handles (Windows) atau termios (Linux)
- Does NOT configure terminal yet (call `initialize()` for that)

---

### `~Terminal()`

**Destructor** - Cleanup terminal state.

```cpp
~Terminal()
```

**Behavior:**
- Automatically call `cleanup()`
- Restore terminal to original state

---

### `initialize()`

Configure terminal untuk aplikasi.

```cpp
void initialize()
```

**Windows:**
1. Get console handles (`GetStdHandle`)
2. Save original console mode
3. Enable Virtual Terminal Processing (ANSI support)
4. Enable raw mode

**Linux:**
1. Save original termios
2. Enable raw mode (no echo, no canonical)

**Common:**
1. Enter alternate screen buffer (`\033[?1049h`)
2. Hide cursor

> ⚠️ **Must Call:** Sebelum menggunakan Terminal operations.

---

### `cleanup()`

Restore terminal ke state original.

```cpp
void cleanup()
```

**Comprehensive Reset:**
1. Reset SGR attributes (`\033[0m`)
2. Reset scroll region (`\033[r`)
3. Reset character set (`\033(B`)
4. Show cursor (`\033[?25h`)
5. Reset cursor style (`\033[0 q`)
6. Clear screen (`\033[2J`)
7. Home position (`\033[H`)
8. Exit alternate screen (`\033[?1049l`)
9. Restore window title
10. Flush all commands

**Platform-Specific:**
- Windows: Restore via `SetConsoleMode`
- Linux: Restore via `tcsetattr`

> ℹ️ Auto-called by destructor.

---

## 🎨 Drawing Methods

### `clear()`

Clear entire terminal screen.

```cpp
void clear()
```

**ANSI Code:** `\033[2J\033[H`
- `2J`: Clear screen
- `H`: Move cursor to home (1,1)

**Note:** Immediately flushed (critical operation).

---

### `setCursor(int x, int y)`

Set cursor position.

```cpp
void setCursor(int x, int y)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | int | Column (1-based) |
| `y` | int | Row (1-based) |

**ANSI Code:** `\033[<y>;<x>H`

**Example:**
```cpp
terminal.setCursor(10, 5);  // Column 10, Row 5
terminal.print("Hello");
```

---

### `setColor(Color color)`

Set foreground text color.

```cpp
void setColor(Color color)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `color` | Color | Enum value |

**Example:**
```cpp
terminal.setColor(Color::GREEN);
terminal.print("Success!");
terminal.resetColor();
```

---

### `setBackgroundColor(Color color)`

Set background color.

```cpp
void setBackgroundColor(Color color)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `color` | Color | Enum value |

---

### `resetColor()`

Reset all colors to default.

```cpp
void resetColor()
```

**ANSI Code:** `\033[0m`

---

### `beep()`

Play system beep sound.

```cpp
void beep()
```

**ANSI Code:** `\007` (BEL character)

---

### `print(const std::string& text)`

Print text at current cursor position.

```cpp
void print(const std::string& text)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | string | Text to print |

> ⚠️ **Note:** Output is buffered. Call `flush()` to display.

---

### `printAt(int x, int y, const std::string& text)`

Print text at specific position.

```cpp
void printAt(int x, int y, const std::string& text)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | int | Column |
| `y` | int | Row |
| `text` | string | Text to print |

Equivalent to:
```cpp
terminal.setCursor(x, y);
terminal.print(text);
```

---

### `hideCursor()`

Hide terminal cursor.

```cpp
void hideCursor()
```

**ANSI Code:** `\033[?25l`

---

### `showCursor()`

Show terminal cursor.

```cpp
void showCursor()
```

**ANSI Code:** `\033[?25h`

---

### `flush()`

Flush internal buffer to screen.

```cpp
void flush()
```

**Purpose:** Memaksa output buffer untuk langsung ditampilkan.

**Usage:** Dipanggil di akhir setiap frame rendering untuk performa optimal.

**Example:**
```cpp
terminal.setCursor(1, 1);
terminal.setColor(Color::CYAN);
terminal.print("Frame rendered");
terminal.resetColor();
terminal.flush();  // NOW content appears
```

---

## ⌨️ Input Methods

### `hasInput()`

Check if input available (non-blocking).

```cpp
bool hasInput()
```

**Returns:** `true` if key is pressed

**Platform:**
- Windows: `_kbhit()`
- Linux: `select()` with 0 timeout

---

### `getInput()`

Read one character from input.

```cpp
char getInput()
```

**Returns:** Character code

**Platform:**
- Windows: `_getch()`
- Linux: `read(STDIN_FILENO, ...)`

**Special Keys:**
| Code | Key |
|------|-----|
| 27 | ESC |
| 9 | TAB |
| 13 | ENTER |
| 127, 8 | BACKSPACE |

---

### `enableRawMode()`

Enable raw mode (no echo, no line buffering).

```cpp
void enableRawMode()
```

**Effect:**
- Characters available immediately (no ENTER needed)
- Input not echoed to screen
- Special keys can be captured

---

### `disableRawMode()`

Disable raw mode (restore normal mode).

```cpp
void disableRawMode()
```

**Usage:** Temporarily disable for external script execution.

---

### `isCapsLockOn()`

Check if Caps Lock is currently active.

```cpp
bool isCapsLockOn()
```

**Returns:** `true` if Caps Lock is on, `false` otherwise

**Platform:**
- Windows: `GetKeyState(VK_CAPITAL) & 0x0001`
- Linux: X11 keyboard state query via `XkbGetIndicatorState()`

**Usage Example:**
```cpp
if (terminal.isCapsLockOn()) {
    // Show warning indicator bahwa Caps Lock aktif
    terminal.setColor(Color::YELLOW);
    terminal.print("[CAPS LOCK]");
}
```

---

## ℹ️ Info Methods

### `getWidth()`

Get terminal width.

```cpp
int getWidth()
```

**Returns:** Width in columns

**Platform:**
- Windows: `GetConsoleScreenBufferInfo`
- Linux: `ioctl(TIOCGWINSZ)`

---

### `getHeight()`

Get terminal height.

```cpp
int getHeight()
```

**Returns:** Height in rows

---

## 🎨 Color Reference

### Color Enum

```cpp
enum class Color {
    DEFAULT,    // Warna default terminal
    RED,        // Merah (error/salah)
    GREEN,      // Hijau (benar/sukses)
    YELLOW,     // Kuning (warning/cursor)
    BLUE,       // Biru (header/accent)
    CYAN,       // Cyan (highlight)
    MAGENTA,    // Magenta (accent)
    WHITE,      // Putih (normal)
    BLACK       // Hitam
};
```

### ANSI Color Codes

| Color | Foreground | Background |
|-------|------------|------------|
| BLACK | 30 | 40 |
| RED | 31 | 41 |
| GREEN | 32 | 42 |
| YELLOW | 33 | 43 |
| BLUE | 34 | 44 |
| MAGENTA | 35 | 45 |
| CYAN | 36 | 46 |
| WHITE | 37 | 47 |
| DEFAULT | 39 | 49 |

---

## 🖥️ Platform Details

### Windows Implementation

```cpp
#ifdef _WIN32
    #include <windows.h>
    #include <conio.h>
    
    // Console handles
    HANDLE hStdin = GetStdHandle(STD_INPUT_HANDLE);
    HANDLE hStdout = GetStdHandle(STD_OUTPUT_HANDLE);
    
    // Enable VT processing for ANSI support
    DWORD mode;
    GetConsoleMode(hStdout, &mode);
    SetConsoleMode(hStdout, mode | ENABLE_VIRTUAL_TERMINAL_PROCESSING);
    
    // Raw mode
    SetConsoleMode(hStdin, 0);
    
    // Input check
    if (_kbhit()) {
        char c = _getch();
    }
    
    // Terminal size
    CONSOLE_SCREEN_BUFFER_INFO csbi;
    GetConsoleScreenBufferInfo(hStdout, &csbi);
    int width = csbi.srWindow.Right - csbi.srWindow.Left + 1;
    int height = csbi.srWindow.Bottom - csbi.srWindow.Top + 1;
#endif
```

### Linux/macOS Implementation

```cpp
#ifndef _WIN32
    #include <termios.h>
    #include <unistd.h>
    #include <sys/ioctl.h>
    #include <sys/select.h>
    
    struct termios originalTermios;
    
    // Save original
    tcgetattr(STDIN_FILENO, &originalTermios);
    
    // Raw mode
    struct termios raw = originalTermios;
    raw.c_lflag &= ~(ECHO | ICANON);
    tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
    
    // Input check (non-blocking)
    fd_set fds;
    FD_ZERO(&fds);
    FD_SET(STDIN_FILENO, &fds);
    struct timeval tv = {0, 0};
    if (select(STDIN_FILENO + 1, &fds, NULL, NULL, &tv) > 0) {
        char c;
        read(STDIN_FILENO, &c, 1);
    }
    
    // Terminal size
    struct winsize ws;
    ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws);
    int width = ws.ws_col;
    int height = ws.ws_row;
#endif
```

### Alternate Screen Buffer

| Action | Escape Code |
|--------|-------------|
| Enter | `\033[?1049h` |
| Exit | `\033[?1049l` |

**Purpose:** Create isolated screen, prevent game output from polluting terminal history.

---

## 💡 Usage Examples

### Basic Usage

```cpp
#include "Terminal.h"

int main() {
    Terminal term;
    term.initialize();
    
    // Clear and draw
    term.clear();
    term.setCursor(10, 5);
    term.setColor(Color::GREEN);
    term.print("Hello, World!");
    term.resetColor();
    term.flush();
    
    // Wait for input
    while (!term.hasInput()) {}
    char c = term.getInput();
    
    term.cleanup();
    return 0;
}
```

### Drawing Box

```cpp
void drawBox(Terminal& term, int x, int y, int w, int h) {
    term.setColor(Color::CYAN);
    
    // Top border
    term.setCursor(x, y);
    term.print("+" + std::string(w-2, '-') + "+");
    
    // Sides
    for (int i = 1; i < h-1; i++) {
        term.setCursor(x, y + i);
        term.print("|");
        term.setCursor(x + w - 1, y + i);
        term.print("|");
    }
    
    // Bottom border
    term.setCursor(x, y + h - 1);
    term.print("+" + std::string(w-2, '-') + "+");
    
    term.resetColor();
    term.flush();
}
```

### Real-time Input Loop

```cpp
while (running) {
    // Check for input
    if (term.hasInput()) {
        char c = term.getInput();
        if (c == 27) {  // ESC
            running = false;
        } else {
            processKey(c);
        }
    }
    
    // Render
    renderFrame(term);
    term.flush();
    
    // Frame delay
    std::this_thread::sleep_for(std::chrono::milliseconds(33));
}
```

---

## 📚 Related Documentation

- [[API-Reference]] - Overview
- [[API-GameUI]] - UI rendering (uses Terminal)
- [[API-GameEngine]] - Main controller

---

**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ API GameEngine|API-GameEngine]] • [[API GameUI ▶|API-GameUI]]

</div>

