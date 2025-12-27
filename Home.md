# 🚀 Rapid Texter Wiki

Welcome to the **Rapid Texter** documentation! A fast, elegant, terminal-based typing speed game built with C++17.

---

## 📖 Documentation

### 🏗️ [[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure)
Complete breakdown of the codebase architecture, file organization, and design patterns.

**Learn about:**
- Folder and file structure
- Component responsibilities
- Data flow and architecture
- Build system configuration

---

### 🔨 [[Build Guide](https://claude.ai/chat/Build-Guide)](Build-Guide)
Step-by-step instructions to compile Rapid Texter from source on any platform.

**Covers:**
- Windows (MinGW, MSVC, Visual Studio)
- Linux (Debian, Fedora, Arch)
- macOS (Xcode, Homebrew)
- Creating distributions (Installer, AppImage)
- Troubleshooting common issues

---

### 📚 [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)
Complete technical reference for all classes, methods, and interfaces.

**Includes:**
- Core classes (GameEngine, Terminal, TextProvider)
- Data structures and enums
- Method signatures and parameters
- Usage examples
- Best practices

---

### 🎮 [[Game Mechanics](https://claude.ai/chat/Game-Mechanics)](Game-Mechanics)
Comprehensive guide to gameplay, scoring, and progression systems.

**Covers:**
- Game modes (Manual, Campaign)
- Language options (ID, EN, Programmer)
- Difficulty levels and unlock requirements
- Scoring system (WPM, Accuracy)
- Easter eggs and secrets
- Tips and strategies

---

### 🤝 [[Contributing Guide](https://claude.ai/chat/Contributing-Guide)](Contributing-Guide)
Guidelines for contributing code, documentation, or bug reports.

**Learn how to:**
- Set up development environment
- Follow code style guidelines
- Submit pull requests
- Report bugs effectively
- Get your contributions merged

---

## ⚡ Quick Start

### For Users

**Download & Run:**

**Windows:**
1. Download `RapidTexter_Setup.exe` from [[Releases](https://github.com/aleafarrel-id/rapid-texter/releases)](https://github.com/aleafarrel-id/rapid-texter/releases)
2. Run installer
3. Launch from Start Menu or Desktop

**Linux:**
1. Download `RapidTexter-x86_64.AppImage` from [[Releases](https://github.com/aleafarrel-id/rapid-texter/releases)](https://github.com/aleafarrel-id/rapid-texter/releases)
2. Make executable: `chmod +x RapidTexter-x86_64.AppImage`
3. Run: `./RapidTexter-x86_64.AppImage`

---

### For Developers

**Build from Source:**

```bash
# Clone repository
git clone https://github.com/aleafarrel-id/rapid-texter.git
cd rapid-texter

# Configure with CMake
cmake CMakeLists.txt

# Build
cmake --build .

# Run
./RapidTexter  # Linux/macOS
.\RapidTexter.exe  # Windows
```

**Need help?** See the [[Build Guide](https://claude.ai/chat/Build-Guide)](Build-Guide) for detailed instructions.

---

## ✨ Features

### 🌐 Multi-Language Support
- **Indonesian (ID):** 1000+ common words
- **English (EN):** 1000+ frequent words  
- **Programmer Mode:** 200+ C++ syntax patterns

### 🎯 Two Game Modes
- **Manual Mode:** Practice with custom WPM targets
- **Campaign Mode:** Structured progression with unlockable levels

### 📊 Real-Time Statistics
- **WPM (Words Per Minute):** Industry-standard calculation
- **Accuracy Percentage:** Keystroke precision tracking
- **Error Count:** Mistake monitoring
- **Time Tracking:** Elapsed or countdown timer

### 🏆 Progressive Difficulty
- **Easy:** Short words (≤6 chars) - Perfect for beginners
- **Medium:** Medium words (≤10 chars) - Intermediate challenge
- **Hard:** Long words (≤14 chars) - Expert level
- **Programmer:** Code syntax - For developers

### 🎨 Beautiful Terminal UI
- **Color-coded feedback:** Green (correct), Red (error), Yellow (cursor)
- **Word-aware wrapping:** Words never split mid-character
- **Responsive design:** Adapts to terminal resize
- **Status indicators:** Real-time mode, time, and progress info

### ⏱️ Flexible Time Modes
- **15 seconds:** Quick speed bursts
- **30 seconds:** Standard practice (default)
- **60 seconds:** Endurance training
- **Custom duration:** Set your own time
- **Unlimited:** No time pressure

### 💾 Progress Persistence
- **Campaign progress saved** automatically
- **Unlock achievements** tracked per language
- **Cross-session persistence** via JSON storage
- **Reset option** available in Campaign menu

### 🎁 Easter Eggs
- **Rick Roll surprise** on Hard completion! 🎵
- **Programmer Certification** for code wizards
- **Hidden credits** screen with special animation

---

## 🎯 At a Glance

| Feature | Description |
|---------|-------------|
| **Platform** | Windows, Linux, macOS |
| **Language** | C++17 |
| **Build System** | CMake 3.10+ |
| **Terminal** | Any modern terminal emulator |
| **Size** | ~1 MB executable |
| **Dependencies** | None (standalone) |
| **License** | MIT (Open Source) |

---

## 🚀 Getting Help

### 📝 Documentation
Start with the wiki pages above for comprehensive guides.

### 🐛 Found a Bug?
[[Open an issue](https://github.com/aleafarrel-id/rapid-texter/issues)](https://github.com/aleafarrel-id/rapid-texter/issues) with:
- Clear description
- Steps to reproduce
- System information

### 💡 Have an Idea?
[[Create a feature request](https://github.com/aleafarrel-id/rapid-texter/issues)](https://github.com/aleafarrel-id/rapid-texter/issues) and share your suggestion!

### 💬 General Questions
[[Start a discussion](https://github.com/aleafarrel-id/rapid-texter/discussions)](https://github.com/aleafarrel-id/rapid-texter/discussions) for:
- Usage questions
- Best practices
- Community support

### 🤝 Want to Contribute?
See the [[Contributing Guide](https://claude.ai/chat/Contributing-Guide)](Contributing-Guide) to get started!

---

## 🏅 Project Info

### 🧑‍💻 Developers
- **Alea Farrel** - [[@aleafarrel-id](https://github.com/aleafarrel-id)](https://github.com/aleafarrel-id)
- **Hensa Katelu**
- **Yanuar Adi Candra**
- **Arif Wibowo P.**
- **Aria Mahendra U.**

### 📄 License
**MIT License** - Free to use, modify, and distribute.

See [[LICENSE](https://github.com/aleafarrel-id/rapid-texter/blob/main/LICENSE)](https://github.com/aleafarrel-id/rapid-texter/blob/main/LICENSE) for details.

### 🔗 Links
- **Repository:** [[github.com/aleafarrel-id/rapid-texter](https://github.com/aleafarrel-id/rapid-texter)](https://github.com/aleafarrel-id/rapid-texter)
- **Releases:** [[Download latest version](https://github.com/aleafarrel-id/rapid-texter/releases)](https://github.com/aleafarrel-id/rapid-texter/releases)
- **Issues:** [[Report bugs or request features](https://github.com/aleafarrel-id/rapid-texter/issues)](https://github.com/aleafarrel-id/rapid-texter/issues)
- **Discussions:** [[Community forum](https://github.com/aleafarrel-id/rapid-texter/discussions)](https://github.com/aleafarrel-id/rapid-texter/discussions)

---

## 🎓 Learning Path

**New to the project?** Follow this recommended reading order:

1. **[[Game Mechanics](https://claude.ai/chat/Game-Mechanics)](Game-Mechanics)** - Understand how to play
2. **[[Build Guide](https://claude.ai/chat/Build-Guide)](Build-Guide)** - Get the game running
3. **[[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure)** - Learn the architecture
4. **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** - Deep dive into the code
5. **[[Contributing Guide](https://claude.ai/chat/Contributing-Guide)](Contributing-Guide)** - Make your first contribution

---

## 🌟 Highlights

### Why Rapid Texter?

✅ **Lightweight** - No heavy GUI frameworks, pure terminal  
✅ **Fast** - Instant startup, optimized rendering  
✅ **Cross-platform** - Same experience on Windows, Linux, macOS  
✅ **Offline** - No internet required, no tracking  
✅ **Open Source** - Free forever, MIT licensed  
✅ **Educational** - Great for learning C++ and CMake  
✅ **Fun** - Engaging gameplay with progression system  

### Perfect For:

- 💼 **Professionals** improving typing speed
- 🎓 **Students** practicing coding syntax
- 👨‍💻 **Developers** training on real C++ patterns
- 🎮 **Gamers** who love terminal aesthetics
- 📚 **Learners** studying C++ project structure

---

## 🎉 Ready to Start?

### For Players
Download the latest release and start improving your typing speed today!

**[[📥 Download Rapid Texter](https://github.com/aleafarrel-id/rapid-texter/releases)](https://github.com/aleafarrel-id/rapid-texter/releases)**

### For Developers
Clone the repository and explore the clean, well-documented C++ codebase!

**[[👨‍💻 View on GitHub](https://github.com/aleafarrel-id/rapid-texter)](https://github.com/aleafarrel-id/rapid-texter)**

---

<div align="center">

**Made with ❤️ by the Rapid Texter Team**

*Fast fingers, faster code!* ⚡

</div>