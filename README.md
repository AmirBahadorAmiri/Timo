<p align="center">
  📄 Read in Persian: <a href="README.fa.md"><b>فارسی</b></a>
</p>

<p align="center">
  <img src="icons/icon400.png" width="400" title="Timo Logo">
</p>

# Timo (تیمو) ⏱
### A Chrome extension for tasks, Pomodoro and the Persian calendar

**Timo** is a self-contained Chrome extension that turns the new tab page into an `Application → Task` dashboard with a Pomodoro timer and a full Persian calendar. Everything runs locally in your browser — no PHP, no database server, no internet connection needed.

---

## 🆕 What's New in v2.0 — Folderless tasks and Pomotroid

This release simplifies the dashboard and brings the timer back alongside the calendar:

*   **Folders removed:** tasks belong directly to an application; existing local data is migrated once, and older backups still import.
*   **Pomotroid is back:** Work/Break timer with a progress ring, start/pause/reset/skip controls, sound and notifications; the minutes are saved in `localStorage`.
*   **New tab page:** Manifest V3 `chrome_url_overrides` opens Timo on every new tab — no build step and no server.
*   **Persian calendar:** Solar Hijri month view with holidays, religious occasions and clickable day details.
*   **Two task states:** `doing` is gone; `✓` toggles done and a done title is struck through.
*   **Layout:** tasks and the timer share the board; the clock and calendar stay in the tools column.

---

## 🌟 Key Features

### 🗂 Task management
*   `Application → Task` hierarchy; deleting an application removes its tasks.
*   Circular application rail with an optional logo and a gradient first-letter fallback.
*   One shared dialog for creating and editing tasks: title, description, priority and status.

### ✅ Task workflow
*   Statuses `todo` / `done` (not done / done), priorities `low` / `medium` / `high`.
*   Sort menu with newest, oldest, priority, status and alphabetical order; the choice is remembered.
*   Right-click or the `⋯` button opens edit, status and delete actions; `✓` toggles done.
*   **Done tasks:** the title gets a strike-through, so finished work is easy to scan.

### ⏱ Pomotroid timer
*   Work (30 min) and Break (10 min) modes with a progress ring and a countdown in the tab title.
*   Start, pause, reset and skip controls; a chime and a notification mark the end of each session.
*   **Local settings:** work and break minutes are editable in the card and saved in `localStorage`.

### 📅 Persian calendar
*   Solar Hijri month view with Persian numerals, Saturday-first weeks and month navigation.
*   **Details on click:** pick any day to see its full Solar, Gregorian and Lunar dates and the occasions listed underneath the grid.
*   Official holidays (Nowruz, Republic Day, Imam Khomeini's passing, Victory of the Revolution, Eid al-Fitr, Eid al-Adha, Eid al-Ghadir, Ashura, Fridays) and national/religious occasions are marked with coloured dots.

### 🎨 Interface
*   Bilingual FA/EN with full RTL support and bundled Vazirmatn font.
*   Light / dark theme with animated colour tokens.
*   Full browser page as the new tab, with no popup size limit.

### 💾 Data & backup
*   JSON export and import with **merge** and **replace** modes; older v1 backups are flattened into their application.
*   Logos are stored as data URLs inside the same local workspace, so backups keep them too.

---

## 🛠 Technologies Used

Timo is built with plain web technologies and needs no toolchain:

*   **Language:** Vanilla JavaScript, no build step.
*   **Architecture:** Chrome Extension Manifest V3 with a new-tab override and a local API adapter.
*   **Storage:** `localStorage` (`timo.data.v1`) for applications, tasks and logos; timer minutes live in `timo_work` / `timo_break`.
*   **Date math:** Borkowski Solar Hijri conversion plus `Intl` Islamic (Umm al-Qura) for Lunar dates.
*   **Timer:** Pomotroid in vanilla JS with an SVG ring, Web Audio chime and browser notifications.
*   **UI:** HTML, native `<dialog>` modals, custom right-click menu, CSS custom properties.
*   **Design:** Hand-written CSS with `@property` colour tokens and a bundled Vazirmatn font.

---

## 🚀 Installation & Run Guide

1. Clone the repository:
```bash
git clone https://github.com/AmirBahadorAmiri/Timo.git
```
2. Open **chrome://extensions** in Chrome.
3. Turn on **Developer mode** using the switch in the top-right corner.
4. Click **Load unpacked** and select the `Timo` folder (the one that contains `manifest.json`).
5. Open a new tab (`Ctrl+T` / `⌘T`) — Timo loads automatically as the page.

No XAMPP, PHP, MySQL or `npm install` step is required.

---

## 🧭 How to Use

1. Click **+** in the application rail to create an application; you can attach a logo in the same dialog.
2. Select the application and click **+ New task** to add tasks to it — no folders needed.
3. Use `⋯`, right-click or `✓` on a row to edit, change status or delete; `⇅` changes the sort order.
4. In Pomotroid, set the Work and Break minutes, then use **Start / Pause / Reset / Skip**; the ring counts down and a chime sounds at the end.
5. In the calendar, use `‹` / `›` to move between months and **Today** to jump back; click a day to read its dates and occasions below the grid.
6. Use **💾** in the header to export a JSON backup or import one back, choosing merge or replace.
7. `🌙` switches theme and `FA/EN` switches language; every new tab opens this same dashboard.

---

## 👨‍💻 Developer

Developed by **Amir Bahador Amiri**

> [!TIP]
> A day cell with a red dot is an official holiday — click any day to see its Solar, Gregorian and Lunar dates and its occasions underneath the calendar.
