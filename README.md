# CourtLED

A lightweight, single-file basketball scrimmage scoreboard designed for a tablet **Display** (like an iPad) paired with a phone **Remote** controller. Hosted on GitHub Pages with optional real-time sync via Firebase Realtime Database.

**Live App:** https://jackglenwood.github.io/CourtLED

---

## Features

- **Two Device Modes:**
  - **Display Mode:** Large, high-contrast LED scoreboard with clock, period/quarter indicator (`Q1–Q4` or `H1–H2`), team scores, and possession arrow.
  - **Remote Mode:** Compact, thumb-friendly phone controller for updating scores (`+1`, `+2`, `+3`, `-1`), clock, period, possession, undo, and buzzer.
- **Touch & Gesture Controls (Display):**
  - Tap the clock to start/pause.
  - Tap the period badge (`Q1` / `H1`) to advance.
  - Tap the possession arrow to flip possession.
  - Swipe **up** (`+1`) or **down** (`-1`) directly on either team's score card.
- **Built-In QR Code Pairing:** Inline SVG QR code encodes the room code and Firebase sync URL so another coach or parent can scan and jump straight into Remote mode already synced.
- **Audio Buzzer & Visual Flash:** Web Audio API synthesized buzzer with screen flash when the clock hits `0:00` or when triggered from the Remote.
- **Clock Presets & Custom Time:** Quick presets for `8`, `10`, `12`, `15`, and `20` minutes, plus custom `MM:SS` entry and `+1s` / `-1s` fine adjustments. Displays tenths of a second under `1:00`.
- **Works Offline or Synced:** Uses `BroadcastChannel` for local same-device tabs and optional Firebase Realtime Database (free Spark plan) for cross-device sync over cellular/Wi-Fi.
- **Auto-Saved Settings:** Saves room code, team names, game format, and Firebase URL to `localStorage`.

---

## Quick Start

1. Open **CourtLED** on your Display device (iPad/tablet).
2. Select **Display**.
3. *(Optional, for cross-device sync)* Paste your **Firebase Realtime Database URL** into the Sync Database URL field.
4. Tap **Launch Scoreboard**.
5. On a phone, scan the **QR code** (or select **Remote** and enter the room code). The phone will open directly in Remote mode and display `SYNCED` when connected.

### Add to Home Screen (iOS / iPadOS)
1. Open `https://jackglenwood.github.io/CourtLED` in Safari.
2. Tap **Share** → **Add to Home Screen**.

---

## Firebase Sync Setup (Optional, Free)

CourtLED works out of the box with a free **Firebase Spark** plan (no credit card required).

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a project (Google Analytics can be disabled).
2. Navigate to **Build → Realtime Database → Create Database**.
3. Choose your region (e.g., `us-central1`) and start in **locked mode**.
4. Copy the root database URL shown at the top of the **Data** tab (e.g., `https://your-project-default-rtdb.firebaseio.com` or `https://your-project-default-rtdb.region.firebasedatabase.app`).
5. Open the **Rules** tab and publish these locked-down validation rules:

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "rooms": {
      ".read": false,
      ".write": false,
      "$roomId": {
        ".read": "$roomId.matches(/^[A-Z0-9]{4}-[A-Z0-9]{2}$/)",
        ".write": "$roomId.matches(/^[A-Z0-9]{4}-[A-Z0-9]{2}$/)",
        ".validate": "newData.hasChildren(['seq', 'homeScore', 'awayScore', 'format', 'segment', 'clockMs', 'clockRunning', 'lastTick', 'possession', 'buzzerSeq'])",
        "seq": { ".validate": "newData.isNumber() && newData.val() >= 0" },
        "homeScore": { ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() <= 999" },
        "awayScore": { ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() <= 999" },
        "format": { ".validate": "newData.val() === 'quarters' || newData.val() === 'halves'" },
        "segment": { ".validate": "newData.isNumber() && newData.val() >= 1 && newData.val() <= 4" },
        "clockMs": { ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() <= 5999000" },
        "clockRunning": { ".validate": "newData.isBoolean()" },
        "lastTick": { ".validate": "newData.isNumber() && newData.val() >= 0" },
        "possession": { ".validate": "newData.val() === 'home' || newData.val() === 'away'" },
        "buzzerSeq": { ".validate": "newData.isNumber() && newData.val() >= 0" },
        "$other": { ".validate": false }
      }
    }
  }
}

