# EcoCart

A browser-based shopping journal for tracking spending and exploring illustrative environmental impact. Built with vanilla HTML, CSS and JavaScript.
## Live Demo

[![Live Demo](https://img.shields.io/badge/Live%20Demo-EcoCart-2E7D32)](https://pranjalbanthia27-stack.github.io/EcoCart/)

[Explore EcoCart Live](https://pranjalbanthia27-stack.github.io/EcoCart/)

## Run locally
Open `index.html` in a modern browser, or serve the folder with `python -m http.server 8000` and visit `http://localhost:8000`.

## Features
- Purchase CRUD, search, month and category filters
- Monthly budget and six-month spending visualization
- Category impact estimates and practical shopping suggestions
- Separate temporary demo workspace
- CSV export, validated JSON backup and restore
- Local browser storage and light/dark themes

## Deploy
Push the contents of this folder to a GitHub repository. In Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`, and Save. Open the URL GitHub provides.

## Data and limitations
No account or backend is needed. Each browser profile has its own journal; data is not synchronized between devices. Export backups before clearing storage. Currency selection relabels amounts, not exchange-rate conversion. Budget is a recurring monthly limit. CSV exports all purchases in the active workspace. Demo data is temporary. Category factors are invented illustrative values per item, not sourced product lifecycle data; do not use them for carbon accounting or purchasing claims. The application uses rule-based suggestions, not AI or ML.

## Structure
- `index.html` — page structure and purchase form
- `style.css` — responsive styling and themes
- `app.js` — application state, validation, analytics and exports

## Manual checks
Add/edit/delete a purchase; reload; change month and category; set budget; enter and leave demo mode; export CSV; restore JSON; test invalid JSON; check mobile layout and theme.
