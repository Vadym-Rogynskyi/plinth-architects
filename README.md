# Plinth Architects

A small practice that draws your house while you describe it. Move the sliders, turn the model, see the cost.

**Live site:** https://vadym-rogynskyi.github.io/plinth-architects/

![Screenshot of Plinth Architects](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Live isometric house drawn from your brief
- Roof, slope, windows, courtyard and season controls
- Sun study that casts real shadows by hour
- Area, cost and glazing figures
- Drawing export and an index of built work

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
