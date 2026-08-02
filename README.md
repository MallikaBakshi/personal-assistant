# Task Manager

A lightweight, privacy-first task management app for personal productivity.

## Features

- ✅ Tasks with priority levels
- 📱 Mobile-first responsive design
- 💾 Local browser storage (no account needed)
- 📤 Export/import tasks as JSON
- 🔍 Search and filter tasks
- 📊 Task statistics dashboard

## Tech Stack

- **HTML** — semantic markup
- **CSS** — mobile-first, responsive
- **Vanilla JavaScript** — zero dependencies, no frameworks

## Getting Started

1. Open `task-manager/index.html` in your browser
2. Start adding tasks
3. Tasks auto-save to browser storage

### Development

See [task-manager/.claude/CLAUDE.local.md](task-manager/.claude/CLAUDE.local.md) for local dev setup and architecture details.

## Architecture

```
task-manager/
├── index.html          # App shell
├── style.css           # Styling
├── app.js              # Main app logic
├── src/
│   ├── models/         # Data models & validation
│   ├── storage/        # Persistence layer
│   ├── ui/             # UI components
│   ├── sync/           # Future: cloud sync
│   └── utils/          # Helpers
└── tests/              # Unit tests
```

## Data Export & Backup

- Click "Export Data" to download tasks as JSON
- Click "Import Data" to restore from a backup
- Exports are stored in `/data` for reference

## Future Roadmap

- ☁️ Cloud sync (Firebase/Supabase)
- 👥 Task sharing
- 📅 Calendar integration
- 🔔 Reminders
