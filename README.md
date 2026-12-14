<div align="center">

# ✦ Dua Memon — Portfolio

**A personal developer portfolio** built with pure HTML, CSS & Vanilla JavaScript.
Custom 3D avatar · Animated particle canvas · Glassmorphism UI — no frameworks.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)

![Status](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)
![Responsive](https://img.shields.io/badge/responsive-yes-blue?style=flat-square)
![Dependencies](https://img.shields.io/badge/dependencies-Three.js%20only-orange?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

<br/>

> *"Building full-stack products on the MERN stack — with Python and machine learning wherever a project needs intelligence, not just logic."*

</div>

---

## 🌟 Overview

This is my personal developer portfolio — a hand-coded single-page site showcasing my skills, experience, projects, certifications and contact details. I'm a 3rd-year Software Engineering student at **NED University of Engineering & Technology**, Karachi, and a MERN-stack full-stack developer with a growing focus on AI/ML. I recently completed a **Backend AI Engineering internship at FlyRank AI**.

No CSS framework or JS library is used — the only external script is Three.js (loaded from a CDN) for the 3D avatar. Everything else, from the custom cursor to the particle canvas, is written from scratch.

---

## 🎬 Features

| Feature | Details |
|---|---|
| 🖱️ **Custom Cursor** | Pink dot + lagging ring that expands over all interactive elements |
| 🎆 **Particle Canvas** | 120 coloured floating particles + 7 rotating geometric shapes (triangles, squares, hexagons) on `<canvas>` |
| 👩‍💻 **3D Character (Three.js r128)** | Toon-shaded 3D avatar with hair, suit, laptop and orbiting stars; reacts to mouse movement |
| 💬 **Floating Hero Chips** | React.js, Node.js, MongoDB and Machine Learning chips plus an "Open to internships" status badge |
| ⌨️ **Typewriter Role** | Cycles through *MERN Stack Developer · AI & Machine Learning Enthusiast · Full-Stack Problem Solver* |
| 🪪 **3D Tilt ID Card** | Interactive identity card using CSS `perspective` + `rotateX/Y` on mouse move |
| 📊 **Animated Skill Bars** | 13 progress bars animate to their percentages on scroll via `IntersectionObserver` |
| 🎴 **Scroll Reveal** | Skill cards, timeline items, project cards, tools, certifications, achievements and contact links fade/slide in |
| 🌈 **Gradient Design System** | Pink → Purple → Teal gradients across text, buttons, bars, borders and glows |
| 🌐 **Background Layers** | Radial blob gradients + 80px CSS grid overlay + animated canvas particles |
| 📱 **Responsive** | Collapses cleanly on mobile — nav links hidden, hero stacks, 3D canvas hidden |

---

## 🗂️ File Structure

The whole site lives in a single self-contained file (HTML, CSS and JS inline):

```
portfolio/
├── index.html      ← Structure, styles (<style>) and scripts (<script>) in one file
└── README.md       ← This file
```

---

## 🎨 Design System

**Fonts** — [Syne](https://fonts.google.com/specimen/Syne) (headings · 700, 800) · [DM Sans](https://fonts.google.com/specimen/DM+Sans) (body · 300, 400, 500) · [Raleway](https://fonts.google.com/specimen/Raleway) (light labels · 200, 300)

**Colour Palette**

```css
--pk:  #ff6b9d   /* Pink — primary accent         */
--pu:  #c77dff   /* Purple — secondary accent      */
--te:  #72efdd   /* Teal — highlight               */
--go:  #f8c537   /* Gold — roles & certifications  */
--dk:  #07060f   /* Deep black background          */
--dk2: #0d0b1e   /* Slightly lighter sections      */
--cd:  #130f2a   /* Card surface                   */
--tx:  #e8e0ff   /* Primary text                   */
--mt:  #7b6fa0   /* Muted / secondary text         */
```

---

## 📐 Page Sections

```
┌──────────────────────────────────────────────────┐
│  NAV             Fixed glassmorphism bar + Hire Me │
│  HERO            3D avatar · Typewriter · CTAs     │
│  ABOUT           Bio · 3D tilt ID card · Stats     │
│  SKILLS          13 animated progress bars         │
│  EXPERIENCE      Timeline — FlyRank AI · NED · Google │
│  PROJECTS        5 featured projects               │
│  TOOLS           14 tool pills                     │
│  CERTIFICATIONS  Google AI Essentials · FlyRank AI │
│  ACHIEVEMENTS    6 key wins                        │
│  CONTACT         Phone · Email · LinkedIn · GitHub │
│  FOOTER          Logo · Location · Year            │
└──────────────────────────────────────────────────┘
```

---

## 📊 Skills

| Skill | Level | Skill | Level |
|---|---|---|---|
| Python | 90% | Node.js / Express.js | 78% |
| React.js | 88% | Oracle Database (SQL) | 75% |
| JavaScript | 82% | Matplotlib / Pandas | 74% |
| HTML5 / CSS3 | 80% | PostgreSQL | 74% |
| TypeScript | 76% | LLM Integration (Mistral API) | 72% |
| FastAPI | 72% | MongoDB | 70% |
| Machine Learning | 68% | | |

---

## 💼 Experience & Education

- **Backend AI Engineer Intern — FlyRank AI** *(Jul 2026 – Sep 2026 · Remote)*
  Built the Widget Platform (CRUD, CORS, rate limiting, spam detection) and contributed to back-end development and AI feature integration.
- **BE Software Engineering, 3rd Year — NED University of Engineering & Technology** *(2024 – Present)*
  Coursework spanning algorithms, databases, software architecture and systems design.
- **Software Developer (Coursework & Independent)** *(2024 – Now)*
  Data-driven apps on the MERN stack with Python and Oracle DB; built CyberSentrix and co-developed CampusCert.
- **AI Essentials Certified Learner — Google** *(2024)*
  ML fundamentals, generative AI tools, prompt engineering and responsible AI practices.

---

## 🛠️ Projects Showcased

### ⚙️ NEXORA — Intelligent Automation Suite
Windows desktop automation and file-management platform: organize files, bulk-rename, run rules on new files with a live folder monitor, schedule tasks and create verified backups. Previews before every change, no overwriting or deleting, and an undo journal for moves and renames. An optional **Groq** AI assistant turns plain language into rules that you review before saving. Runs fully offline with 150+ automated tests.

<img src="https://raw.githubusercontent.com/dua536/Nexora/main/docs/screenshots/nexora-dashboard.png" alt="NEXORA dashboard" width="100%">

- **Stack:** Python · PySide6 · SQLAlchemy · SQLite · watchdog · APScheduler
- **Link:** [github.com/dua536/Nexora](https://github.com/dua536/Nexora)

### 🛒 CartZen
Full-stack smart grocery management web app with real-time item browsing and cart management. RESTful APIs built with **Express.js**, persistent storage in **Oracle Database**.
- **Stack:** Node.js · Express.js · Oracle DB · HTML/CSS
- **Link:** [github.com/dua536/CARTZEN](https://github.com/dua536/CARTZEN)

### 🧩 Widget Platform
Embeddable widget platform with CRUD, CORS, rate limiting and spam detection, built during the FlyRank AI internship.
- **Stack:** TypeScript · React · Next.js · Node.js
- **Link:** [github.com/dua536/WIDGET-PLATFORM](https://github.com/dua536/WIDGET-PLATFORM)

### 🛡️ CyberSentrix — Intrusion Detection
Full-stack AI security platform: a **RandomForest** model trained on **NSL-KDD** detects malicious network traffic, a static analyser flags dangerous uploads, and an admin console spots compromised accounts. Includes a 114-request attack-test kit.
- **Stack:** Python · FastAPI · React · scikit-learn
- **Link:** [github.com/dua536/AI-BASED-INTRUSION-SYSTEM](https://github.com/dua536/AI-BASED-INTRUSION-SYSTEM)

### 🎓 CampusCert
Secure online examination platform built with a team of five: admin, examiner and student portals, AI exam-paper generation, automatic grading and live integrity monitoring.
- **Stack:** React · FastAPI · PostgreSQL · Groq LLM
- **Link:** [github.com/dua536/CAMPUS-CERT](https://github.com/dua536/CAMPUS-CERT)

---

## 🧰 Tools

Git & GitHub · VS Code · Figma · Postman · Docker · FastAPI · PostgreSQL · SonarQube · SQL · Oracle DB · MongoDB · React.js · TypeScript · HTML / CSS

---

## 🏅 Certifications

- **Google AI Essentials** — Professional Certificate · Google · 2024 · Verified ✓
- **Backend AI Engineer Internship** — Certificate · FlyRank AI · Jul – Sep 2026

---

## 📱 Responsive Breakpoints

| Breakpoint | Changes |
|---|---|
| `> 960px` | Full layout — side-by-side hero, nav links visible, 3D canvas shown |
| `≤ 960px` | Nav links hidden, hero stacks vertically, 3D canvas hidden, single-column grids, stacked footer |

---

## 🚀 Run Locally

Open `index.html` directly in a browser, or serve it locally:

```bash
python -m http.server 8000
```

Then visit **http://localhost:8000**.

> Three.js (r128) and Google Fonts are loaded from CDNs — an internet connection is required for the 3D avatar and fonts to load.

---

## 🌐 Browser Support

| Browser | Support |
|---|---|
| Chrome / Edge 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Internet Explorer | ❌ Not supported |

---

## 📄 License

MIT — free for personal use and inspiration.

---

<div align="center">

**Made with 💜 in Karachi, Pakistan · Dua Memon · NED University · 2026**

</div>
