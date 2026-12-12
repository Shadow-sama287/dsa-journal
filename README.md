# DSA Journal

A minimalist, **100% offline** Data Structures & Algorithms (DSA) revision notebook built for Android devices and desktop browsers. Log your LeetCode practice, track repetition counts, perceived difficulty, confidence ratings, direct problem links, and structured Markdown notes—with zero cloud storage, zero accounts, and zero AI dependencies.

---

## Features

- **Journal (Recent Feed)**
  - Clean, distraction-free list of recently solved problems showing latest difficulty, repetition count (`3x solved`), relative timestamp, and confidence score.
  - Instant search across problem titles and tags, plus a floating `+` button to log a new question or revision session.
- **Activity Calendar**
  - 20-week GitHub-style solve heatmap showing daily activity intensity.
  - Tap any date square to inspect the entries logged on that day or add a backdated entry directly on that date.
- **Problem Catalog (Database)**
  - Master catalog of every logged problem with full-text search across titles, category tags, and notes.
  - Filter by category tag or difficulty (`Easy`, `Medium`, `Hard`) and sort by recent, most/least repetitions, A–Z, or lowest confidence.
  - One-tap **Solve** button to quickly record another revision attempt.
- **Problem Details, Direct Links & Collapsible History**
  - Attach any external URL (LeetCode problem page, editorial, or YouTube tutorial) and jump straight to it via the **Open Link** button.
  - Edit titles, links, and category tags anytime.
  - Chronological revision history with per-attempt **Open Notes / Hide Notes** toggles so lengthy notes never clutter the view.
- **Split-Pane Markdown Notes Editor**
  - Formatting toolbar for **Bold**, **Italic**, **Bullet list**, inline code, and code blocks.
  - Switch between focused **Edit** mode and side-by-side **Live Preview** mode.
- **Obsidian-Inspired Minimalist Design**
  - Sharp `1px` borders, monochrome surfaces with high-contrast muted category tag colors, hidden scrollbars, and Inter + JetBrains Mono typography.
  - Switch between **Obsidian Dark**, **Clean Light**, and **System** themes in **Settings**.
- **100% Offline Storage & Portable Backups**
  - All journal data stays strictly on your device (`localStorage`).
  - Export and import your full library as a `.json` backup file whenever switching devices.

---

## Android App (`.apk`) & Installation

This repository includes a native Kotlin Android wrapper (`android-project/`) using AndroidX `WebViewAssetLoader` to serve the offline web bundle locally inside a standalone Android app (`com.dsajournal.app`, compatible with Android 7.0+ / API 24–34, including Android 11–15).

### Option 1: Download Pre-Built APK from GitHub Releases (Automated CI)

Every push to `main` (or manual run of the **Build Android APK** workflow in the **Actions** tab) automatically:
1. Builds the production offline web bundle (`npm run build`).
2. Copies `dist/*` into `android-project/app/src/main/assets/`.
3. Compiles and signs `dsa-journal.apk` using JDK 17 and Gradle 8.7.
4. Uploads `dsa-journal.apk` as a workflow artifact and publishes it to **GitHub Releases**.

To install on your phone:
1. Open the repository's **Releases** page and download **`dsa-journal.apk`**.
2. Open the downloaded `.apk` on your Android device and allow installation from your browser/file manager if prompted.

### Option 2: Build the `.apk` Locally with Android Studio or Gradle

**Prerequisites**: Node.js 20+, JDK 17, Android SDK 34, and Gradle 8.7 (or Android Studio).

```bash
# 1. Build the offline web bundle
npm install
npm run build

# 2. Copy the built bundle into Android assets
rm -rf android-project/app/src/main/assets
mkdir -p android-project/app/src/main/assets
cp -r dist/* android-project/app/src/main/assets/

# 3. Build the debug APK
cd android-project
gradle assembleDebug
```

The generated APK will be at `android-project/app/build/outputs/apk/debug/app-debug.apk` (or open `android-project/` in Android Studio and choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**).

### Option 3: Install Directly as an Offline PWA (Android Chrome)

1. Open the hosted web app URL in **Chrome** on your Android device.
2. Tap the **⋮** menu and select **Install app** (or **Add to Home screen**).
3. Launch **DSA Journal** from your home screen in full-screen offline mode.

---

## Local Web Development

```bash
# Install dependencies
npm install

# Start development server on http://localhost:3000
npm run dev

# Run TypeScript type-checking
npm run lint

# Build production offline bundle
npm run build

# Preview production build locally
npm run preview
```

---

## Project Structure

```text
├── .github/workflows/
│   └── build-apk.yml              # Automated Vite + Gradle Android APK build & GitHub Release
├── android-project/               # Native Kotlin Android WebView wrapper (com.dsajournal.app)
│   ├── app/
│   │   ├── build.gradle.kts       # Android app config (minSdk 24, targetSdk 34, AndroidX WebKit)
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       └── java/com/dsajournal/app/MainActivity.kt
│   ├── build.gradle.kts
│   └── settings.gradle.kts
├── public/                        # App & PWA icons (SVG, PNG, maskable icons)
├── src/
│   ├── components/
│   │   ├── AddEntryModal.tsx      # Create problem / log revision, link input & Markdown editor
│   │   ├── AppHeader.tsx          # Minimalist brand header
│   │   ├── BottomNav.tsx          # 4-tab navigation (Journal, Calendar, Database, Settings)
│   │   ├── CalendarTab.tsx        # 20-week GitHub-style heatmap & daily entry inspector
│   │   ├── DatabaseTab.tsx        # Searchable, filterable & sortable problem catalog
│   │   ├── HomeTab.tsx            # Recent revision feed & floating action button
│   │   ├── ProblemDetailModal.tsx # Problem details, Open Link, edit mode & collapsible history
│   │   └── SettingsTab.tsx        # Theme switcher, JSON backup export/import & tag manager
│   ├── hooks/
│   │   ├── usePWAInstall.ts       # PWA install prompt helper
│   │   └── useTheme.ts            # Obsidian Dark / Clean Light / System theme persistence
│   ├── services/
│   │   └── storage.ts             # Offline localStorage persistence & JSON backup import/export
│   ├── types/
│   │   └── journal.ts             # TypeScript interfaces for Problem, Attempt & BackupData
│   ├── utils/
│   │   ├── markdown.tsx           # Zero-dependency Markdown renderer & split-pane editor
│   │   └── tagColors.ts           # Deterministic high-contrast muted tag color palette
│   ├── App.tsx                    # Root shell, state coordination & modal wiring
│   ├── index.css                  # Tailwind CSS v4 setup, theme variables & hidden scrollbars
│   └── main.tsx                   # React entry point
├── index.html                     # App metadata, fonts & PWA tags
└── vite.config.ts                 # Vite 8 + Tailwind v4 + Workbox PWA config
```

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 8, Tailwind CSS v4, Lucide React
- **Offline Caching**: `vite-plugin-pwa` (Workbox service worker) + `localStorage`
- **Android Wrapper**: Native Kotlin (`MainActivity.kt`) with AndroidX `WebViewAssetLoader` & Gradle 8.7
- **CI/CD**: GitHub Actions automated APK compilation and GitHub Releases publishing
