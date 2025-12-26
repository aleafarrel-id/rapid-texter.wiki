<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔨 Build Guide</h1>
<p>Panduan lengkap untuk compile <strong>Rapid Texter</strong> dari source code di berbagai platform.</p>
<hr>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-quick-start">Quick Start</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-windows-build">Windows Build</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-linux-build">Linux Build</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-macos-build">macOS Build</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-creating-distributions">Creating Distributions</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-advanced-configuration">Advanced Configuration</a></li>
</ul>
<hr>
<h2>🎯 Prerequisites</h2>
<h3>Required Tools</h3>

Tool | Minimum Version | Purpose
-- | -- | --
CMake | 3.10+ | Build system generator
C++ Compiler | C++17 support | Code compilation
Git | Any | Clone repository


<p><strong>Tested on:</strong> AMD Ryzen 7 4800H, 16GB RAM, SSD</p>
<hr>
<h3>Parallel Compilation</h3>
<p>Speed up builds dengan multi-threading:</p>
<pre><code class="language-bash"># Linux/macOS
cmake --build . -- -j$(nproc)

# Windows (MinGW)
cmake --build . -- -j%NUMBER_OF_PROCESSORS%

# Windows (MSVC)
cmake --build . -- /maxcpucount
</code></pre>
<hr>
<h2>📝 Build Checklist</h2>
<p>Before distributing, verify:</p>
<ul>
<li>[ ] Executable runs without dependencies</li>
<li>[ ] All assets (assets/, roll/, resources/) present</li>
<li>[ ] Icon visible in File Explorer / application menu</li>
<li>[ ] Rick Roll easter egg works (complete Hard mode)</li>
<li>[ ] Progress saves and loads correctly</li>
<li>[ ] Terminal resizing works smoothly</li>
<li>[ ] Keyboard input responsive</li>
<li>[ ] No crashes on exit</li>
<li>[ ] Clean terminal state after exit</li>
</ul>
<hr>
<h2>🎓 Next Steps</h2>
<p>After successful build:</p>
<ol>
<li><strong>Test thoroughly</strong> - Try all modes and difficulties</li>
<li><strong>Read API Reference</strong> - Understand codebase structure</li>
<li><strong>Check Contributing Guide</strong> - If you want to modify code</li>
<li><strong>Report issues</strong> - GitHub Issues tab for bugs</li>
</ol>
<hr>
<h2>📞 Need Help?</h2>
<ul>
<li><strong>GitHub Issues</strong>: <a href="https://github.com/aleafarrel-id/rapid-texter/issues">Report build problems</a></li>
<li><strong>Discussions</strong>: Ask questions in GitHub Discussions</li>
<li><strong>Email</strong>: Contact maintainers</li>
</ul>
<hr>
<p><strong>Last Updated:</strong> December 2025<br>
<strong>Build System Version:</strong> CMake 3.10+<br>
<strong>Tested Platforms:</strong> Windows 10/11, Ubuntu 20.04+, Fedora 35+, macOS 12+</p></body></html><!--EndFragment-->
</body>
</html># 🔨 Build Guide

Panduan lengkap untuk compile **Rapid Texter** dari source code di berbagai platform.

---

## 📋 Table of Contents

- [[Prerequisites](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-prerequisites)](#-prerequisites)
- [[Quick Start](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-quick-start)](#-quick-start)
- [[Windows Build](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-windows-build)](#-windows-build)
- [[Linux Build](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-linux-build)](#-linux-build)
- [[macOS Build](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-macos-build)](#-macos-build)
- [[Creating Distributions](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-creating-distributions)](#-creating-distributions)
- [[Troubleshooting](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-troubleshooting)](#-troubleshooting)
- [[Advanced Configuration](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-advanced-configuration)](#-advanced-configuration)

---

## 🎯 Prerequisites

### Required Tools

| Tool | Minimum Version | Purpose |
|------|----------------|---------|
| **CMake** | 3.10+ | Build system generator |
| **C++ Compiler** | C++17 support | Code compilation |
| **Git** | Any | Clone repository |

### Platform-Specific Requirements

#### 🪟 Windows

**Option 1: MinGW (Recommended for Portability)**
- [[MinGW-w64](https://www.mingw-w64.org/downloads/)](https://www.mingw-w64.org/downloads/)
- Produces portable static executables

**Option 2: Visual Studio**
- [[Visual Studio 2019 or later](https://visualstudio.microsoft.com/)](https://visualstudio.microsoft.com/)
- Install "Desktop development with C++" workload
- CMake is included

**Option 3: Clang (LLVM)**
- [[LLVM/Clang for Windows](https://releases.llvm.org/)](https://releases.llvm.org/)

#### 🐧 Linux

**Debian/Ubuntu:**
```bash
sudo apt update
sudo apt install build-essential cmake git
```

**Fedora/RHEL:**
```bash
sudo dnf install gcc-c++ cmake git
```

**Arch Linux:**
```bash
sudo pacman -S base-devel cmake git
```

#### 🍎 macOS

```bash
# Install Xcode Command Line Tools
xcode-select --install

# Install CMake via Homebrew
brew install cmake
```

---

## ⚡ Quick Start

Untuk yang sudah familiar dengan CMake:

```bash
# Clone repository
git clone https://github.com/aleafarrel-id/rapid-texter.git
cd rapid-texter

# Configure and build
cmake CMakeLists.txt
cmake --build .

# Run (Windows)
.\RapidTexter.exe

# Run (Linux/macOS)
./RapidTexter
```

**Done!** Skip to [[Running the Application](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#running-the-application)](#running-the-application) jika sudah berhasil.

---

## 🪟 Windows Build

### Method 1: Visual Studio (GUI) - Easiest

#### Step 1: Open Project

1. Launch **Visual Studio**
2. Click **"Open a local folder"**
3. Navigate ke folder `rapid-texter/`
4. Visual Studio akan auto-detect `CMakeLists.txt`

#### Step 2: Configure

Visual Studio akan otomatis menjalankan CMake configuration. Tunggu hingga selesai (lihat Output window).

**Output:**
```
CMake generation started for configuration: 'x64-Debug'
...
CMake generation finished
```

#### Step 3: Build

- **Menu Bar**: `Build` → `Build All`
- **Shortcut**: `Ctrl + Shift + B`
- **Status**: Lihat progress di Output window

#### Step 4: Locate Executable

Setelah build selesai, executable berada di:
```
rapid-texter\out\build\x64-Debug\RapidTexter.exe
```

**Note:** Visual Studio otomatis copy folder `assets/`, `roll/`, dan `resources/` ke output directory.

#### Step 5: Run

Double-click `RapidTexter.exe` atau run dari Visual Studio (`F5` atau `Ctrl+F5`).

---

### Method 2: Command Line (MinGW) - Most Portable

#### Step 1: Open Terminal

- **PowerShell** (Recommended)
- **CMD**
- **Git Bash**

#### Step 2: Navigate to Project

```powershell
cd C:\path\to\rapid-texter
```

#### Step 3: Configure with CMake

```powershell
cmake CMakeLists.txt -G "MinGW Makefiles"
```

**Expected Output:**
```
-- The C compiler identification is GNU 11.2.0
-- The CXX compiler identification is GNU 11.2.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: C:/mingw64/bin/gcc.exe - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: C:/mingw64/bin/g++.exe - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Adding Windows resource file: C:/path/to/rapid-texter/resources/app.rc
-- Configuring done
-- Generating done
-- Build files have been written to: C:/path/to/rapid-texter
```

#### Step 4: Compile

```powershell
cmake --build .
```

**Alternative (if mingw32-make is in PATH):**
```powershell
mingw32-make
```

**Compilation Output:**
```
[ 14%] Building CXX object CMakeFiles/RapidTexter.dir/src/main.cpp.obj
[ 28%] Building CXX object CMakeFiles/RapidTexter.dir/src/GameEngine.cpp.obj
[ 42%] Building CXX object CMakeFiles/RapidTexter.dir/src/Terminal.cpp.obj
[ 57%] Building CXX object CMakeFiles/RapidTexter.dir/src/TextProvider.cpp.obj
[ 71%] Building CXX object CMakeFiles/RapidTexter.dir/src/ProgressManager.cpp.obj
[ 85%] Building CXX object CMakeFiles/RapidTexter.dir/src/GameUI.cpp.obj
[100%] Linking CXX executable RapidTexter.exe
[100%] Built target RapidTexter
```

#### Step 5: Verify Output

```powershell
dir RapidTexter.exe
```

**Expected Structure:**
```
rapid-texter/
├── RapidTexter.exe    ← Your executable
├── assets/            ← Auto-copied
├── roll/              ← Auto-copied
└── resources/         ← Auto-copied
```

#### Step 6: Run

```powershell
.\RapidTexter.exe
```

---

### Method 3: MSVC Command Line

#### Step 1: Open Developer Command Prompt

- Search **"Developer Command Prompt for VS 2022"** in Start Menu
- Or open PowerShell and run:
  ```powershell
  & "C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Tools\Launch-VsDevShell.ps1"
  ```

#### Step 2: Configure

```cmd
cmake CMakeLists.txt -G "NMake Makefiles"
```

#### Step 3: Build

```cmd
nmake
```

---

## 🐧 Linux Build

### Step 1: Install Dependencies

```bash
# Debian/Ubuntu
sudo apt install build-essential cmake git

# Fedora
sudo dnf install gcc-c++ cmake git make

# Arch
sudo pacman -S base-devel cmake git
```

### Step 2: Clone Repository

```bash
git clone https://github.com/aleafarrel-id/rapid-texter.git
cd rapid-texter
```

### Step 3: Configure

```bash
cmake CMakeLists.txt
```

**Expected Output:**
```
-- The C compiler identification is GNU 11.4.0
-- The CXX compiler identification is GNU 11.4.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- Configuring done
-- Generating done
-- Build files have been written to: /home/user/rapid-texter
```

### Step 4: Compile

```bash
cmake --build .
```

**Alternative:**
```bash
make
```

**Compilation Output:**
```
[ 14%] Building CXX object CMakeFiles/RapidTexter.dir/src/main.cpp.o
[ 28%] Building CXX object CMakeFiles/RapidTexter.dir/src/GameEngine.cpp.o
[ 42%] Building CXX object CMakeFiles/RapidTexter.dir/src/Terminal.cpp.o
[ 57%] Building CXX object CMakeFiles/RapidTexter.dir/src/TextProvider.cpp.o
[ 71%] Building CXX object CMakeFiles/RapidTexter.dir/src/ProgressManager.cpp.o
[ 85%] Building CXX object CMakeFiles/RapidTexter.dir/src/GameUI.cpp.o
[100%] Linking CXX executable RapidTexter
[100%] Built target RapidTexter
```

### Step 5: Make Executable

```bash
chmod +x RapidTexter
```

### Step 6: Run

```bash
./RapidTexter
```

---

## 🍎 macOS Build

### Step 1: Install Tools

```bash
# Install Xcode Command Line Tools
xcode-select --install

# Install CMake
brew install cmake
```

### Step 2: Clone and Build

```bash
git clone https://github.com/aleafarrel-id/rapid-texter.git
cd rapid-texter
cmake CMakeLists.txt
cmake --build .
chmod +x RapidTexter
./RapidTexter
```

**Note:** macOS build menggunakan Clang sebagai default compiler.

---

## 📦 Creating Distributions

### Windows Installer ([NSIS](https://nsis.sourceforge.io/Download))

#### Prerequisites

Download and install [NSIS](https://nsis.sourceforge.io/Download) (Nullsoft Scriptable Install System).

#### Step 1: Build Executable

```powershell
cmake CMakeLists.txt -G "MinGW Makefiles"
cmake --build . --config Release
```

#### Step 2: Ensure All Files Present

Verify file structure:
```
rapid-texter/
├── RapidTexter.exe
├── assets/
├── roll/
├── resources/
│   └── app_icon.ico
├── LICENSE
└── make_installer.nsi
```

#### Step 3: Compile Installer

**Right-click method:**
- Right-click `make_installer.nsi`
- Select **"Compile NSIS Script"**

**Command line:**
```powershell
makensis make_installer.nsi
```

#### Step 4: Output

Installer akan muncul di:
```
rapid-texter/RapidTexter_Setup.exe
```

**Installer Features:**
- Modern UI dengan wizard
- License agreement screen
- Custom install location
- Start Menu shortcuts
- Desktop shortcut
- Uninstaller generation
- Registry integration

---

### Linux AppImage

#### Prerequisites

```bash
# Install required tools
sudo apt install wget file
```

#### Step 1: Build Executable

```bash
cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

#### Step 2: Run AppImage Script

```bash
chmod +x create_appimage.sh
./create_appimage.sh
```

**Script Process:**
1. Download `appimagetool` (jika belum ada)
2. Create clean build directory
3. Compile project
4. Setup AppDir structure
5. Copy executable and assets
6. Setup icon (PNG format)
7. Create `.desktop` file
8. Generate `AppRun` launcher
9. Package into AppImage

#### Step 3: Output

AppImage akan muncul di:
```
rapid-texter/RapidTexter-x86_64.AppImage
```

#### Step 4: Make Executable and Run

```bash
chmod +x RapidTexter-x86_64.AppImage
./RapidTexter-x86_64.AppImage
```

**AppImage Features:**
- Single-file distribution
- No installation required
- Works on most Linux distros
- Auto-detects and opens terminal
- Portable (can run from USB)

---

## 🚨 Troubleshooting

### Common Issues

#### ❌ "CMake not found"

**Problem:** CMake tidak ada di system PATH.

**Solution:**

**Windows:**
```powershell
# Cek apakah CMake installed
cmake --version

# Jika error, add CMake to PATH atau re-install
```

**Linux:**
```bash
sudo apt install cmake
```

---

#### ❌ "No CMAKE_CXX_COMPILER could be found"

**Problem:** Tidak ada C++ compiler terinstall.

**Solution:**

**Windows:**
- Install MinGW atau Visual Studio
- Pastikan compiler ada di PATH

**Linux:**
```bash
sudo apt install build-essential
```

---

#### ❌ "error: 'filesystem' is not a member of 'std'"

**Problem:** Compiler tidak support C++17.

**Solution:**

Update compiler:
```bash
# Ubuntu/Debian
sudo apt install g++-11

# Set as default
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 100
```

Or specify C++17 explicitly di CMakeLists.txt (sudah done by default).

---

#### ❌ Windows: "app.rc not found" atau Icon not embedded

**Problem:** Resource file tidak di-compile.

**Solution:**

1. Verify file exists:
   ```powershell
   Test-Path resources\app.rc
   Test-Path resources\app_icon.ico
   ```

2. Clean and rebuild:
   ```powershell
   cmake --build . --clean-first
   ```

3. Jika masih error, check CMakeLists.txt line 18-29.

---

#### ❌ Linux: "./RapidTexter: Permission denied"

**Problem:** Executable tidak punya execute permission.

**Solution:**
```bash
chmod +x RapidTexter
./RapidTexter
```

---

#### ❌ "assets/en.txt not found" saat run

**Problem:** Asset files tidak ter-copy atau executable di-run dari wrong directory.

**Solution:**

**Method 1: Re-run CMake build**
```bash
cmake --build .
```
CMake will auto-copy assets via `POST_BUILD` commands.

**Method 2: Manual copy**
```bash
# Ensure you're in project root
cp -r assets roll resources ./
```

**Method 3: Run from correct directory**
```bash
cd /path/to/rapid-texter
./RapidTexter
```

---

#### ❌ AppImage: "AppRun not found"

**Problem:** Script create_appimage.sh tidak jalan sempurna.

**Solution:**

Clean dan re-run:
```bash
rm -rf AppDir build_linux *.AppImage appimagetool-x86_64.AppImage
./create_appimage.sh
```

---

#### ❌ Windows: Executable runs but no icon in taskbar

**Problem:** Icon tidak embedded dengan benar.

**Solution:**

1. Verify resource compilation:
   ```powershell
   # Should show .rc file in object list
   cmake --build . --verbose
   ```

2. Rebuild from scratch:
   ```powershell
   # Clean everything
   Remove-Item CMakeFiles, CMakeCache.txt, Makefile -Recurse -Force
   
   # Reconfigure
   cmake CMakeLists.txt -G "MinGW Makefiles"
   cmake --build .
   ```

---

#### ❌ Linux: Rick Roll audio tidak main

**Problem:** Audio player tidak terinstall.

**Solution:**

Install PulseAudio atau ALSA:
```bash
# Debian/Ubuntu
sudo apt install pulseaudio-utils alsa-utils

# Fedora
sudo dnf install pulseaudio-utils alsa-utils

# Test audio
paplay /usr/share/sounds/alsa/Front_Center.wav
```

---

#### ❌ macOS: "Symbol not found: _std::__cxx11"

**Problem:** Mismatch antara C++ standard libraries.

**Solution:**

```bash
# Use Homebrew GCC instead of Apple Clang
brew install gcc

# Configure with GCC
cmake CMakeLists.txt -DCMAKE_CXX_COMPILER=/usr/local/bin/g++-13
cmake --build .
```

---

### Build Warnings (Safe to Ignore)

#### ⚠️ "warning: ISO C++ forbids converting a string constant to 'char*'"

**Status:** Safe to ignore, tidak affect functionality.

**Reason:** Old-style C string literals. Project menggunakan `std::string` di internal code.

---

#### ⚠️ "warning: unused variable 'xyz'"

**Status:** Safe to ignore, debug variable.

**Fix (if annoying):** Add `-Wno-unused-variable` to CMake.

---

## ⚙️ Advanced Configuration

### Custom Build Types

#### Debug Build (with symbols)

```bash
cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=Debug
cmake --build .
```

**Benefits:**
- Better error messages
- Debugger support (GDB, LLDB, Visual Studio Debugger)

**Drawbacks:**
- Larger executable size
- Slower performance

---

#### Release Build (optimized)

```bash
cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

**Benefits:**
- Smaller executable
- Maximum performance (-O3 optimization)

**For Distribution:** Always use Release build.

---

### Compiler-Specific Flags

#### GCC/Clang: Enable All Warnings

Edit `CMakeLists.txt`, add after `project()`:
```cmake
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    add_compile_options(-Wall -Wextra -pedantic)
endif()
```

#### MSVC: Warning Level 4

```cmake
if(MSVC)
    add_compile_options(/W4)
endif()
```

---

### Cross-Compilation

#### Windows → Linux (via WSL)

```bash
# Install WSL2 with Ubuntu
wsl --install

# Inside WSL
cd /mnt/c/path/to/rapid-texter
cmake CMakeLists.txt
cmake --build .
```

#### Linux → Windows (via MinGW cross-compiler)

```bash
sudo apt install mingw-w64

cmake CMakeLists.txt -DCMAKE_TOOLCHAIN_FILE=mingw-toolchain.cmake
cmake --build .
```

Create `mingw-toolchain.cmake`:
```cmake
set(CMAKE_SYSTEM_NAME Windows)
set(CMAKE_C_COMPILER x86_64-w64-mingw32-gcc)
set(CMAKE_CXX_COMPILER x86_64-w64-mingw32-g++)
set(CMAKE_FIND_ROOT_PATH /usr/x86_64-w64-mingw32)
```

---

### Static Analysis

#### Clang-Tidy

```bash
# Install
sudo apt install clang-tidy

# Run analysis
clang-tidy src/*.cpp -- -Iinclude -std=c++17
```

#### Cppcheck

```bash
# Install
sudo apt install cppcheck

# Run
cppcheck --enable=all --std=c++17 src/
```

---

## 📊 Build Performance

### Typical Build Times

| Platform | Compiler | Config | Time |
|----------|----------|--------|------|
| Windows | MinGW GCC 11 | Release | ~15s |
| Windows | MSVC 2022 | Release | ~12s |
| Windows | Clang 15 | Release | ~13s |
| Linux | GCC 11 | Release | ~10s |
| Linux | Clang 14 | Release | ~11s |
| macOS | Apple Clang 14 | Release | ~14s |

**Tested on:** Intel Core i5-8250U, 8GB RAM, SSD

---

### Parallel Compilation

Speed up builds dengan multi-threading:

```bash
# Linux/macOS
cmake --build . -- -j$(nproc)

# Windows (MinGW)
cmake --build . -- -j%NUMBER_OF_PROCESSORS%

# Windows (MSVC)
cmake --build . -- /maxcpucount
```

---

## 📝 Build Checklist

Before distributing, verify:

- [ ] Executable runs without dependencies
- [ ] All assets (assets/, roll/, resources/) present
- [ ] Icon visible in File Explorer / application menu
- [ ] Rick Roll easter egg works (complete Hard mode)
- [ ] Progress saves and loads correctly
- [ ] Terminal resizing works smoothly
- [ ] Keyboard input responsive
- [ ] No crashes on exit
- [ ] Clean terminal state after exit

---

## 🎓 Next Steps

After successful build:

1. **Test thoroughly** - Try all modes and difficulties
2. **Read API Reference** - Understand codebase structure
3. **Check Contributing Guide** - If you want to modify code
4. **Report issues** - GitHub Issues tab for bugs

---

## 📞 Need Help?

- **GitHub Issues**: [[Report build problems](https://github.com/aleafarrel-id/rapid-texter/issues)](https://github.com/aleafarrel-id/rapid-texter/issues)
- **Discussions**: Ask questions in GitHub Discussions
- **Email**: Contact maintainers

---

**Last Updated:** December 2025  
**Build System Version:** CMake 3.10+  
**Tested Platforms:** Windows 10/11, Ubuntu 20.04+, Fedora 35+