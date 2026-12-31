# Orlee Gillis Portfolio — Monorepo

This is a consolidated monorepo containing three portfolio sites, each with independent build and deployment processes.

## Structure

```
orlee-gillis-portfolio/
├── homepage/              # Personal homepage (static)
├── portfolio/             # AI workflows portfolio (static)
├── ridgeline/             # Ridgeline technical docs (Docusaurus)
├── .github/workflows/     # Shared CI/CD pipelines
└── .markdown-link-check.json
```

## Deployment Logic

### Homepage (`homepage/`)
- **Type:** Static HTML
- **Files:** `index.html`, `styles/`, `images/`
- **Deployment:** Served from repository root on GitHub Pages
- **URL:** https://orlee-gillis.github.io/
- **Deploy:** Automatic on push to main (GitHub Pages serves index.html from root)

### Portfolio (`portfolio/`)
- **Type:** Static HTML
- **Files:** `index.html`, `case-studies/`, `images/`, etc.
- **Deployment:** Served from `/ai-workflows-portfolio/` subdirectory
- **URL:** https://orlee-gillis.github.io/ai-workflows-portfolio/
- **Deploy:** Requires setup in GitHub Pages settings to serve from `portfolio/` subdirectory

### Ridgeline Docs (`ridgeline/`)
- **Type:** Docusaurus (Node.js build)
- **Build:** `npm install && npm run build` (outputs to `build/`)
- **Deployment:** Served from `/ridgeline-docs/` subdirectory
- **URL:** https://orlee-gillis.github.io/ridgeline-docs/
- **Deploy:** Requires build step + GitHub Pages configured to serve from `ridgeline/build/`

## CI/CD Pipeline

### Workflow: `.github/workflows/check-links.yml`

Runs on: Every push to `main` + daily at 9 AM UTC

**Jobs:**
1. **build-ridgeline** — Builds Docusaurus to catch build errors early
2. **check-markdown-links** — Validates all markdown links and images across all subdirectories
3. **check-deployed-links** — Tests live deployed sites for broken links

## GitHub Pages Setup for Monorepo

Currently GitHub Pages serves from the repository root or a single folder. To serve multiple subdirectories as separate sites, we need a deployment strategy:

**Option A: Per-subdirectory gh-pages branches (Recommended)**
- Build ridgeline → push output to `gh-pages-ridgeline` branch
- Push portfolio → push to `gh-pages-portfolio` branch
- Push homepage → push to `gh-pages-homepage` branch
- Configure each in GitHub Pages settings to point to its branch

**Option B: GitHub Actions deploy script**
- Build all sites
- Push each to its own orphan branch
- Deploy from those branches

**Option C: Custom domain routing**
- Use separate repos for each site (current state)
- Or use a custom server/CDN to route subdomains

## Local Development

### Homepage & Portfolio
No build step needed — open `homepage/index.html` or `portfolio/index.html` in a browser.

### Ridgeline Docs
```bash
cd ridgeline
npm install
npm start  # Runs dev server on localhost:3000
```

## Link Checking

### Local Check
```bash
npm install -g markdown-link-check
find . -name "*.md" -type f ! -path "./node_modules/*" | while read file; do
  markdown-link-check "$file" -c .markdown-link-check.json
done
```

### Live Site Check
```bash
npm install -g broken-link-checker
blc https://orlee-gillis.github.io/ -r
blc https://orlee-gillis.github.io/ai-workflows-portfolio/ -r
blc https://orlee-gillis.github.io/ridgeline-docs/ -r
```

## Rules

- **Main branch only:** All changes go to `main` via pull request
- **Independent builds:** Each site builds independently (or not, for static sites)
- **Link checking:** Runs automatically on every push
- **No secrets in source:** All credentials in GitHub Secrets, never committed

## See Also

- `homepage/README.md` — Homepage style and rules
- `portfolio/CLAUDE.md` — Portfolio guidelines
- `ridgeline/CLAUDE.md` — Ridgeline docs conventions
- `.github/workflows/check-links.yml` — Full CI/CD pipeline
