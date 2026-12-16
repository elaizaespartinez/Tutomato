# 🍅 Tutomato

**Lock in to ripen up: A Pomodori focus timer for students.**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Riverpod](https://img.shields.io/badge/Riverpod-00599C?style=for-the-badge&logo=dart&logoColor=white)](https://riverpod.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

---

## 📌 Problem Statement

Many students sit down to study with good intentions, only to lose hours to phone notifications, messy to-do lists, or plain burnout. While the standard Pomodoro technique splits work into focused sessions and short breaks, existing timer apps are cold and mechanical. They count down numbers on a screen without offering motivation, positive reinforcement, or progress tracking.

**Tutomato** transforms focus time into a rewarding, gamified experience. By combining strict lock-in focus sessions, earnable Study Points, character customization in Pomodori's Little Wardrobe, and shared daily streaks with friends, Tutomato makes studying consistent, engaging, and enjoyable.

---

## 🌍 UN Sustainable Development Goals (SDG) Alignment

Tutomato is designed in alignment with two primary United Nations Sustainable Development Goals:

### 🎯 Goal 4: Quality Education (Target 4.4 & 4.a)
- **Self-Regulated Learning:** Empowers students to build structured time-management habits, improving retention and academic outcomes.
- **Goal Management:** The integrated *"To Learn"* task manager helps students organize study items by subject and check them off upon session completion.

### 💚 Goal 3: Good Health and Well-Being
- **Burnout Prevention:** Automatically transitions focus sessions into **Rest Mode** with audio and haptic alerts, ensuring students take mandatory break intervals.
- **Supportive Productivity:** Replaces stress- and guilt-driven study habits with positive, character-driven encouragement.

---

## ✨ Key Features

- ⏱️ **Flexible Pomodoro Timer:** Standard 25/5 focus cycles or customizable durations tailored to your workflow.
- 🔒 **Lock-In Mode:** Detects app switching during focus rounds to encourage single-tasking and discipline.
- 👗 **Pomodori's Wardrobe & Collection:** Earn Study Points (+25 pts / 25 min) and spend them on unlocking custom outfits, colorways, and accessories for your Pomodori character.
- 👥 **Better Together (Shared Streaks):** Add study buddies via invite codes. When both you and your friend complete a focus session on the same day, your shared streak grows (+1 day).
- 🔊 **Audio & Haptic Alerts:** Plays loud notification ringtones (`audioplayers`) and double-pulse haptics when timer rounds end.
- 🎨 **Unified Fredoka Typography:** Styled using Google Fonts **Fredoka** for a warm, clean, and friendly design system.
- 📱 **Responsive Design:** Optimized layout scaling across Android phones, tablets, and desktop views.

---

## 🛠️ Tech Stack & Architecture

- **Frontend Framework:** [Flutter](https://flutter.dev) (Dart)
- **State Management:** [Riverpod](https://riverpod.dev) (`flutter_riverpod: 2.6.1`)
- **Backend & Database:** [Firebase Cloud Firestore](https://firebase.google.com/docs/firestore) & [Firebase Auth](https://firebase.google.com/docs/auth)
- **Local Storage:** `SharedPreferences` for offline preference caching
- **Typography:** [Google Fonts](https://pub.dev/packages/google_fonts) (`Fredoka`)
- **Audio & Haptics:** `audioplayers` & `flutter/services.dart`

---

## 📁 Project Structure

```
lib/
├── app.dart                    # MaterialApp & AuthGate routing
├── main.dart                   # App entrypoint & Firebase initialization
├── core/
│   ├── app_exception.dart      # Strongly typed domain exceptions
│   ├── constants.dart          # App colors, preset configs, and constants
│   ├── routes.dart             # Named route mappings
│   ├── theme/                  # Color palette & Fredoka typography theme
│   └── widgets/                # Reusable UI components & PomodoriAvatar
├── logic/
│   └── timer_state.dart        # Immutable state models for Pomodoro timer
├── models/                     # Data models (UserProfile, StudyTask, ShopItem, Friends)
├── providers/                  # Riverpod providers & TimerController
├── services/                   # Firebase Auth, Firestore, DND, & LockInService
└── screens/
    ├── auth/                   # Welcome, Login, & Signup screens
    ├── home/                   # Home Dashboard & Stats
    ├── pomodori/               # Shop & My Collection Wardrobe
    ├── session/                # Focus Timer, Rest Mode, & Session Complete
    ├── tasks/                  # To Learn task list & Add Task modal
    ├── friends/                # Study Circle, Shared Streaks, & Invites
    ├── records/                # Historical stats & progress records
    └── profile/                # User Profile & Settings
```

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://flutter.dev/docs/get-started/install) (v3.13+)
- [Android Studio](https://developer.android.com/studio) / Android SDK (API 34+)
- Connected Android Device or Emulator

### Setup Steps
1. **Clone the repository:**
   ```bash
   git clone https.github.com/elaizaespartinez/Tutomato.git
   cd Tutomato
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run tests:**
   ```bash
   flutter test
   ```

4. **Launch the app:**
   ```bash
   flutter run
   ```

---

<div align="center">

## 🍅 Thank You for Checking Out Tutomato!

<b>Lock in. Ripen up.</b> 🍅

© 2026 **Tutomato**. All rights reserved.

</div>
