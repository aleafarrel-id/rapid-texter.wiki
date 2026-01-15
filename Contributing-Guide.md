# 🤝 Contributing Guide

Terima kasih atas minat Anda untuk berkontribusi ke **Rapid Texter**! Panduan ini akan membantu Anda memulai dengan cepat.

---

## 📋 Daftar Isi

- [Ways to Contribute](#-ways-to-contribute)
- [Getting Started](#-getting-started)
- [Code Style Guide](#-code-style-guide)
- [Git Workflow](#-git-workflow)
- [Pull Request Process](#-pull-request-process)
- [Issue Reporting](#-issue-reporting)
- [Questions?](#-questions)

---

## 🎯 Ways to Contribute

### 🐛 Report Bugs
[Buka issue](https://github.com/aleafarrel-id/rapid-texter/issues) dengan:
- Title dan description yang jelas
- Steps to reproduce
- Expected vs actual behavior
- System information (OS, compiler)

### 💡 Suggest Features
[Buat feature request](https://github.com/aleafarrel-id/rapid-texter/issues) dengan:
- Problem yang ingin diselesaikan
- Solusi yang diusulkan
- Alternative approaches

### 📚 Improve Documentation
- Fix typos
- Add missing information
- Create tutorials
- Translate documentation

### 💻 Write Code
- Cari label `good-first-issue`
- Bug fixes dan new features
- Performance improvements
- Code refactoring

### 🧪 Test & Review
- Test pull requests
- Review code changes
- Verify bug fixes
- Test on different platforms

---

## 🚀 Getting Started

### Quick Start

```bash
# 1. Fork repository di GitHub

# 2. Clone fork Anda
git clone https://github.com/YOUR_USERNAME/rapid-texter.git
cd rapid-texter

# 3. Add upstream remote
git remote add upstream https://github.com/aleafarrel-id/rapid-texter.git

# 4. Create branch
git checkout -b feature/your-feature-name

# 5. Make changes and test
cmake CMakeLists.txt
cmake --build .
./RapidTexter  # Test your changes

# 6. Commit dengan message jelas
git add .
git commit -m "Add: your feature description"

# 7. Push ke fork Anda
git push origin feature/your-feature-name

# 8. Open Pull Request di GitHub
```

### Before Contributing

**Required:**
- Git installed
- CMake 3.10+
- C++17 compiler (GCC/Clang/MSVC)
- Basic C++ knowledge

**Recommended Reading:**
- [[Project-Structure]] - Understand architecture
- [[API-Reference]] - Learn the API
- [[Build-Guide]] - Setup environment

---

## 📝 Code Style Guide

### Naming Conventions

```cpp
// Classes & Structs: PascalCase
class GameEngine { };
struct Stats { };

// Functions & Variables: camelCase
void handleMenuLanguage();
int cursorPosition;
std::string currentLanguage;

// Enums: PascalCase with UPPER_CASE values
enum class GameState {
    MENU_LANGUAGE,
    PLAYING
};

// Files: PascalCase
GameEngine.h
GameEngine.cpp
```

### Code Formatting

**Indentation:** 4 spaces (no tabs)

**Braces:** Opening brace on same line
```cpp
void function() {
    if (condition) {
        doSomething();
    }
}
```

**Spacing:** Space around operators
```cpp
// ✓ Good
int x = 5;
if (x > 0) {
    return x + 1;
}

// ✗ Bad
int x=5;
if(x>0){return x+1;}
```

### Modern C++ Practices

```cpp
// ✓ Use standard library
#include <vector>
std::vector<int> numbers;

// ✓ Use smart pointers
std::unique_ptr<MyClass> ptr = std::make_unique<MyClass>();

// ✓ Use RAII
{
    Terminal term;
    term.initialize();
    // Automatic cleanup
}

// ✓ Check return values
if (!file.is_open()) {
    std::cerr << "Error: Cannot open file\n";
    return false;
}
```

### Platform-Specific Code

```cpp
#ifdef _WIN32
    // Windows-specific
    #include <windows.h>
    SetConsoleMode(handle, mode);
#else
    // Linux/macOS-specific
    #include <termios.h>
    tcsetattr(fd, TCSAFLUSH, &termios);
#endif
```

Keep platform code isolated in `Terminal.cpp`.

---

## 🌿 Git Workflow

### Branch Naming

```bash
feature/add-theme-support      # New features
bugfix/fix-terminal-crash      # Bug fixes
docs/update-api-reference      # Documentation
refactor/optimize-rendering    # Code refactoring
hotfix/critical-save-bug       # Critical fixes
```

### Commit Messages

**Format:**
```
Type: Brief description (50 chars max)

Optional detailed explanation.
Explain WHY, not just WHAT.

Fixes #123
```

**Types:**
| Type | Description |
|------|-------------|
| `Add:` | New feature |
| `Fix:` | Bug fix |
| `Update:` | Modify existing feature |
| `Refactor:` | Code restructuring |
| `Docs:` | Documentation only |
| `Style:` | Formatting changes |
| `Test:` | Add/modify tests |
| `Chore:` | Build, dependencies |

**Example:**
```bash
# ✓ Good
Add: Theme support for custom colors

Allows users to customize terminal colors via config.
New themes: dark, light, monokai, solarized.

Fixes #45

# ✗ Bad
Update: stuff
```

### Keeping Fork Updated

```bash
# Fetch and merge upstream changes
git checkout main
git fetch upstream
git merge upstream/main
git push origin main

# Rebase your feature branch
git checkout feature/your-feature
git rebase main
git push origin feature/your-feature --force
```

---

## 🔍 Pull Request Process

### Before Opening PR

**Checklist:**
- [ ] Code compiles without warnings
- [ ] Tested on your platform
- [ ] Follows code style guide
- [ ] Commits are clean
- [ ] Documentation updated (if needed)

### PR Template

```markdown
## Description
Brief summary of changes.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update

## Testing
Tested on:
- [ ] Windows
- [ ] Linux
- [ ] macOS

## Related Issues
Fixes #123

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
```

### PR Title Format

```
Type: Brief description

Examples:
Add: Theme customization support
Fix: Terminal crash on Windows resize
Docs: Add contributing guidelines
```

### After PR Submission

1. Wait for review (3-7 days)
2. Address feedback
3. Re-request review
4. Merge! 🎉

### After Merge

```bash
# Cleanup
git checkout main
git pull upstream main
git branch -d feature/your-feature
git push origin --delete feature/your-feature
```

---

## 🐛 Issue Reporting

### Bug Report Template

```markdown
## Bug Description
Clear description of the bug.

## To Reproduce
1. Launch application
2. Select 'Campaign Mode'
3. Application crashes

## Expected Behavior
Application should work normally.

## Actual Behavior
Crash with error: [error message]

## System Information
- OS: Windows 11
- Compiler: MinGW GCC 11.2.0
- Terminal: Windows Terminal

## Screenshots/Logs
[Attach if available]
```

### Feature Request Template

```markdown
## Feature Description
Brief description.

## Motivation
Why is this needed?

## Proposed Solution
How should it work?

## Alternatives
Other approaches considered?
```

---

## 🧪 Testing Guidelines

### Before Committing

```bash
# Clean build
rm -rf CMakeFiles/ CMakeCache.txt
cmake CMakeLists.txt
cmake --build .

# Test your changes
./RapidTexter  # or .\RapidTexter.exe
```

### Test Scenarios

**Essential Tests:**
- Feature works as intended
- No new warnings/errors
- Existing features still work
- Terminal resize handling
- Invalid input handling

**Platform Testing (if possible):**
- Windows (MinGW/MSVC)
- Linux (GCC/Clang)
- macOS

---

## ❓ Questions?

### Getting Help

**Before Asking:**
- Read the documentation
- Search existing issues
- Try to solve it yourself

**Where to Ask:**
- **Technical questions:** [GitHub Issues](https://github.com/aleafarrel-id/rapid-texter/issues)
- **General discussion:** [GitHub Discussions](https://github.com/aleafarrel-id/rapid-texter/discussions)

**When Asking:**
- Be specific
- Provide context
- Show what you've tried
- Include error messages

### Code of Conduct

**Be respectful and professional:**
- Use welcoming language
- Be respectful of different viewpoints
- Accept constructive criticism
- Focus on what's best for the project

---

## 🌟 Recognition

**All contributors are valued!**
- Listed in Credits
- Mentioned in release notes
- May be invited as maintainers

**Contributing is more than code:**
- Bug reports and testing
- Documentation improvements
- Code reviews
- Community support

---

## 📚 Related Documentation

- [[Home]] - Wiki home page
- [[Project-Structure]] - Understand the codebase
- [[Build-Guide]] - Setup development
- [[API-Reference]] - Technical docs
- [[Game-Mechanics]] - Game features

---

**Maintainer:** Alea Farrel - [@aleafarrel-id](https://github.com/aleafarrel-id)  
**License:** MIT  
**Last Updated:** December 2025

---

## 🔗 Navigasi

<div align="center">

[[◀ Project Structure|Project-Structure]] • [[Home ▶|Home]]

</div>
