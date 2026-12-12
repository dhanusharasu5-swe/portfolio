README.MD
# Developer Portfolio

A sleek, responsive, mobile-first developer portfolio built with semantic HTML5, modern CSS (Flexbox, CSS Grid, and CSS Custom Properties), and vanilla ES6+ JavaScript. Designed as a zero-dependency, single-file static site for effortless deployment on **Vercel**, **Netlify**, or **GitHub Pages**.

---

## Features

- **Semantic HTML5 Architecture**: Built with `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, and `<footer>` landmarks, skip-to-content navigation, and full ARIA accessibility support.
- **Mobile-First Responsive Design**: Adaptive Flexbox and CSS Grid layouts that scale smoothly from mobile viewports (`360px+`) to widescreen displays.
- **Persistent Dark / Light Theme**: Respects `prefers-color-scheme` on initial visit and persists manual theme toggles via `localStorage`.
- **Smooth Scrolling & Scroll-Spy Navigation**: Automatically highlights the active navigation link as you scroll through sections, paired with a responsive mobile hamburger drawer.
- **Interactive Project Showcase**:
  - Category filtering (`All`, `Full-Stack`, `Frontend`, `Systems / API`).
  - Detailed case-study modal popups with architecture breakdowns, tech stack tags, key metrics, and live/source links.
- **Interactive Resume Modal**: Built-in credential viewer with one-click print/PDF export and plain-text resume download.
- **Contact & Quick Actions**: One-click email copy with toast notifications and a client-side validated contact form.

---

## Tech Stack

- **Markup**: HTML5 (Semantic & Accessible)
- **Styling**: CSS3 (Custom Properties, CSS Grid, Flexbox, Responsive Media Queries)
- **Scripting**: Vanilla JavaScript (ES6+ — IntersectionObserver, LocalStorage, Event Delegation)
- **Hosting**: Vercel, Netlify, or GitHub Pages

---

## Project Structure

```text
developer-portfolio/
├── index.html      # Complete markup, styles, and interactive scripts
└── README.md       # Project documentation and deployment guide