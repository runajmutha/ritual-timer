# ⏱️ Atomic Timer — Identity-Based Deep Work System

> *"Every action you take is a vote for the type of person you wish to become."* — James Clear

A beautiful, minimalist PWA (Progressive Web App) for casting daily votes toward the identity you're building. Based on **Atomic Habits** principles: Systems > Goals, Identity > Outcomes.

## ✨ Features

### Core Functionality
- **Identity-First Onboarding** — Define who you're becoming before you start
- **Customizable Timer** — 5-90 minute sessions (default 25 min)
- **Daily Vote Tracking** — Visual dot progress (max 4 per day)
- **Session Logging** — Track all completed and skipped votes with timestamps
- **Intent-Based System** — Every timer requires a clear intention/vote

### Advanced Features
- **🔥 Streak Tracking** — Current consecutive day streak with flame badge
- **📊 Analytics Dashboard** — Weekly/monthly stats, completion rates
- **🎯 Achievement Badges** — Unlock badges as you progress
  - First Vote (1 vote)
  - On Fire (5+ votes)
  - Legend (10+ votes)
  - Weekly Warrior (7+ days)
  - Unbreakable (20+ days)
- **⚡ Quick Timer** — 5-minute rapid votes for busy days
- **🔊 Sound Notifications** — Completion feedback (togglable)
- **💾 Backup & Restore** — Export/import JSON backups
- **📱 PWA (Offline)** — Works as mobile app, no internet required
- **🎨 Dark Minimalist Design** — Distraction-free interface

### Technical Features
- **Zero Dependencies** — Pure HTML/CSS/JavaScript + Tailwind
- **Local Storage** — All data stored locally (90-day retention)
- **Wake Lock** — Prevents screen sleep during active timer
- **Haptic Feedback** — Mobile vibration on completion
- **Screen Lock Support** — Full notch/safe area support
- **Responsive** — Works on mobile, tablet, desktop

---

## 🚀 Getting Started

### Online (Recommended)
Just open the app directly:
- **Full Version**: [rk_enhanced.html](https://github.com/runajmutha/ritual-timer/blob/main/rk_enhanced.html) (with analytics)
- **Original**: [rk.html](https://github.com/runajmutha/ritual-timer/blob/main/rk.html)

Or deploy to GitHub Pages and access at your custom URL.

### Local
1. Clone the repo:
   ```bash
   git clone https://github.com/runajmutha/ritual-timer.git
   cd ritual-timer
   ```

2. Open `rk_enhanced.html` in your browser (or serve with any local server)

3. Or use Python's built-in server:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit: `http://localhost:8000/`

### Install as PWA
On mobile or desktop:
1. Open the app
2. Click "Share" → "Add to Home Screen" (mobile)
3. Or use the browser's "Install app" option (desktop)
4. Works offline after first load

---

## 📖 How It Works

### The System
1. **Define Identity** — "Who am I becoming?" (writer, coder, artist, etc.)
2. **Cast Votes** — Each session is a vote for that identity
3. **Build Streaks** — Consistency = compound growth
4. **Unlock Badges** — Achievement milestones keep you motivated
5. **Review Stats** — Analytics show your progress over time

### The Interface
```
┌─────────────────────────────────────────┐
│  Atomic  [🔥 7 streak]  [Stats] [⚙️]    │ Header
├─────────────────────────────────────────┤
│     7 days active  │  42 votes cast     │ Compound Stats
├─────────────────────────────────────────┤
│          ● ● ● ●                       │ Daily Progress Dots
├─────────────────────────────────────────┤
│              ⏱️  25:00                   │ Timer Display
│             Ready                      │
├─────────────────────────────────────────┤
│  [Cast Your Vote]  [Quick 5min]         │ Controls
├─────────────────────────────────────────┤
│      What vote are you casting?         │ Intent Input
├─────────────────────────────────────────┤
│  "The most powerful outcomes are..."    │ Plateau Message
├─────────────────────────────────────────┤
│        ▼ Today's Votes                  │ Session Log
│  • Writing (3:45 PM) ✓ Completed       │
│  • Coding (2:10 PM) ✓ Completed        │
└─────────────────────────────────────────┘
```

### Key Screens
- **Onboarding**: Choose your identity
- **Main Timer**: Cast votes, track progress
- **Analytics** (📊): View weekly/monthly stats, achievements
- **Settings** (⚙️): Customize duration, export data, manage identity

---

## ⚙️ Settings & Customization

### Timer Duration
- **Range**: 5-90 minutes (default 25)
- **Adjust** in Settings panel
- Affects all new sessions

### Daily Goals
- **Options**: 2, 3, or 4 votes per day
- Visual feedback via progress dots
- No penalties, just tracking

### Notifications
- **Sound Toggle**: Enable/disable completion sounds
- **Haptic**: Mobile vibration on completion
- **Browser Notifications**: Permission-based (future feature)

### Data Management
- **Export Backup**: Download JSON of all sessions
- **Import Backup**: Restore from backup file
- **Reset Identity**: Start over with new identity
- **Clear All**: Erase all data (irreversible)

---

## 📊 Analytics & Achievements

### Dashboard Metrics
- **This Week**: Vote count + active days
- **This Month**: Long-term progress
- **Completion Rate**: % of started sessions finished
- **Peak Time**: Hour of day you vote most
- **Achievements**: Unlocked badges + progress

### Achievement Tiers
| Badge | Requirement | Symbol |
|-------|-------------|--------|
| First Vote | 1+ vote | 🎯 |
| On Fire | 5+ votes (week) | 🔥 |
| Legend | 10+ votes (week) | 👑 |
| Weekly Warrior | 7+ active days (month) | 💪 |
| Unbreakable | 20+ active days (month) | 💎 |

---

## 💾 Data & Privacy

### Storage
- **All data stored locally** in browser's localStorage
- **90-day retention** — Old sessions auto-purge
- **No cloud sync** — 100% on-device
- **No tracking** — No analytics, no ads, no telemetry

### Backup Strategy
1. Regularly export backups (Settings → Export)
2. Save to a secure location
3. Import if needed (Settings → Import)

### Browser Compatibility
- ✅ Chrome/Edge (Android, Desktop)
- ✅ Safari (iOS, macOS)
- ✅ Firefox (all platforms)
- ✅ All modern browsers with localStorage support

---

## 🎯 Use Cases

### For Writers
Cast daily votes toward "I am a writer"
- Morning writing sessions
- Track productive hours
- Build publishing habit

### For Coders
Vote for "I am a developer"
- Deep work sessions
- Learning time tracking
- Coding consistency

### For Creators
Vote for "I am an artist/designer"
- Creative practice blocks
- Project time allocation
- Skill-building streaks

### For Students
Vote for "I am a learner"
- Study sessions
- Focus blocks
- Learning streaks

---

## 🔧 Technical Stack

- **Framework**: Vanilla JavaScript (no dependencies)
- **Styling**: Tailwind CSS (CDN)
- **Storage**: Browser LocalStorage API
- **Audio**: Web Audio API
- **PWA**: Service Worker ready (manifest.json)
- **Fonts**: Google Fonts (Inter, JetBrains Mono)

### File Structure
```
ritual-timer/
├── index.html                 # Landing page
├── rk.html                    # Original core version
├── rk_enhanced.html           # Full-featured version (recommended)
├── manifest.json              # PWA metadata
├── sw.js                      # Service worker
├── README.md                  # This file
├── CHANGELOG.md               # Version history
├── LICENSE                    # MIT License
├── DEPLOYMENT.md              # Deployment guide
└── .github/
    ├── CONTRIBUTING.md        # Contributing guidelines
    └── CODE_OF_CONDUCT.md     # Community guidelines
```

---

## 🚀 Deployment Options

### GitHub Pages (Free)
1. Go to repo Settings → Pages
2. Select "Deploy from a branch"
3. Choose `main` branch
4. Access at: `https://runajmutha.github.io/ritual-timer/`

### Vercel (Free, Recommended)
```bash
vercel --prod
```
Auto-deployed on every push

### Netlify (Free)
- Connect repo
- Auto-deploys on push
- Custom domain support

### Self-Hosted
- Any static file host works
- Just serve the HTML files
- Perfect for Raspberry Pi, NAS, etc.

👉 **See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed instructions**

---

## 📝 Philosophy

This app is built on three core principles from *Atomic Habits*:

### 1. **Identity > Outcomes**
Instead of "I want to write a book," think "I am a writer."
Identity-based habits are more sustainable.

### 2. **Systems > Goals**
Instead of targeting 100 pages written, vote daily for "writer."
Small consistent votes compound over time.

### 3. **Make It Satisfying**
Progress dots, streaks, and badges provide immediate feedback.
Visible progress reinforces the identity.

---

## 🤝 Contributing

Found a bug or have a feature request?
1. Open an issue
2. Create a pull request
3. Share feedback

👉 **See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for details**

---

## 📜 License

MIT License — Feel free to use, modify, and distribute.

---

## 🎓 Inspired By

- **Atomic Habits** by James Clear
- **Tiny Habits** by BJ Fogg
- **The Power of Habit** by Charles Duhigg
- **Deep Work** by Cal Newport

---

## 📱 Quick Links

- **Live App**: [rk_enhanced.html](https://github.com/runajmutha/ritual-timer/blob/main/rk_enhanced.html)
- **Original**: [rk.html](https://github.com/runajmutha/ritual-timer/blob/main/rk.html)
- **Report Bug**: [Create Issue](https://github.com/runajmutha/ritual-timer/issues)
- **Contribute**: [CONTRIBUTING.md](.github/CONTRIBUTING.md)

---

## 💡 Pro Tips

1. **Mobile App** — Install as PWA for best experience
2. **Morning Session** — Cast your first vote right after waking up
3. **Streaks Matter** — Consistency beats duration
4. **Review Weekly** — Check analytics on Sundays
5. **Export Monthly** — Backup your data regularly
6. **Identity First** — Spend time defining *who* you're becoming

---

**Version**: 2.0  
**Last Updated**: June 2026  
**Built with ❤️ for the identity-driven**