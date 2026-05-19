# Agency Rate Calculator

A local-first rate calculator for agencies to build client proposals based on service base charges plus team-member labor cost (derived from monthly salaries).

## Features

- **Admin** — manage employees (with auto-computed hourly rate from salary), services with base charge + profit margin (% or flat), and creative types.
- **Proposal builder** — pick services, allocate team hours, add creatives (count × hours × assignee), with live cost breakdown.
- **GST 18%** applied automatically at the final stage.
- **Local storage** — all data persists in the browser; no backend required.
- **Print-friendly** proposal output for client sharing.
- **JSON export/import** for backups.

## Run locally

Open `index.html` in any modern browser. That's it.

## Deploy to Netlify

This is a static single-page site — drag-and-drop the folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect this repo and Netlify will auto-detect `index.html` at the root.

## Stack

Pure HTML + CSS + vanilla JavaScript. No build step, no dependencies.
