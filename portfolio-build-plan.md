> This is the build plan I gave an AI coding agent to build this site. It is published as written, apart from removing personal account names. The site lives in `webcode-site/` rather than `portfolio-site/`, and the architecture diagrams use a small custom SVG renderer instead of mermaid-cli.

# Portfolio Website: Full Build Plan

You are building my personal portfolio website. I'm **Erfan Hemati**, a senior full-stack developer with 8+ years of experience (Laravel/PHP, Vue, Python/FastAPI, Node/TypeScript, AWS). I'm looking for a fully remote role with small European companies, so the site must convince hiring managers in seconds that I'm a strong, reliable engineer who ships fast with AI.

This file is the whole job. Follow the phases in order. Work on your own; stop only at the single checkpoint at the end of Phase 1.

---

## Phase 0: Understand my projects (read-only)

The current folder contains my past projects, mostly private client work.

**If `portfolio-projects.md` already exists here, read it and skip to Phase 1.** Otherwise, create it as follows.

### Rules
1. Read-only. Never modify, move, delete or commit anything in the project folders.
2. Never copy secrets or private data: no .env values, keys, tokens, passwords, connection strings, server IPs or customer data. You may say a secret exists.
3. Don't install dependencies, run the projects, run migrations or call external services.
4. Don't invent facts or numbers. Mark guesses with "(likely)". Put missing results and metrics under "Questions for Erfan".
5. Skip noise: node_modules, vendor, dist, build, .next, .nuxt, storage, cache, logs, uploads, DB dumps and large binaries.
6. Ignore the `portfolio-site/` folder (that's where you'll build the site).

### Method
1. Find every project: top-level subfolders, folders with `.git`, and folders with manifests (composer.json, package.json, requirements.txt, pyproject.toml, go.mod, Dockerfile, serverless.yml…). Group the backend, frontend, mobile and infra parts of one product as one project.
2. Per project, read: README/docs, then manifests, then config (.env.example, docker-compose, CI, Terraform/CloudFormation), then routes/APIs, then migrations/models, then core business logic, then frontend structure.
3. Use git history for date range, total commits and my share. Match my git identities.
4. With many projects, use one subagent per project in parallel, then merge. Write each section as soon as it's done.

### Output: `portfolio-projects.md`
For each project, record:
- Working title (no client names)
- Internal name (private)
- One-line pitch
- What it does (3–5 sentences)
- Domain
- Tech stack with versions
- Architecture: a paragraph plus a Mermaid diagram
- Infrastructure (each AWS service and its purpose)
- Integrations
- Notable engineering, with file references
- Scale signals
- My contribution
- A case-study draft (problem, what I built, results as `{{TODO}}`)
- Keywords
- Confidentiality notes
- Questions for Erfan
- Confidence level

At the end of the file, add:
- an overview table
- a skills matrix (each technology mapped to the projects that use it)
- all open questions in one list

---

## Phase 1: Prioritize, then checkpoint

Score every project with this rubric (1–5 per row):

| Criterion | Weight |
|---|---|
| Relevance to target roles: fintech/crypto, AI/LLM, cloud/AWS, remote full-stack | ×3 |
| Technical depth and difficulty | ×2 |
| Evidence of impact (users, scale, results) | ×2 |
| My ownership of the work | ×2 |
| Recency | ×1 |
| Showability (can be shown with screenshots or a diagram) | ×1 |
| Confidentiality risk | subtract 0–5 |

Then:
1. Pick **3–5 featured projects**, highest score first. Make the set varied: if possible, at least one Laravel/Vue project, one Python/AI project and one Node/Cloud project, and **at least one AI-related project**.
2. Ranks 6–12 go into a smaller "More projects" grid. Drop the rest.
3. Add a "Ranking" section to `portfolio-projects.md` with the scores and a one-line reason for each.

**CHECKPOINT:** show me the ranked list, the featured picks and the top open questions. Wait for my OK or changes, then continue.

---

## Phase 2: Tech stack and setup

Build the site in `./portfolio-site/` as a **static, frontend-only** site. There is no backend.

| Need | Choice | Why |
|---|---|---|
| Framework | Latest stable **Nuxt** with TypeScript, static generation (`nuxt generate`) | Vue is my core stack, so the repo itself proves the skill |
| Content | **@nuxt/content**, with case studies as Markdown files | Easy for me to edit later |
| Styling | **Tailwind CSS** (latest), with design tokens as CSS variables | Fast and consistent |
| Motion | **GSAP + ScrollTrigger** (free), **Lenis** for smooth scrolling | Industry standard, performant |
| Images | **@nuxt/image** (AVIF/WebP, lazy-loaded below the fold) | Speed |
| Icons | **Lucide**; tech logos from **Simple Icons** (CC0) | Clean, licence-safe |
| Fonts | Self-hosted via **@fontsource** (no Google Fonts CDN) | Speed, privacy, works everywhere |
| Diagrams | Mermaid pre-rendered to SVG at build time (mermaid-cli, custom theme); fall back to hand-made SVG | No heavy JS shipped |
| Hosting (later) | GitHub Pages via GitHub Actions | Free and reliable |

Run it **locally first**. Don't deploy, push or create remote repos unless I ask.

### Structure
```
portfolio-site/
  nuxt.config.ts
  app.config.ts / site.config.ts   ← ALL personal details + replaceable assets in one place
  assets/css/tokens.css            ← colours, type, spacing, radius, shadows
  components/
    layout/   SiteHeader, SiteFooter, MobileMenu, CommandPalette, ThemeToggle, SkipLink
    home/     HeroSection, HeroField (client-only canvas), ProofStats, TechMarquee,
              FeaturedWork, MoreProjects, AiWorkflow, TerminalDemo, PromptShowcase,
              SkillsGrid, ExperienceSection, AboutSection, ContactSection
    ui/       BaseButton, Chip, SectionHeading, MetricCounter, BrowserFrame,
              ArchitectureDiagram, GlowCard, CopyButton
  content/projects/*.md            ← one file per case study
  pages/      index.vue, work/[slug].vue, how-i-build.vue, 404.vue
  public/     images/placeholders/, diagrams/, resume/, og/, favicon.svg
  scripts/    render-diagrams.mjs, make-placeholders.mjs
  TODO.md, README.md
```

---

## Phase 3: Design system

**Mood:** dark, precise, premium and technical, like a top developer-tools company. It should be impressive through craft and polish, not noise. Speed always beats effects.

### Colours (dark theme is the default; a light theme is also needed)

| Token | Dark | Light | Use |
|---|---|---|---|
| `--bg` | `#07090F` | `#F8FAFC` | page background |
| `--surface` | `#0D111C` | `#FFFFFF` | cards, header when scrolled |
| `--surface-2` | `#131A2A` | `#F1F5F9` | chips, code blocks |
| `--border` | `rgba(148,163,184,.12)` | `rgba(15,23,42,.10)` | hairlines |
| `--text` | `#E6EAF2` | `#0B1220` | main text |
| `--muted` | `#94A3B8` | `#475569` | secondary text |
| `--accent-1` | `#3B82F6` | `#2563EB` | gradient start (electric blue) |
| `--accent-2` | `#8B5CF6` | `#7C3AED` | gradient end (violet) |
| `--accent-3` | `#22D3EE` | `#0891B2` | small highlights, eyebrows, focus |
| `--success` | `#34D399` | `#059669` | "available" dot |

- The accent gradient is `linear-gradient(135deg, var(--accent-1), var(--accent-2))`. Use it only for primary buttons, key metrics, the logo and hover glows. Never use it on large areas.
- Background texture: a faint 1px grid at about 4% opacity, plus a very light grain overlay at about 3%. Add one large blurred gradient "aura" behind the hero at about 15% opacity.
- All text must pass WCAG AA contrast in both themes.
- Default to the system preference. The toggle saves the choice to localStorage (wrapped in try/catch).

### Typography
- **Headings:** Space Grotesk, weights 500/600/700
- **Body:** Inter (variable), weights 400/500
- **Code and labels:** JetBrains Mono, weights 400/500
- Use `font-display: swap` and preload the two main weights.

| Style | Size (fluid) | Weight | Line height | Tracking |
|---|---|---|---|---|
| Display (hero h1) | `clamp(2.75rem, 6vw + 1rem, 5.5rem)` | 600 | 1.02 | -0.03em |
| H2 | `clamp(2rem, 3vw + 1rem, 3.25rem)` | 600 | 1.1 | -0.02em |
| H3 | `clamp(1.375rem, 1vw + 1rem, 1.75rem)` | 600 | 1.25 | -0.01em |
| Lead | 1.25rem | 400 | 1.6 | 0 |
| Body | 1.0625rem (17px) | 400 | 1.7 | 0 |
| Small | 0.875rem | 400/500 | 1.5 | 0 |
| Eyebrow (mono) | 0.75rem, uppercase | 500 | 1 | 0.12em |
| Big metric | `clamp(2.5rem, 4vw, 4rem)`, tabular numbers, gradient text | 600 | 1 | -0.02em |

### Layout and spacing
- 4px base unit. Container max width 1200px. Prose max width 68ch.
- Side gutters: 16px on mobile, 24px on tablet, 32px on desktop.
- Section padding: `clamp(80px, 12vh, 160px)` top and bottom.
- Radius: 16px for cards, 10px for buttons, 999px for chips.
- Shadows: subtle by default. On hover, add a soft accent glow (`0 8px 30px` of the accent at 25%).

### Components
- **Primary button:** gradient background, white text, 44px tall, 20px horizontal padding. On hover, a little brighter with a glow and a subtle magnetic pull toward the cursor.
- **Secondary button:** transparent with a 1px border; on hover, the border turns accent.
- **Focus:** always a visible 2px `--accent-3` ring with a 2px offset.
- **Chip:** 12px mono text, `--surface-2` background, 1px border.
- **GlowCard:** `--surface` background, 1px border, 16px radius. On hover, a radial highlight follows the cursor (set with CSS variables), and the card lifts 4px and tilts at most 4°.
- **SectionHeading:** a numbered mono eyebrow in `--accent-3` (e.g. `01 / SELECTED WORK`), then the H2, then one muted line of intro.
- **BrowserFrame:** a minimal window chrome (three dots, URL pill) around every screenshot.

---

## Phase 4: Page structure and content

The first screen must answer "who, what level, what stack, why hire" in about 7 seconds, and the best project must be one scroll away.

### Header
- Sticky, 64px tall (72px on desktop). Transparent at the top. After 24px of scroll it becomes `--surface` at 70% opacity with a backdrop blur and a bottom hairline. It hides on scroll down and shows on scroll up.
- **Left:** a gradient "EH" monogram (32px rounded square) plus "Erfan Hemati" (the name is hidden under 640px).
- **Right:** nav links (Work, How I build, Experience, About, Contact) in 15px medium, `--muted` colour, turning `--text` on hover with a sliding underline. The current section is highlighted, tracked with IntersectionObserver.
- After the links: a `⌘K` keyboard-style button, the theme toggle, and a small primary "Get in touch" button.
- **Mobile:** a hamburger opens a full-screen overlay menu whose links slide in with a stagger.

### 1. Hero
- **Left (7 columns):**
  - an availability pill with a pulsing green dot: "Available for remote work · overlaps with EU hours" (editable in config)
  - the H1 headline (pick the best fit; keep the others in config):
    1. "I build reliable products end to end — and ship them faster with AI."
    2. "Senior full-stack engineer turning complex business problems into fast, reliable software."
    3. "Laravel, Vue, Python & AWS — shipped end to end, accelerated by AI."
  - a lead line: "Erfan Hemati · Senior Full-Stack Engineer · 8+ years · fintech, IoT and cloud platforms" (adjust to match the projects you found)
  - CTAs: primary "Get in touch" (mailto) and secondary "View my work" (scrolls down)
- **Right (5 columns):**
  - my photo in a rounded frame with a thin animated gradient border (use the placeholder for now)
  - a small floating glass card on the photo: "Currently: {{TODO: e.g. IoT telemetry on AWS}}"
- **Background:** an interactive dot-grid field on canvas, where dots gently move away from the cursor with a spring back.
  - Cap it at about 1,500 points and a device pixel ratio of 1.5.
  - Start it after first paint and pause it when off-screen.
  - Show a static gradient instead on mobile and when reduced motion is on.
- **Proof stats row under the hero:** "8+ years" · "20+ products shipped" · "3 core stacks" · "AI-native workflow". The numbers count up once on first view. Confirm the numbers in TODO.md.

### 2. Tech marquee
Show grayscale Simple Icons logos (Laravel, PHP, Vue, Nuxt, Python, FastAPI, Node.js, TypeScript, AWS, Docker, PostgreSQL, MySQL, Redis…) in one slow infinite row (about 40 seconds per loop). They gain colour on hover, and the row pauses on hover. Use only technologies that appear in my projects.

### 3. Selected work (featured projects from Phase 1)
- Show large GlowCards in rank order: the first card spans full width, the rest go in a 2-column grid.
- Each card shows:
  - a cover (screenshot in a BrowserFrame, or a placeholder)
  - a domain chip
  - the title
  - a one-line pitch
  - a **big headline metric** (e.g. "10s → under 2s", left as a `{{TODO}}` if unknown)
  - stack chips
  - "Read case study →"
- Under the cards, a **More projects** compact grid for ranks 6–12, each with a title, one line and stack chips (no pages needed).
- Add a small note: "Most of my work is private client code. Every case study is anonymised, and I'm happy to walk through the architecture on a call."

### 4. How I build: AI-accelerated engineering (very important)
This section must prove I'm a strong **prompt engineer** who uses AI agents to deliver faster without losing quality.
- **Headline:** "I use AI agents to ship faster — and I own every line they write."
- **Workflow:** five steps shown as a horizontal timeline (vertical on mobile), each with an icon and one line:
  1. **Spec**: clear requirements and acceptance criteria
  2. **Prompt**: structured context, constraints, examples and output format
  3. **Generate**: agents write code in small, reviewable diffs
  4. **Verify**: tests, types, linters, security checks and human review
  5. **Ship**: CI/CD, monitoring, post-mortems
- **TerminalDemo:** a terminal window that, when scrolled into view, types out a short agent session (prompt → plan → files changed → "✓ 42 tests passed"). It has a replay button and shows the final state instantly when reduced motion is on.
- **PromptShowcase:** a real, sanitised prompt of mine (use a cleaned-up version of the Phase 0 instructions) in a code card with a copy button. Add numbered annotation callouts explaining why each part exists: context, constraints, guardrails, output format, verification.
- **Results row:** `{{TODO: e.g. ~2–3× faster feature delivery}}` and `{{TODO: time this site took to build}}`, left as placeholders until I confirm.
- **Principles:**
  - context is everything
  - small diffs, always reviewed
  - tests are the guardrails
  - no secrets in prompts
- **Tools chips:** "Claude / Claude Code" and `{{TODO: other tools}}`.
- Link to the full page `/how-i-build`. It expands all of the above and adds a short "How this site was built" story that links to this build plan.

### 5. Skills
- Group them: Backend, Frontend, Cloud & DevOps, Data, AI & LLM, Messaging/IoT.
- Each skill links to the projects that use it ("Used in 4 projects"). Take this from the skills matrix.
- **No progress bars or percentages.**

### 6. Experience
- Show 8+ years as **domains and roles**, not a dated project list, e.g. "Fintech & crypto platforms", "IoT & telemetry", "Logistics", "AI products".
- Add 2–3 lines per domain covering what I typically own.
- **Don't show per-project dates on the site.** My résumé carries the dates.

### 7. About
- Photo (placeholder), a short first-person bio (5–6 sentences, warm and confident), and "How I work remotely":
  - async-first
  - clear written updates
  - daily stand-up notes
  - overlap with EU hours
- Languages: English, Persian.
- Leave a testimonials block in the code but **hidden** until I add real quotes. Never invent testimonials.

### 8. Contact
- A big headline: "Let's build something reliable."
- My email in large text with a **copy button** and a mailto link.
- GitHub and LinkedIn links, plus one **"Download résumé"** button pointing to a single PDF set in config. Don't publish several résumé versions on the site.
- No backend form for now.

### Footer
- Three columns:
  - monogram, one-line pitch and availability
  - nav links
  - email and social icons
- Bottom bar:
  - "© 2026 Erfan Hemati"
  - "Designed & built with Nuxt, Tailwind and AI agents — see how" (links to `/how-i-build`)
  - "Last updated: {build date}"
  - a back-to-top button
- Below everything, a huge faint outline wordmark "ERFAN HEMATI" at about 4% opacity.

### Case study page (`/work/[slug]`)
1. Hero: title, one-line pitch, chips, big cover in a BrowserFrame
2. "At a glance" strip: role, team size, duration, stack, domain
3. **Problem**: the business context in plain English
4. **What I built**: the approach and key features
5. **Architecture**: the SVG diagram (draws itself on scroll) plus 3–5 bullets on components and data flow
6. **Key engineering decisions**: trade-offs (e.g. "queue vs. cron", "per-IP rate limits")
7. **Results**: metric cards (`{{TODO}}` placeholders)
8. **How AI helped**: what I delegated to agents, and what I reviewed and verified
9. **What I'd improve next**
10. Previous/next project navigation, plus a CTA: "Want to talk about a similar project?"

Project frontmatter:
```yaml
title: ""            # public, anonymised
slug: ""
rank: 1
featured: true
domain: ""
pitch: ""
role: ""
team: "{{TODO}}"
duration: "{{TODO}}"
stack: []
headlineMetric: { value: "{{TODO}}", label: "{{TODO}}" }
cover: /images/placeholders/project-1.svg
diagram: /diagrams/<slug>.svg
```

### Extras that signal senior craft
- **⌘K / Ctrl+K command palette:** jump to a section or project, copy email, download résumé, toggle theme. Build it yourself and keep it light.
- A custom 404 page with a small terminal joke and a link home.
- `View source` link in the footer to the public repo, added later.

---

## Phase 5: Motion spec

Use GSAP + ScrollTrigger and Lenis.

**Golden rules:**
- Animate only `transform` and `opacity`.
- No scroll-jacking and no blocking loaders.
- All content is visible without JS.
- `prefers-reduced-motion` turns off everything except simple opacity fades.

| Element | Animation | Timing |
|---|---|---|
| Hero text | Lines rise from a mask (y 100% → 0), staggered | 700ms, stagger 80ms, `expo.out`, finished in under 1.2s |
| Hero photo | Fade + scale 0.96 → 1; gradient border slowly rotates | 800ms; border loop 8s |
| Hero field | Fades in after first paint; dots react to the cursor | spring, 60fps target |
| Section reveals | Fade up 24px, once | 600ms, stagger 60ms |
| Metrics | Count up when in view | 1.2s, ease-out |
| Cards | Cursor-following glow, 4px lift, ≤4° tilt | 250ms |
| Primary CTA | Magnetic pull (strength 0.3) | 300ms |
| Marquee | Linear infinite loop; pauses on hover | 40s per loop |
| Diagrams | SVG strokes draw on (stroke-dashoffset) | 1.2s |
| Terminal | Typing at about 35 characters per second, plays once, replay button | ~6s total |
| Header | Hide/show on scroll direction; blur after 24px | 250ms |
| Page transitions | Fade + 0.98 scale (View Transitions API, with Nuxt transition fallback) | 300ms |
| Micro-interactions | Hover and focus states | 150–200ms |

---

## Phase 6: Images and placeholders

- **My photo:** download a random placeholder from `https://picsum.photos/seed/portfolio-portrait/800/800` into `public/images/placeholders/profile.jpg`. With no network, generate an SVG with the initials "EH" on the accent gradient instead. Use it in the hero and About sections.
  - In README and TODO.md, add guidance for the real photo: shoulders-up, natural light, plain background, friendly expression, 1:1 crop, at least 800px.
  - Keep the photo **small to medium**, never a full-screen hero.
- **Project covers:** generate local SVG placeholders with `scripts/make-placeholders.mjs`, each a dark gradient with a subtle grid, the project's title and a BrowserFrame. Later I'll replace them with sanitised screenshots (client names and data blurred).
- **OG image:** 1200×630 with my name, title and the gradient. Also make an "EH" monogram favicon as SVG plus PNG fallbacks.
- **One place to swap everything:** every replaceable asset and personal detail (name, email, links, résumé path, photo, availability text, headline) lives in `site.config.ts`. Mark each placeholder with `REPLACE` in its filename.

---

## Phase 7: SEO, accessibility, performance

- **SEO:**
  - title: "Erfan Hemati — Senior Full-Stack Engineer (Laravel, Vue, Python, AWS)"
  - meta description
  - canonical URL, Open Graph and Twitter cards
  - JSON-LD `Person` and `WebSite`
  - `sitemap.xml` and `robots.txt`
  - indexable by my name
- **Accessibility:**
  - semantic landmarks and a skip link
  - full keyboard navigation and visible focus states
  - alt text on every image
  - AA contrast in both themes
  - reduced-motion support
- **Performance budgets (mobile):**
  - Lighthouse ≥ 95 in every category
  - LCP < 1.8s, CLS < 0.05, INP < 200ms
  - initial JS < 150KB gzipped
  - hero canvas lazy-loaded and client-only
  - images AVIF/WebP with explicit sizes

---

## Phase 8: QA and delivery

Before you say you're done:
1. `npm run generate` succeeds, then serve `.output/public` locally and test it.
2. Run Lighthouse (mobile and desktop) and an axe accessibility check. Fix issues until the budgets above pass.
3. Check:
   - widths of 320, 768, 1280 and 1920px with no horizontal scroll
   - both themes
   - reduced motion
   - keyboard-only navigation
   - no console errors
4. **Privacy sweep:** search the whole site for client names, company domains, emails other than mine, IPs and anything secret. Remove anything you find.
5. Make sure no invented metrics, testimonials or claims are left. Every unknown stays a `{{TODO}}`.

Deliver:
- the site running locally (tell me the URL and the command)
- `portfolio-projects.md` with the ranking
- `TODO.md`: every placeholder and every question for me, grouped by page, with the most important first
- `README.md`: how to run, how to edit content and case studies, how to replace the photo and screenshots, and how to deploy to GitHub Pages later (step by step, not done yet)
- a short final summary covering what you built, the featured projects, the Lighthouse scores, and the 5 most important TODOs for me
