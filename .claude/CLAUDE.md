 # CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Spendly is a Flask-based personal expense tracker web app. It uses server-rendered Jinja2 templates with vanilla CSS/JS — no frontend framework or bundler. The database layer uses SQLite (scaffolded in `database/db.py`, not yet implemented).

## Commands

```bash
# Setup
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt

# Run dev server (port 5001)
python3 app.py

# Run tests
pytest
pytest path/to/test_file.py::test_name   # single test
```

## Architecture

- **`app.py`** — Single-file Flask app. All routes live here. Entry point via `python3 app.py` (debug mode, port 5001).
- **`database/db.py`** — Database module (SQLite). Expected to expose `get_db()`, `init_db()`, and `seed_db()`.
- **`templates/`** — Jinja2 templates. `base.html` is the shared layout (navbar, footer) that other pages extend via `{% block content %}`.
- **`static/css/`** — `style.css` has global styles and component classes (navbar, auth forms, buttons, features section, footer). `landing.css` has landing-page-specific styles (hero, dashboard mock, video modal). Both use CSS custom properties defined in `:root` in `style.css`.
- **`static/js/main.js`** — Client-side JavaScript (currently a placeholder).

## Style Conventions

- CSS uses a design-token system via custom properties (`--ink`, `--paper`, `--accent`, `--font-display`, `--font-body`, etc.) defined in `style.css :root`. Use these variables rather than hardcoding colors or fonts.
- Typography: DM Serif Display for headings, DM Sans for body text.
- Templates use Flask's `url_for()` for all internal links and static asset references.
