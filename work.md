# Work Log (`work.md`)

A chronological log of all changes, additions, and verifications performed in this portfolio repository, recorded with local date and time (IST / UTC+05:30).

---

## 2026-12-01

### 09:57 IST — Portfolio Codebase Scan & Documentation Setup
- **Scanned** the full Next.js 14 portfolio repository (`app/`, `components/`, `data/`, `lib/`, `public/`, `tailwind.config.ts`).
- **Created** [`summary.md`](./summary.md) explaining the portfolio's purpose, tech stack, data flow, routing (`/go/[slug]`, `/resume`, `/admin/resume`, `/experience/[id]`), file system layout, and local editing workflow in plain language.
- **Created** [`work.md`](./work.md) to track all ongoing work with dates and timestamps.

### 10:00 IST — Added VOID Chrome New Tab Project (`void-newtab`)
- **Inspected** source project at `C:\Users\hp\Downloads\VOID-Chrome-New-Tab\void-newtab` (`summary.md`, `README.md`, `changes.md`, `package.json`, `public/manifest.json`, `src/lib/void/logic.ts`).
- **Copied** 4 screenshots from `void-newtab/assets/screenshots/` into `public/images/works/Void/`:
  - `void.jpg` (Dashboard view — cover image)
  - `void_2.png` (Minimal Dark mode)
  - `void_3.png` (Focus Mode / Pomodoro timer)
  - `void_4.jpg` (Zen Mode)
- **Updated** `data/index.tsx` to add **VOID** (`slug: "void"`, `featured: true`, `statusNote: "Chrome Extension"`) with GitHub repository link (`https://github.com/rishabhgjr10/void-newtab`), technical highlights, and tech stack tags.
- **Updated** `components/ui/bento-grid.tsx` and `components/works-section.tsx` so projects without a hosted web URL (`liveUrls: []`, such as browser extensions) omit the "Live demo" link instead of rendering a `#` placeholder and only show the green "Live" badge when a live URL exists.
- **Held** changes locally without committing or pushing to Git, pending local verification by the user.

### 10:03 IST — Local Verification
- **Ran** `npm run lint` (`next lint`): passed with no ESLint warnings or errors.
- **Ran** `npm run build` (`next build`): compiled, type-checked, and generated static pages (`10/10`) cleanly.

### 10:17 IST — Single-Row 3-Column Project Card Layout
- **Updated** `components/works-section.tsx` grid from `gap-8 md:grid-cols-2` to `gap-6 md:grid-cols-2 lg:grid-cols-3` so all 3 featured projects (**SnapLink**, **Verdikt**, **VOID**) sit side-by-side in a single row on desktop.
- **Adjusted** `components/ui/bento-grid.tsx` card padding, title size (`text-2xl`), highlight text sizing (`text-[13px]`), and spacing so the 3-column cards stay balanced and compact.
- **Tuned** `components/project-card-stack.tsx` fan-out spacing (`FAN_X_STEP = 24`, `FAN_ROTATE_STEP = 6`) and responsive image `sizes` (`360px` on `lg`) to fit 3-column cards cleanly on hover.
- **Verified** with `npm run lint` (0 errors/warnings) and `npm run build` (`10/10` static pages generated cleanly).

---

## 2026-12-04

### 20:41 IST — Committed & Pushed Changes to GitHub
- **Staged** `summary.md`, `work.md`, `data/index.tsx`, `components/works-section.tsx`, `components/ui/bento-grid.tsx`, `components/project-card-stack.tsx`, and `public/images/works/Void/`.
- **Committed and pushed** to `origin/main` (`https://github.com/rishabhgjr10/Portfolio.git`) after user review.
