# FrameCheevos: Technical Architecture, Evaluation Model, and Security Review for RetroAchievements Administration

---

## Table of Contents

1. [Introduction and Historical Context](#1-introduction-and-historical-context)
2. [Part I: FrameCheevos - Runtime DLL](#part-i-framecheevos---runtime-dll)
   - [1.1 Startup, Hooking, and the Runtime Sequence](#11-startup-hooking-and-the-runtime-sequence)
   - [1.2 Security Model and Hardcore Submission Integrity](#12-security-model-and-hardcore-submission-integrity)
   - [1.3 What FrameCheevos Evaluates](#13-what-framecheevos-evaluates)
   - [1.4 rcheevos and the FrameCheevos Evaluator](#14-rcheevos-and-the-framecheevos-evaluator)
   - [1.5 How Achievements and Leaderboards Work in Practice](#15-how-achievements-and-leaderboards-work-in-practice)
   - [1.6 The FrameCheevos User Experience](#16-the-framecheevos-user-experience)
   - [1.7 Achievement Standards and Hardcore/Softcore Behavior](#17-achievement-standards-and-hardcoresoftcore-behavior)
   - [1.8 The Profile Interface and Settings](#18-the-profile-interface-and-settings)
   - [1.9 The Spatial Minimap and Collectibles System](#19-the-spatial-minimap-and-collectibles-system)
3. [Part II: FrameCheevos - Developer Toolkit](#part-ii-framecheevos---developer-toolkit)
   - [2.1 The Three-Project Architecture](#21-the-three-project-architecture)
   - [2.2 The Developer Environment](#22-the-developer-environment)
   - [2.3 Toolkit Detection and Runtime Restrictions](#23-toolkit-detection-and-runtime-restrictions)
   - [2.4 FrameDump Recorder and Post-Event Diagnostics](#24-framedump-recorder-and-post-event-diagnostics)
4. [Part III: FrameCheevos - Development History and Architectural Decisions](#part-iii-framecheevos---development-history-and-architectural-decisions)
   - [3.1 The Original `Memory.def` Philosophy](#31-the-original-memorydef-philosophy)
   - [3.2 The Transition to RetroAchievements Conventions](#32-the-transition-to-retroachievements-conventions)
   - [3.3 Regression Testing After the Refactor](#33-regression-testing-after-the-refactor)
5. [Part IV: FrameCheevos - Developer Adoption, Standalone Policy, and Limitations](#part-iv-framecheevos---developer-adoption-standalone-policy-and-limitations)
   - [4.1 Relationship with the RetroAchievements Standalone Policy](#41-relationship-with-the-retroachievements-standalone-policy)
   - [4.2 Current Technical Limitations](#42-current-technical-limitations)
   - [4.3 Source Code Visibility, Obfuscation, and Distribution](#43-source-code-visibility-obfuscation-and-distribution)
   - [4.4 What Developers Should Understand Before Adopting FrameCheevos](#44-what-developers-should-understand-before-adopting-framecheevos)

---

## 1. Introduction and Historical Context

FrameCheevos is a Windows PC integration framework built to support RetroAchievements features, including achievements, leaderboards, Rich Presence, and an in-game overlay, on eligible standalone PC games without an emulator.

When I first brought the FrameCheevos proposal forward, the project was an early prototype. Its subsystems were isolated, its internal formats did not yet follow RetroAchievements conventions, and it lacked the architectural separation and runtime safeguards needed for administrative review.

Over the roughly eight months that followed, I rebuilt and refined the framework through continuous testing, debugging, and architectural work. During that period, I studied the publicly available source code of RAIntegration, rcheevos, and RAWeb. My objective was to understand how RetroAchievements evaluates triggers, tracks hit counts, handles resets and pauses, structures Code Notes, and expects Connect API clients to behave.

Through that investigation, early assumptions were replaced whenever they conflicted with RetroAchievements semantics. The custom variable layer was refactored around RA Code Notes and bytecode, and the achievement and leaderboard engines were playtested repeatedly. This document explains how FrameCheevos works today, so RAdmin can evaluate its architecture, evaluation model, and Hardcore submission safeguards.

---

# Part I: FrameCheevos - Runtime DLL

The runtime DLL is the primary user-facing component of FrameCheevos. For an ordinary player running a standalone game, it is the only FrameCheevos binary present in the game directory. Rendering interception, input handling, integrity monitoring, server communication, 60 Hz memory evaluation, and the overlay all run inside this library.

---

## 1.1 Startup, Hooking, and the Runtime Sequence

FrameCheevos is compiled into two DirectX proxy DLL targets: `dxgi.dll` for DirectX 10 and 11 games, and `d3d9.dll` for DirectX 9 and 9Ex games. When placed alongside a game executable, Windows loads the proxy DLL in place of the system graphics library, and FrameCheevos forwards standard DirectX creation and factory exports to the real system `dxgi.dll` or `d3d9.dll` while intercepting device creation, swap chain presentation, and device resets.

Booting a complex runtime inside `DllMain` is unsafe under Windows because of the OS loader lock, so `DllMain` keeps initialization minimal. It checks that the host process is not the Developer Toolkit itself, anchors `FileService` to the game directory, reads `FrameCheevos.txt` via `DeveloperConfig`, and spawns a CRT-initialized worker thread to attach the graphics VTable hooks. Heavy initialization waits until the game renders its first frame.

On that first rendered frame, `EngineBootstrapper::OnFrame()` triggers a one-time `BootEngine()` sequence. This loads `UserPreferences` (reading encrypted settings and saved credentials from `Integration Data\RAPrefs.dat`), maps the shared-memory IPC region (`ToolkitBridge`), starts `SecurityMonitor`, initializes the WinHTTP `ApiClient` worker pool, designates the DLL as the authoritative Master Process in `SessionManager`, and initializes `SoundManager`, `DiscordRpc`, `AchievementManager`, `SubmissionManager`, and `CollectiblesManager`. If `FrameCheevosToolkit.exe` is present or already running, `EngineBootstrapper` links to it; in normal standalone distribution, the Toolkit executable is absent and the DLL runs purely as a standalone runtime.

Once the player authenticates (either automatically from saved preferences when Remember Me is enabled, or through the in-game Profile window), the runtime proceeds through the following sequence:

1. `SecurityMonitor` computes the MD5 hash of the main game executable on disk, and `GameContentSync::VerifyGameHash()` sends that hash to `r=gameid` so the server can identify the linked title.
2. Once a game ID is resolved, `GameContentSync::SynchronizeGameData()` downloads Code Notes (`r=codenotes2`, falling back to `r=codenotes` if needed) and the full set data (`r=achievementsets`).
3. With the sets loaded, `SessionManager::InitiateGameSession()` calls `r=startsession` with the active game or subset ID, the Hardcore flag, and the executable MD5, recording the player's existing `HardcoreUnlocks` and `Unlocks`.
4. `AchievementManager::ReloadScripts()` compiles the achievements, leaderboards, and Rich Presence script into runtime structures, filters out Unofficial assets (`CategoryFlags == 5`) during normal standalone play, and begins prefetching badge textures.
5. The Game Card notification appears at the top-left of the screen, and the 60 Hz evaluation loop begins. Every two minutes thereafter, `SessionManager` sends a heartbeat ping (`r=ping`) carrying the active Rich Presence string and game hash.

---

## 1.2 Security Model and Hardcore Submission Integrity

A central question for RAdmin is how FrameCheevos separates development sessions from normal gameplay, and what prevents someone from using the Developer Toolkit or external tools to submit illegitimate unlocks.

When a player runs a game in standalone mode without the Developer Toolkit, `GameContentSync` keeps all downloaded server payloads, including achievement sets, Code Notes, Rich Presence, and any spatial configuration, strictly in memory. `FileService` creates only the base `Integration Data\` folder needed for `RAPrefs.dat` and local minimap collection state (`CollectiblesState.dat`). The local development folders (`Integration Data\Local\` and `Integration Data\Image Cache\`) are not created, and `BadgeManager` decodes downloaded PNG badges directly in memory without caching them to disk.

The Developer Toolkit is treated as a development-only environment that cannot coexist with official submissions. Inside the DLL, `SecurityMonitor` checks for the Toolkit's global instance mutex (`Global\FrameCheevosToolkit_Instance`), verifies Toolkit process liveness, and reads the attachment flag in shared-memory IPC. When the runtime detects that the Toolkit has attached, either at launch or mid-session, it switches into disk-backed development mode, materializing `ServerPatch.json`, `Notes.json`, `User.txt`, and `RichPresence.txt` so the developer can edit and hot-reload assets, and records the attachment in the session state.

From that point onward, `Evaluator` and `LeaderboardManager` block all server achievement and leaderboard submissions. This restriction is not a temporary toggle that clears when the developer closes the Toolkit window. `SecurityMonitor` latches the attachment state (`m_ToolkitEverAttached`) for the lifetime of the game process, so closing the Toolkit does not restore submission privileges. A clean restart of the game without the Toolkit attached is required before another submission-enabled session can begin. While the Toolkit is attached, triggering an achievement or leaderboard shows a local-only toast (`"Achievement Unlocked LOCALLY"` or `"Leaderboard Submitted LOCALLY"` with `"Toolkit Attached (No Submission)"`), allowing full testing without touching the RetroAchievements server.

Beyond Toolkit detection, the runtime enforces several additional integrity checks:

- **Administrator elevation:** During `SecurityMonitor::Initialize()`, the DLL checks whether the game process is elevated. If launched without Administrator privileges, `SecurityMonitor` flags the session as tampered and disables `AwardAchievement` and `SubmitLeaderboardEntry` calls for the session, blocking both Hardcore and Casual server submissions and displaying an elevation warning in-game and in the Profile window. Elevation is required so the runtime can enable `SeDebugPrivilege` and audit handles opened against the game by external processes.
- **External process handle auditing:** `SecurityMonitor::ScanForeignProcessHandles()` enumerates open process handles on the system and flags the session as tampered if an external process outside standard Windows system components holds write, memory-operation, thread-creation, or suspend privileges against the game process.
- **Debugger and breakpoint checks:** `SecurityMonitor` checks standard Windows kernel debug state (`ProcessDebugPort`, `ProcessDebugFlags`, `ProcessDebugObjectHandle`), PEB debug flags, and CPU debug registers, blocking server submissions if debugging is active.
- **Core-only submission filtering and network protections:** For achievements, `Evaluator`, `SubmissionManager`, and `ApiClient` verify that only Core achievements (`CategoryFlags == 3` and non-local IDs below `111000000`) can be sent to `r=awardachievement` or queued for 5-minute retries. On the network side, `ApiClient` configures WinHTTP with `WINHTTP_ACCESS_TYPE_NO_PROXY` by default (bypassing Windows and WinINet proxies unless overridden in `FrameCheevos.txt`) and enforces TLS 1.2 and certificate validation by default. Released binaries also obfuscate API request strings, endpoints, headers, and validation hash components at compile time (`OBFUSCATE` in `SharedCore/Utils/Obfuscate.h`), keeping plaintext request templates out of the binary's `.rdata` section until decrypted onto the stack during request construction.

### Scope and Limitations of the Security Model

FrameCheevos incorporates these safeguards to discourage unauthorized manipulation, prevent accidental mixed-mode submissions, and protect the integrity of achievement and leaderboard submissions. At the same time, FrameCheevos operates as a user-mode proxy DLL inside the game's own process, and a user-mode application does not provide the same security guarantees as a kernel-level anti-cheat solution.

Static string obfuscation and proxy bypass raise the bar against casual binary inspection and local HTTP sniffing, and runtime handle and debugger checks catch common external memory editors and debugging sessions. They cannot make a user-mode process completely immune to an attacker with full administrative control over the host machine. Likewise, the executable MD5 check verifies the main game executable on disk, not external mods or data files loaded by the game. In practice, FrameCheevos' user-mode safeguards work together with RetroAchievements' server-side validation and per-game Standalone policy rules rather than claiming to replace them.

---

## 1.3 What FrameCheevos Evaluates

A natural question for any standalone framework is whether it reads a game's exposed scripting API or evaluates raw game memory like an emulator integration. FrameCheevos does the latter. It does not depend on a game's public modding API, C# reflection hooks, or game-specific event callbacks. Instead, it follows the RetroAchievements memory-evaluation model.

Every running game stores its state, such as player health, currency, coordinates, inventory slots, mission flags, timers, and area IDs, at virtual addresses in RAM. Some values sit at fixed offsets from the game executable's base address; more often in PC games, they live inside dynamically allocated structures reached by dereferencing one or more pointers (`BaseAddress + Offset -> +Offset -> ...`). Achievement logic describes conditions over those memory locations, and FrameCheevos reads those addresses directly from the game's memory while it runs, evaluating the condition trees and triggering achievements or leaderboard events when the criteria are met.

Evaluating raw memory makes FrameCheevos independent of any specific game engine or modding interface, and allows achievement sets to be authored and audited using standard RetroAchievements concepts. However, low-level memory evaluation does not automatically make a framework secure. If an outside tool modifies memory or a cheat mod alters gameplay state, the memory evaluator simply reads the altered value in RAM. Memory evaluation therefore has to work alongside runtime integrity checks, executable hashing, and game-specific rules around mods and cheats under RetroAchievements' Standalone policy.

---

## 1.4 rcheevos and the FrameCheevos Evaluator

In the official RetroAchievements ecosystem, rcheevos is the C library responsible for parsing and evaluating trigger bytecode, condition sets, hit counters, leaderboards, and Rich Presence scripts. FrameCheevos' evaluator (`Engine/Evaluator.cpp`, `Engine/LeaderboardManager.cpp`, `Engine/RPManager.cpp`, and `SharedCore/Parsers/ConditionDebugEvaluator.cpp`) follows the rcheevos evaluation model and bytecode conventions closely while fitting FrameCheevos' Windows PC architecture.

Like rcheevos, FrameCheevos decouples logic evaluation from rendering frame rate. `AchievementManager::Update()` feeds elapsed frame time into a fixed 60 Hz accumulator (`1/60s` per step), keeping frame-based hit counts (`TargetHits`) and historical operand comparisons deterministic regardless of whether a game renders at 30 FPS or 144 FPS. On every 60 Hz step, `Evaluator::Update()` updates `Mem`, `Delta` (previous frame), `Prior` (last value different from `Mem`), and `Inverted` (bitwise NOT masked to operand size) across all tracked variables and operands.

Each condition group runs in the three-phase sequence used by rcheevos's `rc_test_condset`:

1. **`PauseIf` chains** run first, including PauseLock behavior, where a `PauseIf` condition with a hit target keeps the group paused until reset once its target hits are reached. Consistent with rcheevos's `rc_update_condition_pause_remember`, `PauseIf` chains run in Pass 1 so `Remember` values captured inside a `PauseIf` chain stay isolated from non-Pause `Recall` (`{recall}`) operands.
2. **`ResetIf` chains** run second. When satisfied, they clear hit counts across the achievement trigger, or across the active clause when inside a Leaderboard `Value` expression (`rc_value.c`).
3. **Standard, `Trigger`, `Measured`, `Measured%`, and `MeasuredIf` conditions** run third, supporting `AndNext`, `OrNext`, `ResetNextIf`, `AddHits`, `SubHits`, `AddSource`, `SubSource`, `AddAddress`, and `Remember`/`{recall}`.

Arithmetic and comparison rules follow `EvalTypedVal` coercions (`Unsigned`, `Signed`, and `Float` with `FLT_EPSILON` float comparison tolerance). Core and Alt groups follow standard RetroAchievements semantics: Core must pass, and if Alt groups exist, at least one Alt group must also pass. Newly loaded achievements start with `isWaiting = true` (`RC_TRIGGER_STATE_WAITING`), requiring the trigger to evaluate false for at least one frame before it can unlock so pre-satisfied conditions on game load do not fire immediately.

### Why FrameCheevos Did Not Directly Link rcheevos

It helps to distinguish between three approaches: reimplementing an evaluation model, maintaining compatibility with an established expression language, and directly linking an upstream library. FrameCheevos reimplements the evaluation model and maintains compatibility with RA syntax (`RATranslator`) instead of linking the rcheevos C library directly.

Several practical requirements drove that design. Native Windows PC games follow multi-level pointer chains through heap objects that may be uninitialized during loading screens, unmapped during level transitions, or freed mid-frame. In FrameCheevos, every memory read and pointer dereference passes through `Core::MemoryReader::SafeReadMemory()`, which isolates `memcpy` inside Win32 Structured Exception Handling (`__try` / `__except`). If a pointer in a chain temporarily points to unmapped memory, the read returns `0` without crashing the host game. At the same time, FrameCheevos' evaluator updates lock-free shared-memory arrays (`hitCounts`, `assetStates`, `measuredValues`) for the Developer Toolkit and feeds self-contained `DumpVars` into `FrameDumpRecorder`'s 600-frame timeline on every tick.

This choice carries an important trade-off. Nothing prevents rcheevos itself from running on PC; maintaining an independent evaluator means FrameCheevos does not automatically inherit rcheevos's upstream unit test suite, and any future bytecode additions to rcheevos have to be implemented explicitly in FrameCheevos. Confidence in the evaluator comes from alignment with rcheevos rules and extensive playtesting rather than linking the reference C library directly.

---

## 1.5 How Achievements and Leaderboards Work in Practice

In normal gameplay, the DLL evaluates loaded achievements every 1/60th of a second without requiring any external tooling. Take a real achievement from *Assassin's Creed: Director's Cut* (`Base Set 37651`), **Hurtful Horseplay** (`ID: 571227`), which requires defeating 5 guards while riding on horseback.

At runtime, the DLL resolves the achievement's pointer chains relative to the executable base (`0x00400000`) and evaluates its `Core`, `Alt 1`, and `Alt 2` groups together. In `Core`, `ResetIf` conditions watch `AreaID` and the player's mount state, clearing accumulated hits whenever the player is unmounted or inside the present-day Abstergo Laboratory (`AreaID == 1`). In `Alt 1`, `MeasuredIf` conditions check that the player is in-game (`AreaID != 0`), mounted, and in an active combat or alert state (`SocialStealthState` `2` or `3`), gating a `Measured` condition that counts each defeat (`OpponentsDefeated > Delta(OpponentsDefeated)`) up to 5 hits. In `Alt 2`, the same gameplay checks are paired with an always-false `Trigger` condition (`0 == 1`), priming `Alt 2` whenever the player is mounted in combat so the Challenge indicator appears on the HUD.

<video src="resources/Challenge.mp4" title="Hurtful Horseplay: Challenge indicator, Measured counters, and Hardcore unlock" controls></video>

In the recording above, mounting and engaging guards primes the gold **Challenge Active** indicator for **Hurtful Horseplay** in the bottom-left corner while unrelated `Measured` bars (*The Anomaly* and *The Chosen One*) increment above it during combat. Once the fifth defeat is counted while `Core` remains clear, `Alt 1` passes and the runtime latches `isUnlocked` to true. On screen, the Challenge badge sweeps upward into the notification stack to become the unlock toast, `SoundManager` plays the unlock chime, `FrameDumpRecorder` silently retains the preceding 10 seconds of memory and hit history in RAM, and `ApiClient::AwardAchievement` submits the unlock to the server (provided the session is standalone, elevated, and untampered). If the network request fails during a temporary outage, `SubmissionManager` retains the unlock in RAM, alerts the player, and retries every 5 minutes without writing an offline award queue to disk.

<video src="resources/Leaderboard.mp4" title="Leaderboard live timer pill and submission toast (Time Trial - Abu'l Nuqoud Assassination)" controls></video>

Leaderboards follow a parallel state machine in `LeaderboardManager::Update()`. Each leaderboard evaluates four clauses: `Start`, `Cancel`, `Submit`, and `Value`. Once `Start` evaluates false at least once (`Waiting` to `Active`), meeting `Start` without `Cancel` transitions the leaderboard to `Started`, fires an `"Attempt Started"` toast, and displays a live tabular-numeric value pill on the HUD. While `Started`, `Evaluator::EvaluateValueClauses()` recalculates the score or time every 60 Hz tick and updates the pill. If `Cancel` becomes true, the attempt cancels and the pill retracts; if `Submit` becomes true (including single-frame instant-submit leaderboards), the final value is latched and sent via `ApiClient::SubmitLeaderboardEntry`, displaying the resulting rank and personal best, shown here submitting **Time Trial - Abu'l Nuqoud Assassination** (`3:42:50`, `Rank #1 of 1`).

---

## 1.6 The FrameCheevos User Experience

Although the evaluator and security model form the foundation of FrameCheevos, considerable attention also went into how the overlay behaves during gameplay. Every HUD element is drawn procedurally using Dear ImGui `ImDrawList` (`VectorGraphics.cpp`), animated with critically-damped analytical springs and exponential smoothing (`Animation.cpp`), and typeset with the embedded `ChakraPetch-SemiBold` font (`OverlayTheme.h`).

### Notification Toasts and Audio Feedback

Notifications are managed by `NotificationManager` in a stacked deck (capped at 10 concurrent visible cards, compressing vertical spacing smoothly when multiple alerts arrive together). When an event occurs, the badge card slides into the screen edge, expands horizontally to reveal its title and up to two lines of word-wrapped description, holds for reading, and retracts out. Every notification category triggers an accompanying WAV cue through `SoundManager` (`unlock.wav`, `mastery.wav`, `lbstart.wav`, `lbsubmit.wav`, `lbcancel.wav`, `info.wav`, plus system alerts `err.wav` and `dump.wav`). To keep audio clean during rapid events, `SoundManager` enforces single-channel priority scheduling: achievement unlocks and mastery banners (Priority 4) preempt lower-priority audio and discard queued lower-priority chimes from the same burst, while delayed cues are dropped if their toast fades off-screen before the channel clears.

### Visual Identity: Hardcore Gold, Softcore Silver, and Feature Blue

FrameCheevos distinguishes Hardcore and Softcore visually across the interface. Seeing a gold or silver border tells the player immediately which mode context produced the event without adding extra clutter.

![Hardcore unlock toast for Meteor Smashed displaying a gold outline and gold title text](resources/Hardcore.png)

**Hardcore** achievement unlock toasts, active Challenge indicators, and Hardcore overlay cards use a warm **gold** outline and amber-tinted card styling. Here, unlocking *Meteor Smashed* in Hardcore mode renders with a crisp gold border and gold title text.

![Softcore unlock toast for Meteor Smashed displaying a silver outline and silver title text](resources/Softcore.png)

**Softcore (Casual)** achievement unlock toasts and Challenge indicators use a cool **silver-slate** outline and silver accents, shown here on the same *Meteor Smashed* achievement in Softcore mode. Meanwhile, **Leaderboards** and **Measured** progress indicators keep their own **blue** visual identity instead of inheriting gold or silver, preventing players from confusing live telemetry or incremental counters with achievement mode indicators.

### The Mastery Notification

<video src="resources/Mastery.mp4" title="Top-center Game Mastered! banner animation with glow, shimmer, and icon plaque" controls></video>

When `SessionManager` or `Evaluator` detects 100% Core completion, `NotificationManager` displays a dedicated top-center Mastery banner (`DrawMasteryBanner`) separate from standard corner toasts. A `140x108` framed plaque holding the `96x96` game icon drops from the top center of the screen, expands a banner reading `"Game Mastered!"` / `"You've Mastered <Game Title>"` in gold for Hardcore Mastery (or `"Game Beaten!"` / `"You've Beaten <Game Title>"` in silver for Softcore completion), and plays `mastery.wav`. Subtle outer glow pulses, diagonal shimmer sweeps across the plaque, and corner sparkle glints highlight the milestone before the banner folds back into the icon plaque and retracts upward.

### Challenge and Measured Indicators

<video src="resources/Measured.mp4" title="Blue Measured progress bar updating in the bottom-left corner after synchronizing a View Point" controls></video>

When an achievement with a `Trigger` condition becomes primed, `AchievementOverlay` brings its badge into the bottom Challenge Deck, briefly expanding a `"Challenge Active"` banner in gold or silver before compacting down to the `64x64` badge. Multiple primed challenges overlap in a compact deck and part aside if a deeper badge unlocks and shuffles under the deck to Slot 0, where it sweeps continuously upward (`SweepUp`) to become the unlock toast (as seen in the `Challenge.mp4` recording in [Section 1.5](#15-how-achievements-and-leaderboards-work-in-practice)); if a challenge fails, it moves to the tail of the deck, briefly shows `"Challenge Failed"` in red, and drops away. Above the Challenge Deck, up to three `Measured` or `Measured%` achievements appear whenever their tracked progress updates, holding for four seconds with a blue border, a `Current / Target` or `Percentage%` readout, and a smoothly interpolated progress bar, demonstrated above with *Look Before Y...* advancing to `35 / 81`.

### The Achievement Overlay

Opening the fullscreen dashboard (`OverlayListManager`, default `Alt + A`) organizes achievements into four sections (**Active Challenges**, **Locked Achievements**, **Recently Unlocked**, and **Unlocked Achievements**) with mouse, keyboard, and full controller navigation including variable-speed left-stick scrolling, `LB`/`RB` switching to Leaderboards, and an animated Xbox 360 button guidance strip along the bottom.

![Achievement overlay showing the dual-color Hardcore/Softcore progress bar, a Softcore Recently Unlocked achievement, and Locked Achievements](resources/Dual-color.png)

The top summary card displays the game icon, total unlocked count and points, and a **dual-color segmented progress bar** splitting Hardcore unlocks (amber-to-gold gradient) from Softcore-only unlocks (silver). Here, `13 Hardcore, 1 Softcore` (`23% Complete`) is reflected in the bar directly above the silver-bordered Softcore **Recently Unlocked** entry (*Meteor Smashed*) and the **Locked Achievements** list below it.

![Achievement overlay displaying gold Hardcore Recently Unlocked achievements above Locked Achievements](resources/Recent&Locked.png)

**Recently Unlocked** highlights achievements earned during the current play session (`unlockedThisSession == true`), shown here with *Will You Teach Me How to Fly?* and *Fourty Hour Work Week*, so a player opening the overlay right after a busy gameplay sequence immediately sees what they just earned above the remaining **Locked Achievements**.

![Achievement overlay displaying previously Unlocked Achievements in Hardcore gold](resources/Unlocked.png)

**Unlocked Achievements** collects achievements already completed prior to the current session, styled in Hardcore gold (or Softcore silver where applicable) alongside their point values, category tags, and unlock rates.

---

## 1.7 Achievement Standards and Hardcore/Softcore Behavior

Because RetroAchievements maintains strict separation between Hardcore and Softcore unlocks, `SessionManager` tracks two distinct sets received from `r=startsession`: `m_HardcoreUnlockedIDs` (from `HardcoreUnlocks`) and `m_SoftcoreUnlockedIDs` (from `Unlocks`). Checking the actual implementation in `SessionManager::IsAchievementUnlockedInMode()` (`SharedCore/Network/SessionManager.cpp`) and `Evaluator::EvaluateAchievements()` shows the following behavior:

- **Softcore to Hardcore:** When Hardcore mode is active, `IsAchievementUnlockedInMode(achId, true)` checks only `m_HardcoreUnlockedIDs`. An achievement unlocked previously in Softcore is treated as locked in Hardcore mode, allowing the player to earn and submit it in Hardcore.
- **Softcore to Softcore:** When Softcore mode is active, `IsAchievementUnlockedInMode(achId, false)` checks both `m_SoftcoreUnlockedIDs` and `m_HardcoreUnlockedIDs`. An achievement already unlocked in Softcore is marked unlocked and will not re-trigger or resubmit in Softcore.
- **Hardcore to Softcore (Flagged for Verification):** As currently written in `SessionManager::IsAchievementUnlockedInMode`, when `hardcore == false`, the function returns `(m_SoftcoreUnlockedIDs.count(achId) > 0) || (m_HardcoreUnlockedIDs.count(achId) > 0)`. That means an achievement already in `m_HardcoreUnlockedIDs` is treated as unlocked in Softcore mode as well, and will not re-trigger or call `AwardAchievement` in Softcore (and in Encore Mode, `Evaluator.cpp` skips server submission whenever `IsAchievementUnlocked(ach.id)` returns true). If RAdmin expects Hardcore-unlocked achievements to remain resubmissible in Softcore, or prefers them treated as already satisfied in Softcore, that check in `SessionManager.cpp` should be confirmed during review.

---

## 1.8 The Profile Interface and Settings

Pressing `Alt + P` (or the un-overrideable emergency failsafe `Ctrl + Shift + Alt + P`) opens the Profile interface (`ProfileOverlay.cpp`). In standalone mode, it houses two tabs: Profile (or Sign In) and Settings.

When logged out, the Profile tab accepts a username and password along with a Remember Me checkbox; when Remember Me is unchecked, `UserPreferences` omits credentials from `RAPrefs.dat` on disk. Once logged in, the Profile tab shows the active player name, current mode, active game title, an Active Set dropdown for switching between Base Sets and Subsets (guarded by a confirmation dialog), connection retry controls if the server is unreachable, an Administrator elevation warning if launched unelevated, and a Sign Out button. If the Developer Toolkit is attached, the Profile window switches to a dedicated read-only banner noting that account and asset management are handled inside the Toolkit.

![Profile & Settings overlay showing the Settings tab with Gameplay Modes, Controller Selection & Telemetry, Overlay & HUD Layout, Hotkeys & Gamepad Chords, and Audio & Notifications](resources/Profile.png)

All user-facing options live in the **Settings** tab (shown above running against the Stage environment) and are saved to `Integration Data\RAPrefs.dat` (XOR-obfuscated with an Adler-32 checksum). Scrolling below Audio & Notifications reveals the Discord Rich Presence toggle and live pipe status. The sections below describe each group of settings, followed by a summary table showing when each change takes effect.

### Gameplay Modes

The three gameplay mode settings, Achievement Mode, Unofficial Mode, and Encore Mode, all follow the same latching rule: `UserPreferences` latches their active values once at startup (`s_SessionModesLatched`). Changing any of them saves the preference immediately and displays a notice in the Settings tab that a game restart is required to apply the change, preventing players from toggling modes mid-session to circumvent mode rules.

- **Achievement Mode** switches between Hardcore and Casual (Softcore). In Casual mode, achievements submit in Softcore while leaderboards continue operating normally; as enforced by `SecurityMonitor`, Administrator elevation is required in both modes.
- **Unofficial Mode** swaps Core assets (`CategoryFlags == 3`) for Unofficial assets (`CategoryFlags == 5`) during standalone playtesting. It is disabled while the Developer Toolkit is attached because the Toolkit manages asset activation directly, and Unofficial achievements never submit to the server.
- **Encore Mode** lets a player replay an achievement set from scratch during the current session even if those achievements are already unlocked on their RetroAchievements account. In `AchievementManager::ReloadScripts()`, Encore Mode initializes already-unlocked achievements as locked locally; when triggered in `Evaluator::EvaluateAchievements()`, already-unlocked achievements display an `"(Encore Replay)"` notification and skip `AwardAchievement` so server progress is untouched, while achievements not yet unlocked on the server still submit normally.

### Controller Selection and Telemetry

FrameCheevos polls gamepads directly via XInput (ports 0 through 3) and WinMM (ports mapped at index 100+) without intercepting the game's own controller pipeline. **Active Controller Port** lets the player choose which connected device drives FrameCheevos' overlay navigation and gamepad chords. Directly beneath it, the **Live Gamepad Telemetry** box displays the active device name, live hexadecimal button mask, POV/D-Pad angle, and analog stick coordinates so players can confirm their controller is detected before binding chords.

### Overlay and HUD Layout

Four layout options control on-screen placement. **HUD Screen Position** moves notification popups, the Challenge Deck, and Measured progress bars between Left (Default) and Right; the initial Game Card popup stays anchored on the left, the Live Leaderboard value pill mirrors to the opposite bottom corner for balance, and changing sides automatically migrates the Minimap corner if it would overlap. **Minimap Screen Position** places the spatial radar in Top-Left, Top-Right, Bottom-Left, or Bottom-Right (if no spatial configuration exists for the game, this dropdown is replaced by an informational message). **Challenge Indicators** and **Measured Indicators** independently toggle the Challenge badge deck and live Measured progress bars on the HUD.

### Hotkeys and Gamepad Chords

FrameCheevos provides parallel dual-slot bindings for four actions: **Achievements** (`Alt + A` default), **Leaderboards** (`Alt + L` default), **Profile & Settings** (`Alt + P` default), and **Minimap Overlay** (`Alt + M` default, disabled if the game has no spatial configuration). For each action, the keyboard slot and gamepad chord slot can be bound or cleared independently (`Delete` or `Escape` clears a slot). Gamepad buttons `A` and `B` are reserved for UI navigation (`ReservedNavigationMask`) and cannot be bound. A **Reset All Bindings to Default** button restores the default hotkeys and Left HUD layout, while `Ctrl + Shift + Alt + P` remains hardcoded as an un-overrideable failsafe to force the Profile window open.

### Audio and Discord Integration

**Notification Sounds** toggles user-facing notification WAVs (`unlock.wav`, `mastery.wav`, `info.wav`, `lbstart.wav`, `lbsubmit.wav`, `lbcancel.wav`), which players can customize by placing matching WAV files inside `Integration Data\Sounds\`. **System Sounds** toggles internal framework alerts (`err.wav`, `dump.wav`), which strictly use embedded DLL resources and cannot be overridden. **Discord Rich Presence** enables or disables communication over Discord's local named pipes (`\\.\pipe\discord-ipc-0..9`), displaying the game title, live Rich Presence string, elapsed playtime, unlock count, and (in Production mode only, never in Stage/Developer Mode) links to the game and player pages on RetroAchievements. It also reports live pipe status, including a prompt to run Discord as Administrator if the elevated game hits Win32 Error 5 (`ERROR_ACCESS_DENIED`) opening Discord's pipe.

*Note on Subsets:* Gameplay modes (`Hardcore`, `Unofficial`, `Encore`), HUD preferences, and bindings apply globally across Base Sets and Subsets, while `UserPreferences` stores the player's last selected subset ID per Base Game ID (`SelectedSubsets`).

### Settings Quick-Reference Summary

| Setting | Purpose | Behavior When Changed | Takes Effect | Scope / Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Achievement Mode** (`Hardcore` / `Casual (Softcore)`) | Chooses Hardcore vs. Softcore achievement progression. | Saves `HardcoreMode` to `RAPrefs.dat`. Displays a restart warning if changed from the active session mode. Leaderboards still operate normally in Casual mode; Admin elevation is required for both. | **Requires Restart** (latched at startup in `UserPreferences`). | Gameplay and server submissions. |
| **Unofficial Mode** | Swaps Core (`Flags=3`) assets for Unofficial (`Flags=5`) assets in standalone mode. | When enabled, `ReloadScripts()` loads Unofficial achievements/leaderboards instead of Core. Disabled while Developer Toolkit is attached. | **Requires Restart** (latched at startup). | Development / playtesting only (Unofficial achievements never submit to server). |
| **Encore Mode** | Allows replaying an achievement set from scratch in the current session even if already unlocked. | Unlocks start reset locally (`ach.isUnlocked = false`). Triggering an already-earned achievement displays `(Encore Replay)` and skips server submission; un-unlocked achievements still submit normally. | **Requires Restart** (latched at startup). | Gameplay UX / replayability (does not duplicate server unlocks). |
| **Active Controller Port** | Selects the active XInput (0-3) or WinMM USB/DirectInput (100+) controller for FrameCheevos navigation and chords. | Switches active polling port and updates the Live Gamepad Telemetry box (buttons mask, POV angle, analog sticks). | **Immediate**. | Input and overlay navigation. |
| **HUD Screen Position** (`Left (Default)` / `Right`) | Anchors notification toasts, challenge deck, and measured bars to the left or right side of the screen. | Mirrors HUD elements; Game Card remains left-anchored; Live Leaderboard pill mirrors to opposite bottom corner. Auto-migrates Minimap corner to avoid overlap. | **Immediate**. | Overlay presentation. |
| **Minimap Screen Position** (`Top-Left`, `Top-Right`, `Bottom-Left`, `Bottom-Right`) | Selects the corner for the Spatial Minimap (shown only if spatial config is active). | Updates minimap corner and triggers collision guarding against active notification stacks. | **Immediate**. | Minimap presentation. |
| **Challenge Indicators** | Enables/disables the bottom Challenge badge deck for primed `Trigger` achievements. | Hides or shows the deck. When disabled, unlocks use standard top-corner slide-in instead of `SweepUp` handoff. | **Immediate**. | Overlay presentation. |
| **Measured Indicators** | Enables/disables live `Measured` / `Measured%` progress bars on the HUD. | Hides or displays up to 3 active measured progress bars when values change. | **Immediate**. | Overlay presentation. |
| **Hotkeys & Gamepad Chords** (`Achievements`, `Leaderboards`, `Profile & Settings`, `Minimap Overlay`) | Assigns independent Keyboard and Gamepad chord bindings per overlay action. | Keyboard and gamepad slots work in parallel (`Del`/`Esc` clears a slot; `A`/`B` reserved for UI navigation). `Reset All Bindings to Default` restores `Alt+A/L/P/M` and Left HUD. | **Immediate**. | Overlay input. |
| **Notification Sounds** | Enables/disables user-facing notification WAVs (`unlock`, `mastery`, `info`, `lb*`). | Plays embedded defaults or custom `.wav` overrides from `Integration Data\Sounds\`. | **Immediate**. | Audio presentation. |
| **System Sounds** | Enables/disables internal framework WAVs (`err.wav`, `dump.wav`). | Always uses embedded DLL resources (not user-overridable). | **Immediate**. | Audio presentation. |
| **Discord Rich Presence** | Enables/disables real-time Discord Rich Presence over local `discord-ipc` named pipes. | Connects/disconnects pipe; publishes game title, live RP string, elapsed time, unlock count, and (in Production) RA links. Displays live connection status. | **Immediate**. | External Discord RPC. |

---

## 1.9 The Spatial Minimap and Collectibles System

The Spatial Minimap was not part of FrameCheevos' original design. It grew out of testing *Assassin's Creed: Director's Cut*, where tracking down hundreds of flags and Templars across large city districts normally forces players to Alt-Tab repeatedly to external browser maps. The Minimap gives players a lightweight radar directly inside the overlay instead.

When a developer configures a spatial layout in the Toolkit and publishes it, `CollectiblesSyncSystem` uploads `Collectibles.ini` to **server Code Note `0x00000001`**, accompanied by a comment explaining why that address is used as a plug-and-play transport mechanism. In standalone mode, `CollectiblesManager` reads that configuration directly from RAM (`GameContentSync::GetInMemoryCollectiblesIni()`), so only titles that publish a configuration at `0x00000001` enable the Minimap.

During gameplay, `CollectiblesManager` reads the player's `X`, `Y`, `Z`, `Yaw`, and optional `AreaID` from memory variables defined in Code Notes, rotates uncollected markers relative to the player's facing angle, and renders them on a 2D radar with distance labels and upward or downward triangles for elevation differences.

![Spatial Minimap overlay displaying nearby Saracen Flags, a Templar Target, distance labels, elevation triangles, and category totals](resources/Minimap.png)

The Minimap is strictly a navigation convenience and plays no role in achievement evaluation. Walking near a marker never marks an item as collected and never triggers an achievement. Notice in the screenshot above that the player is standing `1m` from a Saracen Flag while the counter still reads `0 / 100`. Instead, each collectible category watches a game memory counter (`memoryVar` or `counterOffset`). Only when the game's own counter increments in RAM does `CollectiblesManager` mark the closest uncollected marker within `collectRadius` as collected and save that visual fade state locally to `Integration Data\CollectiblesState.dat`.

---

# Part II: FrameCheevos - Developer Toolkit

While the runtime DLL is built for players, the Developer Toolkit (`FrameCheevosToolkit.exe`) is the desktop authoring environment for set developers.

---

## 2.1 The Three-Project Architecture

FrameCheevos is structured across three CMake targets (`SharedCore`, `FrameCheevos_DLL`, and `FrameCheevos_Toolkit`) instead of compiling development tools directly into the game DLL. `SharedCore` acts as the common foundation containing the data models (`ProjectContext`, `AchievementData`, `FrameDumpData`, `SpatialData`), parsers (`RATranslator`, `AssetCompiler`, `CodeNotesParser`, `CodeNoteHierarchyEngine`, `CEParser`, `FrameDumpParser`, `IniParser`), asset validation (`AssetValidator`), debug evaluator (`ConditionDebugEvaluator`), network/IPC layers (`ApiClient`, `SessionManager`, `GameContentSync`, `ConnectionMonitor`, `GatewayDispatcher`, `ToolkitBridge`), and file/preference services. Linking `SharedCore` into both targets keeps the syntax and evaluation semantics identical between what a developer edits in the Toolkit and what the DLL evaluates in-game.

Placing all authoring tools (`TriggerEditor`, `AssetManagerPane`, `InspectorHierarchy`, `DissectWorkspace`, `CollectiblesEditor`, `FrameDumpViewer`) inside `FrameCheevosToolkit.exe` also keeps heavy UI workspaces, memory-writing freeze/breakpoint controls, and 3D teleportation tools completely out of the runtime DLL binary shipped to players.

Communication between the two processes runs through `ToolkitBridge` over a named shared-memory block (`FrameCheevos_SharedMem_v2`) guarded by `Global\FrameCheevos_GlobalIPCMutex`. The DLL publishes live hit counts (`hitCounts[4096]`), asset states (`assetStates[2048]`), measured progress (`measuredValues[2048]`), module base address, elevation status, and connection/auth state. When the developer triggers a server mutation in the Toolkit, such as publishing an achievement, uploading a badge PNG, promoting or demoting an asset, or publishing Code Notes, the Toolkit pushes the command into a 256-slot FIFO queue in shared memory, and `GatewayDispatcher` inside the DLL executes those HTTP requests sequentially so concurrent uploads (such as server badge ID assignments) never collide.

As noted in Section 1.2, this architectural separation keeps development tools out of the player DLL and keeps runtime evaluation clean, though it does not by itself provide tamper-resistance against external reverse engineering.

---

## 2.2 The Developer Environment

Modeled closely after RAIntegration (with workflow refinements inspired by tools like RALE), the Developer Toolkit organizes set creation into four main workspaces:

- **Asset Editor (`Alt + 1`):** Combines the Asset Manager sidebar (subset selector, category/dirty/state filtering, activation toggles, and single/bulk Publish, Promote, and Demote actions), the visual Condition Matrix and Rich Presence editor (`TriggerEditor`, with live hit counts, RAIntegration-style debug row highlights via `ConditionDebugEvaluator`, `AddAddress` chain collapsing, and `AssetValidator` checks), and the Code Notes Inspector (`InspectorHierarchy` and `ProcessMemory`, supporting live reads/writes, freeze and break-on-change monitoring, custom grouping, and Cheat Engine XML copy/paste).
- **Dissect Structure (`Alt + 2`):** Provides a three-pane visual Code Note and structure dissector pairing a hierarchy tree, a 60 Hz 64 KB hex/ASCII memory viewer (`MemoryViewerWidget` with live byte-change highlights, VTable detection, pointer following, and range-based array definition), and a synchronized raw Code Note editor.
- **Spatial Collectibles (`Alt + 3`):** Offers a 2D/3D authoring environment (`CollectiblesEditor` and `SpatialViewport3D`) for binding coordinate variables, calibrating yaw offsets, placing markers, testing positions via developer-only teleport bookmarks, and publishing `Collectibles.ini` to Code Note `0x00000001`.
- **Frame Dump Viewer (`Alt + 4`):** Loads obfuscated `.dat` diagnostics for offline timeline inspection.

![FrameCheevos Developer Toolkit showing the Asset Editor for Assassin's Creed (Base Set 37651), with the Asset Manager sidebar, Condition Matrix with live debug highlights, and Code Notes Inspector](resources/DevToolkit.png)

Shown above in the **Asset Editor** workspace (`Alt + 1`), the Asset Manager sidebar on the left lists loaded set assets, the center Condition Matrix displays trigger logic with live green debug highlights and collapsed `AndNext` chains, and the Code Notes Inspector on the right provides live memory values, freeze/breakpoint toggles, and structure browsing. Each editing pane maintains its own `ScopedUndoStack` history so undo/redo actions in one workspace never interfere with edits in another.

---

## 2.3 Toolkit Detection and Runtime Restrictions

Whenever `FrameCheevosToolkit.exe` runs, a dedicated 250 ms background heartbeat thread (`AppController::HeartbeatWorker`) keeps its liveness timestamp updated even during Win32 window dragging or modal loops, and `ProcessMemory::AttachToGame()` opens the game process (requiring matching Administrator elevation if the game is elevated).

As described in [Section 1.2](#12-security-model-and-hardcore-submission-integrity), the moment `SecurityMonitor` detects the Toolkit, the DLL blocks all server achievement and leaderboard submissions for the remainder of that game process's lifetime. The Toolkit is strictly an authoring and debugging companion; it cannot be used to earn or submit achievements.

---

## 2.4 FrameDump Recorder and Post-Event Diagnostics

When a trigger fails to fire, or fires unexpectedly, looking at live memory seconds later rarely shows why. To solve that, `FrameDumpRecorder` maintains a continuous 60 Hz rolling buffer of the last **600 frames (10 seconds)** of memory values and condition hit counts (`TIMELINE_CAPACITY = 600`). `FrameDumpRecorder` derives its tracked variables (`DumpVarDef`) directly from every active achievement and leaderboard condition at script load time, making it self-contained and independent of whether the developer documented every address in Code Notes while still preserving Code Note aliases when present.

Whenever an achievement unlocks during gameplay, `Evaluator` silently invokes `RequestUnlockCapture()`, freezing a snapshot of that moment and its preceding 10 seconds in RAM without interrupting gameplay or writing to disk. When the user presses **`F12`**, `FrameDumpRecorder` captures the current Frame 0 state (variables, resolved addresses, evaluated group outcomes, condition colors, and leaderboard clauses), appends the 600-frame timeline, merges any silently retained unlock captures from the session, compresses the timeline with sparse-delta encoding, adds an Adler-32 checksum, and writes an obfuscated `.dat` (`"FCDF"` v5) file asynchronously to `Integration Data\Dumps\`.

In the Toolkit's Frame Dump Viewer, developers can switch between the manual `F12` capture and any merged unlock captures, scrub frame-by-frame across the `-10s` to `0s` timeline, inspect `Mem`, `Delta`, and `Prior` transitions alongside hit counts, and view the evaluator's frame-by-frame verdict. FrameDump is strictly a local diagnostic facility and cannot submit or alter achievements.

---

# Part III: FrameCheevos - Development History and Architectural Decisions

---

## 3.1 The Original `Memory.def` Philosophy

In the earliest iterations of FrameCheevos, memory definitions were built around a custom file named `Memory.def`. That decision came directly out of my own workflow. When investigating a PC game, I typically used Cheat Engine to locate variables, trace pointer chains back to static base addresses, and organize everything in Cheat Engine's XML table format. I wanted a bridge so developers could copy entries from Cheat Engine into FrameCheevos without manually retyping offsets or duplicating research.

Building an intermediate `Memory.def` symbol table initially seemed like a practical way to connect those two tools. Conditions and Rich Presence scripts could refer to friendly names like `PlayerHealth`, while `Memory.def` held the underlying pointer chains and types. For a standalone prototype, that abstraction felt clean and self-contained.

---

## 3.2 The Transition to RetroAchievements Conventions

As I spent more time studying RAIntegration, rcheevos, and RAWeb, it became clear that `Memory.def` was pulling FrameCheevos away from the rest of the RetroAchievements ecosystem instead of integrating with it. Three limitations forced the issue:

1. `Remember` and `Recall` (`K:` / `{recall}`) were never implemented in the old model, leaving out a standard rcheevos building block needed for complex multi-step triggers.
2. Rich Presence relied on plain-English and symbolic `Mem(...)` syntax instead of standard RetroAchievements RP rules (`?condition?Text` and `@Macro(...)`), which meant scripts authored in FrameCheevos would not match RAWeb's expectations or validator rules.
3. Maintaining `Memory.def` alongside Code Notes duplicated address documentation and prevented triggers from round-tripping cleanly as standard RA bytecode.

I therefore undertook a full refactor of the memory and translation subsystem. `Memory.def` was replaced with RetroAchievements' native Code Note model (`Notes.json` baseline plus `User.txt` `N0:` local overrides), unified under `CodeNotesParser` and `CodeNoteHierarchyEngine`. Cheat Engine XML import and export (`CEParser`) was preserved directly on top of Code Notes rather than through a separate file, allowing developers to keep the Cheat Engine workflow while storing standard RA Code Notes. `RATranslator` was updated to serialize and parse native RA bytecode (including folding right-hand pointer-chain comparisons via `B:` against `0` since `I:` only applies to left operands in RA bytecode), `Remember`/`Recall` was added across both `Evaluator` and `ConditionDebugEvaluator`, and `AssetValidator` was updated to reject legacy symbolic `Mem()`, `Delta()`, and `Prior()` expressions in Rich Presence.

---

## 3.3 Regression Testing After the Refactor

A refactor that changes how memory definitions, pointer chains, and Rich Presence scripts are parsed and bound affects every asset in the runtime. Even after the refactored codebase compiled cleanly and passed static checks, I did not treat compilation as proof that runtime behavior was intact. I ran another full playtest across achievement unlocks, challenge and measured indicators, leaderboards, and Rich Presence evaluation, verifying that the refactored pipeline behaved as expected in live gameplay.

---

# Part IV: FrameCheevos - Developer Adoption, Standalone Policy, and Limitations

---

## 4.1 Relationship with the RetroAchievements Standalone Policy

FrameCheevos is intended to be a community-driven framework that developers can adopt for eligible standalone Windows games, but adopting FrameCheevos does not make any game automatically eligible for RetroAchievements support. Every standalone project remains subject to RetroAchievements' official [Standalone Support Policy (`standalone-support.md`)](https://github.com/RetroAchievements/docs/blob/main/docs/general/standalone-support.md) and requires explicit approval from RAdmin.

Under `standalone-support.md`, eligible games must be at least 10 years old and must have received no non-bugfix updates within the last 5 years, unless the original developer has explicitly declared the final update, the integration is a mod or plugin for a live-service game, or the game's own developer is implementing official support. Proposals must be led or supported by a full RetroAchievements Developer responsible for set design, must offer a distinct achievement set without copying existing platform sets (such as Steam), and must enforce Hardcore rules, including addressing mods or cheats that reduce challenge and restricting multiplayer advantages to Casual mode. Fangames cannot be hosted by RetroAchievements, and MMO private server integrations require collaboration with the server host.

In addition, while decompilations, recompilations, and other unofficial ports were previously excluded altogether, RAdmin has introduced a partial allowance for these categories: they may be considered for **Casual** support only, whereas **Hardcore** support is not currently available for them. Any developer considering an unofficial port, decompilation, or recompilation must verify current eligibility directly under `standalone-support.md` and understand that Hardcore submissions are not permitted for those builds.

FrameCheevos handles only the technical integration layer; policy eligibility and per-game approval remain entirely with RAdmin.

---

## 4.2 Current Technical Limitations

Developers and administrators evaluating FrameCheevos should be aware of two hard technical limitations in the current codebase:

- **32-bit x86 games only:** FrameCheevos currently supports 32-bit x86 Windows games exclusively and does not support 64-bit (`x64`) games. The Structure Dissector, `MemoryViewerWidget`, `StructureAnalyzer`, address formatting, and evaluation semantics are built around 32-bit virtual address spaces (`uint32_t`, `IsValidPointerTarget32`, `ReadDword32Cached`, `[32-bit] Pointer`, and 32-bit `EvalTypedVal` widths). Any game compiled solely as a 64-bit binary is outside the current framework's support.
- **Game code and base offsets must reside in the main executable:** FrameCheevos currently anchors all static base offsets relative to the main `.exe` module (`GetModuleHandleW(NULL)` in `MemoryReader::GetBaseAddress()`, and `GetModuleFileNameW(NULL, ...)` in `SecurityMonitor::CalculateCodeSectionMD5()`). It does not support addressing variables or game code stored inside external DLLs (for example, engine DLLs such as `client.dll`/`server.dll` or Unity runtime DLLs such as `GameAssembly.dll` or `Assembly-CSharp.dll`). Games whose tracked state cannot be reached from pointers inside the main `.exe` are not compatible with the current implementation.

---

## 4.3 Source Code Visibility, Obfuscation, and Distribution

An important operational question is how FrameCheevos' source code and binaries should be distributed. My preferred approach for the time being is to keep the FrameCheevos source code repository **private**. That is not a permanent refusal to ever make the codebase public, but rather a practical precaution at this stage. Because FrameCheevos runs as a user-mode integration inside native PC games, publishing the full source code publicly right now would make it easier for bad actors to inspect the runtime's internal checks, IPC layouts, and request construction in search of weaknesses or bypasses.

Keeping the repository private does not mean locking out reviewers or legitimate contributors. RAdmin can review the full source code directly, and my intention is to grant controlled source access to vetted RetroAchievements developers who are actively working on standalone PC sets with FrameCheevos. That approach maintains reasonable control over the codebase while allowing qualified developers to inspect, build, and work with the framework.

This also ties into binary distribution. As noted in Section 1.2, released FrameCheevos binaries compile API request strings, endpoints, and validation hash components using `Obfuscate.h`, removing plaintext request bodies from `.rdata` while enforcing `WINHTTP_ACCESS_TYPE_NO_PROXY` and TLS validation. Binary obfuscation alone is never a substitute for sound security design, and I remain open to discussing the visibility decision with RAdmin, whether keeping the source restricted to RAdmin and approved standalone developers is acceptable for now, or under what conditions broader public access would be expected.

---

## 4.4 What Developers Should Understand Before Adopting FrameCheevos

Before proposing a standalone set built with FrameCheevos, a developer should verify that the target game satisfies all criteria in [`standalone-support.md`](https://github.com/RetroAchievements/docs/blob/main/docs/general/standalone-support.md), confirm whether the title qualifies for Hardcore or only Casual support, verify that it is a 32-bit x86 DirectX 9, 10, or 11 Windows title with tracked memory reachable from the main executable, and check whether external mods or cheats exist that would require game-specific Hardcore restrictions. Developers must keep the Developer Toolkit (`FrameCheevosToolkit.exe`) and local development configurations strictly separated from any player-facing release, author all triggers, leaderboards, Code Notes, and Rich Presence using standard RetroAchievements conventions, and bring a concrete technical plan and prototype to RAdmin for review.

---

### Closing Note

FrameCheevos has come a long way from an isolated `Memory.def` prototype. Eight months of studying RAIntegration, rcheevos, and RAWeb, refactoring the framework around RetroAchievements' own conventions, and playtesting the runtime and Toolkit together have brought it to a stable, coherent state. I have tried to present both its capabilities and its limitations transparently here, including the boundaries of user-mode security, our preference for controlled private-source access while the framework matures, and the exact technical restrictions of the current runtime, so that RAdmin has everything needed to evaluate FrameCheevos fairly.
