# Command Center

A single-file dashboard for the work week: tasks, Outlook email and calendar imports, follow-ups, dashboards, and a printable brief. Everything runs in the browser — no server, no account, no network calls.

**Live app:** https://coleslaw510.github.io/cc-aoewr1r5/

## What it does

- **Quick capture** — type `Send voucher copies to Priya friday !high` or `f: Sam - invoice packet by 12/4` and press Enter. `f:` makes a follow-up, `m:` a meeting.
- **Outlook drag-and-drop** — drag `.msg`/`.eml` files or an exported `.ics` calendar anywhere on the page. Emails become tasks or follow-ups; calendar events become real meetings on the week grid. CSV/TSV exports are auto-detected as tasks or calendar.
- **Clickable KPIs** — Overdue, Due today, This week, Meetings today, Chasing, Dashboards each filter the workspace.
- **Week calendar** — drag meetings to reschedule (15-minute snap, undo toast), drag tasks onto a day to set the due date, click any block to edit. Day mode gives a clean agenda.
- **In Progress** — compact rows with age and status, filter chips (overdue / due soon / stale / closed), inline expansion with the email recap and next action. Drop a task here to start tracking it.
- **Two jobs in one file** — turn on **Separate workspaces** in Settings and a switcher appears in the top bar. Each workspace has its own tasks, meetings, follow-ups, dashboards and role; your name stays the same. Press `W` to switch.
- **Dashboards** — freshness tracking with cadence-aware health and "needs refresh" filter.
- **Printable brief** — one page, Letter: week at a glance, top priorities, chasing, dashboards, carry-over, next week heads-up and ruled notes. Print this week, next week, or today only.
- **Download** — exports the whole app as one HTML file, with or without your data, for a work computer or a backup. There is also a zipped copy in [`desktop/command-center.zip`](desktop/command-center.zip).

## Two jobs, one file

Settings → **Separate workspaces** is off by default. Turn it on and a workspace pill appears next to the title. Add a second workspace (for example "City job" and "Bank job"), give each its own role, and switch with the pill or `W`. Everything else — theme, hours, name — stays shared, and the printed brief uses the active workspace's role.

Workspaces are stored in the same file and the same browser data, so **Download → App + my data** carries all of them.

## Saving and privacy

Data lives in this browser's `localStorage` and never leaves the device. Use **Download → App + my data** to carry it to another computer, or **Data backup (.json)** for a snapshot. **Save as HTML** writes a copy with the data baked in.

On Edge/Chrome you can also link a data file once (`Save`), after which every save writes straight to that file.

## Install as an app

- **iPhone/iPad:** open in Safari → Share → Add to Home Screen.
- **Desktop:** open the page in Edge or Chrome → Install app (or the install icon in the address bar).

## Keyboard

`/` search · `N` new task · `M` meeting · `F` follow-up · `P` print · `D` download · `T` theme · `W` workspace · `Ctrl/Cmd+Z` undo · `?` shortcuts

## Files

`index.html` is the entire app. `manifest.webmanifest`, `sw.js` and the icons make it installable and offline-capable.
