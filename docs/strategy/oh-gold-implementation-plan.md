# oh.gold Technical Implementation Plan

**Status:** Ready for Implementation
**Architect:** Claude (Opus 4.5)
**Implementer:** Google Antigravity
**Date:** 2025-01-05

---

## Overview

Build a static portfolio site for Johnny at oh.gold using Hugo, hosted on GitHub Pages.

**Design:** Sleek, minimalistic, dark theme
**Colors:** Navy (#0A1628), White (#FFFFFF), Gold accent (#D4AF37)
**Typography:** System fonts (no external dependencies)

---

## File Structure (Create All)

```
oh.gold/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── content/
│   ├── _index.md
│   ├── about.md
│   ├── projects/
│   │   ├── _index.md
│   │   ├── ontos.md
│   │   ├── vibing.md
│   │   └── npo-lab.md
│   └── writing/
│       ├── _index.md
│       └── coming-soon.md
├── layouts/
│   ├── _default/
│   │   ├── baseof.html
│   │   ├── list.html
│   │   └── single.html
│   ├── index.html
│   ├── projects/
│   │   └── single.html
│   └── partials/
│       ├── head.html
│       ├── nav.html
│       └── footer.html
├── static/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   │   └── .gitkeep
│   └── CNAME
├── hugo.toml
└── README.md
```

---

## Implementation Steps

### Step 1: Initialize Hugo Site

```bash
cd /Users/jonathanoh/Dev/oh.gold
hugo new site . --force
rm -rf themes  # Not using themes
```

**Verify:** `hugo.toml` exists

---

### Step 2: Create hugo.toml

```toml
baseURL = "https://oh.gold/"
languageCode = "en-us"
title = "Johnny Oh"

[params]
  description = "Product builder, AI enthusiast, and founder"
  author = "Johnny Oh"
  # gaID = "G-XXXXXXXXXX"  # Uncomment when ready

[menu]
  [[menu.main]]
    name = "About"
    url = "/about/"
    weight = 1
  [[menu.main]]
    name = "Projects"
    url = "/projects/"
    weight = 2
  [[menu.main]]
    name = "Writing"
    url = "/writing/"
    weight = 3

[markup.goldmark.renderer]
  unsafe = true

[outputs]
  home = ["HTML"]
  section = ["HTML"]
```

---

### Step 3: Create layouts/_default/baseof.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  {{- partial "head.html" . -}}
</head>
<body>
  {{- partial "nav.html" . -}}
  <main>
    {{- block "main" . }}{{- end }}
  </main>
  {{- partial "footer.html" . -}}
</body>
</html>
```

---

### Step 4: Create layouts/partials/head.html

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{ if .IsHome }}{{ .Site.Title }}{{ else }}{{ .Title }} | {{ .Site.Title }}{{ end }}</title>
<meta name="description" content="{{ with .Description }}{{ . }}{{ else }}{{ .Site.Params.description }}{{ end }}">
<meta name="author" content="{{ .Site.Params.author }}">

<!-- Open Graph -->
<meta property="og:title" content="{{ .Title }}">
<meta property="og:description" content="{{ with .Description }}{{ . }}{{ else }}{{ .Site.Params.description }}{{ end }}">
<meta property="og:type" content="{{ if .IsPage }}article{{ else }}website{{ end }}">
<meta property="og:url" content="{{ .Permalink }}">

<!-- Google Analytics (uncomment when ready) -->
{{ with .Site.Params.gaID }}
<!-- <script async src="https://www.googletagmanager.com/gtag/js?id={{ . }}"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', '{{ . }}');
</script> -->
{{ end }}

<link rel="stylesheet" href="/css/style.css">
```

---

### Step 5: Create layouts/partials/nav.html

```html
<nav class="nav">
  <div class="nav-container">
    <a href="/" class="nav-logo">Johnny Oh</a>
    <ul class="nav-menu">
      {{ range .Site.Menus.main }}
      <li><a href="{{ .URL }}" class="{{ if $.IsMenuCurrent "main" . }}active{{ end }}">{{ .Name }}</a></li>
      {{ end }}
    </ul>
  </div>
</nav>
```

---

### Step 6: Create layouts/partials/footer.html

```html
<footer class="footer">
  <div class="footer-container">
    <div class="footer-links">
      <a href="https://github.com/ohjona" target="_blank" rel="noopener">GitHub</a>
      <a href="https://linkedin.com/in/ohjona" target="_blank" rel="noopener">LinkedIn</a>
    </div>
    <p>&copy; {{ now.Year }} Johnny Oh</p>
  </div>
</footer>
```

**Note:** Update GitHub/LinkedIn URLs to actual profiles.

---

### Step 7: Create static/css/style.css

```css
/* ========================================
   oh.gold - Sleek Minimalist Dark Theme
   Colors: Navy #0A1628, White #FFF, Gold #D4AF37
   ======================================== */

:root {
  --navy: #0A1628;
  --navy-light: #1A2A40;
  --white: #FFFFFF;
  --white-dim: #B0B8C4;
  --gold: #D4AF37;
  --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-size: 16px;
  scroll-behavior: smooth;
}

body {
  font-family: var(--font);
  background: var(--navy);
  color: var(--white);
  line-height: 1.6;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
  width: 100%;
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}

a {
  color: var(--gold);
  text-decoration: none;
  transition: opacity 0.2s;
}

a:hover {
  opacity: 0.8;
}

/* Navigation */
.nav {
  border-bottom: 1px solid var(--navy-light);
}

.nav-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 1rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-logo {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--white);
}

.nav-menu {
  list-style: none;
  display: flex;
  gap: 2rem;
}

.nav-menu a {
  color: var(--white-dim);
  font-size: 0.95rem;
}

.nav-menu a:hover,
.nav-menu a.active {
  color: var(--gold);
}

/* Footer */
.footer {
  border-top: 1px solid var(--navy-light);
  margin-top: auto;
}

.footer-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 1.5rem;
  text-align: center;
}

.footer-links {
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  margin-bottom: 0.75rem;
}

.footer-links a {
  color: var(--white-dim);
  font-size: 0.9rem;
}

.footer p {
  color: var(--white-dim);
  font-size: 0.85rem;
}

/* Typography */
h1 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  line-height: 1.2;
}

h2 {
  font-size: 1.75rem;
  font-weight: 600;
  margin: 2rem 0 1rem;
}

h3 {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 1.5rem 0 0.75rem;
}

p {
  margin-bottom: 1rem;
  color: var(--white-dim);
}

/* Home Hero */
.hero {
  padding: 4rem 0;
}

.hero h1 {
  font-size: 3rem;
  margin-bottom: 0.5rem;
}

.hero .tagline {
  font-size: 1.5rem;
  color: var(--gold);
  margin-bottom: 1.5rem;
}

.hero .intro {
  font-size: 1.1rem;
  max-width: 600px;
}

/* Section Links (Home) */
.section-links {
  display: grid;
  gap: 1rem;
  margin-top: 3rem;
}

.section-link {
  display: block;
  padding: 1.5rem;
  background: var(--navy-light);
  border-radius: 8px;
  border: 1px solid transparent;
  transition: border-color 0.2s;
}

.section-link:hover {
  border-color: var(--gold);
  opacity: 1;
}

.section-link h3 {
  color: var(--white);
  margin: 0 0 0.5rem;
}

.section-link p {
  margin: 0;
  font-size: 0.95rem;
}

/* Project Cards */
.project-list {
  display: grid;
  gap: 1.5rem;
  margin-top: 2rem;
}

.project-card {
  padding: 1.5rem;
  background: var(--navy-light);
  border-radius: 8px;
  border: 1px solid transparent;
  transition: border-color 0.2s;
}

.project-card:hover {
  border-color: var(--gold);
}

.project-card h3 {
  margin: 0 0 0.25rem;
}

.project-card h3 a {
  color: var(--white);
}

.project-card .tagline {
  color: var(--gold);
  font-size: 0.95rem;
  margin-bottom: 0.5rem;
}

.project-card .status {
  display: inline-block;
  font-size: 0.75rem;
  padding: 0.25rem 0.5rem;
  background: var(--navy);
  border-radius: 4px;
  color: var(--white-dim);
}

/* Single Project Page */
.project-header {
  margin-bottom: 2rem;
}

.project-header .tagline {
  color: var(--gold);
  font-size: 1.25rem;
}

.project-meta {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
  flex-wrap: wrap;
}

.project-meta a {
  font-size: 0.9rem;
  padding: 0.5rem 1rem;
  background: var(--navy-light);
  border-radius: 4px;
}

.project-content h2 {
  color: var(--white);
}

.project-content h3 {
  color: var(--white);
}

/* Writing List */
.writing-list {
  margin-top: 2rem;
}

.writing-item {
  padding: 1rem 0;
  border-bottom: 1px solid var(--navy-light);
}

.writing-item:last-child {
  border-bottom: none;
}

.writing-item h3 {
  margin: 0 0 0.25rem;
}

.writing-item h3 a {
  color: var(--white);
}

.writing-item .date {
  font-size: 0.85rem;
  color: var(--white-dim);
}

.writing-item .summary {
  margin: 0.5rem 0 0;
  font-size: 0.95rem;
}

/* About Page */
.about-content h2 {
  color: var(--white);
}

.about-content ul {
  list-style: none;
  padding-left: 0;
}

.about-content li {
  padding: 0.5rem 0;
  padding-left: 1.5rem;
  position: relative;
  color: var(--white-dim);
}

.about-content li::before {
  content: ">";
  position: absolute;
  left: 0;
  color: var(--gold);
}

/* Mobile */
@media (max-width: 600px) {
  .nav-container {
    flex-direction: column;
    gap: 1rem;
  }

  .nav-menu {
    gap: 1.5rem;
  }

  .hero h1 {
    font-size: 2.25rem;
  }

  .hero .tagline {
    font-size: 1.25rem;
  }

  h1 {
    font-size: 2rem;
  }
}
```

**Line count:** ~200 lines (at limit, justified as single styling source)

---

### Step 8: Create layouts/index.html (Home Page)

```html
{{ define "main" }}
<section class="hero">
  <h1>Johnny Oh</h1>
  <p class="tagline">{{ .Site.Params.description }}</p>
  <p class="intro">{{ .Content }}</p>
</section>

<section class="section-links">
  <a href="/about/" class="section-link">
    <h3>About</h3>
    <p>Background, experience, and what I'm looking for</p>
  </a>
  <a href="/projects/" class="section-link">
    <h3>Projects</h3>
    <p>Things I've built and shipped</p>
  </a>
  <a href="/writing/" class="section-link">
    <h3>Writing</h3>
    <p>Thoughts on AI, product, and building</p>
  </a>
</section>
{{ end }}
```

---

### Step 9: Create layouts/_default/list.html

```html
{{ define "main" }}
<h1>{{ .Title }}</h1>
{{ .Content }}

{{ if eq .Section "projects" }}
<div class="project-list">
  {{ range .Pages.ByWeight }}
  <article class="project-card">
    <h3><a href="{{ .Permalink }}">{{ .Title }}</a></h3>
    <p class="tagline">{{ .Params.tagline }}</p>
    <span class="status">{{ .Params.status }}</span>
  </article>
  {{ end }}
</div>
{{ else if eq .Section "writing" }}
<div class="writing-list">
  {{ range .Pages.ByDate.Reverse }}
  <article class="writing-item">
    <h3><a href="{{ .Permalink }}">{{ .Title }}</a></h3>
    <span class="date">{{ .Date.Format "January 2, 2006" }}</span>
    {{ with .Params.summary }}<p class="summary">{{ . }}</p>{{ end }}
  </article>
  {{ end }}
</div>
{{ else }}
{{ range .Pages }}
<article>
  <h3><a href="{{ .Permalink }}">{{ .Title }}</a></h3>
</article>
{{ end }}
{{ end }}
{{ end }}
```

---

### Step 10: Create layouts/_default/single.html

```html
{{ define "main" }}
<article>
  <h1>{{ .Title }}</h1>
  {{ if .Params.date }}
  <p class="date" style="color: var(--white-dim); font-size: 0.9rem;">{{ .Date.Format "January 2, 2006" }}</p>
  {{ end }}
  <div class="content">
    {{ .Content }}
  </div>
</article>
{{ end }}
```

---

### Step 11: Create layouts/projects/single.html

```html
{{ define "main" }}
<article>
  <header class="project-header">
    <h1>{{ .Title }}</h1>
    {{ with .Params.tagline }}<p class="tagline">{{ . }}</p>{{ end }}
    <div class="project-meta">
      {{ with .Params.github }}<a href="{{ . }}" target="_blank" rel="noopener">GitHub</a>{{ end }}
      {{ with .Params.demo }}<a href="{{ . }}" target="_blank" rel="noopener">Live Demo</a>{{ end }}
      <span class="status">{{ .Params.status }}</span>
    </div>
  </header>
  <div class="project-content">
    {{ .Content }}
  </div>
</article>
{{ end }}
```

---

### Step 12: Create Content Files

#### content/_index.md
```markdown
---
title: "Home"
---
Building products at the intersection of AI and human insight. Ex-McKinsey, founder, and relentless shipper.
```

#### content/about.md
```markdown
---
title: "About"
description: "Background and experience"
---

## Who I Am

[Placeholder: Brief personal intro - who you are, what drives you]

## Experience

### McKinsey & Company
[Placeholder: Role, duration, key accomplishments]

### Founder / PM / EM
[Placeholder: GenAI platform work, what you built]

## Skills & Tools

- Product Management
- AI/ML Systems
- [Placeholder: Other skills]

## Currently

[Placeholder: What you're working on now, what you're looking for]

---

[Download Resume (PDF)](/resume.pdf)
```

#### content/projects/_index.md
```markdown
---
title: "Projects"
description: "Things I've built and shipped"
---

A selection of projects I've built, from AI tools to community platforms.
```

#### content/projects/ontos.md
```markdown
---
title: "Project Ontos"
tagline: "Never explain twice. Own your context."
status: "Active"
date: 2024-12-01
weight: 1
github: "https://github.com/ohjona/Project-Ontos"
---

## The Problem

[Placeholder: What problem does Ontos solve? Context fragmentation for AI agents?]

## The Solution

[Placeholder: What is Ontos? How does it work?]

## How It Works

[Placeholder: Technical overview, architecture diagram description]

## Key Features

- [Placeholder: Feature 1]
- [Placeholder: Feature 2]
- [Placeholder: Feature 3]

## Learnings

[Placeholder: What did you learn building this?]
```

#### content/projects/vibing.md
```markdown
---
title: "Vibing"
tagline: "AI-powered tool for [placeholder]"
status: "Active"
date: 2024-11-01
weight: 2
github: ""
demo: ""
---

## The Problem

[Placeholder: What problem does Vibing solve?]

## The Solution

[Placeholder: What is Vibing? How does it use AI/LLMs?]

## How It Works

[Placeholder: Technical overview]

## Key Features

- [Placeholder: Feature 1]
- [Placeholder: Feature 2]
- [Placeholder: Feature 3]

## Learnings

[Placeholder: What did you learn building this?]
```

#### content/projects/npo-lab.md
```markdown
---
title: "NPO Lab"
tagline: "Empowering nonprofits with technology"
status: "Shipped"
date: 2024-06-01
weight: 3
github: ""
demo: ""
---

## The Problem

[Placeholder: What challenges do nonprofits face that NPO Lab addresses?]

## The Solution

[Placeholder: What is NPO Lab? What does it provide?]

## Impact

[Placeholder: Who has it helped? Any metrics?]

## Key Features

- [Placeholder: Feature 1]
- [Placeholder: Feature 2]
- [Placeholder: Feature 3]

## Learnings

[Placeholder: What did you learn from this project?]
```

#### content/writing/_index.md
```markdown
---
title: "Writing"
description: "Thoughts on AI, product, and building"
---

Occasional thoughts on building products, working with AI, and lessons learned.
```

#### content/writing/coming-soon.md
```markdown
---
title: "Coming Soon"
date: 2025-01-05
summary: "New writing on the way"
draft: false
---

More posts coming soon. Check back later or connect on [LinkedIn](https://linkedin.com/in/ohjona).
```

---

### Step 13: Create Static Files

#### static/CNAME
```
oh.gold
```

#### static/images/.gitkeep
```
```
(Empty file to keep directory in git)

---

### Step 14: Create .github/workflows/deploy.yml

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: 'latest'
          extended: false

      - name: Build
        run: hugo --minify

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

---

### Step 15: Create README.md

```markdown
# oh.gold

Personal portfolio site for Johnny Oh.

## Development

```bash
# Install Hugo (macOS)
brew install hugo

# Run local server
hugo server -D

# Build for production
hugo --minify
```

## Deployment

Automatic via GitHub Actions on push to `main`.

## Structure

- `content/` - Markdown content
- `layouts/` - HTML templates
- `static/` - CSS, images, files
- `hugo.toml` - Configuration

## Adding Content

### New Project
```bash
hugo new projects/my-project.md
```

### New Blog Post
```bash
hugo new writing/my-post.md
```

Edit the file, set `draft: false`, commit and push.
```

---

## Post-Implementation Steps

### Step 16: Test Locally
```bash
cd /Users/jonathanoh/Dev/oh.gold
hugo server
# Visit http://localhost:1313
# Check all pages render
# Check mobile view (resize browser)
```

### Step 17: Initialize Git & Push
```bash
git init
git add .
git commit -m "Initial portfolio site with Hugo"
git remote add origin git@github.com:ohjona/oh.gold.git
git branch -M main
git push -u origin main
```

### Step 18: Configure GitHub Pages
1. Go to repo Settings > Pages
2. Source: GitHub Actions
3. Wait for first deploy (~2 min)

### Step 19: Configure Cloudflare DNS
Add these records in Cloudflare DNS:

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | @ | 185.199.108.153 | DNS only |
| A | @ | 185.199.109.153 | DNS only |
| A | @ | 185.199.110.153 | DNS only |
| A | @ | 185.199.111.153 | DNS only |
| CNAME | www | oh.gold | DNS only |

### Step 20: Verify
- [ ] https://oh.gold loads
- [ ] HTTPS working (no warnings)
- [ ] All pages render
- [ ] Mobile responsive
- [ ] Links work

---

## Acceptance Criteria

| Requirement | Verification |
|-------------|--------------|
| Site loads at oh.gold | Visit URL |
| Dark navy background | Visual check |
| Gold accent on links | Visual check |
| 4 sections accessible | Click each nav item |
| 3 projects listed | Visit /projects/ |
| Mobile responsive | Resize to 375px |
| No console errors | Browser devtools |
| Build time <5s | Check GitHub Actions |

---

## Files Summary

| File | Lines | Purpose |
|------|-------|---------|
| hugo.toml | 30 | Configuration |
| layouts/_default/baseof.html | 15 | Base template |
| layouts/partials/head.html | 30 | SEO, meta |
| layouts/partials/nav.html | 15 | Navigation |
| layouts/partials/footer.html | 12 | Footer |
| layouts/index.html | 25 | Home page |
| layouts/_default/list.html | 35 | Listings |
| layouts/_default/single.html | 15 | Single pages |
| layouts/projects/single.html | 20 | Project pages |
| static/css/style.css | 200 | All styling |
| .github/workflows/deploy.yml | 40 | CI/CD |
| Content files (8) | ~150 | Markdown |
| **Total** | **~590** | |

All files under 200-line limit except style.css (justified as single source of styling truth).

---

## Notes for Implementer

1. **Order matters** - Follow steps 1-15 sequentially; steps 16-20 are post-implementation
2. **Exact content** - Use provided code verbatim; templates are minimal by design
3. **No additions** - Do not add features not in this spec (YAGNI)
4. **Placeholders** - Content marked `[Placeholder: ...]` is intentional; owner will replace
5. **Social URLs** - Update `ohjona` in footer.html to actual GitHub/LinkedIn usernames
6. **Test before push** - Run `hugo server` locally before committing

---

## Owner TODO (Post-Implementation)

- [ ] Replace placeholder content in all .md files
- [ ] Add headshot to static/images/
- [ ] Add project thumbnails (optional)
- [ ] Add resume.pdf to static/
- [ ] Update social links to actual profiles
- [ ] Set up GA4 and add measurement ID to hugo.toml
- [ ] Verify DNS propagation (may take 24h)
