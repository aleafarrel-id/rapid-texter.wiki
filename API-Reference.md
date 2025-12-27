<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 API Reference</h1>
<p>Complete technical reference untuk semua classes, methods, dan interfaces di <strong>Rapid Texter</strong>.</p>
<hr>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-overview">Overview</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-core-classes">Core Classes</a>
<ul>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#gameengine">GameEngine</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#terminal">Terminal</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#textprovider">TextProvider</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#progressmanager">ProgressManager</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#gameui">GameUI</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-data-structures">Data Structures</a>
<ul>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#stats">Stats</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#languageprogress">LanguageProgress</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-enumerations">Enumerations</a>
<ul>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#gamestate">GameState</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#difficulty">Difficulty</a></li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#color">Color</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-usage-examples">Usage Examples</a></li>
</ul>
<hr>
<h2>🎯 Overview</h2>
<p>Rapid Texter menggunakan <strong>object-oriented architecture</strong> dengan clear separation of concerns:</p>
<ul>
<li><strong>GameEngine</strong>: Orchestrator utama (State Machine)</li>
<li><strong>Terminal</strong>: Platform abstraction layer</li>
<li><strong>TextProvider</strong>: Data provider untuk word banks</li>
<li><strong>ProgressManager</strong>: Persistence layer</li>
<li><strong>GameUI</strong>: Rendering utility functions</li>
</ul>
<p><strong>Design Principles:</strong></p>
<ul>
<li>Single Responsibility</li>
<li>Dependency Injection (GameUI menerima Terminal reference)</li>
<li>Platform Independence (via conditional compilation)</li>
</ul>
<hr>
<h2>🏗️ Core Classes</h2>
<h2>GameEngine</h2>
<p><strong>Header:</strong> <code>include/GameEngine.h</code><br>
<strong>Implementation:</strong> <code>src/GameEngine.cpp</code></p>
<p><strong>Purpose:</strong> Main controller aplikasi yang mengelola State Machine, game logic, dan koordinasi antar components.</p>
<h3>Class Declaration</h3>
<pre><code class="language-cpp">class GameEngine {
public:
    GameEngine();
    void run();

private:
    // Components
    Terminal terminal;
    GameUI gameUI;
    TextProvider textProvider;
    ProgressManager progressManager;
    
    // State Management
    GameState currentState;
    GameState previousState;
    
    // User Settings
    std::string currentLanguage;
    std::string originalLanguage;
    std::string currentMode;
    Difficulty currentDifficulty;
    int targetWPM;
    int selectedDuration;
    
    // Game Session Data
    std::vector&lt;std::string&gt; targetWords;
    std::string flatTargetString;
    std::string typedString;
    int cursorPosition;
    std::chrono::steady_clock::time_point startTime;
    Stats currentStats;
    int timeLimitSeconds;
    bool isGameStarted;
    bool rickRollAlreadyShown;
    
    // Private Methods
    void handleMenuLanguage();
    void handleMenuDuration();
    void handleMenuMode();
    void handleMenuDifficulty();
    void gameLoop();
    void showResults();
    void showCredits();
    void renderGame();
    void processInput(char c);
    void resetSession();
    void playRickRoll();
    void restoreLanguageFromProgrammerMode();
    bool showResetConfirmation();
};
</code></pre>
<hr>
<h3>Public Methods</h3>
<h4><code>GameEngine()</code></h4>
<p><strong>Constructor</strong> - Menginisialisasi game engine.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">GameEngine()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Initialize terminal dengan <code>terminal.initialize()</code></li>
<li>Load word databases dari <code>assets/</code> folder</li>
<li>Set default values (duration: 30s, state: MENU_LANGUAGE)</li>
<li>Initialize gameUI dengan terminal reference</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-cpp">GameEngine engine;  // Ready to run
</code></pre>
<hr>
<h4><code>run()</code></h4>
<p><strong>Main Loop</strong> - Menjalankan State Machine utama aplikasi.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void run()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Loop indefinitely hingga <code>currentState == GameState::EXIT</code></li>
<li>Switch-case dispatch berdasarkan current state</li>
<li>Call handler untuk setiap state</li>
<li>Automatic terminal cleanup saat exit</li>
</ul>
<p><strong>State Flow:</strong></p>
<pre><code>MENU_LANGUAGE → MENU_DURATION → MENU_MODE → MENU_DIFFICULTY → PLAYING → RESULTS → EXIT
                                                    ↓                        ↓
                                                 CREDITS ←-------------------┘
</code></pre>
<p><strong>Example:</strong></p>
<pre><code class="language-cpp">GameEngine engine;
engine.run();  // Blocks until user exits
</code></pre>
<hr>
<h3>Private Methods (Internal API)</h3>
<h4><code>handleMenuLanguage()</code></h4>
<p>Handle language selection menu (ID/EN).</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void handleMenuLanguage()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Display ASCII art banner</li>
<li>Show language options</li>
<li>Handle input: '1' (ID), '2' (EN), 'Q' (Quit)</li>
<li>Transition to <code>MENU_DURATION</code> on selection</li>
</ul>
<hr>
<h4><code>handleMenuDuration()</code></h4>
<p>Handle duration selection menu (15s/30s/60s/Custom/Unlimited).</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void handleMenuDuration()
</code></pre>
<p><strong>Input Options:</strong></p>
<ul>
<li><code>1</code>: 15 seconds</li>
<li><code>2</code>: 30 seconds</li>
<li><code>3</code>: 60 seconds</li>
<li><code>4</code>: Custom (prompt for input)</li>
<li><code>5</code>: Unlimited (-1 internally)</li>
<li><code>B</code>: Back to language menu</li>
</ul>
<hr>
<h4><code>handleMenuMode()</code></h4>
<p>Handle mode selection (Manual/Campaign).</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void handleMenuMode()
</code></pre>
<p><strong>Input Options:</strong></p>
<ul>
<li><code>1</code>: Manual Mode</li>
<li><code>2</code>: Campaign Mode</li>
<li><code>B</code>: Back</li>
</ul>
<hr>
<h4><code>handleMenuDifficulty()</code></h4>
<p>Handle difficulty selection atau manual setup.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void handleMenuDifficulty()
</code></pre>
<p><strong>Behavior:</strong></p>
<p><strong>Manual Mode:</strong></p>
<ul>
<li>Prompt user untuk target WPM</li>
<li>Accept digits only</li>
<li>ENTER: Confirm, ESC: Cancel</li>
</ul>
<p><strong>Campaign Mode:</strong></p>
<ul>
<li>Show difficulty list dengan unlock status</li>
<li>Display completion status (PASSED/LOCKED)</li>
<li>Show unlock requirements</li>
<li>Handle difficulty selection (1-4)</li>
<li>Reset progress option (R) jika Easy completed</li>
</ul>
<p><strong>Input Options:</strong></p>
<ul>
<li><code>1</code>: Easy (unlocked by default)</li>
<li><code>2</code>: Medium (unlock: 40 WPM, 80% accuracy di Easy)</li>
<li><code>3</code>: Hard (unlock: 60 WPM, 90% accuracy di Medium)</li>
<li><code>4</code>: Programmer Mode (always unlocked)</li>
<li><code>C</code>: Credits shortcut</li>
<li><code>R</code>: Reset progress (if available)</li>
<li><code>B</code>: Back</li>
</ul>
<hr>
<h4><code>gameLoop()</code></h4>
<p>Main gameplay loop - handle input dan rendering.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void gameLoop()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Loop while <code>currentState == PLAYING</code></li>
<li>Detect terminal resize (redraw if needed)</li>
<li>Timer management:
<ul>
<li>Start timer on first keystroke</li>
<li>Count down (limited duration)</li>
<li>Count up (unlimited duration)</li>
</ul>
</li>
<li>Call <code>renderGame()</code> setiap frame</li>
<li>Call <code>processInput()</code> saat input available</li>
<li>Transition to <code>RESULTS</code> saat:
<ul>
<li>Time expired (limited mode)</li>
<li>All words typed (completion)</li>
</ul>
</li>
</ul>
<p><strong>Frame Rate:</strong> ~33ms per frame (~30 FPS)</p>
<hr>
<h4><code>renderGame()</code></h4>
<p>Render gameplay screen dengan word highlighting.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void renderGame()
</code></pre>
<p><strong>Rendering Features:</strong></p>
<ul>
<li><strong>Word-aware wrapping</strong>: Kata tidak pernah terpotong di tengah</li>
<li><strong>Color coding</strong>:
<ul>
<li>White: Belum diketik</li>
<li>Green: Correct</li>
<li>Red: Error</li>
</ul>
</li>
<li><strong>Cursor indicator</strong>: Yellow <code>^</code> di bawah current position</li>
<li><strong>Header info</strong>: Mode, time remaining/elapsed</li>
<li><strong>Footer controls</strong>: TAB (Restart), ESC (Exit)</li>
</ul>
<p><strong>Algorithm:</strong></p>
<pre><code>For each word:
    Check if word fits in current line
    If not, move to next line
    For each character in word:
        Determine color based on typed status
        Render character with color
        Show cursor indicator if at position
    Add space after word (except last word)
</code></pre>
<hr>
<h4><code>processInput(char c)</code></h4>
<p>Process single character input selama gameplay.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void processInput(char c)
</code></pre>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>c</code> (char): Karakter yang ditekan user</li>
</ul>
<p><strong>Behavior:</strong></p>
<p><strong>ESC (27):</strong></p>
<ul>
<li>Restore language dari Programmer mode</li>
<li>Transition ke <code>MENU_DIFFICULTY</code></li>
</ul>
<p><strong>TAB (9):</strong></p>
<ul>
<li>Call <code>resetSession()</code></li>
<li>Restart dengan kata baru</li>
</ul>
<p><strong>BACKSPACE (127, 8, '\b'):</strong></p>
<ul>
<li>Smart lock: Tidak bisa hapus kata yang sudah benar</li>
<li>Find checkpoint (last correct space)</li>
<li>Only delete characters after checkpoint</li>
</ul>
<p><strong>Regular Character:</strong></p>
<ul>
<li>Start timer on first character</li>
<li>Compare dengan target character</li>
<li>Update statistics:
<ul>
<li>Increment <code>totalKeystrokes</code></li>
<li>Increment <code>correctKeystrokes</code> if match</li>
<li>Increment <code>errors</code> if mismatch</li>
</ul>
</li>
<li>Advance cursor position</li>
<li>Check completion (if cursor &gt;= target length)</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-cpp">char c = terminal.getInput();
processInput(c);  // Handle the keystroke
</code></pre>
<hr>
<h4><code>resetSession()</code></h4>
<p>Reset semua data game session.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void resetSession()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Call <code>textProvider.getWords()</code> untuk kata baru</li>
<li>Join words dengan spasi → <code>flatTargetString</code></li>
<li>Clear <code>typedString</code> dan reset <code>cursorPosition</code></li>
<li>Reset statistics via <code>currentStats.reset()</code></li>
<li>Reset timer variables</li>
<li>Clear screen</li>
</ul>
<p><strong>Note:</strong> Tidak restore bahasa dari Programmer mode (karena digunakan untuk TAB restart).</p>
<hr>
<h4><code>showResults()</code></h4>
<p>Display hasil permainan dan handle achievement logic.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void showResults()
</code></pre>
<p><strong>Behavior:</strong></p>
<p><strong>Statistics Calculation:</strong></p>
<ul>
<li>Calculate elapsed time</li>
<li>Call <code>currentStats.calculate()</code></li>
<li>Display: WPM, Accuracy, Time, Errors</li>
</ul>
<p><strong>Campaign Mode Logic:</strong></p>
<ul>
<li><strong>Easy Pass</strong>: 40 WPM + 80% accuracy → Unlock Medium</li>
<li><strong>Medium Pass</strong>: 60 WPM + 90% accuracy → Unlock Hard</li>
<li><strong>Hard Pass</strong>: 70 WPM + 90% accuracy → Complete Hard
<ul>
<li>First time completion → Trigger Rick Roll</li>
</ul>
</li>
<li><strong>Programmer Cert</strong>: 50 WPM + 90% accuracy → Certification
<ul>
<li>Save to original language (ID/EN), not "prog"</li>
</ul>
</li>
</ul>
<p><strong>Rick Roll Flow:</strong></p>
<ol>
<li>Display congratulations message (3 seconds)</li>
<li>Clear input buffer aggressively</li>
<li>Call <code>playRickRoll()</code></li>
<li>Set <code>rickRollAlreadyShown = true</code></li>
<li>Clear buffer again after script</li>
<li>Redirect to Credits</li>
</ol>
<p><strong>Input Options:</strong></p>
<ul>
<li><code>ENTER</code>: Continue to menu</li>
<li><code>C</code>: Go to Credits</li>
</ul>
<hr>
<h4><code>showCredits()</code></h4>
<p>Display credits screen dengan easter egg.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void showCredits()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Check <code>rickRollAlreadyShown</code> flag</li>
<li>If false (called from menu): Play Rick Roll</li>
<li>Display developer names:
<ul>
<li>Alea Farrel</li>
<li>Hensa Katelu</li>
<li>Yanuar Adi Candra</li>
<li>Arif Wibowo P.</li>
<li>Aria Mahendra U.</li>
</ul>
</li>
<li>Reset <code>rickRollAlreadyShown</code> untuk next session</li>
</ul>
<p><strong>Input:</strong></p>
<ul>
<li><code>ENTER</code>: Return to previous state</li>
</ul>
<hr>
<h4><code>playRickRoll()</code></h4>
<p>Execute Rick Roll easter egg.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void playRickRoll()
</code></pre>
<p><strong>Behavior:</strong></p>
<p><strong>Terminal State Management:</strong></p>
<ol>
<li>Disable raw mode (untuk script interactivity)</li>
<li>Show cursor</li>
<li>Clear screen (stay in alternate buffer)</li>
</ol>
<p><strong>Script Execution:</strong></p>
<ul>
<li>Windows: <code>powershell -ExecutionPolicy Bypass -File roll/roll.ps1</code></li>
<li>Linux: <code>bash roll/roll.sh</code></li>
</ul>
<p><strong>Comprehensive Reset After:</strong></p>
<ol>
<li>Reset ALL SGR attributes (<code>\033[0m</code>)</li>
<li>Reset scroll region (<code>\033[r</code>)</li>
<li>Reset character set (<code>\033(B</code>)</li>
<li>Clear screen (<code>\033[2J</code>)</li>
<li>Home position (<code>\033[H</code>)</li>
<li>Hide cursor (<code>\033[?25l</code>)</li>
<li>Flush all commands</li>
<li>Delay for stabilization (150ms)</li>
<li>Re-enable raw mode</li>
</ol>
<p><strong>Note:</strong> Tidak keluar dari alternate screen buffer untuk mencegah "flash" ke CLI.</p>
<hr>
<h4><code>restoreLanguageFromProgrammerMode()</code></h4>
<p>Restore bahasa ke pilihan asli setelah Programmer Mode.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void restoreLanguageFromProgrammerMode()
</code></pre>
<p><strong>Behavior:</strong></p>
<pre><code class="language-cpp">if (currentDifficulty == Difficulty::PROGRAMMER &amp;&amp; !originalLanguage.empty()) {
    currentLanguage = originalLanguage;
}
</code></pre>
<p><strong>Called From:</strong></p>
<ul>
<li><code>processInput()</code> saat ESC</li>
<li><code>showResults()</code> setelah game selesai</li>
<li><code>handleMenuDifficulty()</code> saat back</li>
</ul>
<p><strong>Purpose:</strong> Memastikan language kembali ke ID/EN yang dipilih user.</p>
<hr>
<h4><code>showResetConfirmation()</code></h4>
<p>Display confirmation dialog untuk reset progress.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">bool showResetConfirmation()
</code></pre>
<p><strong>Returns:</strong></p>
<ul>
<li><code>true</code>: User confirmed reset</li>
<li><code>false</code>: User cancelled</li>
</ul>
<p><strong>Behavior:</strong></p>
<ul>
<li>Display warning message</li>
<li>Show consequences (delete ALL progress)</li>
<li>Wait for input:
<ul>
<li><code>Y</code>: Call <code>progressManager.resetProgress()</code>, show success message</li>
<li><code>N</code>: Cancel, return false</li>
</ul>
</li>
</ul>
<p><strong>UI Elements:</strong></p>
<ul>
<li>Red box untuk danger indication</li>
<li>Clear warning text</li>
<li>"This action CANNOT be undone!"</li>
</ul>
<hr>
<h2>Terminal</h2>
<p><strong>Header:</strong> <code>include/Terminal.h</code><br>
<strong>Implementation:</strong> <code>src/Terminal.cpp</code></p>
<p><strong>Purpose:</strong> Cross-platform abstraction untuk terminal operations.</p>
<h3>Class Declaration</h3>
<pre><code class="language-cpp">class Terminal {
public:
    Terminal();
    ~Terminal();
    
    // Initialization
    void initialize();
    void cleanup();
    
    // Drawing &amp; Rendering
    void clear();
    void setCursor(int x, int y);
    void setColor(Color color);
    void setBackgroundColor(Color color);
    void resetColor();
    void beep();
    void print(const std::string&amp; text);
    void printAt(int x, int y, const std::string&amp; text);
    void hideCursor();
    void showCursor();
    void flush();
    
    // Input Handling
    bool hasInput();
    char getInput();
    void enableRawMode();
    void disableRawMode();
    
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
</code></pre>
<hr>
<h3>Public Methods</h3>
<h4><code>Terminal()</code></h4>
<p><strong>Constructor</strong> - Initialize member variables.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">Terminal()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Initialize platform-specific handles (Windows) atau termios (Linux)</li>
<li>Does NOT configure terminal yet (call <code>initialize()</code> for that)</li>
</ul>
<hr>
<h4><code>~Terminal()</code></h4>
<p><strong>Destructor</strong> - Cleanup terminal state.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">~Terminal()
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>Automatically call <code>cleanup()</code></li>
<li>Restore terminal to original state</li>
</ul>
<hr>
<h4><code>initialize()</code></h4>
<p>Configure terminal untuk aplikasi.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void initialize()
</code></pre>
<p><strong>Behavior:</strong></p>
<p><strong>Windows:</strong></p>
<ol>
<li>Get console handles (<code>GetStdHandle</code>)</li>
<li>Save original console mode</li>
<li>Enable Virtual Terminal Processing (ANSI support)</li>
<li>Enable raw mode</li>
</ol>
<p><strong>Linux:</strong></p>
<ol>
<li>Save original termios</li>
<li>Enable raw mode (no echo, no canonical)</li>
</ol>
<p><strong>Common:</strong></p>
<ol>
<li>Enter alternate screen buffer (<code>\033[?1049h</code>)</li>
<li>Hide cursor</li>
</ol>
<p><strong>Must Call:</strong> Sebelum menggunakan Terminal operations.</p>
<hr>
<h4><code>cleanup()</code></h4>
<p>Restore terminal ke state original.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void cleanup()
</code></pre>
<p><strong>Behavior:</strong></p>
<p><strong>Comprehensive Reset:</strong></p>
<ol>
<li>Reset SGR attributes (<code>\033[0m</code>)</li>
<li>Reset scroll region (<code>\033[r</code>)</li>
<li>Reset character set (<code>\033(B</code>)</li>
<li>Show cursor (<code>\033[?25h</code>)</li>
<li>Reset cursor style (<code>\033[0 q</code>)</li>
<li>Clear screen (<code>\033[2J</code>)</li>
<li>Home position (<code>\033[H</code>)</li>
<li>Exit alternate screen (<code>\033[?1049l</code>)</li>
<li>Restore window title</li>
<li>Flush all commands</li>
</ol>
<p><strong>Platform-Specific:</strong></p>
<ul>
<li>Windows: Restore console mode via <code>SetConsoleMode</code></li>
<li>Linux: Restore termios via <code>tcsetattr</code></li>
</ul>
<p><strong>Auto-Called:</strong> By destructor.</p>
<hr>
<h4><code>clear()</code></h4>
<p>Clear entire terminal screen.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void clear()
</code></pre>
<p><strong>ANSI Code:</strong> <code>\033[2J\033[H</code></p>
<ul>
<li><code>2J</code>: Clear screen</li>
<li><code>H</code>: Move cursor to home (1,1)</li>
</ul>
<p><strong>Optimization:</strong> Immediately flushed (critical operation).</p>
<hr>
<h4><code>setCursor(int x, int y)</code></h4>
<p>Set cursor position.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void setCursor(int x, int y)
</code></pre>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>x</code> (int): Column (1-based)</li>
<li><code>y</code> (int): Row (1-based)</li>
</ul>
<p><strong>ANSI Code:</strong> <code>\033[&lt;y&gt;;&lt;x&gt;H</code></p>
<p><strong>Optimization:</strong> Buffered (not flushed immediately).</p>
<p><strong>Example:</strong></p>
<pre><code class="language-cpp">terminal.setCursor(10, 5);  // Column 10, Row 5
terminal.print("Hello");     // Print at that position
</code></pre>
<hr>
<h4><code>setColor(Color color)</code></h4>
<p>Set foreground text color.</p>
<p><strong>Signature:</strong></p>
<pre><code class="language-cpp">void setColor(Color color)
</code></pre>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>color</code> (Color): Enum value (RED, GREEN, YELLOW, etc.)</li>
</ul>
<p><strong>ANSI Codes:</strong></p>

Color | Code
-- | --
BLACK | 30
RED | 31
GREEN | 32
YELLOW | 33
BLUE | 34
MAGENTA | 35
CYAN | 36
WHITE | 37
DEFAULT | 39


<hr>
<h2>💡 Usage Examples</h2>
<h3>Example 1: Basic Terminal Usage</h3>
<pre><code class="language-cpp">#include "Terminal.h"

int main() {
    Terminal term;
    term.initialize();
    
    // Clear screen
    term.clear();
    
    // Print colored text
    term.setCursor(10, 5);
    term.setColor(Color::GREEN);
    term.print("Hello, World!");
    term.resetColor();
    
    // Flush output
    term.flush();
    
    // Wait for input
    while (!term.hasInput()) {}
    char c = term.getInput();
    
    // Cleanup
    term.cleanup();
    return 0;
}
</code></pre>
<hr>
<h3>Example 2: Word Provider Usage</h3>
<pre><code class="language-cpp">#include "TextProvider.h"

int main() {
    TextProvider provider;
    
    // Load databases
    provider.loadWords("en", "assets/en.txt");
    
    // Get 30 easy words
    auto words = provider.getWords("en", Difficulty::EASY, 30);
    
    // Print words
    for (const auto&amp; word : words) {
        std::cout &lt;&lt; word &lt;&lt; " ";
    }
    
    return 0;
}
</code></pre>
<hr>
<h3>Example 3: Progress Management</h3>
<pre><code class="language-cpp">#include "ProgressManager.h"

int main() {
    ProgressManager progress;
    
    // Check unlock status
    if (progress.isUnlocked("en", Difficulty::EASY)) {
        std::cout &lt;&lt; "Easy is unlocked!\n";
    }
    
    // Simulate achievement
    progress.setUnlocked("en", Difficulty::MEDIUM, true);
    progress.setCompleted("en", Difficulty::EASY, true);
    
    // Save to disk
    progress.saveProgress();
    
    return 0;
}
</code></pre>
<hr>
<h3>Example 4: Drawing UI</h3>
<pre><code class="language-cpp">#include "Terminal.h"
#include "GameUI.h"

int main() {
    Terminal term;
    term.initialize();
    GameUI ui(term);
    
    // Draw a box
    int w = term.getWidth();
    int h = term.getHeight();
    ui.drawBox(w/2 - 25, h/2 - 5, 50, 10, Color::CYAN);
    
    // Print centered text
    ui.printCentered(h/2, "RAPID TEXTER", Color::WHITE);
    
    // Draw status bar
    ui.drawStatusBar("en", 30, "campaign");
    
    term.flush();
    
    // Wait
    while (!term.hasInput()) {}
    
    term.cleanup();
    return 0;
}
</code></pre>
<hr>
<h3>Example 5: Complete Mini-Game</h3>
<pre><code class="language-cpp">#include "GameEngine.h"

int main() {
    // Initialize game engine
    GameEngine engine;
    
    // Run game (blocks until exit)
    engine.run();
    
    // Automatic cleanup by destructor
    return 0;
}
</code></pre>
<hr>
<h2>🔄 State Machine Flow</h2>
<pre><code>              Start
                ↓
         MENU_LANGUAGE ←──────────┐
                ↓                 │
         MENU_DURATION ←──────┐   │
                ↓             │   │
            MENU_MODE ←────┐  │   │
                ↓          │  │   │
       MENU_DIFFICULTY ────┤  │   │
                ↓          │  │   │
            PLAYING        │  │   │
                ↓          │  │   │
            RESULTS ───────┴──┘   │
                ↓                 │
            CREDITS ──────────────┘
                ↓
              EXIT
</code></pre>
<hr>
<h2>🎯 Best Practices</h2>
<h3>1. Terminal Usage</h3>
<p><strong>Always flush after rendering:</strong></p>
<pre><code class="language-cpp">// ❌ Bad
terminal.print("Hello");
// Output tidak muncul

// ✅ Good
terminal.print("Hello");
terminal.flush();
</code></pre>
<hr>
<h3>2. Color Management</h3>
<p><strong>Always reset colors:</strong></p>
<pre><code class="language-cpp">// ❌ Bad
terminal.setColor(Color::RED);
terminal.print("Error!");
// Next text tetap merah

// ✅ Good
terminal.setColor(Color::RED);
terminal.print("Error!");
terminal.resetColor();
</code></pre>
<hr>
<h3>3. Progress Saving</h3>
<p><strong>Save after every achievement:</strong></p>
<pre><code class="language-cpp">// ✅ Good
progress.setUnlocked("en", Difficulty::MEDIUM, true);
progress.saveProgress();  // Immediate persistence
</code></pre>
<hr>
<h3>4. Resource Management</h3>
<p><strong>Use RAII:</strong></p>
<pre><code class="language-cpp">// ✅ Good - Automatic cleanup
{
    Terminal term;
    term.initialize();
    // Use terminal
}  // Destructor calls cleanup()
</code></pre>
<hr>
<h3>5. Error Handling</h3>
<p><strong>Check file operations:</strong></p>
<pre><code class="language-cpp">// ✅ Good
if (!provider.loadWords("en", "assets/en.txt")) {
    std::cerr &lt;&lt; "Failed to load word database!\n";
    return 1;
}
</code></pre>
<hr>
<h2>🚨 Common Pitfalls</h2>
<h3>1. Forgetting to Flush</h3>
<p><strong>Problem:</strong> Output tidak muncul di screen.</p>
<p><strong>Solution:</strong> Call <code>terminal.flush()</code> setelah batch rendering.</p>
<hr>
<h3>2. Color Bleeding</h3>
<p><strong>Problem:</strong> Warna ter-apply ke text berikutnya.</p>
<p><strong>Solution:</strong> Always <code>resetColor()</code> setelah colored output.</p>
<hr>
<h3>3. Progress Not Saving</h3>
<p><strong>Problem:</strong> Achievement hilang setelah restart.</p>
<p><strong>Solution:</strong> Call <code>progressManager.saveProgress()</code> setelah setiap achievement.</p>
<hr>
<h3>4. Platform-Specific Issues</h3>
<p><strong>Problem:</strong> Code work di Linux tapi tidak di Windows.</p>
<p><strong>Solution:</strong> Use Terminal abstraction, jangan langsung pakai POSIX APIs.</p>
<hr>
<h2>📖 Further Reading</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Project-Structure">Project Structure</a></strong> - Understand file organization</li>
<li><strong><a href="https://claude.ai/chat/Build-Guide">Build Guide</a></strong> - Compile the project</li>
<li><strong><a href="https://claude.ai/chat/Game-Mechanics">Game Mechanics</a></strong> - Understand gameplay rules</li>
<li><strong><a href="https://claude.ai/chat/Contributing-Guide">Contributing Guide</a></strong> - Modify the code</li>
</ul>
<hr>
<p><strong>Last Updated:</strong> December 2025<br>
<strong>API Version:</strong> 1.0.0<br>
<strong>C++ Standard:</strong> C++17</p></body></html><!--EndFragment-->
</body>
</html># 📚 API Reference

Complete technical reference untuk semua classes, methods, dan interfaces di **Rapid Texter**.

---

## 📋 Table of Contents

- [[Overview](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-overview)](#-overview)
- [[Core Classes](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-core-classes)](#-core-classes)
  - [[GameEngine](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#gameengine)](#gameengine)
  - [[Terminal](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#terminal)](#terminal)
  - [[TextProvider](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#textprovider)](#textprovider)
  - [[ProgressManager](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#progressmanager)](#progressmanager)
  - [[GameUI](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#gameui)](#gameui)
- [[Data Structures](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-data-structures)](#-data-structures)
  - [[Stats](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#stats)](#stats)
  - [[LanguageProgress](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#languageprogress)](#languageprogress)
- [[Enumerations](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-enumerations)](#-enumerations)
  - [[GameState](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#gamestate)](#gamestate)
  - [[Difficulty](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#difficulty)](#difficulty)
  - [[Color](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#color)](#color)
- [[Usage Examples](https://claude.ai/chat/5832e22d-101e-4703-b009-079df9a87866#-usage-examples)](#-usage-examples)

---

## 🎯 Overview

Rapid Texter menggunakan **object-oriented architecture** dengan clear separation of concerns:

- **GameEngine**: Orchestrator utama (State Machine)
- **Terminal**: Platform abstraction layer
- **TextProvider**: Data provider untuk word banks
- **ProgressManager**: Persistence layer
- **GameUI**: Rendering utility functions

**Design Principles:**
- Single Responsibility
- Dependency Injection (GameUI menerima Terminal reference)
- Platform Independence (via conditional compilation)

---

## 🏗️ Core Classes

## GameEngine

**Header:** `include/GameEngine.h`  
**Implementation:** `src/GameEngine.cpp`

**Purpose:** Main controller aplikasi yang mengelola State Machine, game logic, dan koordinasi antar components.

### Class Declaration

```cpp
class GameEngine {
public:
    GameEngine();
    void run();

private:
    // Components
    Terminal terminal;
    GameUI gameUI;
    TextProvider textProvider;
    ProgressManager progressManager;
    
    // State Management
    GameState currentState;
    GameState previousState;
    
    // User Settings
    std::string currentLanguage;
    std::string originalLanguage;
    std::string currentMode;
    Difficulty currentDifficulty;
    int targetWPM;
    int selectedDuration;
    
    // Game Session Data
    std::vector<std::string> targetWords;
    std::string flatTargetString;
    std::string typedString;
    int cursorPosition;
    std::chrono::steady_clock::time_point startTime;
    Stats currentStats;
    int timeLimitSeconds;
    bool isGameStarted;
    bool rickRollAlreadyShown;
    
    // Private Methods
    void handleMenuLanguage();
    void handleMenuDuration();
    void handleMenuMode();
    void handleMenuDifficulty();
    void gameLoop();
    void showResults();
    void showCredits();
    void renderGame();
    void processInput(char c);
    void resetSession();
    void playRickRoll();
    void restoreLanguageFromProgrammerMode();
    bool showResetConfirmation();
};
```

---

### Public Methods

#### `GameEngine()`

**Constructor** - Menginisialisasi game engine.

**Signature:**
```cpp
GameEngine()
```

**Behavior:**
- Initialize terminal dengan `terminal.initialize()`
- Load word databases dari `assets/` folder
- Set default values (duration: 30s, state: MENU_LANGUAGE)
- Initialize gameUI dengan terminal reference

**Example:**
```cpp
GameEngine engine;  // Ready to run
```

---

#### `run()`

**Main Loop** - Menjalankan State Machine utama aplikasi.

**Signature:**
```cpp
void run()
```

**Behavior:**
- Loop indefinitely hingga `currentState == GameState::EXIT`
- Switch-case dispatch berdasarkan current state
- Call handler untuk setiap state
- Automatic terminal cleanup saat exit

**State Flow:**
```
MENU_LANGUAGE → MENU_DURATION → MENU_MODE → MENU_DIFFICULTY → PLAYING → RESULTS → EXIT
                                                    ↓                        ↓
                                                 CREDITS ←-------------------┘
```

**Example:**
```cpp
GameEngine engine;
engine.run();  // Blocks until user exits
```

---

### Private Methods (Internal API)

#### `handleMenuLanguage()`

Handle language selection menu (ID/EN).

**Signature:**
```cpp
void handleMenuLanguage()
```

**Behavior:**
- Display ASCII art banner
- Show language options
- Handle input: '1' (ID), '2' (EN), 'Q' (Quit)
- Transition to `MENU_DURATION` on selection

---

#### `handleMenuDuration()`

Handle duration selection menu (15s/30s/60s/Custom/Unlimited).

**Signature:**
```cpp
void handleMenuDuration()
```

**Input Options:**
- `1`: 15 seconds
- `2`: 30 seconds
- `3`: 60 seconds
- `4`: Custom (prompt for input)
- `5`: Unlimited (-1 internally)
- `B`: Back to language menu

---

#### `handleMenuMode()`

Handle mode selection (Manual/Campaign).

**Signature:**
```cpp
void handleMenuMode()
```

**Input Options:**
- `1`: Manual Mode
- `2`: Campaign Mode
- `B`: Back

---

#### `handleMenuDifficulty()`

Handle difficulty selection atau manual setup.

**Signature:**
```cpp
void handleMenuDifficulty()
```

**Behavior:**

**Manual Mode:**
- Prompt user untuk target WPM
- Accept digits only
- ENTER: Confirm, ESC: Cancel

**Campaign Mode:**
- Show difficulty list dengan unlock status
- Display completion status (PASSED/LOCKED)
- Show unlock requirements
- Handle difficulty selection (1-4)
- Reset progress option (R) jika Easy completed

**Input Options:**
- `1`: Easy (unlocked by default)
- `2`: Medium (unlock: 40 WPM, 80% accuracy di Easy)
- `3`: Hard (unlock: 60 WPM, 90% accuracy di Medium)
- `4`: Programmer Mode (always unlocked)
- `C`: Credits shortcut
- `R`: Reset progress (if available)
- `B`: Back

---

#### `gameLoop()`

Main gameplay loop - handle input dan rendering.

**Signature:**
```cpp
void gameLoop()
```

**Behavior:**
- Loop while `currentState == PLAYING`
- Detect terminal resize (redraw if needed)
- Timer management:
  - Start timer on first keystroke
  - Count down (limited duration)
  - Count up (unlimited duration)
- Call `renderGame()` setiap frame
- Call `processInput()` saat input available
- Transition to `RESULTS` saat:
  - Time expired (limited mode)
  - All words typed (completion)

**Frame Rate:** ~33ms per frame (~30 FPS)

---

#### `renderGame()`

Render gameplay screen dengan word highlighting.

**Signature:**
```cpp
void renderGame()
```

**Rendering Features:**
- **Word-aware wrapping**: Kata tidak pernah terpotong di tengah
- **Color coding**:
  - White: Belum diketik
  - Green: Correct
  - Red: Error
- **Cursor indicator**: Yellow `^` di bawah current position
- **Header info**: Mode, time remaining/elapsed
- **Footer controls**: TAB (Restart), ESC (Exit)

**Algorithm:**
```
For each word:
    Check if word fits in current line
    If not, move to next line
    For each character in word:
        Determine color based on typed status
        Render character with color
        Show cursor indicator if at position
    Add space after word (except last word)
```

---

#### `processInput(char c)`

Process single character input selama gameplay.

**Signature:**
```cpp
void processInput(char c)
```

**Parameters:**
- `c` (char): Karakter yang ditekan user

**Behavior:**

**ESC (27):**
- Restore language dari Programmer mode
- Transition ke `MENU_DIFFICULTY`

**TAB (9):**
- Call `resetSession()`
- Restart dengan kata baru

**BACKSPACE (127, 8, '\b'):**
- Smart lock: Tidak bisa hapus kata yang sudah benar
- Find checkpoint (last correct space)
- Only delete characters after checkpoint

**Regular Character:**
- Start timer on first character
- Compare dengan target character
- Update statistics:
  - Increment `totalKeystrokes`
  - Increment `correctKeystrokes` if match
  - Increment `errors` if mismatch
- Advance cursor position
- Check completion (if cursor >= target length)

**Example:**
```cpp
char c = terminal.getInput();
processInput(c);  // Handle the keystroke
```

---

#### `resetSession()`

Reset semua data game session.

**Signature:**
```cpp
void resetSession()
```

**Behavior:**
- Call `textProvider.getWords()` untuk kata baru
- Join words dengan spasi → `flatTargetString`
- Clear `typedString` dan reset `cursorPosition`
- Reset statistics via `currentStats.reset()`
- Reset timer variables
- Clear screen

**Note:** Tidak restore bahasa dari Programmer mode (karena digunakan untuk TAB restart).

---

#### `showResults()`

Display hasil permainan dan handle achievement logic.

**Signature:**
```cpp
void showResults()
```

**Behavior:**

**Statistics Calculation:**
- Calculate elapsed time
- Call `currentStats.calculate()`
- Display: WPM, Accuracy, Time, Errors

**Campaign Mode Logic:**
- **Easy Pass**: 40 WPM + 80% accuracy → Unlock Medium
- **Medium Pass**: 60 WPM + 90% accuracy → Unlock Hard
- **Hard Pass**: 70 WPM + 90% accuracy → Complete Hard
  - First time completion → Trigger Rick Roll
- **Programmer Cert**: 50 WPM + 90% accuracy → Certification
  - Save to original language (ID/EN), not "prog"

**Rick Roll Flow:**
1. Display congratulations message (3 seconds)
2. Clear input buffer aggressively
3. Call `playRickRoll()`
4. Set `rickRollAlreadyShown = true`
5. Clear buffer again after script
6. Redirect to Credits

**Input Options:**
- `ENTER`: Continue to menu
- `C`: Go to Credits

---

#### `showCredits()`

Display credits screen dengan easter egg.

**Signature:**
```cpp
void showCredits()
```

**Behavior:**
- Check `rickRollAlreadyShown` flag
- If false (called from menu): Play Rick Roll
- Display developer names:
  - Alea Farrel
  - Hensa Katelu
  - Yanuar Adi Candra
  - Arif Wibowo P.
  - Aria Mahendra U.
- Reset `rickRollAlreadyShown` untuk next session

**Input:**
- `ENTER`: Return to previous state

---

#### `playRickRoll()`

Execute Rick Roll easter egg.

**Signature:**
```cpp
void playRickRoll()
```

**Behavior:**

**Terminal State Management:**
1. Disable raw mode (untuk script interactivity)
2. Show cursor
3. Clear screen (stay in alternate buffer)

**Script Execution:**
- Windows: `powershell -ExecutionPolicy Bypass -File roll/roll.ps1`
- Linux: `bash roll/roll.sh`

**Comprehensive Reset After:**
1. Reset ALL SGR attributes (`\033[0m`)
2. Reset scroll region (`\033[r`)
3. Reset character set (`\033(B`)
4. Clear screen (`\033[2J`)
5. Home position (`\033[H`)
6. Hide cursor (`\033[?25l`)
7. Flush all commands
8. Delay for stabilization (150ms)
9. Re-enable raw mode

**Note:** Tidak keluar dari alternate screen buffer untuk mencegah "flash" ke CLI.

---

#### `restoreLanguageFromProgrammerMode()`

Restore bahasa ke pilihan asli setelah Programmer Mode.

**Signature:**
```cpp
void restoreLanguageFromProgrammerMode()
```

**Behavior:**
```cpp
if (currentDifficulty == Difficulty::PROGRAMMER && !originalLanguage.empty()) {
    currentLanguage = originalLanguage;
}
```

**Called From:**
- `processInput()` saat ESC
- `showResults()` setelah game selesai
- `handleMenuDifficulty()` saat back

**Purpose:** Memastikan language kembali ke ID/EN yang dipilih user.

---

#### `showResetConfirmation()`

Display confirmation dialog untuk reset progress.

**Signature:**
```cpp
bool showResetConfirmation()
```

**Returns:**
- `true`: User confirmed reset
- `false`: User cancelled

**Behavior:**
- Display warning message
- Show consequences (delete ALL progress)
- Wait for input:
  - `Y`: Call `progressManager.resetProgress()`, show success message
  - `N`: Cancel, return false

**UI Elements:**
- Red box untuk danger indication
- Clear warning text
- "This action CANNOT be undone!"

---

## Terminal

**Header:** `include/Terminal.h`  
**Implementation:** `src/Terminal.cpp`

**Purpose:** Cross-platform abstraction untuk terminal operations.

### Class Declaration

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

### Public Methods

#### `Terminal()`

**Constructor** - Initialize member variables.

**Signature:**
```cpp
Terminal()
```

**Behavior:**
- Initialize platform-specific handles (Windows) atau termios (Linux)
- Does NOT configure terminal yet (call `initialize()` for that)

---

#### `~Terminal()`

**Destructor** - Cleanup terminal state.

**Signature:**
```cpp
~Terminal()
```

**Behavior:**
- Automatically call `cleanup()`
- Restore terminal to original state

---

#### `initialize()`

Configure terminal untuk aplikasi.

**Signature:**
```cpp
void initialize()
```

**Behavior:**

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

**Must Call:** Sebelum menggunakan Terminal operations.

---

#### `cleanup()`

Restore terminal ke state original.

**Signature:**
```cpp
void cleanup()
```

**Behavior:**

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
- Windows: Restore console mode via `SetConsoleMode`
- Linux: Restore termios via `tcsetattr`

**Auto-Called:** By destructor.

---

#### `clear()`

Clear entire terminal screen.

**Signature:**
```cpp
void clear()
```

**ANSI Code:** `\033[2J\033[H`
- `2J`: Clear screen
- `H`: Move cursor to home (1,1)

**Optimization:** Immediately flushed (critical operation).

---

#### `setCursor(int x, int y)`

Set cursor position.

**Signature:**
```cpp
void setCursor(int x, int y)
```

**Parameters:**
- `x` (int): Column (1-based)
- `y` (int): Row (1-based)

**ANSI Code:** `\033[<y>;<x>H`

**Optimization:** Buffered (not flushed immediately).

**Example:**
```cpp
terminal.setCursor(10, 5);  // Column 10, Row 5
terminal.print("Hello");     // Print at that position
```

---

#### `setColor(Color color)`

Set foreground text color.

**Signature:**
```cpp
void setColor(Color color)
```

**Parameters:**
- `color` (Color): Enum value (RED, GREEN, YELLOW, etc.)

**ANSI Codes:**
| Color | Code |
|-------|------|
| BLACK | 30 |
| RED | 31 |
| GREEN | 32 |
| YELLOW | 33 |
| BLUE | 34 |
| MAGENTA | 35 |
| CYAN | 36 |
| WHITE | 37 |
| DEFAULT | 39 |

**Example:**
```cpp
terminal.setColor(Color::GREEN);
terminal.print("Success!");
terminal.resetColor();
```

---

#### `setBackgroundColor(Color color)`

Set background color.

**Signature:**
```cpp
void setBackgroundColor(Color color)
```

**ANSI Codes:** 40-47, 49 (same as foreground + 10)

**Example:**
```cpp
terminal.setBackgroundColor(Color::BLUE);
terminal.print("   Status Bar   ");
terminal.resetColor();
```

---

#### `resetColor()`

Reset all colors to default.

**Signature:**
```cpp
void resetColor()
```

**ANSI Code:** `\033[0m`

**Resets:**
- Foreground color
- Background color
- Bold, italic, underline attributes

---

#### `beep()`

Play system beep sound.

**Signature:**
```cpp
void beep()
```

**Implementation:** Output ASCII bell character (`\a`)

**Note:** Immediately flushed untuk audio feedback.

---

#### `print(const std::string& text)`

Print text at current cursor position.

**Signature:**
```cpp
void print(const std::string& text)
```

**Parameters:**
- `text` (const std::string&): Text to print

**Optimization:** Buffered. Call `flush()` untuk render.

**Example:**
```cpp
terminal.print("Hello ");
terminal.print("World");
terminal.flush();  // Render both at once
```

---

#### `printAt(int x, int y, const std::string& text)`

Print text at specific position.

**Signature:**
```cpp
void printAt(int x, int y, const std::string& text)
```

**Parameters:**
- `x` (int): Column
- `y` (int): Row
- `text` (const std::string&): Text to print

**Equivalent to:**
```cpp
setCursor(x, y);
print(text);
```

---

#### `hideCursor()`

Hide terminal cursor.

**Signature:**
```cpp
void hideCursor()
```

**ANSI Code:** `\033[?25l`

**Use Case:** Prevent cursor interference dengan game rendering.

**Note:** Auto-flushed untuk immediate effect.

---

#### `showCursor()`

Show terminal cursor.

**Signature:**
```cpp
void showCursor()
```

**ANSI Code:** `\033[?25h`

**Use Case:** String input fields.

---

#### `flush()`

Flush internal output buffer ke screen.

**Signature:**
```cpp
void flush()
```

**Behavior:**
1. Get buffered string
2. Output via `std::cout`
3. Flush cout
4. Clear buffer

**Critical:** Call di akhir setiap rendering frame.

**Performance:** Reduce hundreds of I/O calls menjadi one per frame.

---

#### `hasInput()`

Check if keyboard input available (non-blocking).

**Signature:**
```cpp
bool hasInput()
```

**Returns:**
- `true`: Key pressed, ready to read
- `false`: No input

**Implementation:**
- Windows: `_kbhit()`
- Linux: `select()` dengan timeout 0

**Example:**
```cpp
if (terminal.hasInput()) {
    char c = terminal.getInput();
    // Handle input
}
```

---

#### `getInput()`

Read single character dari input.

**Signature:**
```cpp
char getInput()
```

**Returns:**
- Character code (ASCII atau special keys)

**Implementation:**
- Windows: `_getch()`
- Linux: `read(STDIN_FILENO, &c, 1)`

**Special Keys:**
- Arrow keys: 2-byte sequence di Windows
- BACKSPACE: 127, 8, atau '\b'
- ENTER: 10 (LF) atau 13 (CR)
- ESC: 27
- TAB: 9

---

#### `enableRawMode()`

Enable raw mode terminal.

**Signature:**
```cpp
void enableRawMode()
```

**Effects:**
- No echo (typed characters tidak muncul otomatis)
- No line buffering (langsung baca per character)
- No special key processing (Ctrl+C tidak auto-terminate)

**Windows:** Disable `ENABLE_ECHO_INPUT` dan `ENABLE_LINE_INPUT`

**Linux:** Disable `ECHO` dan `ICANON` di termios

---

#### `disableRawMode()`

Restore normal terminal mode.

**Signature:**
```cpp
void disableRawMode()
```

**Use Case:** Sebelum call external scripts (Rick Roll).

---

#### `getWidth()`

Get terminal width dalam columns.

**Signature:**
```cpp
int getWidth()
```

**Returns:** Number of columns

**Implementation:**
- Windows: `GetConsoleScreenBufferInfo`
- Linux: `ioctl(TIOCGWINSZ)`

---

#### `getHeight()`

Get terminal height dalam rows.

**Signature:**
```cpp
int getHeight()
```

**Returns:** Number of rows

---

## TextProvider

**Header:** `include/TextProvider.h`  
**Implementation:** `src/TextProvider.cpp`

**Purpose:** Manage word databases dan provide filtered words berdasarkan difficulty.

### Class Declaration

```cpp
class TextProvider {
public:
    TextProvider();
    
    bool loadWords(const std::string& language, const std::string& filename);
    
    std::vector<std::string> getWords(
        const std::string& language,
        Difficulty difficulty,
        int count
    );

private:
    std::map<std::string, std::vector<std::string>> wordBanks;
    
    bool isWordValidForDifficulty(const std::string& word, Difficulty difficulty);
};
```

---

### Public Methods

#### `TextProvider()`

**Constructor** - Initialize random seed.

**Signature:**
```cpp
TextProvider()
```

**Behavior:**
- Call `std::srand(std::time(nullptr))` untuk random selection

---

#### `loadWords(const std::string& language, const std::string& filename)`

Load word database dari file.

**Signature:**
```cpp
bool loadWords(const std::string& language, const std::string& filename)
```

**Parameters:**
- `language` (const std::string&): Language code ("id", "en", "prog")
- `filename` (const std::string&): Path to text file

**Returns:**
- `true`: File loaded successfully
- `false`: File not found atau error

**Behavior:**
1. Open file dengan `std::ifstream`
2. Read word by word (space/newline delimited)
3. Sanitize words (remove non-ASCII)
4. Store ke `wordBanks[language]`

**Example:**
```cpp
TextProvider provider;
provider.loadWords("id", "assets/id.txt");
provider.loadWords("en", "assets/en.txt");
provider.loadWords("prog", "assets/prog.txt");
```

---

#### `getWords(const std::string& language, Difficulty difficulty, int count)`

Get random words filtered by difficulty.

**Signature:**
```cpp
std::vector<std::string> getWords(
    const std::string& language,
    Difficulty difficulty,
    int count
)
```

**Parameters:**
- `language`: Language code
- `difficulty`: Difficulty level untuk filtering
- `count`: Number of words to return

**Returns:**
- Vector of random words (size = count)

**Algorithm:**
1. Get word bank untuk language
2. Filter words by difficulty:
   - EASY: length ≤ 6
   - MEDIUM: length ≤ 10
   - HARD: length ≤ 14
   - PROGRAMMER: No filter
3. Randomly select `count` words dari filtered list

**Example:**
```cpp
auto words = provider.getWords("en", Difficulty::EASY, 30);
// Returns 30 random easy words
```

---

### Private Methods

#### `isWordValidForDifficulty(const std::string& word, Difficulty difficulty)`

Check if word valid untuk difficulty tertentu.

**Signature:**
```cpp
bool isWordValidForDifficulty(const std::string& word, Difficulty difficulty)
```

**Logic:**
```cpp
switch (difficulty) {
    case Difficulty::EASY:       return len <= 6;
    case Difficulty::MEDIUM:     return len <= 10;
    case Difficulty::HARD:       return len <= 14;
    case Difficulty::PROGRAMMER: return true;
}
```

---

## ProgressManager

**Header:** `include/ProgressManager.h`  
**Implementation:** `src/ProgressManager.cpp`

**Purpose:** Handle save/load campaign progress dari file JSON.

### Class Declaration

```cpp
class ProgressManager {
public:
    ProgressManager();
    
    bool loadProgress();
    bool saveProgress();
    bool resetProgress();
    
    LanguageProgress& getLanguageProgress(const std::string& language);
    
    bool isUnlocked(const std::string& language, Difficulty difficulty);
    bool isCompleted(const std::string& language, Difficulty difficulty);
    
    void setUnlocked(const std::string& language, Difficulty difficulty, bool unlocked = true);
    void setCompleted(const std::string& language, Difficulty difficulty, bool completed = true);
    
    bool wasHardCompletedBefore(const std::string& language);
    void markHardCompleted(const std::string& language);

private:
    std::map<std::string, LanguageProgress> progressData;
    std::string filename;
    
    Difficulty stringToDifficulty(const std::string& diffStr);
    std::string difficultyToString(Difficulty diff);
};
```

---

### Public Methods

#### `ProgressManager()`

**Constructor** - Initialize dengan default progress.

**Signature:**
```cpp
ProgressManager()
```

**Behavior:**
1. Determine data directory:
   - Windows: `%APPDATA%\RapidTexter\`
   - Linux: `~/.local/share/RapidTexter/`
2. Set filename: `<datadir>/progress.json`
3. Initialize default progress untuk "id" dan "en"
4. Call `loadProgress()` (override dengan saved data jika ada)

**Default Values:**
- Easy: Unlocked
- Medium: Locked
- Hard: Locked
- Programmer: Unlocked
- All completed: false

---

#### `loadProgress()`

Load progress dari JSON file.

**Signature:**
```cpp
bool loadProgress()
```

**Returns:**
- `true`: File loaded successfully
- `false`: File tidak ada (use defaults)

**JSON Structure:**
```json
{
  "languages": {
    "id": {
      "easy_unlocked": true,
      "medium_unlocked": false,
      "hard_unlocked": false,
      "programmer_unlocked": true,
      "easy_completed": false,
      "medium_completed": false,
      "hard_completed": false,
      "programmer_completed": false,
      "hard_completed_ever": false
    },
    "en": { ... }
  }
}
```

**Note:** Custom parser (no external JSON library dependency).

---

#### `saveProgress()`

Save progress ke JSON file.

**Signature:**
```cpp
bool saveProgress()
```

**Returns:**
- `true`: File saved successfully
- `false`: Write error

**Behavior:**
1. Open file untuk write
2. Generate JSON structure
3. Write untuk setiap language (id, en)
4. Close file

**Call After:**
- Achievement unlock
- Level completion
- Progress reset

---

#### `resetProgress()`

Reset semua progress ke default.

**Signature:**
```cpp
bool resetProgress()
```

**Returns:**
- `true`: Reset successful

**Behavior:**
1. Reinitialize `progressData["id"]` dan `progressData["en"]`
2. Delete file dengan `std::remove()`
3. Call `saveProgress()` untuk create fresh file

---

#### `getLanguageProgress(const std::string& language)`

Get reference ke progress data untuk language.

**Signature:**
```cpp
LanguageProgress& getLanguageProgress(const std::string& language)
```

**Parameters:**
- `language`: "id", "en", atau "prog"

**Returns:** Reference ke `LanguageProgress` struct

**Use Case:** Direct manipulation (advanced usage).

---

#### `isUnlocked(const std::string& language, Difficulty difficulty)`

Check jika difficulty unlocked.

**Signature:**
```cpp
bool isUnlocked(const std::string& language, Difficulty difficulty)
```

**Returns:**
- `true`: User dapat play difficulty ini
- `false`: Locked, perlu unlock dulu

**Example:**
```cpp
if (progressManager.isUnlocked("en", Difficulty::MEDIUM)) {
    // Can play Medium
}
```

---

#### `isCompleted(const std::string& language, Difficulty difficulty)`

Check jika difficulty completed.

**Signature:**
```cpp
bool isCompleted(const std::string& language, Difficulty difficulty)
```

**Returns:**
- `true`: User sudah pass difficulty ini
- `false`: Belum completed

**UI Usage:** Display "PASSED" badge.

---

#### `setUnlocked(const std::string& language, Difficulty difficulty, bool unlocked = true)`

Set unlock status untuk difficulty.

**Signature:**
```cpp
void setUnlocked(const std::string& language, Difficulty difficulty, bool unlocked = true)
```

**Parameters:**
- `language`: Language code
- `difficulty`: Difficulty level
- `unlocked`: Unlock status (default: true)

**Call After:** Achievement reached.

**Example:**
```cpp
// Unlock Medium after Easy pass
progressManager.setUnlocked("en", Difficulty::MEDIUM, true);
progressManager.saveProgress();
```

---

#### `setCompleted(const std::string& language, Difficulty difficulty, bool completed = true)`

Set completion status untuk difficulty.

**Signature:**
```cpp
void setCompleted(const std::string& language, Difficulty difficulty, bool completed = true)
```

**Example:**
```cpp
// Mark Easy as completed
progressManager.setCompleted("id", Difficulty::EASY, true);
progressManager.saveProgress();
```

---

#### `wasHardCompletedBefore(const std::string& language)`

Check jika Hard pernah completed sebelumnya (untuk Rick Roll logic).

**Signature:**
```cpp
bool wasHardCompletedBefore(const std::string& language)
```

**Returns:**
- `true`: Rick Roll sudah triggered sebelumnya
- `false`: Pertama kali complete Hard

**Purpose:** Prevent Rick Roll duplicate.

---

#### `markHardCompleted(const std::string& language)`

Mark Hard sebagai completed ever (set flag untuk Rick Roll).

**Signature:**
```cpp
void markHardCompleted(const std::string& language)
```

**Call Once:** Saat first Hard completion.

---

## GameUI

**Header:** `include/GameUI.h`  
**Implementation:** `src/GameUI.cpp`

**Purpose:** High-level UI rendering utilities.

### Class Declaration

```cpp
class GameUI {
public:
    explicit GameUI(Terminal& term);
    
    void drawBox(int x, int y, int w, int h, Color color = Color::WHITE);
    void printCentered(int y, std::string text, Color color = Color::DEFAULT);
    void drawStatusBar(const std::string& language, int duration, const std::string& mode);
    std::string getStringInput(bool digitsOnly = false);

private:
    Terminal& terminal;
};
```

---

### Public Methods

#### `GameUI(Terminal& term)`

**Constructor** - Initialize dengan Terminal reference.

**Signature:**
```cpp
explicit GameUI(Terminal& term)
```

**Parameters:**
- `term` (Terminal&): Reference ke Terminal object

**Design:** Dependency injection (tidak own Terminal).

**Example:**
```cpp
Terminal terminal;
GameUI gameUI(terminal);
```

---

#### `drawBox(int x, int y, int w, int h, Color color = Color::WHITE)`

Draw ASCII box dengan border.

**Signature:**
```cpp
void drawBox(int x, int y, int w, int h, Color color = Color::WHITE)
```

**Parameters:**
- `x`: Left-top corner column
- `y`: Left-top corner row
- `w`: Width (karakter)
- `h`: Height (baris)
- `color`: Border color (default: WHITE)

**ASCII Characters:**
- Corners: `+`
- Horizontal: `-`
- Vertical: `|`

**Example:**
```cpp
gameUI.drawBox(10, 5, 50, 10, Color::CYAN);
// Draw 50x10 box at position (10, 5) dengan cyan border
```

---

#### `printCentered(int y, std::string text, Color color = Color::DEFAULT)`

Print text centered horizontally.

**Signature:**
```cpp
void printCentered(int y, std::string text, Color color = Color::DEFAULT)
```

**Parameters:**
- `y`: Row position
- `text`: Text to center
- `color`: Text color (default: terminal default)

**Algorithm:**
```cpp
int cx = terminal.getWidth() / 2;
int x = cx - (text.length() / 2);
terminal.setCursor(x, y);
terminal.print(text);
```

**Example:**
```cpp
gameUI.printCentered(10, "GAME OVER", Color::RED);
```

---

#### `drawStatusBar(const std::string& language, int duration, const std::string& mode)`

Draw bottom status bar dengan info.

**Signature:**
```cpp
void drawStatusBar(const std::string& language, int duration, const std::string& mode)
```

**Parameters:**
- `language`: "id", "en", "prog"
- `duration`: Seconds (-1 untuk unlimited)
- `mode`: "manual" atau "campaign"

**Display Format:**
```
[ Lang: ID | Time: 30s | Mode: Campaign ]
```

**Features:**
- Blue background
- White text
- Centered
- Auto-resize dengan terminal width

---

#### `getStringInput(bool digitsOnly = false)`

Get string input dari user dengan validation.

**Signature:**
```cpp
std::string getStringInput(bool digitsOnly = false)
```

**Parameters:**
- `digitsOnly`: If true, hanya accept 0-9 (default: false)

**Returns:**
- String hasil input
- Empty string jika ESC

**Input Handling:**
- `ENTER`: Confirm dan return
- `ESC`: Cancel dan return ""
- `BACKSPACE`: Delete last character
- Regular characters: Append (dengan validation)

**Visual:**
- Show cursor
- Real-time character display
- Max length: 20 characters

**Example:**
```cpp
std::string wpm = gameUI.getStringInput(true);  // Digits only
if (!wpm.empty()) {
    targetWPM = std::stoi(wpm);
}
```

---

## 📊 Data Structures

## Stats

**Header:** `include/Stats.h`

**Purpose:** Store dan calculate gameplay statistics.

### Struct Declaration

```cpp
struct Stats {
    double wpm = 0.0;
    double accuracy = 0.0;
    double timeTaken = 0.0;
    int totalKeystrokes = 0;
    int correctKeystrokes = 0;
    int errors = 0;
    
    void calculate(int totalMappedChars);
    void reset();
};
```

---

### Members

| Member | Type | Description |
|--------|------|-------------|
| `wpm` | double | Words Per Minute |
| `accuracy` | double | Percentage (0-100) |
| `timeTaken` | double | Seconds elapsed |
| `totalKeystrokes` | int | Total keys pressed |
| `correctKeystrokes` | int | Correct keys pressed |
| `errors` | int | Error count |

---

### Methods

#### `calculate(int totalMappedChars)`

Calculate WPM dan accuracy dari raw data.

**Signature:**
```cpp
void calculate(int totalMappedChars)
```

**Parameters:**
- `totalMappedChars`: Total character di target string

**Formulas:**

**WPM:**
```cpp
double minutes = timeTaken / 60.0;
wpm = (correctKeystrokes / 5.0) / minutes;
```

**Accuracy:**
```cpp
accuracy = (correctKeystrokes / totalKeystrokes) * 100.0;
```

**Why 5?** Standard typing test convention: 1 word = 5 characters (average).

---

#### `reset()`

Reset all statistics ke 0.

**Signature:**
```cpp
void reset()
```

---

## LanguageProgress

**Header:** `include/ProgressManager.h`

**Purpose:** Store progress data untuk satu bahasa.

### Struct Declaration

```cpp
struct LanguageProgress {
    std::map<Difficulty, bool> unlocked;
    std::map<Difficulty, bool> completed;
    bool hardCompletedEver;
    
    LanguageProgress();
};
```

---

### Members

| Member | Type | Description |
|--------|------|-------------|
| `unlocked` | map<Difficulty, bool> | Unlock status per difficulty |
| `completed` | map<Difficulty, bool> | Completion status per difficulty |
| `hardCompletedEver` | bool | Rick Roll flag |

---

### Constructor

```cpp
LanguageProgress();
```

**Default Values:**
- Easy: Unlocked
- Medium: Locked
- Hard: Locked
- Programmer: Unlocked
- All completed: false
- hardCompletedEver: false

---

## 🏷️ Enumerations

## GameState

**Header:** `include/GameEngine.h`

**Purpose:** State Machine states.

### Enum Declaration

```cpp
enum class GameState {
    MENU_LANGUAGE,
    MENU_DURATION,
    MENU_MODE,
    MENU_DIFFICULTY,
    PLAYING,
    RESULTS,
    CREDITS,
    EXIT
};
```

---

### Values

| Value | Description |
|-------|-------------|
| `MENU_LANGUAGE` | Language selection screen |
| `MENU_DURATION` | Duration selection screen |
| `MENU_MODE` | Mode selection (manual/campaign) |
| `MENU_DIFFICULTY` | Difficulty/setup screen |
| `PLAYING` | Gameplay state |
| `RESULTS` | Results screen |
| `CREDITS` | Credits screen |
| `EXIT` | Exit application |

---

## Difficulty

**Header:** `include/TextProvider.h`

**Purpose:** Difficulty levels.

### Enum Declaration

```cpp
enum class Difficulty {
    EASY,
    MEDIUM,
    HARD,
    PROGRAMMER
};
```

---

### Values & Filters

| Value | Word Length Filter | Description |
|-------|-------------------|-------------|
| `EASY` | ≤ 6 characters | Beginner level |
| `MEDIUM` | ≤ 10 characters | Intermediate level |
| `HARD` | ≤ 14 characters | Advanced level |
| `PROGRAMMER` | No filter | Coding syntax mode |

---

## Color

**Header:** `include/Terminal.h`

**Purpose:** ANSI color codes abstraction.

### Enum Declaration

```cpp
enum class Color {
    DEFAULT,
    RED,
    GREEN,
    YELLOW,
    BLUE,
    CYAN,
    MAGENTA,
    WHITE,
    BLACK
};
```

---

### ANSI Mapping

| Color | Foreground Code | Background Code |
|-------|----------------|-----------------|
| DEFAULT | 39 | 49 |
| BLACK | 30 | 40 |
| RED | 31 | 41 |
| GREEN | 32 | 42 |
| YELLOW | 33 | 43 |
| BLUE | 34 | 44 |
| MAGENTA | 35 | 45 |
| CYAN | 36 | 46 |
| WHITE | 37 | 47 |

---

## 💡 Usage Examples

### Example 1: Basic Terminal Usage

```cpp
#include "Terminal.h"

int main() {
    Terminal term;
    term.initialize();
    
    // Clear screen
    term.clear();
    
    // Print colored text
    term.setCursor(10, 5);
    term.setColor(Color::GREEN);
    term.print("Hello, World!");
    term.resetColor();
    
    // Flush output
    term.flush();
    
    // Wait for input
    while (!term.hasInput()) {}
    char c = term.getInput();
    
    // Cleanup
    term.cleanup();
    return 0;
}
```

---

### Example 2: Word Provider Usage

```cpp
#include "TextProvider.h"

int main() {
    TextProvider provider;
    
    // Load databases
    provider.loadWords("en", "assets/en.txt");
    
    // Get 30 easy words
    auto words = provider.getWords("en", Difficulty::EASY, 30);
    
    // Print words
    for (const auto& word : words) {
        std::cout << word << " ";
    }
    
    return 0;
}
```

---

### Example 3: Progress Management

```cpp
#include "ProgressManager.h"

int main() {
    ProgressManager progress;
    
    // Check unlock status
    if (progress.isUnlocked("en", Difficulty::EASY)) {
        std::cout << "Easy is unlocked!\n";
    }
    
    // Simulate achievement
    progress.setUnlocked("en", Difficulty::MEDIUM, true);
    progress.setCompleted("en", Difficulty::EASY, true);
    
    // Save to disk
    progress.saveProgress();
    
    return 0;
}
```

---

### Example 4: Drawing UI

```cpp
#include "Terminal.h"
#include "GameUI.h"

int main() {
    Terminal term;
    term.initialize();
    GameUI ui(term);
    
    // Draw a box
    int w = term.getWidth();
    int h = term.getHeight();
    ui.drawBox(w/2 - 25, h/2 - 5, 50, 10, Color::CYAN);
    
    // Print centered text
    ui.printCentered(h/2, "RAPID TEXTER", Color::WHITE);
    
    // Draw status bar
    ui.drawStatusBar("en", 30, "campaign");
    
    term.flush();
    
    // Wait
    while (!term.hasInput()) {}
    
    term.cleanup();
    return 0;
}
```

---

### Example 5: Complete Mini-Game

```cpp
#include "GameEngine.h"

int main() {
    // Initialize game engine
    GameEngine engine;
    
    // Run game (blocks until exit)
    engine.run();
    
    // Automatic cleanup by destructor
    return 0;
}
```

---

## 🔄 State Machine Flow

```
              Start
                ↓
         MENU_LANGUAGE ←──────────┐
                ↓                 │
         MENU_DURATION ←──────┐   │
                ↓             │   │
            MENU_MODE ←────┐  │   │
                ↓          │  │   │
       MENU_DIFFICULTY ────┤  │   │
                ↓          │  │   │
            PLAYING        │  │   │
                ↓          │  │   │
            RESULTS ───────┴──┘   │
                ↓                 │
            CREDITS ──────────────┘
                ↓
              EXIT
```

---

## 🎯 Best Practices

### 1. Terminal Usage

**Always flush after rendering:**
```cpp
// ❌ Bad
terminal.print("Hello");
// Output tidak muncul

// ✅ Good
terminal.print("Hello");
terminal.flush();
```

---

### 2. Color Management

**Always reset colors:**
```cpp
// ❌ Bad
terminal.setColor(Color::RED);
terminal.print("Error!");
// Next text tetap merah

// ✅ Good
terminal.setColor(Color::RED);
terminal.print("Error!");
terminal.resetColor();
```

---

### 3. Progress Saving

**Save after every achievement:**
```cpp
// ✅ Good
progress.setUnlocked("en", Difficulty::MEDIUM, true);
progress.saveProgress();  // Immediate persistence
```

---

### 4. Resource Management

**Use RAII:**
```cpp
// ✅ Good - Automatic cleanup
{
    Terminal term;
    term.initialize();
    // Use terminal
}  // Destructor calls cleanup()
```

---

### 5. Error Handling

**Check file operations:**
```cpp
// ✅ Good
if (!provider.loadWords("en", "assets/en.txt")) {
    std::cerr << "Failed to load word database!\n";
    return 1;
}
```

---

## 🚨 Common Pitfalls

### 1. Forgetting to Flush

**Problem:** Output tidak muncul di screen.

**Solution:** Call `terminal.flush()` setelah batch rendering.

---

### 2. Color Bleeding

**Problem:** Warna ter-apply ke text berikutnya.

**Solution:** Always `resetColor()` setelah colored output.

---

### 3. Progress Not Saving

**Problem:** Achievement hilang setelah restart.

**Solution:** Call `progressManager.saveProgress()` setelah setiap achievement.

---

### 4. Platform-Specific Issues

**Problem:** Code work di Linux tapi tidak di Windows.

**Solution:** Use Terminal abstraction, jangan langsung pakai POSIX APIs.

---

## 📖 Further Reading

- **[[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure)** - Understand file organization
- **[[Build Guide](https://claude.ai/chat/Build-Guide)](Build-Guide)** - Compile the project
- **[[Game Mechanics](https://claude.ai/chat/Game-Mechanics)](Game-Mechanics)** - Understand gameplay rules
- **[[Contributing Guide](https://claude.ai/chat/Contributing-Guide)](Contributing-Guide)** - Modify the code

---

**Last Updated:** December 2025  
**API Version:** 1.0.0  
**C++ Standard:** C++17