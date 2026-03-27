# Project Brief

**Company**: Apex AI — an AI consulting agency that helps businesses automate workflows, integrate AI into their products, and gain a competitive edge through intelligent systems.

**Website Goal**: Generate leads and establish credibility as a premium AI partner. The site should feel authoritative, modern, and approachable — not overhyped.

**Pages**:
- Home: Hero (bold headline + CTA), Services overview (4 services), Process (3 steps), Testimonials (3 clients), Final CTA banner
- Services: Full detail on each service with benefits and use cases
- About: Company story, values, team section (3 people), why choose us
- Contact: Contact form (name, email, company, message), contact info, FAQ

**Tone & Style**: Minimal, professional, modern dark-on-light. Think Stripe meets Linear. Clean grid, strong typography hierarchy, restrained color use.

**Must-haves**:
- Mobile-responsive navigation (hamburger on mobile)
- Contact form with validation
- Smooth scroll and subtle entrance animations
- Favicon and OG meta tags
- 404 page
- sitemap.xml and robots.txt

**Brand**: Apex AI | tagline: "Intelligence, engineered."

---

# Orchestration Rules

## Agent Communication
Agents communicate via files in `.claude/`:
- `.claude/project-plan.md` — written by @manager, read by all
- `.claude/design-system.md` — written by @ux-designer, read by @developer and @qa-reviewer
- `.claude/review-notes.md` — written by @qa-reviewer, read by @developer
- `.claude/project-status.md` — written by orchestrator, read by all

## Principles
- Ship over perfection
- Simple stack — no unnecessary frameworks
- Mobile-first
- Accessible by default
- Real content — no lorem ipsum
- No placeholder images — use Unsplash URLs, SVG illustrations, or CSS-only visuals
