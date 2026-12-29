<div align="center">

# Iron Glass

### Offline-First Strength Training &amp; Gym Analytics App (Android &amp; iOS)

**Flutter &amp; Dart `3.13` &middot; Custom GLSL `460` Liquid Glass Shader &middot; Deterministic Progressive Overload &middot; `1,014` Curated Exercises &middot; `100%` Local SQLite**

<p>
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.47-02569B?style=for-the-badge&logo=flutter&logoColor=white"/>
  <img alt="Dart" src="https://img.shields.io/badge/Dart-3.13-0175C2?style=for-the-badge&logo=dart&logoColor=white"/>
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-100%25_Local-0F172A?style=for-the-badge&logo=sqlite&logoColor=8FD3FF"/>
  <img alt="GLSL" src="https://img.shields.io/badge/Shader-GLSL_460_Lens-8B5CF6?style=for-the-badge"/>
  <img alt="Platforms" src="https://img.shields.io/badge/Android_%2B_iOS-EN_%7C_AR_(RTL)-10B981?style=for-the-badge"/>
</p>

<p>
  <img alt="Version" src="https://img.shields.io/badge/version-1.6.0-8b5cf6?style=flat-square"/>
  <img alt="Exercises" src="https://img.shields.io/badge/exercise_library-1%2C014-06b6d4?style=flat-square"/>
  <img alt="Arabic Search" src="https://img.shields.io/badge/Arabic_slang_search-20%2F20_top_hit-22c55e?style=flat-square"/>
  <img alt="Rebuilds" src="https://img.shields.io/badge/timer_rebuilds-99.8%25_reduction-22c55e?style=flat-square"/>
  <img alt="Tests" src="https://img.shields.io/badge/automated_suites-14_passing-38bdf8?style=flat-square"/>
  <img alt="Source" src="https://img.shields.io/badge/source-private-64748b?style=flat-square"/>
</p>

[Why Iron Glass](#why-iron-glass-stands-out-in-the-market) &nbsp;|&nbsp; [Screens](#interface-showcase) &nbsp;|&nbsp; [Architecture](#architecture-and-shader-pipeline) &nbsp;|&nbsp; [Overload Engine](#progressive-overload-and-strength-analytics) &nbsp;|&nbsp; [Benchmarks](#measured-engineering-improvements)

</div>

---

<div align="center">
  <img src="assets/screenshots/overview-12-screens.png" alt="Iron Glass 12-screen mobile overview: Today, Plan, Library, Progress, Active Workout, Rest Timer, Summary, Body Measurements and Settings" width="100%"/>
</div>

---

## Why Iron Glass Stands Out in the Market

Most fitness trackers on the App Store and Google Play fall into four traps: locking basic workout history behind recurring subscriptions, forcing lifters to tap through tiny spreadsheet tables between heavy sets, guessing next weights with opaque "AI" badges, and breaking completely on real colloquial Arabic gym terminology.

**Iron Glass was engineered from the gym floor up** — a zero-subscription, offline-first personal training companion built for speed under fatigue, transparent strength math, and tactile Liquid Glass craft.

<div align="center">
  <img src="assets/diagrams/diagram-1-market-differentiation.png" alt="Four Market Gaps Solved by Iron Glass: Zero Paywalls, 1-2 Tap Gym Ergonomics, Transparent 7-State Progression and 20/20 Arabic Slang Search" width="100%"/>
</div>

| Dimension | Typical Market Gym Apps | Iron Glass (`v1.6.0`) |
| :--- | :--- | :--- |
| **Privacy &amp; Cost** | Mandatory account, cloud sync wall, monthly subscription for analytics | **100% offline SQLite (`gym_v2.db`)**, zero accounts, full JSON/ZIP export/import, automatic weekly local backups |
| **Workout Ergonomics** | Cluttered multi-exercise tables requiring 5+ taps per set | **1 focused exercise per screen**: **1 tap** for suggested set, **2 taps** to adjust &amp; log, plus instant per-side barbell plate breakdown (`25 + 5 + 1.25 kg`) |
| **Rest Timer** | Tiny corner badge easily missed when stepping away | **Full-screen inverted draining rest display** readable from across the floor + native background Android notifications (`+15s`, `End Rest`, exercise photo &amp; vibration) |
| **Weekly Planning** | Rigid calendar weekdays that break when you miss Tuesday | **Rotation-based day ordering** (`if you miss a day, you resume right where you left off`) with drag-to-reorder and swipe-to-delete undo |
| **Progression Logic** | Opaque black-box "AI" guesses or static previous numbers | **Deterministic 7-state double-progression engine** (`first`, `raise`, `moreReps`, `hold`, `same`, `backOff`, `comeback`) with explicit reasoning next to every target |
| **Arabic Experience** | Machine-translated exercise names that fail real searches | **Native Arabic RTL &amp; English LTR** with `1,014` curated exercises (`121` core movements, `465` variants, `549` extended) scoring **`20/20`** first-result hits on colloquial gym Arabic |
| **Visual Craft** | Generic flat Material cards or unreadable photo overlays | **Custom GLSL `460` refracting Liquid Glass dock** (`shaders/lens.frag`) over contrast-verified dimmed monochrome exercise photography (`glass_test.dart`) |

---

## Interface Showcase

### Active Workout, Draining Rest Timer &amp; PR Summary

<div align="center">
  <img src="assets/screenshots/workout-flow.png" alt="Iron Glass workout flow: Today card, 2-tap set logging with plate breakdown, full-screen draining rest timer and PR summary" width="100%"/>
</div>

### Liquid Glass Refraction Dock (Dark &amp; Light Themes)

<div align="center">
  <img src="assets/screenshots/liquid-glass-dock.png" alt="Iron Glass custom GLSL 460 Liquid Glass refracting bottom navigation dock across dark and light modes" width="100%"/>
</div>

### Strength Analytics, Plateau Detection &amp; Native Background Rest Alerts

<table>
<tr>
<td width="62%" valign="top"><img src="assets/screenshots/progress-analytics.png" alt="Iron Glass progress analytics: 1RM curve, weekly tonnage, muscle volume sets, personal records and plateau alerts"/><br/><sub><b>Strength Analytics.</b> 90-day estimated 1RM, 8-week tonnage bars, weekly/monthly muscle set targets (10-20 sets), PR log, and automatic stagnation detection (3+ sessions without weight increase).</sub></td>
<td width="38%" valign="top"><img src="assets/screenshots/rest-notifications.png" alt="Iron Glass native Android background rest timer notifications"/><br/><sub><b>Background Rest Alerts.</b> Persistent silent countdown notification with <code>+15s</code> and <code>End Rest</code> actions, escalating to sound, vibration, and exercise photo on completion even when locked.</sub></td>
</tr>
</table>

---

## Architecture and Shader Pipeline

<div align="center">
  <img src="assets/diagrams/diagram-2-architecture.png" alt="Iron Glass Flutter, GLSL 460 Shader, Progressive Overload Engine and Local SQLite Architecture" width="100%"/>
</div>

- **Atomic Schema Migration (`lib/next/data/migration.dart`):** Creates a backup snapshot, migrates legacy records into isolated `gym_v2.db`, and verifies row parity inside one transaction — rolling back cleanly on any mismatch.
- **Custom GLSL `460` Fragment Shader (`shaders/lens.frag`):** Computes a rounded-box Signed Distance Field (SDF) with cubic edge refraction (`edge^3 * uPull`), top-rim specular shine, and manual bilinear texture sampling (`behind()`) so bent typography stays crisp. Gracefully degrades on non-Impeller devices without crashes.
- **Cross-Platform CI/CD (`.github/workflows/build_ios_and_android.yml`):** Automatically builds both release Android `.apk` and unsigned cloud iOS `.ipa` packages without requiring a local macOS workstation.

---

## Progressive Overload and Strength Analytics

<div align="center">
  <img src="assets/diagrams/diagram-3-engine-and-metrics.png" alt="Iron Glass 7-State Progressive Overload Engine, GLSL Math and Verified Engineering Benchmarks" width="100%"/>
</div>

- **Honest Volume &amp; 1RM Accounting (`lib/next/progress/progress_data.dart`):** Excludes warm-up sets, assisted machines, timed holds, and zero-rep entries from tonnage; calculates 90-day estimated `1RM` strictly from sets of `10` reps or fewer; flags zero-set neglected muscle groups and plateaued lifts (`3+` consecutive sessions at identical load).
- **Safe Destructive Actions:** Every delete (exercise, day, workout log, measurement) is protected by instant one-tap undo (`lib/core/widgets/undo.dart`).

---

## Measured Engineering Improvements

| Engineering Metric | Initial Baseline (`v1.1.1`) | Redesigned Architecture (`v1.6.0`) |
| :--- | :--- | :--- |
| **Live Workout Widget Rebuilds / sec** | `~3,400` rebuilds/sec | **`6` rebuilds/sec (`99.8%` reduction)** |
| **Arabic Colloquial Gym Search (Top Result)** | `9 / 20` (top 10) | **`20 / 20` (`100%` first-result hit rate)** |
| **Adjust Weight &amp; Log Set** | `3` taps | **`2` taps** (`1` tap for suggested set) |
| **Curated Exercise Library** | Flat ungrouped list | **`1,014` exercises** (`121` core movements + `465` variants + `549` extended) |
| **Automated Verification** | Minimal smoke test | **`14` Flutter test suites** (overload math, migrations, contrast floor, catalog search, alerts) |

---

<div align="center">

### Showcase Scope &amp; Contact

This public repository is an **architectural and visual showcase**. The full Flutter source code remains private.

[GitHub Profile](https://github.com/Abdulqader-Alshihabi) &nbsp;|&nbsp; [Interactive 3D Portfolio](https://abdulqader-alshihabi.github.io/) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/abdulqader-alshihabi-859b19260/)

<sub>&copy; 2026 Abdulqader Alshihabi. All rights reserved.</sub>

</div>
