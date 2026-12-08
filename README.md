# Portfolio & Interactive Prototypes

Personal portfolio and standalone interactive HTML prototypes hosted via GitHub Pages.

## Live Links

| Page | Description | Live URL |
| --- | --- | --- |
| **Portfolio** | Main portfolio website | https://mostafasamy999.github.io/Prtofolio/ |
| **Sahih Azkar — 3-Paradigm Prototype Studio** | Three distinct UI/UX paradigms + live 7-module offline domain engine & edge-case lab | https://mostafasamy999.github.io/Prtofolio/pages/sahih-azkar-paradigms.html |
| **Sahih Azkar App Prototype** | Interactive app & architecture prototype | https://mostafasamy999.github.io/Prtofolio/pages/azkar-app-prototype.html |
| **Sahih Azkar Interactive Prototype Studio (Specs 001–005)** | Flutter-matched interactive HTML prototype studio | https://mostafasamy999.github.io/Prtofolio/pages/sahih-azkar-studio.html |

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

## Repository Structure

```text
Prtofolio/
├── index.html                           # Main portfolio homepage
├── README.md                            # Project overview and prototype documentation
└── pages/
    ├── sahih-azkar-paradigms.html       # 3-paradigm Sahih Azkar prototype studio + domain lab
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
