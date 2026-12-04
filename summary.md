# Portfolio — Easy-to-Understand Project Guide (`summary.md`)

> A plain-English guide to **Rishabh Gurjar's Portfolio**: what it is, how the files are organized, how data flows from start to finish, and how the main features work behind the scenes.

---

## 1. What Is This Project?

This is a **Next.js 14 (App Router)** personal portfolio website. Think of it as a single-source-of-truth website: almost all content (bio, work experience, projects, skills, certifications) lives inside **one file** (`data/index.tsx`), and the React components simply read from that file and render the page.

It also includes a few smart server-side features:
- **Automatic project screenshot loading** from folders in `public/images/works/`
- **Smart live-link fallback** (`/go/<slug>`) so if a primary domain is down, visitors are automatically redirected to a backup URL
- **Live Resume hosting & admin uploader** (`/resume` and `/admin/resume`) backed by Vercel Blob storage, with a bundled PDF fallback (`public/RishabhGurjar.pdf`)

---

## 2. Tech Stack at a Glance

| Layer | Technology | What It's Used For |
| :--- | :--- | :--- |
| **Framework** | Next.js 14.2.3 (App Router) + React 18 | Server & client rendering, routing, API endpoints |
| **Language** | TypeScript 5 | Type-safe data models and components |
| **Styling** | Tailwind CSS 3.4 + `tailwindcss-animate` | Utility CSS, responsive layout, light/dark themes |
| **Fonts** | `@fontsource-variable/manrope` & `oswald` | Self-hosted fonts (no Google Fonts network failure at build time) |
| **Animations** | Framer Motion 11 + CSS keyframes | Hero stagger rise, navbar reveal, screenshot card fan-out & lightbox |
| **Icons** | `lucide-react`, `react-icons` | Clean UI icons and social brand icons |
| **Theme** | `next-themes` | Dark / Light mode toggle (`class`-based) |
| **Storage & Analytics** | `@vercel/blob`, `@vercel/analytics` | Resume PDF cloud storage + visitor analytics |

---

## 3. Basic Architecture & Data Flow

Here is how everything connects when someone visits the site:

```
  [ data/index.tsx ]  <─── Single source of truth (bio, projects, experience, skills, certs)
          │
          ▼
  [ app/page.tsx ]  (Server Component)
    ├── Reads `works` from data/index.tsx
    ├── Calls `lib/getProjectImages.ts` ──► scans `public/images/works/<folder>`
    └── Passes everything into page sections:
          ├── FloatingNav       (top pill navbar; shows GitHub/LinkedIn/Resume after scrolling past hero)
          ├── HeroSection       (name, role, tagline, action buttons, profile photo)
          ├── StatsStrip        (4-card metric bar)
          ├── Experience        (featured Accenture role + timeline + education)
          ├── Works             (featured ProjectCards + "More projects" collapsible list)
          ├── Skills            (grouped tech stack pills)
          ├── Certifications    (Claude certifications with Credly links & PDF links)
          └── About & Footer    (summary highlights + contact CTA)
```

### Key Flows Explained Simply

1. **Home Page Load (`app/page.tsx`)**
   - `app/layout.tsx` wraps the whole app with the `Manrope` font, `ThemeProvider` (defaults to `dark`), the floating `ToggleButton` (theme switcher), `Footer`, and `Analytics`.
   - `app/page.tsx` runs on the server, reads `works` from `data/index.tsx`, and runs `getProjectImages(project.imageFolder)` to automatically find up to 5 screenshots in `public/images/works/<folder>` sorted alphabetically (the first image becomes the cover).
   - It then renders all sections in order: Hero → Stats → Experience → Projects → Skills → Certifications → About.

2. **Interactive Project Cards (`components/ui/bento-grid.tsx` & `components/project-card-stack.tsx`)**
   - Each featured project renders inside a browser-styled card (`ProjectCard`).
   - If a project has 2+ screenshots, `ProjectCardStack` stacks them on top of each other. On desktop hover, the cards fan out in an arc; clicking any screenshot opens a full-screen **Lightbox** modal (with `Esc` and Left/Right arrow keyboard navigation).
   - Projects marked `featured: false` appear inside the expandable **"More projects"** dropdown below the main grid.

3. **Smart Live Demo Redirect (`/go/[slug]`)**
   - When a project has multiple `liveUrls` (like SnapLink with `bauna.xyz` and `bauna.vercel.app`), `liveHref()` points to `/go/<slug>`.
   - `app/go/[slug]/route.ts` checks each URL in order (with a 2.5-second timeout) and `307` redirects the visitor to the first healthy URL.
   - If a project has only 1 live URL, it links directly. If it has none (like a browser extension), only the GitHub link is shown.

4. **Experience Detail Pages (`/experience/[id]`)**
   - Clicking **"All 5 impacts"** on a featured role navigates to `/experience/accenture` (`app/experience/[id]/page.tsx`).
   - Next.js pre-generates these pages at build time using `generateStaticParams()` from `experience` in `data/index.tsx`.

5. **Resume System (`/resume`, `/admin/resume`, `/api/resume`)**
   - Visiting `/resume` runs `app/resume/route.ts` (`force-dynamic`, never cached).
   - It checks Vercel Blob (`lib/resume.ts`) for the newest PDF in `resume/`. If found, it streams (private store) or redirects (public store) to it. If Blob isn't configured or has no uploads yet, it redirects to the bundled `public/RishabhGurjar.pdf`.
   - You can upload a new PDF anytime at `/admin/resume`, which verifies `RESUME_ADMIN_PASSWORD` in `/api/resume`, validates the file is a real PDF (≤ 4 MB), uploads it to Vercel Blob, and deletes older resume blobs.

6. **Social Share Preview (`/opengraph-image`)**
   - `app/opengraph-image.tsx` uses the Edge runtime (`next/og`) to dynamically draw a `1200×630` PNG card when you share the portfolio URL on LinkedIn, WhatsApp, or Slack.

---

## 4. File System Map

```
Portfolio/
├── app/                              # Next.js App Router pages & API routes
│   ├── layout.tsx                    # Root HTML, fonts, theme provider, metadata, footer, analytics
│   ├── page.tsx                      # Home page: loads screenshots & composes all sections
│   ├── globals.css                   # Tailwind base + light/dark HSL color variables (charcoal + amber)
│   ├── opengraph-image.tsx           # Edge-rendered social preview image (1200×630)
│   ├── experience/[id]/page.tsx      # Dynamic detail page for each experience entry
│   ├── go/[slug]/route.ts            # Smart redirect checking liveUrls in priority order
│   ├── resume/route.ts               # Serves newest resume PDF from Vercel Blob or /public fallback
│   ├── api/resume/route.ts           # Password-protected POST endpoint to upload a new resume PDF
│   └── admin/resume/
│       ├── page.tsx                  # Admin UI to check live resume status & upload new PDF
│       └── upload-form.tsx           # Client form handling multipart upload to /api/resume
│
├── components/                       # Page sections & UI building blocks
│   ├── hero-backdrop.tsx             # Subtle fixed 56px background grid + top-right amber radial glow
│   ├── hero-section.tsx              # Intro, availability pill, stack tags, CTAs, portrait photo
│   ├── stats-strip.tsx               # 4-metric proof strip right below the hero
│   ├── experience-section.tsx        # Featured role card, earlier timeline, education card
│   ├── works-section.tsx             # Featured projects grid + collapsible "More projects" list
│   ├── project-card-stack.tsx        # Stacked screenshots, hover fan animation & fullscreen lightbox
│   ├── skills.tsx                    # Categorized tech stack cards
│   ├── certifications-section.tsx    # Anthropic Claude certification cards (Credly + PDF links)
│   ├── about-section.tsx             # Summary paragraphs + 3 core highlight cards
│   ├── section-heading.tsx           # Numbered chapter headings (e.g., "02 · PROJECTS")
│   ├── footer.tsx                    # Contact section CTA + copyright & back-to-top bar
│   ├── theme-provider.tsx            # Wrapper around next-themes
│   ├── toggle-theme.tsx              # Floating bottom-right light/dark mode button
│   └── ui/
│       ├── bento-grid.tsx            # ProjectCard, LiveBadge, StatusNote, liveHref helper
│       ├── button.tsx                # Reusable Radix/CVA button primitive
│       ├── floating-navbar.tsx       # Top pill navbar with scroll-aware action buttons
│       └── tech-tag.tsx              # Mono amber TechTag pill and Bullet list item
│
├── data/
│   ├── index.tsx                     # ★ Main content file: personalInfo, navItems, stats, works, experience, skills, certifications
│   └── constants/fonts.ts            # Local font loaders (Manrope & Oswald)
│
├── lib/
│   ├── dom-ids.ts                    # Shared DOM ID constant (`hero-actions`) for navbar scroll detection
│   ├── getProjectImages.ts           # Server helper reading up to 5 images per project folder
│   ├── resume.ts                     # Vercel Blob helpers to locate newest uploaded resume PDF
│   └── utils.ts                      # `cn()` Tailwind class-merge utility
│
├── public/                           # Static assets served directly at `/`
│   ├── profile.jpg                   # Hero portrait photo
│   ├── Accenture-Logo.png            # Company logo for Experience section
│   ├── RishabhGurjar.pdf             # Bundled fallback resume PDF
│   ├── Certification/                # PDF copies of Claude certifications
│   └── images/works/                 # Project screenshot folders (Snaplink, Verdikt, Pathway, Void)
│
├── next.config.mjs                   # Next.js config
├── tailwind.config.ts                # Custom colors, shadows (`shadow-glow`), and `rise` animation
├── tsconfig.json                     # TypeScript config (`@/*` path alias)
├── package.json                      # Dependencies & scripts (`dev`, `build`, `start`, `lint`)
├── summary.md                        # This plain-English architecture & flow guide
└── work.md                           # Timestamped changelog of work done in this repository
```

---

## 5. How to Run & Update Locally

### Start Local Development Server
```bash
npm install
npm run dev
```
Open `http://localhost:3000` in your browser.

### Verify Production Build & Lint
```bash
npm run lint
npm run build
```

### Quick Guide to Common Edits
- **Add a new project**:
  1. Create a folder under `public/images/works/<FolderName>/` and add up to 5 screenshots (alphabetically first image = cover).
  2. Add a new object to `works` in `data/index.tsx` (`featured: true` for a full card, `featured: false` for the "More projects" drawer).
- **Update experience, skills, or certifications**: Edit `experience`, `skillGroups`, or `certifications` in `data/index.tsx`.
- **Update resume without redeploying**: Visit `/admin/resume` on the deployed site and upload a PDF (≤ 4 MB) using `RESUME_ADMIN_PASSWORD`.
