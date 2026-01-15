# 🔨 Build Guide

Panduan lengkap untuk compile **Rapid Texter** dari source code di berbagai platform.

---

## 📋 Daftar Isi

- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Windows Build](#-windows-build)
- [Linux Build](#-linux-build)
- [macOS Build](#-macos-build)
- [Creating Distributions](#-creating-distributions)
- [Troubleshooting](#-troubleshooting)
- [Advanced Configuration](#-advanced-configuration)

---

## 🎯 Prerequisites

### Required Tools

| Tool | Minimum Version | Tujuan |
|------|----------------|--------|
| **CMake** | 3.10+ | Build system generator |
| **C++ Compiler** | C++17 support | Code compilation |
| **Git** | Any | Clone repository |

### Platform-Specific Requirements

#### 🪟 Windows

**Option 1: MinGW (Recommended)**
- Download dari [MinGW-w64](https://www.mingw-w64.org/downloads/)
- Menghasilkan portable static executables

**Option 2: Visual Studio**
- Download [Visual Studio 2019+](https://visualstudio.microsoft.com/)
- Install workload "Desktop development with C++"
- CMake sudah termasuk

**Option 3: Clang (LLVM)**
- Download dari [LLVM Releases](https://releases.llvm.org/)

#### 🐧 Linux

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install build-essential cmake git

# Fedora/RHEL
sudo dnf install gcc-c++ cmake git

# Arch Linux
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

---

## 🪟 Windows Build

### Method 1: Visual Studio (GUI)

1. **Open Project**
   - Launch Visual Studio
   - Click "Open a local folder"
   - Navigate ke folder `rapid-texter/`
   - CMake auto-detected

2. **Configure**
   - Tunggu CMake generation selesai
   - Lihat Output window untuk status

3. **Build**
   - Menu: `Build` → `Build All`
   - Shortcut: `Ctrl + Shift + B`

4. **Run**
   - Executable di: `out\build\x64-Debug\RapidTexter.exe`
   - Atau tekan `F5` / `Ctrl+F5`

### Method 2: Command Line (MinGW)

```powershell
# Navigate to project
cd C:\path\to\rapid-texter

# Configure
cmake CMakeLists.txt -G "MinGW Makefiles"

# Build
cmake --build .

# Run
.\RapidTexter.exe
```

**Expected Output:**
```
[ 14%] Building CXX object .../main.cpp.obj
[ 28%] Building CXX object .../GameEngine.cpp.obj
[ 42%] Building CXX object .../Terminal.cpp.obj
[ 57%] Building CXX object .../TextProvider.cpp.obj
[ 71%] Building CXX object .../ProgressManager.cpp.obj
[ 85%] Building CXX object .../GameUI.cpp.obj
[100%] Linking CXX executable RapidTexter.exe
```

### Method 3: MSVC Command Line

```cmd
# Buka Developer Command Prompt for VS
cmake CMakeLists.txt -G "NMake Makefiles"
nmake
```

---

## 🐧 Linux Build

```bash
# 1. Install dependencies
sudo apt install build-essential cmake git

# 2. Clone repository
git clone https://github.com/aleafarrel-id/rapid-texter.git
cd rapid-texter

# 3. Configure
cmake CMakeLists.txt

# 4. Compile
cmake --build .

# 5. Make executable
chmod +x RapidTexter

# 6. Run
./RapidTexter
```

---

## 🍎 macOS Build

```bash
# Install tools
xcode-select --install
brew install cmake

# Clone and build
git clone https://github.com/aleafarrel-id/rapid-texter.git
cd rapid-texter
cmake CMakeLists.txt
cmake --build .
chmod +x RapidTexter
./RapidTexter
```

---

## 📦 Creating Distributions

### Windows Installer (NSIS)

**Prerequisites:** Install [NSIS](https://nsis.sourceforge.io/Download)

```powershell
# Build release
cmake CMakeLists.txt -G "MinGW Makefiles"
cmake --build . --config Release

# Create installer
makensis make_installer.nsi
# Output: RapidTexter_Setup.exe
```

**Installer Features:**
- Modern UI wizard
- License agreement
- Custom install location
- Start Menu + Desktop shortcuts
- Uninstaller
- Registry integration

### Linux AppImage

```bash
# Build release
cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=Release
cmake --build .

# Create AppImage
chmod +x create_appimage.sh
./create_appimage.sh
# Output: RapidTexter-x86_64.AppImage
```

**AppImage Features:**
- Single-file distribution
- No installation required
- Works on most Linux distros
- Auto-detects terminal
- Portable (USB-friendly)

---

## 🚨 Troubleshooting

### ❌ "CMake not found"

```bash
# Windows: Add CMake to PATH atau reinstall
cmake --version

# Linux
sudo apt install cmake
```

### ❌ "No CMAKE_CXX_COMPILER could be found"

```bash
# Windows: Install MinGW atau Visual Studio

# Linux
sudo apt install build-essential
```

### ❌ "error: 'filesystem' is not a member of 'std'"

Compiler tidak support C++17:

```bash
# Ubuntu/Debian
sudo apt install g++-11
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 100
```

### ❌ "assets/en.txt not found"

Asset files tidak ter-copy atau run dari wrong directory:

```bash
# Re-run CMake build (auto-copy assets)
cmake --build .

# Atau run dari project root
cd /path/to/rapid-texter
./RapidTexter
```

### ❌ Linux: "Permission denied"

```bash
chmod +x RapidTexter
./RapidTexter
```

### ❌ AppImage: "AppRun not found"

```bash
# Clean dan rebuild
rm -rf AppDir build_linux *.AppImage appimagetool-x86_64.AppImage
./create_appimage.sh
```

---

## ⚙️ Advanced Configuration

### Debug Build

```bash
cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=Debug
cmake --build .
```
- Better error messages
- Debugger support

### Release Build

```bash
cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=Release
cmake --build .
```
- Smaller executable
- Optimized performance

### Parallel Compilation

```bash
# Linux/macOS
cmake --build . -- -j$(nproc)

# Windows MinGW
cmake --build . -- -j%NUMBER_OF_PROCESSORS%

# Windows MSVC
cmake --build . -- /maxcpucount
```

---

## 📝 Build Checklist

Sebelum distribusi, verifikasi:

- [ ] Executable runs tanpa dependencies
- [ ] Semua assets ada (`assets/`, `roll/`, `resources/`)
- [ ] Icon visible di File Explorer
- [ ] Rick Roll easter egg works (complete Hard)
- [ ] Progress saves/loads correctly
- [ ] Terminal resize works
- [ ] Keyboard responsive
- [ ] No crashes on exit
- [ ] Clean terminal state after exit

---

## 🎓 Next Steps

Setelah build berhasil:

1. **Test** - Coba semua mode dan difficulty
2. **[[API-Reference]]** - Pelajari struktur kode
3. **[[Contributing-Guide]]** - Jika ingin modifikasi
4. **[Report Issues](https://github.com/aleafarrel-id/rapid-texter/issues)** - Jika menemukan bug

---

## 📞 Need Help?

- **GitHub Issues**: [Report build problems](https://github.com/aleafarrel-id/rapid-texter/issues)
- **Discussions**: [Ask questions](https://github.com/aleafarrel-id/rapid-texter/discussions)

---

**Last Updated:** December 2025  
**Build System:** CMake 3.10+  
**Tested:** Windows 10/11, Ubuntu 20.04+, Fedora 35+, macOS 12+

---

## 🔗 Navigasi

<div align="center">

[[◀ Game Mechanics|Game-Mechanics]] • [[API Reference ▶|API-Reference]]

</div>
