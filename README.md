# Clarity — Academic Productivity Dashboard

A student academic management web app designed and built by **Vinayak Gavimath**.

🔗 **Live site:** [vinayakgavimath.github.io/clarity](https://vinayakgavimath.github.io/clarity)  
🎨 **Portfolio:** [vinayakgavimath.github.io/vinayak-g](https://vinayakgavimath.github.io/vinayak-g)

---

## What is Clarity?

Clarity is a centralized academic dashboard that helps students track assignments, attendance, and progress in one place — instead of juggling LMS portals, WhatsApp groups, and calendars separately.

---

## Screens

| Screen | File | Description |
|--------|------|-------------|
| Dashboard | `index.html` | Overview with stat cards and upcoming assignments |
| Assignments | `assignments.html` | Full list with filters and search |
| Assignment Detail | `assignment-detail.html` | Individual assignment view with progress tracking |
| Create Assignment | `create-assignment.html` | Form to add a new assignment |
| Empty State | `empty-state.html` | First-time user state with CTA |
| Progress | `progress.html` | Completion stats and activity feed |
| Attendance | `attendance.html` | Calendar view and subject breakdown |
| Settings | `settings.html` | Profile, preferences, notifications |

---

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- No frameworks, no backend
- Data stored in `localStorage`

---

## How to Run Locally

1. Clone this repo
```bash
git clone https://github.com/vinayakgavimath/clarity.git
cd clarity
```

2. Open `index.html` in your browser — that's it. No install needed.

---

## How to Deploy on GitHub Pages

1. Push all files to your GitHub repo
2. Go to **Settings → Pages**
3. Set source to **main branch / root folder**
4. Click Save — your site is live in 60 seconds

---

## Project Structure

```
clarity/
├── index.html              ← Dashboard (entry point)
├── assignments.html
├── assignment-detail.html
├── create-assignment.html
├── empty-state.html
├── progress.html
├── attendance.html
├── settings.html
├── js/
│   └── app.js              ← Shared logic and localStorage data layer
├── css/
│   └── style.css           ← Shared styles (optional)
└── README.md
```

---

## Design

This project started as a UX case study — full process including user research, wireframes, and high-fidelity UI design in Figma — before being built as a live product.

View the full case study on my portfolio.

---

*Designed and built by Vinayak Gavimath — UX Design Intern*
