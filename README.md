[README.md](https://github.com/user-attachments/files/25782190/README.md)
# Discipline

A personal chastity and orgasm tracking web app. Built as a single HTML file — no installation, no server, no account required. Runs entirely in your browser.

---

## Features

### Dashboard
- Personalised greeting using your name and time of day
- Today's lock status badge (Locked / Unlocked)
- Quick-log buttons to mark today as locked or unlocked in one tap
- Monthly summary — lock percentage and orgasm count for the current month
- **Lock Stats** — current streak, record streak, toward record %, lifetime days locked
- **Orgasm Stats** — days since last orgasm, record denial, average days between orgasms, total orgasms logged
- Warden quote — a randomly selected motivational quote each visit

### Log
- Log events by type: Locked, Unlocked, Denied, Masturbation, Sex, or Note
- Date picker — log for any date, not just today
- Optional notes for each entry
- Full history with delete

### Pinned
- At-a-glance counters: days since sex, days since masturbation, days since orgasm, current lock streak
- **The Archive** — a full year heatmap showing every day colour-coded by status
  - 🟣 Purple = Locked
  - 🔵 Blue = Unlocked
  - 🔴 Red dot = Orgasm
  - Red ring = Today
  - Tap any cell to log an entry for that date

### Stats
- Locked vs Unlocked donut chart
- This year and this month lock percentages
- Orgasm count for the current month
- Monthly breakdown table

### Settings
- Set your name for personalised greetings
- **Export** your data as a `.json` backup file
- **Import** a backup file to restore your data

---

## Getting Started

1. Download `discipline-tracker.html`
2. Open it in any modern browser
3. Enter your name when prompted
4. Start logging

### iPhone — Add to Home Screen

For the best experience on iPhone, add it to your home screen so it opens fullscreen like a native app:

1. Open the file in **Safari** (via a hosted URL or the Documents app)
2. Tap the **Share** button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add**

The app will appear on your home screen and open fullscreen without browser navigation bars.

> **Tip:** If you're hosting this on GitHub Pages, you can open the GitHub Pages URL directly in Safari and add it from there — the easiest method.

---

## Data & Privacy

All data is stored locally in your browser using `localStorage`. Nothing is sent to any server. Your data is completely private and stays on your device.

**Important:** If you clear your browser data or switch devices, your logs will be lost. Use the **Export** button in Settings regularly to keep a backup.

---

## Hosting on GitHub Pages

1. Upload `discipline-tracker.html` to a GitHub repository
2. Go to **Settings → Pages**
3. Under Branch, select `main` and click **Save**
4. Your app will be live at `https://yourusername.github.io/your-repo-name/discipline-tracker.html`

---

## Tech Stack

- Plain HTML, CSS, and JavaScript — no frameworks, no dependencies
- Google Fonts: Cormorant Garamond, Cinzel
- Data stored in browser `localStorage`
- Single file, fully self-contained

---

## License

Personal use only.
