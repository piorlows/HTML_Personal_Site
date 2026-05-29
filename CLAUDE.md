# CLAUDE.md — HTML_Personal_Site

## Project Overview

A minimal static personal website for Piotr Orlowski, created as an HTML learning exercise. There is no build step, no framework, and no dependencies — the site is two plain HTML files.

## Tech Stack

- Plain HTML5 (no CSS framework, no JavaScript, no build tools)
- No backend, no package manager, no CI

## Repository Structure

```
HTML_Personal_Site/
├── README.md        # One-line description
├── index.html       # Main landing page
└── hobbies.html     # Hobbies page
```

## Pages

### index.html
Personal landing page containing:
- Passport-size photo placeholder (references `ORLOWSKI Piotr passport photo size.jpg` — **file not committed to the repo**)
- Personal introduction (title/role placeholders still present)
- Books and Teaching section with 4 listed books
- Skills table with star/emoji ratings (iOS dev, Web dev, Photography, Painting)
- Navigation link to `hobbies.html`

### hobbies.html
A short unordered list of hobbies: Computer science, Skiing, Outdoors.

## Development

No build or install step. Open any `.html` file directly in a browser:

```bash
# Quick local server (Python)
python3 -m http.server 8080
# Then visit http://localhost:8080
```

## Conventions

- File names use kebab-case (`hobbies.html`, not `MyHobbies.html`)
- Standard HTML5 boilerplate (`<!DOCTYPE html>`, `lang="en"`, `charset="UTF-8"`)
- Indentation: 2-space or 4-space (files currently mixed; prefer 4-space for new content)
- No external CSS or JS files at the moment; add a `style.css` and `main.js` in a `static/` folder if the project grows

## Known Issues

- `index.html` is missing a closing `</body>` tag before `</html>`; content falls outside the `<body>` element
- The referenced passport photo (`ORLOWSKI Piotr passport photo size.jpg`) is not in the repository — the `<img>` tag will render a broken image
- Several placeholder texts remain: "my title and role", "I am such and such"
- Improper nested list structure in `index.html` (nested `<ul>` inside `<li>` without correct parent `<ul>`)

## What Does Not Exist Yet

- Stylesheet (CSS)
- Any JavaScript
- Responsive / mobile-friendly layout
- Navigation menu
- CI/CD or deployment pipeline
- Missing image asset committed to the repo
