# Personal Portfolio Website PRD

**Owner:** Johnny  
**Status:** Draft  
**Last Updated:** January 2025

---

## Purpose

A canonical personal URL that serves as:
- Professional identity hub (link from LinkedIn, email signatures)
- Extended resume with context recruiters don't get from a PDF
- Project showcase with visual explanations
- Publishing platform for research and thinking

**Not a conversion funnel.** No specific CTA optimization for Q1. Just: send one link, people get the full picture.

---

## Target Audiences

| Audience | What they care about |
|----------|---------------------|
| Recruiters (AI/tech companies) | Clean resume, relevant experience, proof of shipping |
| Potential co-founders | How you think, what you've built, your POV |
| McKinsey colleagues/network | Credibility, thought leadership |
| General professional contacts | Quick context on who you are |

---

## Site Structure

```
/                    → Home (one-liner identity + navigation)
/about               → Resume/background (the "official" version)
/projects            → Portfolio index
  /projects/ontos    → Project Ontos deep-dive
  /projects/npo-lab  → NPO Lab deep-dive
  /projects/pokemon  → Pokemon GO PVP guide
  /projects/[other]  → Future projects
/writing             → Blog/journal index
  /writing/[slug]    → Individual posts
```

---

## Key Features

### P0 (MVP - Ship First)

1. **Home Page**
   - One-liner positioning statement
   - Navigation to main sections
   - Maybe a headshot or visual identity element

2. **About/Resume Page**
   - Professional bio
   - Work history (McKinsey, founding PM/EM for internal GenAI platform)
   - Education
   - Skills/tools
   - Downloadable PDF resume option

3. **Projects Section**
   - Project cards with thumbnail/visual
   - Each project page includes:
     - Problem statement
     - Solution/approach
     - Visual walkthrough (screenshots, diagrams, architecture)
     - Key outcomes/learnings
     - Links (GitHub, live demo if applicable)

4. **Writing Section**
   - Simple blog index
   - Individual post pages
   - Markdown-based (easy to publish)

### P1 (Next Iteration)

- Dark/light mode toggle
- RSS feed for writing
- Project filtering/tagging
- "Now" page (what you're currently working on)

### P2 (Future Consideration)

- Newsletter signup
- Interactive demos embedded
- Analytics dashboard (for your own insights)
- Custom domain with proper branding

---

## Technical Requirements

### Hosting & Infrastructure

| Requirement | Decision |
|-------------|----------|
| Domain | `oh.gold` (Cloudflare) |
| Hosting | GitHub Pages (free, reliable) |
| DNS | Cloudflare (A records → GitHub IPs) |
| SSL | Free via GitHub Pages |
| CDN | GitHub's built-in + Cloudflare |

**Domain Setup:**
1. In Cloudflare DNS, add A records pointing to:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
2. Add `CNAME` file to repo root containing `oh.gold`
3. Enable GitHub Pages in repo settings → "Enforce HTTPS"

### Tech Stack

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Framework | Static site generator (Astro, 11ty, or Hugo) | Fast, no backend needed, Markdown-native |
| Styling | Tailwind CSS or minimal custom CSS | Quick to style, consistent |
| Content | Markdown files | Easy to write, version controlled |
| Images | Optimized static assets | Keep it simple |
| Deployment | GitHub Actions → GitHub Pages | Auto-deploy on push to main |

**Alternative:** If you want zero build step, plain HTML/CSS with GitHub Pages works too. Tradeoff is more manual work for each new post/project.

### Content Format

- **Resume:** Structured data (could be JSON/YAML) rendered to HTML + PDF export
- **Projects:** Markdown with frontmatter for metadata
- **Writing:** Markdown with frontmatter (title, date, tags, summary)

---

## Content Requirements

### Per Project Page

```yaml
title: "Project Ontos"
tagline: "Never explain twice. Own your context."
status: "Active" | "Shipped" | "Archived"
date: "2024-XX-XX"
thumbnail: "/images/ontos-thumb.png"
github: "https://github.com/..."
demo: "https://..." (optional)
```

**Sections:**
1. The Problem (1-2 paragraphs)
2. The Solution (what you built)
3. Visual Walkthrough (screenshots, diagrams, GIFs)
4. Technical Details (optional, for those who care)
5. Outcomes/Learnings
6. Links/Resources

### Per Writing Post

```yaml
title: "Post Title"
date: "2025-01-XX"
tags: ["AI", "product", "career"]
summary: "One-liner for the index page"
draft: false
```

---

## Design Principles

1. **Clean over clever** - No fancy animations, parallax, or JS tricks. Just clear typography and hierarchy.

2. **Fast** - Static pages, optimized images, no unnecessary dependencies.

3. **Scannable** - Recruiters spend 30 seconds. Make it count.

4. **Personal voice** - This isn't a corporate site. Your POV should come through.

5. **Low maintenance** - Adding a new post should take <5 minutes.

---

## Analytics & Discoverability

### Analytics

**Tool:** Google Analytics 4 (free, standard, integrates with everything)

**Setup:**
1. Create GA4 property at analytics.google.com
2. Get measurement ID (`G-XXXXXXXXXX`)
3. Add script to site `<head>` (most SSGs have a config field for this)

**What to track:**
- Page views (which projects get attention?)
- Traffic sources (LinkedIn, direct, search?)
- Time on page (are people reading or bouncing?)

### SEO Basics

| Item | Implementation | Priority |
|------|----------------|----------|
| Page titles | Unique `<title>` per page | P0 |
| Meta descriptions | `<meta name="description">` per page | P0 |
| Open Graph tags | og:title, og:description, og:image | P0 |
| sitemap.xml | Auto-generated by SSG | P0 |
| robots.txt | Simple allow-all | P0 |
| Clean URLs | `/projects/ontos` not `.html` | P0 |
| Mobile responsive | CSS media queries or framework | P0 |
| Alt text on images | Describe images for accessibility + SEO | P1 |

### GenAI Discoverability (Optional/Future)

- **JSON-LD schema markup** - helps AI understand page content
- **llms.txt** - emerging standard for AI crawlers
- **Clear, direct statements** - AI quotes "X is Y" better than vague prose

Not urgent. Revisit when AI search becomes more mainstream.

---

## Success Metrics (Light Touch)

Not optimizing hard for metrics in Q1, but worth tracking:
- Unique visitors (just to know if anyone's looking)
- Time on project pages (are people actually reading?)
- Clicks to GitHub repos

---

## Open Questions

- [x] Domain name decision → `oh.gold` via Cloudflare
- [ ] Static site generator choice (Astro vs 11ty vs Hugo vs plain HTML)
- [ ] Visual identity (colors, fonts, logo?)
- [ ] Which projects to include in MVP?
- [ ] Writing: backfill existing content or start fresh?

---

## Next Steps

1. ~~Purchase `oh.gold` domain on Cloudflare~~ ✓
2. Decide on static site generator
3. Set up repo structure
4. Configure Cloudflare DNS → GitHub Pages
5. Create basic templates (home, about, project, post)
6. Populate with initial content
7. Deploy and verify HTTPS
