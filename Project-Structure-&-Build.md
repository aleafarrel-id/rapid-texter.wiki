<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📁 Project Structure</h1>
<p>Dokumentasi ini menjelaskan struktur folder dan file dari project <strong>Rapid Texter</strong> secara mendetail.</p>
<hr>
<h2>🌲 Tree Structure</h2>
<pre><code>rapid-texter/
│
├── 📄 .gitignore                 # Git ignore configuration
├── 📄 CMakeLists.txt             # CMake build configuration
├── 📄 LICENSE                    # MIT License file
├── 📄 README.md                  # Project documentation
├── 📄 create_appimage.sh         # Linux AppImage builder script
├── 📄 make_installer.nsi         # Windows NSIS installer script
│
├── 📂 assets/                    # Word database files
│   ├── en.txt                    # English word dictionary (1000+ words)
│   ├── id.txt                    # Indonesian word dictionary (1000+ words)
│   └── prog.txt                  # Programming syntax database (C++ keywords)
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
│   ├── ProgressManager.h         # Campaign progress persistence
│   ├── Stats.h                   # Statistics calculation struct
│   ├── Terminal.h                # Cross-platform terminal wrapper
│   └── TextProvider.h            # Word database provider
│
└── 📂 src/                       # C++ Implementation files
    ├── GameEngine.cpp            # Game logic implementation
    ├── GameUI.cpp                # UI rendering implementation
    ├── ProgressManager.cpp       # Progress save/load implementation
    ├── Terminal.cpp              # Terminal API implementation
    ├── TextProvider.cpp          # Word filtering and selection
    └── main.cpp                  # Application entry point
</code></pre>
<hr>
<h2>📋 File &amp; Folder Breakdown</h2>
<h3>🔧 <strong>Root Configuration Files</strong></h3>
<h4><code>.gitignore</code></h4>
<p><strong>Purpose</strong>: Menentukan file/folder yang diabaikan oleh Git version control.</p>
<p><strong>Contents</strong>:</p>
<ul>
<li>Build artifacts (<code>.ninja</code>, <code>CMakeFiles/</code>, <code>*.o</code>, <code>*.obj</code>)</li>
<li>IDE configurations (<code>.vscode/</code>, <code>.vs/</code>)</li>
<li>Compiled executables (<code>RapidTexter.exe</code>, <code>rapid_texter</code>)</li>
<li>Progress data (<code>progress.json</code>)</li>
<li>Distribution files (<code>*.AppImage</code>, <code>build_linux/</code>, <code>AppDir/</code>)</li>
</ul>
<p><strong>Why Important</strong>: Mencegah file temporary dan binary masuk ke repository, menjaga repository tetap bersih.</p>
<hr>
<h4><code>CMakeLists.txt</code></h4>
<p><strong>Purpose</strong>: Konfigurasi build system untuk CMake.</p>
<p><strong>Key Features</strong>:</p>
<ul>
<li><strong>Cross-platform compilation</strong>: Mendukung Windows (MSVC, MinGW) dan Linux (GCC, Clang)</li>
<li><strong>Resource embedding</strong>: Otomatis embed icon di Windows executable melalui <code>app.rc</code></li>
<li><strong>Static linking</strong>: Menghasilkan portable executable (Windows)</li>
<li><strong>Asset copying</strong>: Otomatis copy folder <code>assets/</code>, <code>roll/</code>, dan <code>resources/</code> ke build output</li>
<li><strong>Library linking</strong>: Link ke <code>winmm</code> dan <code>Shell32</code> (Windows) atau <code>Threads</code> (Linux)</li>
</ul>
<p><strong>Build Process</strong>:</p>
<pre><code class="language-bash">cmake CMakeLists.txt
cmake --build .
</code></pre>
<p><strong>Platform-Specific Behavior</strong>:</p>
<ul>
<li><strong>Windows</strong>: Embed icon, static link runtime, link multimedia libraries</li>
<li><strong>Linux</strong>: Link pthread untuk threading</li>
</ul>
<hr>
<h4><code>LICENSE</code></h4>
<p><strong>Purpose</strong>: Lisensi legal project.</p>
<p><strong>Type</strong>: MIT License<br>
<strong>Author</strong>: Alea Farrel<br>
<strong>Year</strong>: 2025</p>
<p><strong>Permissions</strong>: Open source, bebas digunakan, dimodifikasi, dan didistribusikan dengan tetap menyertakan copyright notice.</p>
<hr>
<h4><code>README.md</code></h4>
<p><strong>Purpose</strong>: Dokumentasi utama project untuk GitHub.</p>
<p><strong>Sections</strong>:</p>
<ul>
<li><strong>Features</strong>: Highlight fitur-fitur utama (multi-bahasa, programmer mode, statistik real-time)</li>
<li><strong>Installation</strong>: Panduan compile dan run</li>
<li><strong>Project Structure</strong>: Overview struktur folder</li>
<li><strong>License</strong>: Informasi lisensi</li>
</ul>
<p><strong>Audience</strong>: Developer yang ingin compile dari source atau berkontribusi ke project.</p>
<hr>
<h4><code>create_appimage.sh</code></h4>
<p><strong>Purpose</strong>: Script untuk membuat distribusi <strong>AppImage</strong> di Linux.</p>
<p><strong>What is AppImage?</strong><br>
Format distribusi universal Linux yang:</p>
<ul>
<li>Self-contained (semua dependency termasuk di dalamnya)</li>
<li>Tidak perlu instalasi (double-click to run)</li>
<li>Portable (bisa dijalankan di berbagai distro Linux)</li>
</ul>
<p><strong>Build Process</strong>:</p>
<ol>
<li>Download <code>appimagetool</code> dari GitHub (jika belum ada)</li>
<li>Compile project dengan CMake</li>
<li>Siapkan struktur <code>AppDir/</code> (format khusus AppImage)</li>
<li>Copy executable, assets, dan icon</li>
<li>Buat file <code>.desktop</code> (launcher Linux)</li>
<li>Buat <code>AppRun</code> script (smart launcher yang otomatis buka terminal)</li>
<li>Package semuanya menjadi <code>RapidTexter-x86_64.AppImage</code></li>
</ol>
<p><strong>Smart Launcher Feature</strong>:</p>
<ul>
<li>Jika di-run dari terminal: Langsung jalankan game</li>
<li>Jika di-double click dari GUI: Otomatis buka terminal emulator terlebih dahulu</li>
</ul>
<p><strong>Supported Terminal Emulators</strong>:</p>
<ul>
<li>gnome-terminal</li>
<li>konsole</li>
<li>xfce4-terminal</li>
<li>terminator</li>
<li>xterm</li>
</ul>
<hr>
<h4><code>make_installer.nsi</code></h4>
<p><strong>Purpose</strong>: Script untuk membuat <strong>installer Windows</strong> menggunakan NSIS (Nullsoft Scriptable Install System).</p>
<p><strong>What is NSIS?</strong><br>
Tool untuk membuat installer Windows professional dengan wizard interface.</p>
<p><strong>Installer Features</strong>:</p>
<ul>
<li><strong>Modern UI</strong>: Interface installer yang modern dan user-friendly</li>
<li><strong>Icon embedding</strong>: Installer memiliki icon branded</li>
<li><strong>License agreement</strong>: Menampilkan MIT License sebelum instalasi</li>
<li><strong>Custom install location</strong>: User bisa pilih folder instalasi</li>
<li><strong>Shortcuts</strong>: Otomatis buat shortcut di Start Menu dan Desktop</li>
<li><strong>Uninstaller</strong>: Generate uninstaller otomatis</li>
<li><strong>Registry integration</strong>: Register aplikasi di Windows Add/Remove Programs</li>
</ul>
<p><strong>Installation Structure</strong>:</p>
<pre><code>%PROGRAMFILES%\Rapid Texter\
├── RapidTexter.exe
├── assets/
├── roll/
└── resources/
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-bash">makensis make_installer.nsi
# Output: RapidTexter_Setup.exe
</code></pre>
<hr>
<h3>📦 <strong>Assets Folder</strong></h3>
<h4><code>assets/en.txt</code></h4>
<p><strong>Purpose</strong>: Database kata Bahasa Inggris.</p>
<p><strong>Statistics</strong>:</p>
<ul>
<li><strong>Total words</strong>: 1000+ common English words</li>
<li><strong>Source</strong>: Most frequent words in English language</li>
<li><strong>Range</strong>: 2-9 characters per word</li>
</ul>
<p><strong>Usage</strong>: Digunakan saat user memilih language mode "English (EN)".</p>
<p><strong>Format</strong>: Plain text, satu kata per baris.</p>
<p><strong>Example words</strong>:</p>
<pre><code>as
that
have
with
from
what
</code></pre>
<hr>
<h4><code>assets/id.txt</code></h4>
<p><strong>Purpose</strong>: Database kata Bahasa Indonesia.</p>
<p><strong>Statistics</strong>:</p>
<ul>
<li><strong>Total words</strong>: 1000+ kata umum Bahasa Indonesia</li>
<li><strong>Source</strong>: Kata-kata paling sering digunakan dalam Bahasa Indonesia</li>
<li><strong>Range</strong>: 2-12 karakter per kata</li>
</ul>
<p><strong>Usage</strong>: Digunakan saat user memilih language mode "Indonesia (ID)".</p>
<p><strong>Format</strong>: Plain text, satu kata per baris.</p>
<p><strong>Example words</strong>:</p>
<pre><code>sebagai
saya
bahwa
adalah
untuk
dengan
</code></pre>
<hr>
<h4><code>assets/prog.txt</code></h4>
<p><strong>Purpose</strong>: Database sintaks programming (C++).</p>
<p><strong>Content Types</strong>:</p>
<ul>
<li><strong>Keywords</strong>: <code>int</code>, <code>return</code>, <code>class</code>, <code>public</code>, <code>private</code>, <code>virtual</code></li>
<li><strong>Standard library</strong>: <code>std::vector</code>, <code>std::cout</code>, <code>std::string</code></li>
<li><strong>Syntax patterns</strong>: <code>#include &lt;iostream&gt;</code>, <code>using namespace std;</code></li>
<li><strong>Operators</strong>: <code>++</code>, <code>--</code>, <code>+=</code>, <code>==</code>, <code>!=</code></li>
<li><strong>Control structures</strong>: <code>if</code>, <code>else</code>, <code>for</code>, <code>while</code>, <code>switch</code></li>
<li><strong>Functions</strong>: <code>main()</code>, <code>sizeof()</code>, <code>getline()</code></li>
</ul>
<p><strong>Statistics</strong>:</p>
<ul>
<li><strong>Total entries</strong>: 200+ programming syntax patterns</li>
<li><strong>Range</strong>: 1-30 characters (termasuk syntax dengan spasi)</li>
</ul>
<p><strong>Usage</strong>: Digunakan saat user memilih "Programmer Mode" (difficulty level 4).</p>
<p><strong>Special Feature</strong>: Tidak ada filter panjang kata, semua syntax pattern valid.</p>
<hr>
<h3>🎨 <strong>Resources Folder</strong></h3>
<h4><code>resources/app.rc</code></h4>
<p><strong>Purpose</strong>: Windows Resource Script untuk embed metadata dan icon ke executable.</p>
<p><strong>Components</strong>:</p>
<ol>
<li>
<p><strong>Icon Resource</strong>:</p>
<ul>
<li>ID: <code>IDI_ICON1</code></li>
<li>File: <code>app_icon.ico</code></li>
<li>Digunakan untuk: Executable icon, taskbar icon</li>
</ul>
</li>
<li>
<p><strong>Version Information</strong>:</p>
<ul>
<li>File Version: <code>1.0.0.0</code></li>
<li>Product Version: <code>1.0.0.0</code></li>
<li>Company Name: <code>Alea Farrel</code></li>
<li>File Description: <code>Rapid Texter - Terminal Typing Game</code></li>
<li>Legal Copyright: <code>Copyright (C) 2025 Alea Farrel. Licensed under MIT.</code></li>
<li>Product Name: <code>Rapid Texter</code></li>
</ul>
</li>
</ol>
<p><strong>Why Important</strong>:</p>
<ul>
<li>Membuat executable terlihat professional di Windows</li>
<li>Menampilkan metadata di Properties &gt; Details</li>
<li>Icon muncul di File Explorer dan taskbar</li>
</ul>
<p><strong>Compilation</strong>: Otomatis dicompile oleh CMake jika platform Windows terdeteksi.</p>
<hr>
<h4><code>resources/app_icon.ico</code></h4>
<p><strong>Purpose</strong>: Windows icon file (multi-resolution).</p>
<p><strong>Specifications</strong>:</p>
<ul>
<li><strong>Format</strong>: ICO (Windows Icon)</li>
<li><strong>Resolutions</strong>: Multiple sizes (16x16, 32x32, 48x48, 256x256)</li>
<li><strong>Bit depth</strong>: 32-bit (support transparency)</li>
</ul>
<p><strong>Usage</strong>:</p>
<ul>
<li>Embedded ke executable Windows (via <code>app.rc</code>)</li>
<li>Ditampilkan di File Explorer</li>
<li>Ditampilkan di taskbar saat aplikasi berjalan</li>
<li>Digunakan di installer NSIS</li>
</ul>
<hr>
<h4><code>resources/app_icon.png</code></h4>
<p><strong>Purpose</strong>: PNG icon file untuk Linux AppImage.</p>
<p><strong>Specifications</strong>:</p>
<ul>
<li><strong>Format</strong>: PNG</li>
<li><strong>Resolution</strong>: 256x256 pixels (recommended for Linux icons)</li>
<li><strong>Transparency</strong>: Yes</li>
</ul>
<p><strong>Usage</strong>:</p>
<ul>
<li>Digunakan di AppImage sebagai <code>.DirIcon</code></li>
<li>Dicopy ke <code>hicolor/256x256/apps/</code> (Linux icon standard)</li>
<li>Ditampilkan di application menu Linux</li>
</ul>
<hr>
<h3>🎭 <strong>Roll Folder (Easter Egg Assets)</strong></h3>
<h4><code>roll/roll.wav</code></h4>
<p><strong>Purpose</strong>: Audio file untuk Rick Roll easter egg.</p>
<p><strong>Specifications</strong>:</p>
<ul>
<li><strong>Song</strong>: "Never Gonna Give You Up" by Rick Astley</li>
<li><strong>Format</strong>: WAV (uncompressed audio)</li>
<li><strong>Duration</strong>: ~30 seconds (loopable excerpt)</li>
</ul>
<p><strong>Trigger</strong>: Diputar saat user menyelesaikan Hard difficulty untuk pertama kali.</p>
<p><strong>Platform Support</strong>:</p>
<ul>
<li><strong>Windows</strong>: Dimainkan oleh PowerShell script (<code>roll.ps1</code>)</li>
<li><strong>Linux</strong>: Dimainkan oleh Bash script (<code>roll.sh</code>)</li>
</ul>
<hr>
<h4><code>roll/astley.txt</code></h4>
<p><strong>Purpose</strong>: ASCII art animation frames untuk Rick Roll visual.</p>
<p><strong>Format</strong>:</p>
<ul>
<li>Plain text file</li>
<li>Berisi frame-by-frame ASCII art</li>
<li><strong>32 lines per frame</strong> (standard terminal height)</li>
<li>Total frames: ~3000 lines (multiple frames untuk animasi)</li>
</ul>
<p><strong>Content</strong>: ASCII art representation dari video "Never Gonna Give You Up".</p>
<p><strong>Rendering</strong>: Script membaca file line-by-line dan menampilkan frame secara berurutan dengan delay untuk menciptakan animasi.</p>
<hr>
<h4><code>roll/roll.ps1</code></h4>
<p><strong>Purpose</strong>: PowerShell script untuk menjalankan Rick Roll di Windows.</p>
<p><strong>Features</strong>:</p>
<ol>
<li><strong>ANSI Support</strong>: Enable Virtual Terminal Processing untuk warna</li>
<li><strong>Audio Playback</strong>: Gunakan <code>System.Media.SoundPlayer</code> untuk play WAV</li>
<li><strong>Frame Rendering</strong>: Render ASCII animation dengan ANSI optimization</li>
<li><strong>Frame Rate Control</strong>: 33ms per frame (~30 FPS)</li>
<li><strong>Interrupt Support</strong>: User bisa tekan tombol apa saja untuk skip</li>
<li><strong>Window Sizing</strong>: Otomatis resize console window ke 85x34</li>
<li><strong>Title Change</strong>: Ubah window title jadi "Press ANY KEY to Stop"</li>
</ol>
<p><strong>Optimization Techniques</strong>:</p>
<ul>
<li>ANSI clear codes untuk menghindari flicker</li>
<li>String builder untuk batch output</li>
<li>Atomic write operations (satu flush per frame)</li>
</ul>
<p><strong>Error Handling</strong>:</p>
<ul>
<li>Check file existence (<code>roll.wav</code> dan <code>astley.txt</code>)</li>
<li>Comprehensive cleanup di try-finally block</li>
</ul>
<hr>
<h4><code>roll/roll.sh</code></h4>
<p><strong>Purpose</strong>: Bash script untuk menjalankan Rick Roll di Linux/macOS.</p>
<p><strong>Features</strong>:</p>
<ol>
<li><strong>Audio Playback</strong>: Gunakan <code>paplay</code> (PulseAudio) atau <code>aplay</code> (ALSA)</li>
<li><strong>Frame Rendering</strong>: Read file dengan file descriptor 3 (untuk isolasi input)</li>
<li><strong>Interrupt Support</strong>: <code>read -t 0.005 -n 1</code> untuk non-blocking keyboard check</li>
<li><strong>Terminal State Management</strong>: Simpan dan restore terminal settings</li>
<li><strong>Title Change</strong>: Escape code <code>\033]0;...\007</code> untuk ubah window title</li>
<li><strong>Cleanup Function</strong>: Trap SIGINT/SIGTERM untuk graceful exit</li>
</ol>
<p><strong>Technical Details</strong>:</p>
<ul>
<li><code>stty -echo</code>: Matikan echo untuk prevent visual corruption</li>
<li><code>exec 3&lt; file</code>: File descriptor separation untuk avoid stdin conflict</li>
<li><code>read -t timeout</code>: Replace sleep dengan read timeout untuk responsiveness</li>
</ul>
<p><strong>Compatibility</strong>:</p>
<ul>
<li>Works on Linux (Bash 4.0+)</li>
<li>Works on macOS (zsh/bash)</li>
<li>Fallback audio players jika paplay/aplay tidak ada</li>
</ul>
<hr>
<h3>🔷 <strong>Include Folder (Header Files)</strong></h3>
<h4><code>include/GameEngine.h</code></h4>
<p><strong>Purpose</strong>: Deklarasi class utama yang mengelola seluruh aplikasi.</p>
<p><strong>Key Components</strong>:</p>
<ul>
<li><strong>State Machine Enum</strong>: <code>GameState</code> (MENU_LANGUAGE, MENU_DURATION, MENU_MODE, MENU_DIFFICULTY, PLAYING, RESULTS, CREDITS, EXIT)</li>
<li><strong>GameEngine Class</strong>: Main controller aplikasi</li>
</ul>
<p><strong>Responsibilities</strong>:</p>
<ul>
<li>Mengelola state transitions</li>
<li>Handle user input di setiap state</li>
<li>Coordinate antara Terminal, TextProvider, ProgressManager, dan GameUI</li>
<li>Implement gameplay logic (WPM calculation, accuracy tracking)</li>
<li>Easter egg logic (Rick Roll trigger)</li>
</ul>
<p><strong>Key Methods</strong>:</p>
<ul>
<li><code>run()</code>: Main loop (state machine executor)</li>
<li><code>handleMenuLanguage()</code>: Language selection screen</li>
<li><code>handleMenuDuration()</code>: Duration selection screen</li>
<li><code>handleMenuMode()</code>: Mode selection (manual/campaign)</li>
<li><code>handleMenuDifficulty()</code>: Difficulty/setup screen</li>
<li><code>gameLoop()</code>: Gameplay loop</li>
<li><code>showResults()</code>: Results screen</li>
<li><code>showCredits()</code>: Credits screen</li>
<li><code>playRickRoll()</code>: Easter egg executor</li>
</ul>
<hr>
<h4><code>include/GameUI.h</code></h4>
<p><strong>Purpose</strong>: Deklarasi class helper untuk rendering UI.</p>
<p><strong>Responsibilities</strong>:</p>
<ul>
<li>Abstract UI rendering dari game logic</li>
<li>Menyediakan high-level drawing functions</li>
<li>Handle user input untuk string</li>
</ul>
<p><strong>Key Methods</strong>:</p>
<ul>
<li><code>drawBox()</code>: Menggambar ASCII border box</li>
<li><code>printCentered()</code>: Print text di tengah layar</li>
<li><code>drawStatusBar()</code>: Render status bar di bawah</li>
<li><code>getStringInput()</code>: Read string input dari user (dengan validasi)</li>
</ul>
<p><strong>Design Pattern</strong>: Helper/Utility class (tidak memiliki Terminal sendiri, menerima reference)</p>
<hr>
<h4><code>include/ProgressManager.h</code></h4>
<p><strong>Purpose</strong>: Deklarasi class untuk mengelola progress persistence.</p>
<p><strong>Key Components</strong>:</p>
<ul>
<li>
<p><strong>LanguageProgress Struct</strong>: Menyimpan progress per bahasa</p>
<ul>
<li><code>unlocked</code>: Map difficulty → unlock status</li>
<li><code>completed</code>: Map difficulty → completion status</li>
<li><code>hardCompletedEver</code>: Flag untuk Rick Roll logic</li>
</ul>
</li>
<li>
<p><strong>ProgressManager Class</strong>: Save/load manager</p>
</li>
</ul>
<p><strong>Responsibilities</strong>:</p>
<ul>
<li>Load progress dari <code>progress.json</code> saat startup</li>
<li>Save progress setelah achievement unlock/complete</li>
<li>Track progress terpisah untuk setiap bahasa (ID, EN)</li>
<li>Reset progress (dengan konfirmasi)</li>
</ul>
<p><strong>File Format</strong>: JSON (custom parser, tidak depend external library)</p>
<p><strong>Unlock Requirements</strong>:</p>
<ul>
<li>Easy → Medium: 40 WPM + 80% accuracy</li>
<li>Medium → Hard: 60 WPM + 90% accuracy</li>
<li>Hard Complete: 70 WPM + 90% accuracy (trigger Rick Roll)</li>
<li>Programmer Cert: 50 WPM + 90% accuracy</li>
</ul>
<hr>
<h4><code>include/Stats.h</code></h4>
<p><strong>Purpose</strong>: Deklarasi struct untuk statistik gameplay.</p>
<p><strong>Components</strong>:</p>
<ul>
<li>
<p><strong>Data Members</strong>:</p>
<ul>
<li><code>wpm</code>: Words Per Minute</li>
<li><code>accuracy</code>: Percentage (0-100)</li>
<li><code>timeTaken</code>: Seconds</li>
<li><code>totalKeystrokes</code>: Total keys pressed</li>
<li><code>correctKeystrokes</code>: Correct keys pressed</li>
<li><code>errors</code>: Error count</li>
</ul>
</li>
<li>
<p><strong>Methods</strong>:</p>
<ul>
<li><code>calculate()</code>: Hitung WPM dan accuracy dari raw data</li>
<li><code>reset()</code>: Reset semua nilai ke 0</li>
</ul>
</li>
</ul>
<p><strong>Calculation Formulas</strong>:</p>
<ul>
<li>WPM = <code>(correctKeystrokes / 5) / (timeTaken / 60)</code></li>
<li>Accuracy = <code>(correctKeystrokes / totalKeystrokes) * 100</code></li>
</ul>
<p><strong>Why 5?</strong>: Standar industri typing test menghitung 1 word = 5 characters</p>
<hr>
<h4><code>include/Terminal.h</code></h4>
<p><strong>Purpose</strong>: Deklarasi class wrapper untuk operasi terminal cross-platform.</p>
<p><strong>Key Components</strong>:</p>
<ul>
<li><strong>Color Enum</strong>: RED, GREEN, YELLOW, BLUE, CYAN, MAGENTA, WHITE, BLACK</li>
<li><strong>Terminal Class</strong>: Abstract platform differences</li>
</ul>
<p><strong>Responsibilities</strong>:</p>
<ul>
<li>Initialize terminal (raw mode, ANSI support, alternate screen)</li>
<li>Cleanup terminal (restore original state)</li>
<li>Clear screen</li>
<li>Cursor control (hide/show/move)</li>
<li>Color support (foreground/background)</li>
<li>Non-blocking input</li>
<li>Get terminal dimensions</li>
</ul>
<p><strong>Platform Support</strong>:</p>
<ul>
<li><strong>Windows</strong>: Win32 Console API (<code>GetStdHandle</code>, <code>SetConsoleMode</code>, <code>GetConsoleScreenBufferInfo</code>)</li>
<li><strong>Linux/macOS</strong>: POSIX API (<code>termios</code>, <code>ioctl</code>, <code>select</code>)</li>
</ul>
<p><strong>Optimization</strong>: Internal output buffering untuk reduce I/O overhead</p>
<hr>
<h4><code>include/TextProvider.h</code></h4>
<p><strong>Purpose</strong>: Deklarasi class untuk mengelola word database.</p>
<p><strong>Key Components</strong>:</p>
<ul>
<li><strong>Difficulty Enum</strong>: EASY, MEDIUM, HARD, PROGRAMMER</li>
<li><strong>TextProvider Class</strong>: Word provider dengan filtering</li>
</ul>
<p><strong>Responsibilities</strong>:</p>
<ul>
<li>Load word files ke memory</li>
<li>Filter kata berdasarkan difficulty</li>
<li>Random selection</li>
<li>Support multi-language</li>
</ul>
<p><strong>Difficulty Filters</strong>:</p>
<ul>
<li>EASY: <code>length ≤ 6</code></li>
<li>MEDIUM: <code>length ≤ 10</code></li>
<li>HARD: <code>length ≤ 14</code></li>
<li>PROGRAMMER: No filter (semua syntax valid)</li>
</ul>
<p><strong>Data Structure</strong>: <code>map&lt;string, vector&lt;string&gt;&gt;</code> (language → word list)</p>
<hr>
<h3>💻 <strong>Src Folder (Implementation Files)</strong></h3>
<h4><code>src/GameEngine.cpp</code></h4>
<p><strong>Purpose</strong>: Implementasi seluruh game logic.</p>
<p><strong>File Size</strong>: 1200+ lines (largest file, core of the application)</p>
<p><strong>Key Implementations</strong>:</p>
<ul>
<li><strong>State Machine Loop</strong>: Switch-case untuk handle setiap state</li>
<li><strong>Menu Rendering</strong>: Responsive UI dengan resize detection</li>
<li><strong>Gameplay Loop</strong>: Real-time input processing, timer management</li>
<li><strong>Statistics Calculation</strong>: WPM, accuracy, error tracking</li>
<li><strong>Campaign Logic</strong>: Unlock/complete achievements</li>
<li><strong>Rick Roll Integration</strong>: Terminal state management untuk external scripts</li>
<li><strong>Language Restoration</strong>: Handle Programmer mode language switching</li>
</ul>
<p><strong>Optimization Features</strong>:</p>
<ul>
<li>Terminal flush batching (reduce I/O calls)</li>
<li>Resize detection untuk conditional redraw</li>
<li>Smart input buffer clearing</li>
<li>Frame rate limiting</li>
</ul>
<p><strong>Easter Egg Details</strong>:</p>
<ul>
<li>Triggered on FIRST Hard completion per language</li>
<li>Aggressive input clearing untuk prevent premature exit</li>
<li>Comprehensive terminal state reset after script</li>
<li>Flag tracking (<code>rickRollAlreadyShown</code>) untuk prevent duplicate</li>
</ul>
<hr>
<h4><code>src/GameUI.cpp</code></h4>
<p><strong>Purpose</strong>: Implementasi UI rendering utilities.</p>
<p><strong>Key Implementations</strong>:</p>
<ul>
<li><strong>Box Drawing</strong>: ASCII art border dengan customizable size &amp; color</li>
<li><strong>Centered Text</strong>: Automatic horizontal centering calculation</li>
<li><strong>Status Bar</strong>: Bottom-screen info bar dengan background color</li>
<li><strong>String Input</strong>: Real-time input dengan validation (digits-only mode)</li>
</ul>
<p><strong>Rendering Techniques</strong>:</p>
<ul>
<li>ANSI escape codes untuk colors &amp; positioning</li>
<li>Background color filling dengan spasi</li>
<li>Cursor positioning untuk aligned text</li>
<li>Visual feedback untuk user input</li>
</ul>
<hr>
<h4><code>src/ProgressManager.cpp</code></h4>
<p><strong>Purpose</strong>: Implementasi progress persistence system.</p>
<p><strong>Key Implementations</strong>:</p>
<ul>
<li><strong>Simple JSON Parser</strong>: Custom parser tanpa external dependency</li>
<li><strong>Cross-platform File Paths</strong>:
<ul>
<li>Windows: <code>%APPDATA%\RapidTexter\progress.json</code></li>
<li>Linux: <code>~/.local/share/RapidTexter/progress.json</code></li>
</ul>
</li>
<li><strong>Directory Creation</strong>: Otomatis buat folder jika belum ada</li>
<li><strong>Default Values</strong>: Initialize progress untuk bahasa baru</li>
</ul>
<p><strong>JSON Structure</strong>:</p>
<pre><code class="language-json">{
  "languages": {
    "id": {
      "easy_unlocked": true,
      "medium_unlocked": false,
      "hard_unlocked": false,
      "programmer_unlocked": true,
      "easy_completed": false,
      ...
      "hard_completed_ever": false
    },
    "en": { ... }
  }
}
</code></pre>
<p><strong>Why Custom Parser?</strong>: Menghindari dependency ke library besar seperti nlohmann/json, menjaga executable tetap ringan.</p>
<hr>
<h4><code>src/Terminal.cpp</code></h4>
<p><strong>Purpose</strong>: Implementasi cross-platform terminal API.</p>
<p><strong>Key Implementations</strong>:</p>
<p><strong>Windows</strong>:</p>
<ul>
<li><code>GetStdHandle()</code>: Get console handles</li>
<li><code>SetConsoleMode()</code>: Enable raw mode &amp; VT processing</li>
<li><code>GetConsoleScreenBufferInfo()</code>: Get terminal size</li>
<li><code>_kbhit()</code>: Non-blocking input check</li>
<li><code>_getch()</code>: Read character without echo</li>
</ul>
<p><strong>Linux/macOS</strong>:</p>
<ul>
<li><code>tcgetattr()</code>/<code>tcsetattr()</code>: Terminal attribute control</li>
<li><code>ioctl(TIOCGWINSZ)</code>: Get window size</li>
<li><code>select()</code>: Non-blocking input detection</li>
<li><code>read()</code>: Raw character input</li>
</ul>
<p><strong>Alternate Screen Buffer</strong>:</p>
<ul>
<li>Enter: <code>\033[?1049h</code> (create isolated screen)</li>
<li>Exit: <code>\033[?1049l</code> (restore original screen)</li>
<li>Why: Prevent game output dari mengotori terminal history</li>
</ul>
<p><strong>ANSI Code Support</strong>:</p>
<ul>
<li>Windows: Enable via <code>ENABLE_VIRTUAL_TERMINAL_PROCESSING</code></li>
<li>Linux: Native support</li>
</ul>
<p><strong>Comprehensive Cleanup</strong>:</p>
<ul>
<li>Reset ALL SGR attributes (<code>\033[0m</code>)</li>
<li>Reset scroll region (<code>\033[r</code>)</li>
<li>Reset character set (<code>\033(B</code>)</li>
<li>Show cursor (<code>\033[?25h</code>)</li>
<li>Exit alternate screen</li>
</ul>
<hr>
<h4><code>src/TextProvider.cpp</code></h4>
<p><strong>Purpose</strong>: Implementasi word filtering dan selection.</p>
<p><strong>Key Implementations</strong>:</p>
<ul>
<li><strong>File Loading</strong>: Read text file line-by-line</li>
<li><strong>Word Sanitization</strong>: Remove non-ASCII characters</li>
<li><strong>Difficulty Filtering</strong>: Apply length constraints</li>
<li><strong>Random Selection</strong>: Seed with <code>std::time()</code>, use <code>std::rand()</code></li>
</ul>
<p><strong>Why Sanitization?</strong>: File bisa mengandung BOM (Byte Order Mark) atau karakter khusus yang bisa corrupt terminal output.</p>
<hr>
<h4><code>src/main.cpp</code></h4>
<p><strong>Purpose</strong>: Entry point aplikasi.</p>
<p><strong>Implementation</strong>:</p>
<pre><code class="language-cpp">int main() {
    GameEngine engine;
    engine.run();
    return 0;
}
</code></pre>
<p><strong>Simplicity</strong>: Semua logic ada di GameEngine, main hanya instantiate dan run.</p>
<hr>
<h2>🏗️ Build System Architecture</h2>
<h3>Compilation Flow</h3>
<pre><code>CMakeLists.txt → CMake → Platform Detection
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
         rapid_texter)
</code></pre>
<hr>
<h2>📊 File Statistics</h2>

Category | File Count | Total Lines
-- | -- | --
Headers | 6 | ~600 lines
Implementation | 6 | ~2500 lines
Assets | 3 | 2000+ words
Scripts | 4 | ~500 lines
Config | 5 | ~300 lines
Total | 24 files | ~3900 lines


<hr>
<h2>🎯 Key Design Principles</h2>
<h3>1. <strong>Separation of Concerns</strong></h3>
<ul>
<li>Game logic (<code>GameEngine</code>) terpisah dari UI (<code>GameUI</code>)</li>
<li>Terminal API (<code>Terminal</code>) abstract platform differences</li>
<li>Data persistence (<code>ProgressManager</code>) independent dari game logic</li>
</ul>
<h3>2. <strong>Cross-Platform Compatibility</strong></h3>
<ul>
<li>Conditional compilation (<code>#ifdef _WIN32</code>)</li>
<li>Platform-specific implementations di satu file</li>
<li>Consistent API regardless of platform</li>
</ul>
<h3>3. <strong>No External Dependencies</strong></h3>
<ul>
<li>Pure C++17 standard library</li>
<li>No Boost, no SDL, no ncurses</li>
<li>Custom JSON parser</li>
<li>Self-contained executable</li>
</ul>
<h3>4. <strong>Optimization Focus</strong></h3>
<ul>
<li>Output buffer batching</li>
<li>Conditional rendering (resize detection)</li>
<li>Minimal system calls</li>
<li>Efficient memory usage</li>
</ul>
<h3>5. <strong>User Experience</strong></h3>
<ul>
<li>Responsive design (terminal resize support)</li>
<li>Visual feedback (colors, animations)</li>
<li>Easter eggs (Rick Roll)</li>
<li>Progress persistence (save/load)</li>
</ul>
<hr>
<h2>🔄 Data Flow Diagram</h2>
<pre><code>User Input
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
</code></pre>
<hr>
<h2>📝 Naming Conventions</h2>
<h3>Files</h3>
<ul>
<li><strong>Headers</strong>: PascalCase (<code>GameEngine.h</code>)</li>
<li><strong>Implementation</strong>: PascalCase (<code>GameEngine.cpp</code>)</li>
<li><strong>Scripts</strong>: lowercase with underscore (<code>create_appimage.sh</code>)</li>
</ul>
<h3>Classes</h3>
<ul>
<li><strong>PascalCase</strong>: <code>GameEngine</code>, <code>TextProvider</code>, <code>ProgressManager</code></li>
</ul>
<h3>Functions/Methods</h3>
<ul>
<li><strong>camelCase</strong>: <code>getWords()</code>, <code>handleMenuLanguage()</code>, <code>printCentered()</code></li>
</ul>
<h3>Variables</h3>
<ul>
<li><strong>camelCase</strong>: <code>currentState</code>, <code>typedString</code>, <code>targetWords</code></li>
</ul>
<h3>Constants/Enums</h3>
<ul>
<li><strong>UPPER_CASE</strong>: <code>Color::RED</code>, <code>GameState::PLAYING</code></li>
</ul>
<hr>
<h2>🚀 Next Steps</h2>
<p>Setelah memahami struktur project, Anda bisa lanjut ke dokumentasi lain:</p>
<ul>
<li><strong>[Build Guide]</strong>: Cara compile di berbagai platform</li>
<li><strong>[Architecture Overview]</strong>: Deep dive ke design patterns</li>
<li><strong>[API Reference]</strong>: Detail setiap class dan method</li>
<li><strong>[Contributing Guide]</strong>: Cara berkontribusi ke project</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: December 2025<br>
<strong>Maintained By</strong>: Alea Farrel &amp; Team</p></body></html><!--EndFragment-->
</body>
</html>