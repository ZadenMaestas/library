# This project is now archived due to being out of date compared to my [BookNook Project](https://booknook.zaden.dev/)
# Library

A clean, responsive bookstore landing page built with plain HTML, CSS, and JavaScript — no frameworks, no build tools, just the fundamentals.

## What it is

Library is a front-end landing page for an online bookstore. It showcases a curated selection of books across two sections (Featured and Latest), highlights the platform's selling points, and is designed to feel polished without being complicated.

The purple-accented design keeps things modern, and the layout holds up well on both desktop and mobile.

## Features

- **Responsive navigation** — collapses into a full-screen hamburger menu on small screens
- **Hero section** — welcoming header with an SVG illustration and a call-to-action
- **Highlights section** — three selling points (fast access, 10,000+ books, affordable prices) with animated wave dividers
- **Featured Books** — hand-picked titles like *Atomic Habits*, *Deep Work*, *Can't Hurt Me*, and *Crack the Coding Interview*, each with star ratings and sale pricing
- **Latest Books** — eight more titles including *Rich Dad Poor Dad*, *Mastery*, and *The 5 Second Rule*
- **Footer** — links and copyright

## Tech

| Layer | Choice |
|-------|--------|
| Markup | HTML5 |
| Styles | CSS3 (custom, no framework) |
| Scripts | Vanilla JavaScript |
| Icons | Font Awesome |
| Font | Roboto (Google Fonts) |

## Running it

No install needed. Just open `index.html` in a browser:

```bash
open index.html
```

Or serve it locally with any static file server:

```bash
npx serve .
# or
python3 -m http.server
```

## Structure

```
library/
├── index.html       # All markup
├── styles.css       # All styles, including responsive breakpoints
├── script.js        # Mobile menu open/close
└── assets/          # Book covers, SVG illustrations, wave divider
```

## Responsive breakpoints

- `768px` — books shift to a 2-column grid, headings scale down
- `550px` — desktop nav hides, hamburger menu appears, highlights stack vertically

---

Built by Zaden Maestas · 2026
