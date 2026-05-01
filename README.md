# 🎬 CinePlex Pro — Full Cinema Website

A production-ready cinema management website like CUE Cinemas — with user booking, admin panel, seat selection, revenue tracking, and full localStorage persistence.

---

## 🚀 Deploy to Vercel (3 Steps)

### Step 1 — Sign Up
Go to **[vercel.com](https://vercel.com)** and create a free account.

### Step 2 — Upload
1. Click **"Add New Project"**
2. Click **"Upload"** tab
3. Drag & drop the `cineplex-pro` folder

### Step 3 — Deploy
Click **Deploy** — your site goes live in ~30 seconds!

**Your URL:** `https://cineplex-pro-xxxx.vercel.app`

---

## 💻 Run Locally (VS Code)
1. Install the **Live Server** extension in VS Code
2. Open `public/index.html`
3. Right-click → **"Open with Live Server"**

Or just double-click `public/index.html` — opens in browser directly.

---

## 🔑 Login Credentials

| Role  | Username | Password  |
|-------|----------|-----------|
| Admin | `Admin`  | `admin123` |

---

## ✨ Features

### User Mode (Public)
- 🎬 Hero banner with auto-slideshow
- 🔍 Quick book bar (filter by movie/genre/language)
- 🎞 Now Showing & Coming Soon sections
- 🔎 Search + filter by genre
- 💺 Interactive seat selection grid
- 🎟 Full ticket booking with customer name & phone
- 💰 Live total calculation
- 📊 Live seat availability bars

### Admin Mode (Password Protected)
- 📊 Dashboard with stats & revenue charts
- 🎬 Add/Edit/Remove movies (with image, status, timing)
- 💺 Seat availability monitoring per movie
- 🎟 All bookings with seat numbers, customer info, phone
- 💰 Revenue breakdown by movie + totals
- 📈 Booking history timeline

### Technical
- ✅ **localStorage persistence** — all data saved in browser
- ✅ No backend, no database, no build step needed
- ✅ Pure HTML + CSS + JavaScript — zero dependencies
- ✅ Responsive — works on mobile & desktop
- ✅ Vercel-ready out of the box

---

## 📁 Project Structure

```
cineplex-pro/
├── public/
│   └── index.html     ← Entire app (3000 lines, single file)
├── vercel.json        ← Vercel routing config
└── README.md          ← You are here
```
