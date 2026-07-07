# Pearla — HTML

Static recipe site for authentic West African cooking. Built with plain HTML, CSS, and JavaScript — no build tools, no dependencies.

---

## Tech Stack

- **HTML5** — semantic markup
- **CSS3** — custom properties, grid, flexbox, keyframe animations
- **Vanilla JS** — filter tabs, mobile nav toggle
- **Google Fonts** — Playfair Display + Lato via CDN

---

## Setup

```bash
git clone https://github.com/Fajendagba/Pearla---html
cd "pearla - html"
```

Open `index.html` directly in a browser, or serve via Laragon at `http://localhost/pearla - html`.

No install step. No build step.

---

## Structure

```
pearla - html/
├── index.html
├── about.html
├── recipes.html
├── recipe-jollof-rice.html
├── recipe-egusi-soup.html
├── recipe-suya.html
├── recipe-pounded-yam.html
├── recipe-akara.html
├── recipe-dodo.html
├── css/
│   └── style.css
└── js/
    └── main.js
```

---

## Pages

| File | Route |
|------|-------|
| `index.html` | Home — hero, featured recipes, filter tabs |
| `recipes.html` | All recipes with category filter |
| `about.html` | Story, regions, values |
| `recipe-*.html` | Individual recipe with ingredients + steps |
