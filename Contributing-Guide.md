# 🤝 Contributing Guide

Thank you for your interest in contributing to **Rapid Texter**! This guide will help you get started quickly.

---

## 📋 Table of Contents

- [[Ways to Contribute](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#ways-to-contribute)](#ways-to-contribute)
- [[Getting Started](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#getting-started)](#getting-started)
- [[Code Style Guide](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#code-style-guide)](#code-style-guide)
- [[Git Workflow](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#git-workflow)](#git-workflow)
- [[Pull Request Process](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#pull-request-process)](#pull-request-process)
- [[Issue Reporting](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#issue-reporting)](#issue-reporting)
- [[Questions?](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#questions)](#questions)

---

## 🎯 Ways to Contribute

### 🐛 Report Bugs
Found a bug? [[Open an issue](https://github.com/aleafarrel-id/rapid-texter/issues)](https://github.com/aleafarrel-id/rapid-texter/issues) with:
- Clear title and description
- Steps to reproduce
- Expected vs actual behavior
- System information (OS, compiler)

### 💡 Suggest Features
Have an idea? [[Create a feature request](https://github.com/aleafarrel-id/rapid-texter/issues)](https://github.com/aleafarrel-id/rapid-texter/issues) with:
- Problem you're trying to solve
- Proposed solution
- Alternative approaches considered

### 📚 Improve Documentation
- Fix typos or unclear explanations
- Add missing information
- Create tutorials
- Translate documentation

### 💻 Write Code
- Look for `good-first-issue` label
- Bug fixes and new features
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
# 1. Fork the repository on GitHub

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/rapid-texter.git
cd rapid-texter

# 3. Add upstream remote
git remote add upstream https://github.com/aleafarrel-id/rapid-texter.git

# 4. Create a branch
git checkout -b feature/your-feature-name

# 5. Make changes and test
cmake CMakeLists.txt
cmake --build .
./RapidTexter  # Test your changes

# 6. Commit with clear message
git add .
git commit -m "Add: your feature description"

# 7. Push to your fork
git push origin feature/your-feature-name

# 8. Open Pull Request on GitHub
```

### Before Contributing

**Required:**
- Git installed
- CMake 3.10+
- C++17 compiler (GCC/Clang/MSVC)
- Basic C++ knowledge

**Recommended Reading:**
- [[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure) - Understand architecture
- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) - Learn the API
- [[Build Guide](https://claude.ai/chat/Build-Guide)](Build-Guide) - Setup environment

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
- `Add:` New feature
- `Fix:` Bug fix
- `Update:` Modify existing feature
- `Refactor:` Code restructuring
- `Docs:` Documentation only
- `Style:` Formatting changes
- `Test:` Add/modify tests
- `Chore:` Build, dependencies

**Examples:**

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

1. Wait for review (usually 3-7 days)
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

## 📚 Documentation

### When to Update Docs

- **New feature** → Update [[Game Mechanics](https://claude.ai/chat/Game-Mechanics)](Game-Mechanics)
- **API changes** → Update [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)
- **Build changes** → Update [[Build Guide](https://claude.ai/chat/Build-Guide)](Build-Guide)
- **Architecture changes** → Update [[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure)

### Code Comments

```cpp
// ✓ Good - Explain WHY
// Lock cursor to prevent accidental deletion of correct words
int findCheckpoint() { ... }

// ✗ Bad - State the obvious
// Set x to 5
int x = 5;
```

---

## ❓ Questions?

### Getting Help

**Before Asking:**
- Read the documentation
- Search existing issues
- Try to solve it yourself

**Where to Ask:**
- **Technical questions:** [[Open an issue](https://github.com/aleafarrel-id/rapid-texter/issues)](https://github.com/aleafarrel-id/rapid-texter/issues)
- **General discussion:** [[GitHub Discussions](https://github.com/aleafarrel-id/rapid-texter/discussions)](https://github.com/aleafarrel-id/rapid-texter/discussions)
- **Private matters:** Email maintainers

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

**Unacceptable:**
- Harassment or trolling
- Insulting/derogatory comments
- Publishing private information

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

## 📖 Learning Resources

### C++
- [[cppreference.com](https://en.cppreference.com/)](https://en.cppreference.com/) - C++ reference
- [[learncpp.com](https://www.learncpp.com/)](https://www.learncpp.com/) - Free tutorials

### Git
- [[Git Documentation](https://git-scm.com/doc)](https://git-scm.com/doc)
- [[GitHub Guides](https://guides.github.com/)](https://guides.github.com/)

### CMake
- [[CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)

---

## 🙏 Thank You!

Every contribution makes Rapid Texter better for everyone. Whether it's a bug fix, new feature, documentation, or testing - **your help is appreciated!** 🎉

---

## 📚 Related Documentation

- **[[Home](https://claude.ai/chat/Home)](Home)** - Wiki home page
- **[[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure)** - Understand the codebase
- **[[Build Guide](https://claude.ai/chat/Build-Guide)](Build-Guide)** - Setup development
- **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** - Technical docs
- **[[Game Mechanics](https://claude.ai/chat/Game-Mechanics)](Game-Mechanics)** - Game features

---

**Maintainers:** Alea Farrel - [[@aleafarrel-id](https://github.com/aleafarrel-id)](https://github.com/aleafarrel-id)  
**License:** MIT  
**Last Updated:** December 2025