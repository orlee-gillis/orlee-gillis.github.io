# Orlee Gillis Portfolio — Monorepo

Portfolio site with consolidated case studies and technical documentation.

## Structure

```
orlee-gillis-portfolio/
├── index.html              # Main portfolio homepage
├── case-studies/           # Published case studies
├── drafts/                 # Draft and archive pages
├── about/                  # About page
├── images/                 # Portfolio images
├── ridgeline/              # Technical documentation (Docusaurus)
├── .github/workflows/      # CI/CD pipelines
└── CLAUDE.md, DESIGN.md    # Project guidelines
```

## Deployment Logic

### Portfolio (Root)
- **What it is:** Static HTML portfolio site
- **Deployment:** Served from repository root
- **URL:** `https://orlee-gillis.github.io/`
- **File:** `index.html` with case studies and archive pages
- **Deploy:** Automatic on push to master (GitHub Pages serves root)

### Ridgeline Docs
- **What it is:** Docusaurus technical documentation
- **Build:** `npm install && npm run build` → creates `build/` folder
- **Deployment:** Served from `/ridgeline-docs/` subdirectory
- **URL:** `https://orlee-gillis.github.io/ridgeline-docs/`
- **Config:** Docusaurus baseUrl: '/ridgeline-docs/'
- **Deploy:** CI builds on push; GitHub Pages serves `ridgeline/build/`

## CI/CD Pipeline

### Workflow: `.github/workflows/check-links.yml`

Runs on: Every push to master + daily at 9 AM UTC

**Jobs:**
1. **build-ridgeline** — Builds Docusaurus to catch build errors
2. **check-markdown-links** — Validates all markdown links and images
3. **check-deployed-links** — Tests live deployed sites for broken links

## GitHub Pages Setup

**Current:** 
- Root serves portfolio site automatically
- Ridgeline needs deploy script to serve from `/ridgeline-docs/`

**Solution: GitHub Actions deploy script**
- Build ridgeline-docs
- Use `peaceiris/actions-gh-pages` to publish to `gh-pages-ridgeline` branch
- Configure GitHub Pages: Settings → Pages → Deploy from `gh-pages-ridgeline` branch on custom domain or subdirectory

## Local Development

### Portfolio
No build needed — open `index.html` in a browser.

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
find . -name "*.md" -type f ! -path "./node_modules/*" ! -path "./ridgeline/node_modules/*" | while read file; do
  markdown-link-check "$file" -c .markdown-link-check.json
done
```

### Live Site Check
```bash
npm install -g broken-link-checker
blc https://orlee-gillis.github.io/ -r
blc https://orlee-gillis.github.io/ridgeline-docs/ -r
```

## Rules

- **Main branch only:** All changes go to master via pull request
- **Independent builds:** Ridgeline builds independently; portfolio is static
- **Link checking:** Runs automatically on every push
- **No secrets:** All credentials in GitHub Secrets, never committed

## See Also

- `CLAUDE.md` — Portfolio guidelines and rules
- `DESIGN.md` — Design system and style guide
- `ridgeline/CLAUDE.md` — Technical documentation conventions
- `.github/workflows/check-links.yml` — Full CI/CD pipeline
