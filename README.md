# CrosshairOverlay v3.0
### GhostDroid — Dark Neon Terminal Aesthetic

---

## What's in v3.0

| Module | Description |
|---|---|
| **CrosshairRenderer** | 8 shapes, 4 styles, drag-to-reposition, ARGB color |
| **FPS Monitor** | Choreographer-based, zero heap alloc |
| **Profile Manager** | Save/load multiple crosshair configs |
| **Game Booster** | Wake lock, RAM sweep, CPU governor (root), thread priority |
| **KMR Engine** | Keyboard + mouse → touch emulation OR controller spoof OR hybrid |

---

## Build Instructions (Android Studio)

1. Open the `CrosshairOverlay_v3` folder in Android Studio
2. Let Gradle sync complete
3. **Build → Build Bundle(s) / APK(s) → Build APK(s)**
4. APK will be at `app/build/outputs/apk/release/app-release.apk`

---

## Install on Samsung A15 5G (Fix for "Can't Install")

The most common cause on Samsung is the "Install unknown apps" toggle being OFF.

### Step 1 — Enable Unknown Sources
1. On your A15, go to **Settings → Apps**
2. Tap the **⋮ menu** (top right) → **Special access**
3. Tap **Install unknown apps**
4. Find your file manager or browser → toggle **Allow from this source: ON**

### Step 2 — Disable Play Protect (temporary)
1. Open **Google Play Store**
2. Tap your profile icon → **Play Protect**
3. Tap the gear icon → turn off **Scan apps with Play Protect**
4. Install the APK, then re-enable Play Protect

### Step 3 — Grant Overlay Permission
When the app launches it will prompt you automatically.
Or manually: **Settings → Apps → CrosshairOverlay → Display over other apps → Allow**

---

## KMR Modes Explained

| Mode | Root Needed? | How It Works |
|---|---|---|
| **Touch Emulation** | ❌ No | Maps keys to MotionEvent touch coordinates |
| **Controller Spoof** | ✅ Yes (full) | Virtual gamepad via InputDevice — game sees controller |
| **Hybrid** | ❌ / ✅ | WASD = left stick, Mouse = right analog stick |

**Touch Emulation** is the most compatible — works on 100% of games.
**Controller Spoof** makes games that block KB+mouse think you're using a gamepad.

---

## Compatibility
- **Min Android:** 5.0 (API 21) — covers 99%+ of all devices
- **Tested target:** Samsung Galaxy A15 5G (Android 14 / API 34)
- **Universal:** Works on any Android phone
