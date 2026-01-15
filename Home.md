# 🚀 Rapid Texter Wiki

Selamat datang di dokumentasi **Rapid Texter**! Game typing speed berbasis terminal yang cepat dan elegan, dibangun dengan C++17.

---

## 📖 Dokumentasi

| Halaman | Deskripsi |
|---------|-----------|
| [[Project-Structure]] | Struktur folder, file, dan arsitektur codebase |
| [[Build-Guide]] | Panduan compile dari source di Windows, Linux, macOS |
| [[API-Reference]] | Referensi teknis semua class dan method |
| [[Game-Mechanics]] | Panduan gameplay, scoring, dan progression |
| [[Contributing-Guide]] | Cara berkontribusi ke project |

---

## ⚡ Quick Start

### Untuk Pengguna

**Windows:**
```
1. Download RapidTexter_Setup.exe dari Releases
2. Jalankan installer
3. Launch dari Start Menu atau Desktop
```

**Linux:**
```bash
# Download AppImage
chmod +x RapidTexter-x86_64.AppImage
./RapidTexter-x86_64.AppImage
```

📥 **[Download Latest Release](https://github.com/aleafarrel-id/rapid-texter/releases)**

---

### Untuk Developer

```bash
# Clone repository
git clone https://github.com/aleafarrel-id/rapid-texter.git
cd rapid-texter

# Configure dengan CMake
cmake CMakeLists.txt

# Build
cmake --build .

# Run
./RapidTexter      # Linux/macOS
.\RapidTexter.exe  # Windows
```

📚 **Lihat [[Build-Guide]] untuk panduan lengkap**

---

## ✨ Fitur Utama

### 🌐 Multi-Bahasa
- **Indonesia (ID)** - 1000+ kata umum
- **English (EN)** - 1000+ kata frekuensi tinggi
- **Programmer Mode** - 200+ pola sintaks C++

### 🎯 Dua Mode Game
- **Manual Mode** - Latihan bebas dengan target WPM custom
- **Campaign Mode** - Progression terstruktur dengan level unlock

### 📊 Statistik Real-Time
| Metrik | Deskripsi |
|--------|-----------|
| WPM | Words Per Minute - standar industri |
| Accuracy | Persentase ketepatan penekanan tombol |
| Errors | Jumlah kesalahan |
| Time | Waktu berlalu/tersisa |

### 🏆 Tingkat Kesulitan
| Level | Panjang Kata | Requirement |
|-------|--------------|-------------|
| Easy | ≤6 karakter | Default unlocked |
| Medium | ≤10 karakter | 40 WPM + 80% acc |
| Hard | ≤14 karakter | 60 WPM + 90% acc |
| Programmer | All syntax | Always unlocked |

### 🎨 Terminal UI yang Indah
- Color-coded feedback (Hijau = benar, Merah = salah, Kuning = cursor)
- Word-aware wrapping
- Responsive design
- Real-time status indicators

### ⏱️ Mode Waktu Fleksibel
`15s` • `30s` • `60s` • `Custom` • `Unlimited`

### 🎁 Easter Eggs
- 🎵 Rick Roll surprise saat menyelesaikan Hard!
- 🏅 Programmer Certification
- ✨ Hidden credits dengan animasi khusus

### 🔊 Sound Effects
- Feedback audio untuk navigasi berhasil/gagal
- **Async Startup Loading** - Zero UI lag
- Toggle on/off dengan tombol 'S'
- Persisten (tersimpan di settings)

### 📜 Game History
- Riwayat semua permainan tersimpan
- Pagination untuk navigasi history
- Clear history option

---

## 🎯 Ringkasan

| Aspek | Detail |
|-------|--------|
| **Platform** | Windows, Linux, macOS |
| **Bahasa** | C++17 |
| **Build System** | CMake 3.10+ |
| **Ukuran** | ~1 MB executable |
| **Dependencies** | Tidak ada (standalone) |
| **License** | MIT (Open Source) |

---

## 🎓 Jalur Pembelajaran

Baru di project ini? Ikuti urutan bacaan ini:

1. **[[Game-Mechanics]]** - Pahami cara bermain
2. **[[Build-Guide]]** - Jalankan game
3. **[[Project-Structure]]** - Pelajari arsitektur
4. **[[API-Reference]]** - Deep dive ke kode
5. **[[Contributing-Guide]]** - Buat kontribusi pertama

---

## 🚀 Butuh Bantuan?

| Tipe | Link |
|------|------|
| 🐛 Lapor Bug | [GitHub Issues](https://github.com/aleafarrel-id/rapid-texter/issues) |
| 💡 Saran Fitur | [GitHub Issues](https://github.com/aleafarrel-id/rapid-texter/issues) |
| 💬 Diskusi | [GitHub Discussions](https://github.com/aleafarrel-id/rapid-texter/discussions) |

---

## 🏅 Tim Pengembang

- **Alea Farrel** - [@aleafarrel-id](https://github.com/aleafarrel-id)
- **Hensa Katelu**
- **Yanuar Adi Candra**
- **Arif Wibowo P.**
- **Aria Mahendra U.**

---

## 📄 License

**MIT License** - Bebas digunakan, dimodifikasi, dan didistribusikan.

[Lihat LICENSE](https://github.com/aleafarrel-id/rapid-texter/blob/main/LICENSE)

---

<div align="center">

**Made with ❤️ by the Rapid Texter Team**

*Fast fingers, faster code!* ⚡

</div>

---

## 🔗 Navigasi

<div align="center">

[[Game Mechanics ▶|Game-Mechanics]]

</div>
