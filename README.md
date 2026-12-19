# FindIt Campus — Campus Lost & Found Board

> **Lost it. Left it. Let’s find it.**  
> A student-run campus lost & found directory designed to help students spot missing bottles, ID cards, calculators, notebooks, keys, electronics, bags, and wallets in seconds—and claim them from fellow students or the Central Campus Desk.

---

## Live Demo

- **Netlify Live Link:** [https://agent-6b26378d12036fdf1--frabjous-beignet-651418.netlify.app/#home](https://agent-6b26378d12036fdf1--frabjous-beignet-651418.netlify.app/#home)
- **GitHub Repository:** [teamevolver0-oss/Find-Campus-Lost-Found-Board](https://github.com/teamevolver0-oss/Find-Campus-Lost-Found-Board)

---

## Features

- **Interactive Hero & Orbiting Collage (`#home`)**
  - Draggable orbiting item cards around the hero spotlight with **Pause / Resume motion** controls and `prefers-reduced-motion` support.
  - Instant search bar with live dropdown results, status scope filtering (`All`, `Found`, `Lost`), keyboard arrow navigation, quick-search chips, and `/` shortcut support.
  - Live board counters for **Items waiting**, **Items returned**, and **Active lost reports**.
  - 3D tilted **Recently Found** coverflow carousel (with buttons and touch-swipe navigation) and a **Still Looking** grid for active lost reports.
- **Browse, Search & Filter (`#browse`)**
  - Filter across 8 item categories (`Bottles`, `ID Cards`, `Calculators`, `Notebooks`, `Keys`, `Electronics`, `Bags`, `Wallets`), status (`Found`, `Pending`, `Claimed`, `Lost`), and sorting (`Newest first`, `Oldest first`, `A to Z`).
  - Removable active filter pills and a dedicated mobile **Filter & Sort** bottom sheet.
- **Item Details View (`#item/<id>`)**
  - Poster-style item card, campus location, date reported, pickup/handover instructions, finder/reporter info, bookmark/save toggle, one-click link copy, and **Similar or nearby items**.
- **30-Second Report Flow (`#report`)**
  - Toggle between **I found something** and **I lost something** with client-side validation.
  - Automatic category poster assignment with live preview—no photo upload required.
- **Claim Verification & Contact Finder Modals**
  - **Claim Item** modal with ownership verification fields (Name, Student ID/Roll Number, Contact, Proof detail) and animated `#LF-XXXX` claim reference confirmation.
  - **Contact Finder** modal with direct **Call**, **WhatsApp**, **Email**, and **Copy contact** actions.
  - Accessible dialog focus trapping and `Escape` key dismissal.
- **Profile & My Claims (`#profile`)**
  - Track submitted claims across `Pending`, `Verified`, and `Collected` states, mark verified items as collected, or withdraw pending claims.
- **How to Claim (`#claim-contact`) & Help FAQ (`#help`)**
  - 4-step pickup workflow, Central Campus Desk details (`Admin Block, Room 102`, Mon–Sat, 9:00 AM–5:00 PM), Campus Safety Tips, and a live-searchable FAQ accordion.

---

## Tech Stack

- **HTML5** (Single-file SPA architecture)
- **Tailwind CSS** via CDN (`@tailwindcss/forms`, `@tailwindcss/container-queries`) with custom dark editorial design tokens (`#110C15` surface, `#CA93FF` primary accent)
- **Typography:** Google Fonts (`Instrument Serif` & `Inter`)
- **JavaScript:** Vanilla ES6+ with hash-based routing (`#home`, `#browse`, `#report`, `#claim-contact`, `#help`, `#profile`, `#item/<id>`) and in-memory state

---

## Project Structure

```text
Find-Campus-Lost-Found-Board/
├── index.html   # Complete FindIt Campus web application
└── README.md    # Project documentation
```

---

## Running Locally

No build step or package installation is required:

1. Clone this repository:
   ```bash
   git clone https://github.com/teamevolver0-oss/Find-Campus-Lost-Found-Board.git
   ```
2. Open `index.html` directly in any modern web browser, or serve the folder locally:
   ```bash
   python -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

---

## Deploying to Netlify

1. Log in to [Netlify](https://www.netlify.com/) and choose **Add new site → Import an existing project**.
2. Connect the GitHub repository `teamevolver0-oss/Find-Campus-Lost-Found-Board`.
3. Leave **Build command** blank and set **Publish directory** to `.` (the repository root).
4. Deploy and copy your live `.netlify.app` URL.

---

## Notes

- All initial listings (`18` campus sample items) and sample claims live in in-memory JavaScript state inside `index.html`, so newly posted reports or claims persist for the current session and reset on page refresh.
- No prices or fees are shown anywhere—built strictly as a free student-run campus lost & found directory.
