# CLAUDE.md: CrimeDesk Scanner UI

A single page (`index.html`) that triggers the CrimeDesk scraper in the separate `holygrail` repo. Live at https://kristiansilvaabc.github.io/crimedesk-scanner-ui/

## Working rules
- Before building a new feature, ask clarifying questions and confirm the design. Do not write code until I agree.
- Don't apologise for previously rushing ahead.
- Be brief and use plain language.
- Work on a feature branch. I test it, then merge to `main` by pull request.
- Keep UI changes here. Backend cleanup in `holygrail` is a separate conversation.
- For temporary outages, default the court off with a status label rather than removing it.
- I use it from my phone, so keep it mobile-friendly.

## How it works
- Plain HTML, CSS and JavaScript in one file.
- Calls the GitHub Actions API using `REPO = 'kristiansilvaabc/holygrail'` and `WORKFLOW = 'run.yml'`.
- Dispatches always run against `ref: 'main'`.
- Inputs sent: `date_start`, `date_end`, `include_scv`, `include_mags`, `include_county`, `include_federal`, `include_coroners`.
- Input names must match `run.yml` on `holygrail`'s `main`. GitHub rejects unknown inputs, so merge backend changes first.
- Date ranges over 5 days show a warning.

## Security
- The GitHub token is entered by the user and kept in browser `localStorage` (`gh_pat`).
- Never hardcode, log or commit a token.

## Editing
- `index.html` contains very large base64 images (favicon and logo). Don't print, rewrite or alter them; search for the section you need.
