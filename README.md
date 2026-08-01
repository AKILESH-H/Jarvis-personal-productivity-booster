# JARVIS — Your Personal Productivity OS

A fully offline, local-first productivity app: tasks, calendar, goals, notes,
analytics, and settings — all running in the browser with zero backend.

## Tech stack

- React 19 + Vite
- Tailwind CSS v4 (design tokens in `src/index.css`)
- React Router
- FullCalendar (month / week / day views, drag & drop, resize)
- Recharts (analytics)
- Lucide icons
- date-fns
- Persistence: `localStorage` only — no server, no accounts, no cloud

## Getting started

```bash
npm install
npm run dev
```

Then open the printed local URL (typically `http://localhost:5173`).

To build a production bundle:

```bash
npm run build
npm run preview   # serve the built output locally
```

## Project structure

```
src/
  components/
    layout/       Sidebar, Topbar, GlobalSearch, AppLayout
    ui/            Button, Card, Modal, Badge, ProgressRing, form fields, etc.
    tasks/         TaskCard, TaskModal, TaskFilters
    calendar/      EventModal, FullCalendar theme
    goals/         GoalCard, GoalModal
    notes/         NoteCard, NoteModal
    dashboard/     GreetingHero, QuickActions
  context/         DataContext (all app data), ToastContext, ConfirmContext
  hooks/           useCollection, useReminders, useClock
  pages/           DashboardPage, TasksPage, CalendarPage, GoalsPage,
                   NotesPage, AnalyticsPage, SettingsPage
  services/        storage.js (localStorage read/write/export/import)
  utils/           dateHelpers, reminders, id
  data/            sampleData.js (first-launch seed data), constants.js
```

## Notes

- All data lives in this browser's `localStorage`. Clearing browser data,
  using a different browser, or a different device will not carry your data
  over — use **Settings -> Export data** to download a JSON backup, and
  **Import data** to restore it.
- Reminders use the Browser Notification API. If permission is denied or
  unsupported, JARVIS falls back to in-app toast alerts automatically.
- Sample data is seeded once on first launch (per collection). To reset,
  use **Settings -> Clear local data**.
