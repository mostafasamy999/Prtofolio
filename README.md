# Portfolio & Interactive Prototypes

Personal portfolio and standalone interactive HTML prototypes hosted via GitHub Pages.

## Live Links

| Page | Description | Live URL |
| --- | --- | --- |
| **Portfolio** | Main portfolio website | https://mostafasamy999.github.io/Prtofolio/ |
| **Sahih Azkar App Prototype** | Interactive app & architecture prototype | https://mostafasamy999.github.io/Prtofolio/pages/azkar-app-prototype.html |
| **Sahih Azkar Interactive Prototype Studio (Specs 001–005)** | Flutter-matched interactive HTML prototype studio | https://mostafasamy999.github.io/Prtofolio/pages/sahih-azkar-studio.html |
| **Sahih Azkar — 3-Paradigm Prototype Studio** | Three distinct UI/UX paradigms + live 7-module offline domain engine & edge-case lab | https://mostafasamy999.github.io/Prtofolio/pages/sahih-azkar-paradigms.html |
| **Sahih Azkar — Living App Prototype** | Full phone-frame app (all modules) with time-aware home, real engines & simulation lab | https://mostafasamy999.github.io/Prtofolio/pages/sahih-azkar-living-app.html |
| **Sahih Azkar — App Prototypes** | Collection of Sahih Azkar app screen prototypes | https://mostafasamy999.github.io/Prtofolio/pages/sahih-azkar-app-prototypes.html |

---

## Sahih Azkar (صحيح الأذكار) — 3-Paradigm Interactive Prototype

**File:** `pages/sahih-azkar-paradigms.html`  
**Content Attribution:** Sheikh Dr. Waleed bin Ameen Al-Rifaee (الشيخ د. وليد بن أمين الرفاعي)

A single self-contained, RTL Arabic-first interactive studio that lets you switch live between **three completely different UI/UX paradigms** backed by one shared offline-first domain engine.

### Three UI/UX Paradigms
1. **Prototype A — المِحراب الحي (Living Timeline)**
   - **Aesthetic:** Warm manuscript parchment, sanctuary emerald, and antique gold.
   - **Concept:** Replaces static grids with a time-aware daily feed showing the live UTC-backed next-prayer countdown, today's Sunnah fasting status, inline tap-to-count due Azkar, a continue-listening bar, and an eyes-free Mesbaha.
2. **Prototype B — الموسوعة الدراسية (Scholar's Study & Knowledge Graph)**
   - **Aesthetic:** Crisp editorial ivory and deep ink indigo.
   - **Concept:** Puts Arabic-normalized Unified Search at the forefront, pairs Azkar with targeted Quran verses and the Sheikh's audio/video lessons via bidirectional cross-links, and offers a distraction-free Audio + Video + Text study mode.
3. **Prototype C — مسار النسك والمواقيت (Journey & Precision Command)**
   - **Aesthetic:** High-contrast nocturnal obsidian and sand-gold tuned for outdoor/travel readability in the Haramain.
   - **Concept:** Turns Hajj & Omra rites into a chronological milestone timeline (`isImportant` pillar days + zero-duplication travel Azkar) alongside a precision control panel for the 4-layer Prayer Times engine and offline dual calendar.

### Domain Modules & Rules Implemented Live
- **Unified Master Azkar Catalog (Zero Duplication):** Single source of truth partitioned across **Daily Azkar**, **Salawat Readings** (`hasCounter: false`), **Omra Guide**, and **Elhaj Guide**, with shared travel topics referencing the same `ziker.id`.
- **Inline Footnotes & Targeted Offline Quran Engine:** Clickable `(1)` footnote chips open scholarly `isnad`/takhreej sheets and are stripped in index summaries. Targeted ayah lookup separates the Basmala into a standalone header when `startAyah === 1` for surahs other than Al-Fatiha (`1`) and At-Tawbah (`9`).
- **Mesbaha (المسبحة):** Eyes-free tap surface, Eastern Arabic numerals (`٠–٩`), dhikr phrase selector, `33 / 100 / ∞` milestones, reset, and optional audio/haptic feedback.
- **Books & Lessons (الكتب والدروس):** Optional-volumes branching (`Book → Volumes → Sessions → Session` vs. skipping directly to `Book → Sessions → Session`), unified `allSessions` navigation, mutually exclusive audio/video playback, `-10s / +15s` seek, `1.0x–2.0x` playback speed, and retryable offline stream errors.
- **Unified Arabic Search (البحث الشامل):** Real `normalizeWithMap` engine stripping harakat/tatweel/Quranic marks, folding `أ/إ/آ/ٱ → ا`, `ى/ئ → ي`, `ؤ → و`, `ة → ه`, highlighting vocalized matches without splitting diacritics, enforcing 7-level priority ranking, deduplicating shared travel Zikers, and degrading gracefully when Books are uncached offline.
- **4-Layer Prayer Times Reliability Engine (مواقيت الصلاة):** UTC storage + location-timezone wall-clock projection, pure UTC countdown subtraction, post-Isha rollover to actual tomorrow's Fajr, `TimeSyncService` wrong-clock drift protection (`|clockOffset| >= 2m`), plus DST mode (`Auto / Summer / Winter`), calculation authority, Asr juristic method, and `-30..+30m` per-prayer fine tuning.
- **100% Offline Dual Hijri/Milady Calendar (التقويم الهجري والميلادي):** Hijri-first / Gregorian-first primary mode toggle, globally synced `±2` moon-sighting offset, bidirectional date converter with impossible-date validation (e.g., Feb 29 on non-leap years or day 30 of a 29-day Hijri month), fiqh-accurate occasions & fasting exclusions (excluding `13 Dhul-Hijjah` from White Days and Eid/Tashreeq from Mondays & Thursdays), and direct Dhul-Hijjah `8–13` deep-links into the Elhaj Guide.
- **Supporting Modules:** `وصيتي` (Islamic Will scaling with global `Small / Medium / Large` reading scale), `عن التطبيق` (author attribution), and daily reminder schedules.

### Edge-Case Lab (Built Into the Studio)
Use the companion **Domain Engine & Edge-Case Lab** panel to test:
- Global **Reading Scale** (`صغير / متوسط / كبير`) and **Hijri Offset** (`-2` to `+2`)
- **Time of Day** (`صباح / عصر / مساء / بعد العشاء`) including post-Isha tomorrow-Fajr targeting
- **Phone Clock Drift** (`0m / +18m / -25m`) triggering `TimeSyncService` warnings
- **Network State** (`Online / Offline Cached / Offline Books Uncached`)
- **1-Click Deep-Link Scenarios:** Ayah al-Kursi + companion lesson, Arabic search (`اية الكرسي`), optional-volume books comparison, `13 Dhul-Hijjah` fasting exclusion, and Basmala separation (`Al-Ikhlas` vs. `At-Tawbah`).

---

## Sahih Azkar (صحيح الأذكار) — Living App Prototype

**File:** `pages/sahih-azkar-living-app.html`  
**Content Attribution:** Sheikh Dr. Waleed bin Ameen Al-Rifaee (الشيخ د. وليد بن أمين الرفاعي)

A high-fidelity, clickable **iPhone-frame app** covering every module of the spec, with a desktop **Simulation Lab** side panel for demoing edge cases. Self-contained (inline CSS/JS), RTL, Eastern Arabic numerals, light & night themes.

### Navigation Model
Bottom tabs: **اليوم** (Today) · **الأذكار** (Azkar) · **المسبحة** (Mesbaha) · **المكتبة** (Library) · **المزيد** (More), plus global search from any header.

### Screens
| Screen | Highlights |
| --- | --- |
| **Today (time-aware home)** | Live next-prayer countdown hero with day strip, contextual "Now" Azkar card (morning / evening / sleep chosen from real prayer times), today's Sunnah fast + next occasion, daily Azkar timeline with progress, continue-listening card, module grid, automatic Hajj card on 8–13 Dhul-Hijjah |
| **Azkar library** | 4 collections from one master catalog (Daily 43 · Salawat 11 · Omra 32 · Hajj 37 by topic-ID partition), counter/reading chips, `isImportant` badges, shared-travel tags, surah chips |
| **Hajj & Omra journey** | Chronological ritual timeline (before travel → Ihram → 8, 9, 10, 11–13 Dhul-Hijjah → return), pillar milestones in gold, "today" marker driven by the Hijri date |
| **Zikr reader** | Title/body split (`hasTitle`), tappable `(n)` footnotes → bottom sheet, collapsible takhreej, targeted Quran blocks with standalone Basmala rule, progress ring counter, Arabic count words, auto-advance, completion state, reading-scale toggle |
| **Mesbaha** | Big eyes-free bead, 33 / 100 / ∞ targets, rounds, phrase picker, sound/haptic toggles, Space/Enter key support |
| **Books & lessons** | Optional-volume branching (`Book → Volumes → Sessions` vs `Book → Sessions`), media chips, PDF link, offline cache banner |
| **Session player** | Audio waveform / video stage, mutually-exclusive audio⇄video switch, seek, −10s / +15s, 1×–2× speed, prev/next in sequence, buffering, retryable offline error, mini-player, notes with footnotes + Quran refs |
| **Unified search** | Real `normalizeWithMap` Arabic folding, diacritic-safe highlights, All / Azkar / Books scopes, 7-level ranking groups, title-suppresses-body dedup, `-40/+100` snippets, graceful offline degradation, deep links to exact Hadith/Session |
| **Prayer times** | Offline astronomical calculation stored as UTC + location offset, dial countdown, post-Isha → tomorrow's real Fajr, clock-drift banner, override badge |
| **Prayer overrides** | Authority (Egypt, Umm al-Qura, MWL, ISNA, Karachi), Asr method, DST Auto/Summer/Winter, per-prayer −30…+30 min |
| **Calendar** | Hijri-first / Gregorian-first grids (Umm al-Qura via `Intl`), occasion & fasting dots, day details with Hajj deep-links, ±2 moon-sighting offset, bidirectional converter with impossible-date validation, upcoming list |
| **Settings / Will / About** | Shared reading scale with live preview, feedback toggles, 4 reminder schedules, shared Hijri offset; scalable Islamic will; author page |

### Simulation Lab (desktop side panel)
- **Screen jumps** to every screen above
- **Device clock drift:** `+17m`, `−45m`, `−1 day` → triggers `TimeSyncService` warning while countdowns stay correct
- **Time of day / simulated date:** pre-Fajr, morning, midday, night; 8 Dhul-Hijjah (Tarwiyah), 27 Ramadan, a White Day
- **Offline**, **Books not cached**, and **Night theme** toggles

> Sample Azkar/Book texts are placeholders with real, well-known references; replace them with the authored content of *Sahih Azkar*.

---

## Repository Structure

```text
Prtofolio/
├── index.html                           # Main portfolio homepage
├── README.md                            # Project overview and prototype documentation
└── pages/
    ├── sahih-azkar-paradigms.html       # 3-paradigm Sahih Azkar prototype studio + domain lab
    ├── sahih-azkar-living-app.html      # Living phone-frame app prototype + simulation lab
    ├── sahih-azkar-app-prototypes.html  # Sahih Azkar app prototypes collection
    ├── azkar-app-prototype.html         # Sahih Azkar app & architecture prototype
    └── sahih-azkar-studio.html          # Sahih Azkar prototype studio (Specs 001–005)
```

## Running Locally

All prototype pages are self-contained HTML files and require no build step:

```bash
# Option 1: Open directly in your browser
open pages/sahih-azkar-paradigms.html

# Option 2: Serve locally via Python
python3 -m http.server 8080
# Then visit http://localhost:8080/pages/sahih-azkar-paradigms.html
```
