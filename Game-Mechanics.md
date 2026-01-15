# 🎮 Game Mechanics

Panduan lengkap untuk gameplay, scoring system, dan progression mechanics di **Rapid Texter**.

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Game Modes](#-game-modes)
- [Language Options](#-language-options)
- [Difficulty Levels](#-difficulty-levels)
- [Scoring System](#-scoring-system)
- [Campaign Progression](#-campaign-progression)
- [Gameplay Controls](#-gameplay-controls)
- [Visual Feedback](#-visual-feedback)
- [Time Modes](#-time-modes)
- [Easter Eggs](#-easter-eggs)
- [Tips & Strategies](#-tips--strategies)

---

## 🎯 Overview

**Rapid Texter** adalah terminal-based typing speed game yang menguji kemampuan mengetik Anda.

### Core Concept
- Type words accurately and quickly
- Progress through difficulty levels
- Unlock achievements
- Compete with yourself to improve

### Game Flow

```
1. Main Menu (Start/History/Quit)
   ↓
2. Select Language (ID/EN)
   ↓
3. Choose Duration (15s/30s/60s/Custom/Unlimited)
   ↓
4. Pick Mode (Manual/Campaign)
   ↓
5. Select Difficulty or Set Target
   ↓
6. Play!
   ↓
7. View Results & Progress
```
---

![Menu Flow Details](https://github.com/aleafarrel-id/rapid-texter/blob/main/documentation/flow_menu.png)
---
![Gameplay Flow Details](https://github.com/aleafarrel-id/rapid-texter/blob/main/documentation/flow_gameplay.png)
---
![Credits Flow Details](https://github.com/aleafarrel-id/rapid-texter/blob/main/documentation/flow_credits.png)

---

## 🎲 Game Modes

### Manual Mode

**Description:** Free practice mode dengan custom target WPM.

| Aspek | Detail |
|-------|--------|
| WPM Goal | Custom (user input) |
| Requirements | Tidak ada |
| Progress Tracking | Tidak ada |
| Best For | Practice, warming up |

**Cara Penggunaan:**
1. Pilih "Manual Mode"
2. Masukkan target WPM (misal: 50)
3. Pilih difficulty apapun
4. Play sampai selesai
5. Lihat hasil (target tercapai atau tidak)

---

### Campaign Mode

**Description:** Structured progression system dengan unlock requirements.

| Aspek | Detail |
|-------|--------|
| Levels | 4 difficulty levels |
| Unlocking | Achievement-based |
| Progress | Auto-saved per bahasa |
| Best For | Goal-oriented improvement |

**Progression System:**

```
Easy (Default Unlocked)
  ↓ Pass: 40 WPM + 80% Accuracy
Medium
  ↓ Pass: 60 WPM + 90% Accuracy
Hard
  ↓ Pass: 70 WPM + 90% Accuracy
Complete! 🎉
```

**Bonus:**
- **Programmer Mode** - Always unlocked
- **Certification** - 50 WPM + 90% accuracy

---

## 🌐 Language Options

### Indonesian (ID)

| Aspek | Detail |
|-------|--------|
| Word Bank | 1000+ kata umum |
| Avg Length | 6-8 karakter |
| Content | Vocabulary harian |

**Sample:** `sebagai`, `saya`, `bahwa`, `adalah`, `untuk`, `dengan`

### English (EN)

| Aspek | Detail |
|-------|--------|
| Word Bank | 1000+ common words |
| Avg Length | 4-6 karakter |
| Content | Frequent words |

**Sample:** `the`, `have`, `with`, `from`, `what`, `about`

### Programmer Mode (PROG)

| Aspek | Detail |
|-------|--------|
| Syntax Bank | 200+ C++ patterns |
| Content | Keywords, operators, stdlib |
| Features | Case-sensitive, special chars |

**Sample:**
```cpp
#include <iostream>
using namespace std;
std::vector<int>
if (condition)
for (int i=0; i<10; i++)
```

---

## 📊 Difficulty Levels

| Level | Max Length | Audience | Pass Requirements |
|-------|-----------|----------|-------------------|
| **Easy** | ≤6 chars | Beginners | 40 WPM + 80% |
| **Medium** | ≤10 chars | Intermediate | 60 WPM + 90% |
| **Hard** | ≤14 chars | Advanced | 70 WPM + 90% |
| **Programmer** | All | Developers | 50 WPM + 90% (cert) |

### Easy
- **Unlocks:** Medium difficulty
- **Tips:** Focus on accuracy, build muscle memory, don't look at keyboard

### Medium
- **Unlocks:** Hard difficulty
- **Tips:** Maintain consistency, watch for longer words, use all fingers

### Hard
- **Unlocks:** Campaign completion + Easter egg! 🎉
- **Tips:** Stay calm on long words, rhythm is key

### Programmer
- **Unlocks:** Programmer Certification badge
- **Challenges:** Special characters, case sensitivity, mixed alphanumeric

---

## 📈 Scoring System

### Words Per Minute (WPM)

```
WPM = (Correct Keystrokes / 5) / (Time in Minutes)
```

**Why divide by 5?**
- Standar industri: 1 word = 5 characters
- Accounts for spaces
- Comparable across languages

**Example:**
```
Correct Keystrokes: 250
Time: 60 seconds
WPM = (250 / 5) / 1 = 50 WPM
```

**WPM Ranges:**

| Range | Classification |
|-------|---------------|
| 0-20 | Beginner |
| 21-40 | Intermediate |
| 41-60 | Advanced |
| 61-80 | Expert |
| 81-100 | Professional |
| 100+ | Elite |

### Accuracy

```
Accuracy = (Correct Keystrokes / Total Keystrokes) × 100%
```

**Grades:**

| Accuracy | Grade |
|----------|-------|
| 95-100% | Perfect |
| 90-94% | Excellent |
| 85-89% | Good |
| 80-84% | Fair |
| 75-79% | Needs Improvement |
| <75% | Practice More |

### Error Count

**Counts as error:**
- Wrong character typed
- Typing when already at end

**Does NOT count:**
- Backspace key
- ESC atau TAB

---

## 🎯 Campaign Progression

### Unlock System

**Easy → Medium:**
- Complete Easy difficulty
- Achieve 40+ WPM
- Maintain 80%+ accuracy

**Medium → Hard:**
- Complete Medium difficulty
- Achieve 60+ WPM
- Maintain 90%+ accuracy

**Hard Completion:**
- Achieve 70+ WPM
- Maintain 90%+ accuracy
- 🎉 Trigger Easter Egg!

### Progress Persistence
- Saved per language (ID/EN separate)
- Displayed as badges (PASSED/LOCKED)
- Stored in JSON file
- Reset option available

---

## 🎮 Gameplay Controls

| Key | Action |
|-----|--------|
| `A-Z`, `0-9`, symbols | Type characters |
| `Space` | Type space |
| `Backspace` | Delete (smart lock) |
| `TAB` | Restart with new words |
| `ESC` | Exit to menu |
| `S` | Toggle sound effects |

### Smart Backspace Lock
- Tidak bisa hapus kata yang sudah benar
- Only delete characters after last correct space
- Prevents accidental deletion of progress

---

## 🔊 Sound Effects

Rapid Texter memiliki sound feedback untuk navigasi:

| Sound | Trigger |
|-------|---------|
| `true.wav` | Navigasi berhasil, input valid |
| `false.wav` | Input invalid, pagination mentok |

**Toggle SFX:**
- Tekan `S` dari menu manapun
- Status ditampilkan di status bar
- Settings tersimpan otomatis

---

## 📜 Game History

Semua permainan dicatat di history:

| Data | Description |
|------|-------------|
| WPM | Words Per Minute |
| Accuracy | Persentase akurasi |
| Time | Durasi sesi (detik) |
| Target WPM | Target yang harus dicapai |
| Errors | Jumlah kesalahan |
| Difficulty | Level kesulitan |
| Language | Bahasa yang digunakan |
| Mode | Manual atau Campaign |
| Timestamp | Waktu permainan |

**Akses History:**
- Pilih \"Show History\" dari Main Menu
- Gunakan `1`/`2` untuk navigasi halaman
- Tekan `C` untuk clear history

---

## 🎨 Visual Feedback

### Color Coding

| Color | Meaning |
|-------|---------|
| ⬜ White | Belum diketik |
| 🟩 Green | Correct |
| 🟥 Red | Error |
| 🟨 Yellow | Cursor position (`^`) |

### Screen Layout
```
┌─────────────────────────────────────┐
│ [Mode] [Difficulty]     Time: 30s   │
├─────────────────────────────────────┤
│                                     │
│   the quick brown fox jumps over    │
│                    ^                │
│                                     │
├─────────────────────────────────────┤
│ TAB: Restart    ESC: Exit           │
└─────────────────────────────────────┘
```

---

## ⏱️ Time Modes

| Mode | Duration | Description |
|------|----------|-------------|
| Quick | 15s | Speed bursts |
| Standard | 30s | Default practice |
| Endurance | 60s | Stamina training |
| Custom | User input | Any duration |
| Unlimited | ∞ | No time pressure |

### Timer Behavior
- **Limited:** Countdown, ends when time expires
- **Unlimited:** Count up, ends when all words typed

---

## 🎁 Easter Eggs

### 🎵 Rick Roll
- **Trigger:** Complete Hard difficulty for the first time
- **Content:** ASCII art animation + audio
- **Note:** Only triggers once per language

### 🏅 Programmer Certification
- **Trigger:** Pass Programmer Mode (50 WPM + 90%)
- **Reward:** Certification badge displayed

### ✨ Credits
- **Access:** Press `C` from menu
- **Content:** Developer names with animation
- **Surprise:** May include Rick Roll!

---

## 💡 Tips & Strategies

### For Beginners
1. Focus on **accuracy over speed**
2. Build muscle memory
3. Don't look at keyboard
4. Use proper finger placement

### For Intermediate
1. Maintain consistent rhythm
2. Watch for longer words
3. Use all 10 fingers
4. Practice daily

### For Advanced
1. Stay calm on complex words
2. Develop typing rhythm
3. Perfect your technique
4. Challenge yourself with Hard mode

### For Programmers
1. Practice symbol keys
2. Learn common patterns
3. Don't rush on special characters
4. Memorize bracket positions

---

## 🎓 Training Programs

### 1-Week Beginner
**Goal:** 35 WPM + 85% accuracy

- Day 1-2: Easy mode, 3 sessions × 10 min
- Day 3-4: Easy mode, focus accuracy
- Day 5-6: Mix Easy and Medium
- Day 7: Test on Medium

### 1-Month Intermediate
**Goal:** Unlock Hard difficulty

- Week 1: Master Easy (40+ WPM consistently)
- Week 2: Medium practice (50-60 WPM)
- Week 3: Push to 60+ WPM on Medium
- Week 4: Pass Medium, start Hard

---

## ❓ FAQ

**Q: Can I pause during gameplay?**  
A: Tidak ada pause. Gunakan Unlimited mode jika butuh fleksibilitas.

**Q: Does backspace count as error?**  
A: Tidak, tapi karakter yang salah tetap dihitung.

**Q: Can I unlock Hard without completing Medium?**  
A: Tidak, progression sequential.

**Q: What happens if I close mid-session?**  
A: Progress tidak tersimpan. Harus sampai results screen.

**Q: Can I reset only one language?**  
A: Tidak, reset global untuk semua bahasa.

**Q: What if I score 69 WPM on Hard?**  
A: Perlu exactly 70+ WPM. Coba lagi!

**Q: Can I get Rick Rolled multiple times?**  
A: First time per language auto-trigger. Setelah itu via Credits.

---

## 📚 Related Documentation

- [[API-Reference]] - Technical documentation
- [[Build-Guide]] - Compile from source
- [[Project-Structure]] - Code organization
- [[Contributing-Guide]] - Contribute code

---

**Last Updated:** January 2026  
**Game Version:** 1.0.0  
**Difficulty Levels:** 4 (Easy, Medium, Hard, Programmer)

---

## 🔗 Navigasi

<div align="center">

[[◀ Home|Home]] • [[Build Guide ▶|Build-Guide]]

</div>
