# 🏃 MoveMate - Activity Tracker

**A simple, beautiful web app to help students track their daily movement and reach their weekly fitness goal.**

**Live Demo:** https://arnopdebnath460-maker.github.io/movemate/
**Problem:** IAIB 2026 - Build a Browser-Based Activity Tracker

### Who is it for?
For students who sit and study all day, forget to move, and have no idea how active they were in a week. Example: Arjun wants to do 300 mins of activity per week but can't track it.

### Features (F1 - F6)
- **F1 - Add Activity:** Date, Activity Type (Walking, Running, Cycling, Sports, Yoga, Dance, Gym, Other), Minutes, Energy After (1-5) with validation - no future date, minutes must be positive.
- **F2 - Persistent Data:** All data saved in browser localStorage. Data stays even after refresh / reopen. No login needed.
- **F3 - Edit / Delete:** Edit or Delete any entry from History table. Dashboard updates instantly.
- **F4 - Filter & Search:** Search by Activity, Filter by Activity Type, Filter by Date Range (From - To).
- **F5 - Dashboard & Goal:** Weekly Goal (Minutes/Week), Progress Bar, Total Active Minutes (Last 7 Days), Active Days (x / 7), Avg Energy, Bar Chart of Minutes by Activity Type.
- **F6 - Smart Alerts:** 1) Alert if no activity logged for 3+ days. 2) Alert for minutes remaining to reach weekly goal. 3) Tip for top activity of the week.

### Bonus Features
- Energy selector with emojis (1 😩 to 5 🔥)
- Load Sample Data for demo
- Fully Responsive - Works on Mobile + Laptop

### Tech Stack
- HTML, CSS, JavaScript (Single File App)
- localStorage for data storage
- No backend, No database, No login

### Tools Used
- Meta AI - For planning, code generation and debugging
- GitHub Pages - For deployment

### How to Run
1. Open Live Link OR
2. Download `index.html` and open in any browser

### How to Test (For Examiner)
1. Click **Load Sample Data**
2. Set Goal to **300**
3. Add **30 min Cycling** - See Dashboard update
4. Try Edit / Delete / Filter
5. Check Alerts - Goal remaining + No activity alert

### Future Improvements
- Daily reminder notification
- Step counter integration
- Export data as PDF / CSV

**Made by:** Arnop Debnath
