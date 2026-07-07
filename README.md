<div align="center">

![ZERO TO 50% — LeetCode Sprint Tracker](og.png)

# 🚀 ZERO TO 50% — LeetCode Sprint Tracker

**A live, open-source accountability tracker for solving 1,993 LeetCode problems in 179 days.**

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FBALAVIGNESHWARTG%2Fleetcode-sprint-tracker)
[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](LICENSE)

[**🔗 Live Demo →**](https://leetcodelivetrackerash.vercel.app/)

</div>

---

## 📌 What It Is

A **single-file HTML dashboard** that tracks a 179-day sprint (Jul 6 → Dec 31, 2026) to solve **50% of all LeetCode problems (1,993 out of 3,985)**.

Everything runs in the browser — no backend, no accounts, no build step.

### Features

| Feature | Description |
|---|---|
| 📊 **Cumulative Chart** | Your actual solve count vs. the pace line to 1,993 |
| 🗓️ **179-Day Grid** | Tap any day to log how many problems you solved |
| 🎯 **NeetCode 150 Checklist** | Tick off problems with AGENT-CORE tags for priority topics |
| ⚡ **Pace Buffer Tracker** | See if you're ahead or behind the daily target |
| 📅 **Weekly Rhythm Planner** | 84 problems/week split across weekdays and weekend surges |
| 💾 **Export / Import Progress** | Save your data as JSON and restore it on any device |

All progress is saved in your browser's `localStorage`.

---

## 🔗 Live Demo

👉 **[leetcodelivetrackerash.vercel.app](https://leetcodelivetrackerash.vercel.app/)**

---

## 🍴 Fork & Run Your Own Sprint

1. **Fork** this repository
2. **Deploy** — pick one:
   - **Vercel** (recommended): Click the **"Deploy with Vercel"** button above, or import the fork from [vercel.com/new](https://vercel.com/new)
   - **GitHub Pages**: Go to *Settings → Pages → Source:* `main` branch → Save
   - **Local**: Just open `index.html` in your browser — it works offline too
3. **Start logging** — tap a day cell, enter how many problems you solved, and watch the chart grow

> [!IMPORTANT]
> ### ⚠️ Update These URLs After Forking
>
> The `<head>` of `index.html` contains **three absolute URLs** that point to the original deployment. If you don't update them, the social preview image (LinkedIn, WhatsApp, X) on your fork will break or show the original site's card.
>
> Find and replace these lines:
>
> ```html
> <meta property="og:url"    content="https://leetcodelivetrackerash.vercel.app/">
> <meta property="og:image"  content="https://leetcodelivetrackerash.vercel.app/og.png">
> <meta name="twitter:image" content="https://leetcodelivetrackerash.vercel.app/og.png">
> ```
>
> Change `leetcodelivetrackerash.vercel.app` to **your own domain** (e.g., `your-app-name.vercel.app`).

---

## ⚙️ Tech

| | |
|---|---|
| **Stack** | Single-file HTML — **zero build step** |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) (CDN) |
| **Charts** | [Chart.js](https://www.chartjs.org/) (CDN) |
| **Fonts** | [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts) |
| **Storage** | Browser `localStorage` |
| **Hosting** | Any static host — Vercel, GitHub Pages, Netlify, or just open the file locally |

---

## 🤝 Credits

Built by [**Balavigneshwar T G**](https://github.com/BALAVIGNESHWARTG) as part of a personal coding sprint.

- LeetCode problem set: [leetcode.com](https://leetcode.com/)
- NeetCode 150 roadmap: [neetcode.io](https://neetcode.io/)
- Connect on LinkedIn: [Balavigneshwar T G](https://www.linkedin.com/in/balavigneshwar-t-g/)

---

## ⭐ Support

If this helps your grind, give it a **⭐ star** and fork your own sprint!

<div align="center">
  <sub>Keep coding, keep evolving. ✨</sub>
</div>
