# Isabella Gomez Studios — Portfolio Site Design Spec

**Date:** 2026-03-31
**Stack:** Next.js 16.2.2 (App Router) · React 19 · Tailwind CSS v4 · TypeScript
**Reference:** https://isabellagomezstudios.my.canva.site/

---

## Scope

Build the homepage and contact page of Isabella Gomez's architecture portfolio site, plus stub out the project content directory. Project pages themselves are out of scope for this iteration.

### In scope
- Root layout with nav and analytics
- Homepage (`/`)
- Contact page (`/contact`)
- `content/projects/` directory with 3 sample MDX stubs (no rendering)
- `next.config.ts` remote image config
- `@vercel/analytics` wiring

### Out of scope
- `/projects/[slug]` page implementation
- MDX rendering / lightbox / PDF viewer
- `/about` page (dropped)

---

## Routes

| Route | Component | Notes |
|-------|-----------|-------|
| `/` | `app/page.tsx` | Hero + name strip + about section |
| `/contact` | `app/contact/page.tsx` | CV layout |
| `/projects/[slug]` | directory exists, no `page.tsx` yet | — |

---

## Navigation

- Fixed top bar, white background (`bg-white`), `z-50`
- Right-aligned links: **Home · Portfolio ▾ · Contact**
- Active page: `font-bold`
- Portfolio link: hover dropdown listing project titles, each linking to `/projects/[slug]`. Pages 404 for now — that's expected.
- Project list is read from `content/projects/` on the server (in `app/layout.tsx`) and passed as a `projects` prop to `<Nav />`.
- Mobile: hamburger menu collapses nav links (simple toggle, no animation library)
- Component: `components/Nav.tsx` — client component (needs `useState` for dropdown/hamburger). Receives `projects: {slug: string, title: string}[]` as prop.

---

## Homepage (`/`)

### Section 1 — Hero image
- Full-width, `60vh` min-height, `object-cover object-center`
- Image: Unsplash architecture photo (courtyard/brick building matching original)
- No text overlay
- Uses `next/image` with `fill` prop inside a relative container

### Section 2 — Name strip
- White background, `border-b border-gray-200`
- Two-column flex (`items-start gap-8 px-8 py-6 md:px-16`)
- Left: "Isabella Gomez" — `font-bold text-3xl md:text-4xl tracking-tight`
- Right: "DESIGN,\nARCHITECTURE,\n& EVERYTHING IN BETWEEN" — `text-xs uppercase tracking-widest leading-relaxed text-gray-700`, line breaks preserved

### Section 3 — About section
- Background: sage green `#6b7356`
- Full-width, `px-8 py-16 md:px-24`
- Two-column flex on md+, single column on mobile
- **Left column**: circular profile photo
  - Container: `w-48 h-48` circle with `overflow-hidden rounded-full ring-4 ring-[#4a5240]`
  - Dot grid decoration: a `div` positioned absolutely behind the photo circle, using CSS `background-image: radial-gradient(circle, #4a5240 1px, transparent 1px)` with `background-size: 12px 12px`
  - Photo: Unsplash portrait placeholder, CSS `filter: grayscale(100%)`
- **Right column**:
  - "About Me" — `text-4xl font-light text-black mb-6`
  - Para 1: "**Isabella Gomez** is a 5th-year architecture student at the City College of New York. Raised in Brooklyn, NY, where the melting pot of architecture ignited her interest in the career."
  - Para 2: "Throughout her time at City College, she has discovered a passion for **design-build projects, sustainability, and adaptive reuse**, which she translates into her academics and practice."
  - Text color: `text-gray-900`, `text-base leading-relaxed`

---

## Contact Page (`/contact`)

Background: light gray `#e8e8e8` (full page via layout or body class)

### Layout
Three-column grid on desktop (`grid-cols-[1fr_2fr_1.5fr]`), stacked on mobile.
Outer padding: `px-8 py-16 md:px-16`.

### Left column — CV header + contacts
- "CV" — `text-6xl font-light text-gray-400 mb-12`
- "contacts" — `text-sm text-gray-400 tracking-widest uppercase mb-4`
- Contact items (icon + text):
  - Email icon + `isabellag7802@gmail.com`
  - Phone icon + `(718) 644 - 3630`
  - LinkedIn icon + "LinkedIn" (link)
- Icons: inline SVG — no icon library

### Middle column — Experience
- "EXPERIENCE" — `text-xs text-gray-400 tracking-widest uppercase mb-6`
- Five entries, each: company name (`font-semibold text-sm`), role (`italic text-sm text-gray-500`), dates (`text-sm text-gray-500 text-right`)
  1. NYC School Construction Authority · Construction Management Intern · 10/25 – Present
  2. STUDIOS Architecture · Architecture Design Intern · 06/25 – 09/25
  3. City College Digital Fabrication and Woodshop · Teaching Assistant · 09/24 – 12/24
  4. Department of City Planning · Urban Design Intern · 06/24 – 08/24
  5. TallerKEN – Fundamental Design Build Initiative · Design Intern · 06/23 – 08/23

### Right column — Skills & more
Four subsections, each with a heading (`text-sm text-gray-400 tracking-widest lowercase mb-2`) and a bullet list (`text-sm text-gray-700`):

- **skills**: Rhino, Adobe Suite, Revit, Autocad, Bluebeam, Twinmotion, Lumion, Laser cutting, 3D Printing, Sefaria
- **extracurriculars**: CCNY Green Club (President & Beekeeper), NOMAS (Secretary & Graphics), AIAS (FBD Project Manager), CCNY Track & Field
- **awards**: AIA Staten Island College Scholarship, NAMC NY Tristate Award, Dean's List ×6
- **certificates**: OSHA 10-hour construction safety, LEED GA (in progress)

---

## Content Directory Structure

```
content/
  projects/
    adaptive-reuse-brooklyn/
      index.mdx       ← frontmatter stub only
      assets/         ← empty placeholder
    urban-infill-harlem/
      index.mdx
      assets/
    sustainable-pavilion/
      index.mdx
      assets/
```

### MDX frontmatter shape (index.mdx)
```yaml
---
title: "Adaptive Reuse — Brooklyn Warehouse"
description: "Conversion of a 19th-century warehouse into mixed-use residential and studio space."
year: 2024
category: "Adaptive Reuse"
coverImage: "https://images.unsplash.com/..."
pdfUrl: ""
---
```

Body: single placeholder paragraph. No rendering code needed yet.

---

## Root Layout (`app/layout.tsx`)

- Imports Geist Sans (already configured)
- Renders `<Nav />` above `{children}`
- Renders `<Analytics />` from `@vercel/analytics/react`
- Metadata: title "Isabella Gomez Studios", description "Design, Architecture, & Everything In Between"

---

## next.config.ts

```ts
images: {
  remotePatterns: [
    { protocol: 'https', hostname: 'images.unsplash.com' },
    { protocol: 'https', hostname: 'plus.unsplash.com' },
  ]
}
```

---

## globals.css

Tailwind v4 — keep `@import "tailwindcss"` directive. Extend `@theme` block:
```css
@theme inline {
  --color-sage: #6b7356;
  --color-sage-dark: #4a5240;
}
```
Remove dark-mode media query (site is light-only).

---

## Key Next.js 16 API Notes

- `params` in dynamic routes is `Promise<{slug: string}>` — must be awaited (not relevant until project pages are built, but noted for when they are)
- `PageProps<'/blog/[slug]'>` helper available globally
- `next build` no longer runs the linter — run separately via `npm run lint`
- Turbopack is the default dev bundler

---

## Dependencies to Install

```bash
npm install @vercel/analytics
```

No other new dependencies. MDX libraries deferred to project-page iteration.
