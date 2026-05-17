# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal static HTML website (GitHub Pages site for `ramonrass.github.io`) consisting of a single `index.html` file. There are no build tools, package managers, frameworks, tests, or linting tools.

### Running the site locally

Serve with Python's built-in HTTP server:

```
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/` in a browser.

### Notes

- No dependencies to install — no `package.json`, `requirements.txt`, or similar.
- No build step — just serve the HTML directly.
- No automated tests or lint configuration exist in this repo.
- Production deployment is via GitHub Pages (serves from the `main` branch root).
