# Isabella Gomez Studios — Homepage & Contact Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the homepage (hero + name strip + about section) and contact/CV page, wired up with @vercel/analytics and a Nav component that reads project stubs from the filesystem.

**Architecture:** All pages are server components. A single client component (`Nav`) handles the portfolio dropdown and mobile hamburger; it receives the project list as a prop from the server root layout. Project metadata is read from `content/projects/` via a `lib/projects.ts` helper using Node `fs` — no CMS, no MDX rendering yet.

**Tech Stack:** Next.js 16.2.2 (App Router), React 19, Tailwind CSS v4, TypeScript, @vercel/analytics

---

## File Map

| File | Action | Responsibility |
|------|--------|----------------|
| `next.config.ts` | Modify | Add Unsplash remote image patterns |
| `app/globals.css` | Modify | Add sage color tokens, remove dark mode |
| `app/layout.tsx` | Modify | Metadata, Nav, Analytics |
| `app/page.tsx` | Modify | Homepage: hero, name strip, about |
| `app/contact/page.tsx` | Create | CV layout: experience, skills, contacts |
| `components/Nav.tsx` | Create | Client nav with dropdown + hamburger |
| `lib/projects.ts` | Create | Read project slugs + titles from filesystem |
| `content/projects/adaptive-reuse-brooklyn/index.mdx` | Create | Project stub |
| `content/projects/urban-infill-harlem/index.mdx` | Create | Project stub |
| `content/projects/sustainable-pavilion/index.mdx` | Create | Project stub |
| `content/projects/*/assets/.gitkeep` | Create | Empty asset folder placeholders |

---

## Task 1: Install @vercel/analytics

**Files:**
- Modify: `package.json` (via npm install)

- [ ] **Step 1: Install the package**

```bash
npm install @vercel/analytics
```

Expected output: package added to `dependencies` in `package.json`.

- [ ] **Step 2: Verify install**

```bash
node -e "require('@vercel/analytics')"
```

Expected: no error.

- [ ] **Step 3: Commit**

```bash
git add package.json package-lock.json
git commit -m "feat: install @vercel/analytics"
```

---

## Task 2: Configure next.config.ts and globals.css

**Files:**
- Modify: `next.config.ts`
- Modify: `app/globals.css`

- [ ] **Step 1: Update next.config.ts**

Replace the entire file with:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: "https", hostname: "images.unsplash.com" },
      { protocol: "https", hostname: "plus.unsplash.com" },
    ],
  },
};

export default nextConfig;
```

- [ ] **Step 2: Update globals.css**

Replace the entire file with:

```css
@import "tailwindcss";

:root {
  --background: #ffffff;
  --foreground: #171717;
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --font-sans: var(--font-geist-sans);
  --color-sage: #6b7356;
  --color-sage-dark: #4a5240;
}

body {
  background: var(--background);
  color: var(--foreground);
}
```

- [ ] **Step 3: Verify dev server starts without errors**

```bash
npm run dev
```

Expected: server starts at http://localhost:3000, no compilation errors in terminal.

Stop the server (Ctrl+C).

- [ ] **Step 4: Commit**

```bash
git add next.config.ts app/globals.css
git commit -m "feat: configure remote images and add sage color tokens"
```

---

## Task 3: Create content/projects stubs

**Files:**
- Create: `content/projects/adaptive-reuse-brooklyn/index.mdx`
- Create: `content/projects/adaptive-reuse-brooklyn/assets/.gitkeep`
- Create: `content/projects/urban-infill-harlem/index.mdx`
- Create: `content/projects/urban-infill-harlem/assets/.gitkeep`
- Create: `content/projects/sustainable-pavilion/index.mdx`
- Create: `content/projects/sustainable-pavilion/assets/.gitkeep`

- [ ] **Step 1: Create adaptive-reuse-brooklyn stub**

Create `content/projects/adaptive-reuse-brooklyn/index.mdx`:

```mdx
---
title: "Adaptive Reuse — Brooklyn Warehouse"
description: "Conversion of a 19th-century warehouse into mixed-use residential and studio space."
year: 2024
category: "Adaptive Reuse"
coverImage: "https://images.unsplash.com/photo-1486325212027-8081e485255e?w=1600&q=80"
pdfUrl: ""
---

Placeholder content for the Adaptive Reuse Brooklyn Warehouse project.
```

Create `content/projects/adaptive-reuse-brooklyn/assets/.gitkeep`:

```
```

(empty file)

- [ ] **Step 2: Create urban-infill-harlem stub**

Create `content/projects/urban-infill-harlem/index.mdx`:

```mdx
---
title: "Urban Infill — Harlem Mixed-Use"
description: "A compact mixed-use infill building responding to the scale and rhythm of 125th Street."
year: 2024
category: "Urban Design"
coverImage: "https://images.unsplash.com/photo-1480714378408-67cf0d13bc1b?w=1600&q=80"
pdfUrl: ""
---

Placeholder content for the Urban Infill Harlem project.
```

Create `content/projects/urban-infill-harlem/assets/.gitkeep`:

```
```

(empty file)

- [ ] **Step 3: Create sustainable-pavilion stub**

Create `content/projects/sustainable-pavilion/index.mdx`:

```mdx
---
title: "Sustainable Pavilion"
description: "A net-zero pavilion for the CCNY campus using mass timber and passive ventilation."
year: 2023
category: "Sustainability"
coverImage: "https://images.unsplash.com/photo-1518005020951-eccb494ad742?w=1600&q=80"
pdfUrl: ""
---

Placeholder content for the Sustainable Pavilion project.
```

Create `content/projects/sustainable-pavilion/assets/.gitkeep`:

```
```

(empty file)

- [ ] **Step 4: Commit**

```bash
git add content/
git commit -m "feat: add project content stubs with frontmatter"
```

---

## Task 4: Create lib/projects.ts

**Files:**
- Create: `lib/projects.ts`

- [ ] **Step 1: Create the file**

Create `lib/projects.ts`:

```ts
import fs from "fs";
import path from "path";

export interface ProjectMeta {
  slug: string;
  title: string;
}

export function getProjects(): ProjectMeta[] {
  const projectsDir = path.join(process.cwd(), "content", "projects");

  if (!fs.existsSync(projectsDir)) {
    return [];
  }

  const entries = fs.readdirSync(projectsDir);
  const slugs = entries.filter((entry) =>
    fs.statSync(path.join(projectsDir, entry)).isDirectory()
  );

  return slugs.map((slug) => {
    const mdxPath = path.join(projectsDir, slug, "index.mdx");
    const content = fs.readFileSync(mdxPath, "utf8");
    const match = content.match(/^title:\s*["']?(.+?)["']?\s*$/m);
    const title = match ? match[1] : slug;
    return { slug, title };
  });
}
```

- [ ] **Step 2: Verify it compiles**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add lib/projects.ts
git commit -m "feat: add getProjects() filesystem helper"
```

---

## Task 5: Create components/Nav.tsx

**Files:**
- Create: `components/Nav.tsx`

- [ ] **Step 1: Create the component**

Create `components/Nav.tsx`:

```tsx
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";
import { useState } from "react";
import type { ProjectMeta } from "@/lib/projects";

interface NavProps {
  projects: ProjectMeta[];
}

export default function Nav({ projects }: NavProps) {
  const pathname = usePathname();
  const [mobileOpen, setMobileOpen] = useState(false);
  const [portfolioOpen, setPortfolioOpen] = useState(false);

  const linkCls = (href: string) =>
    `text-sm transition-opacity hover:opacity-60 ${
      pathname === href ? "font-bold" : "font-normal"
    }`;

  return (
    <nav className="fixed top-0 left-0 right-0 z-50 bg-white">
      {/* Desktop */}
      <div className="hidden md:flex items-center justify-end gap-8 px-16 py-4">
        <Link href="/" className={linkCls("/")}>
          Home
        </Link>

        <div
          className="relative"
          onMouseEnter={() => setPortfolioOpen(true)}
          onMouseLeave={() => setPortfolioOpen(false)}
        >
          <button
            className={`text-sm transition-opacity hover:opacity-60 flex items-center gap-1 ${
              pathname.startsWith("/projects") ? "font-bold" : "font-normal"
            }`}
          >
            Portfolio <span className="text-xs leading-none">▾</span>
          </button>

          {portfolioOpen && projects.length > 0 && (
            <div className="absolute right-0 top-full mt-1 bg-white border border-gray-200 shadow-sm min-w-52">
              {projects.map((p) => (
                <Link
                  key={p.slug}
                  href={`/projects/${p.slug}`}
                  className="block px-4 py-2 text-sm hover:bg-gray-50 transition-colors whitespace-nowrap"
                >
                  {p.title}
                </Link>
              ))}
            </div>
          )}
        </div>

        <Link href="/contact" className={linkCls("/contact")}>
          Contact
        </Link>
      </div>

      {/* Mobile header row */}
      <div className="flex md:hidden items-center justify-end px-8 py-4">
        <button
          onClick={() => setMobileOpen((v) => !v)}
          aria-label="Toggle menu"
          className="flex flex-col gap-1.5 p-1"
        >
          <span className="w-5 h-px bg-black block" />
          <span className="w-5 h-px bg-black block" />
          <span className="w-5 h-px bg-black block" />
        </button>
      </div>

      {/* Mobile drawer */}
      {mobileOpen && (
        <div className="md:hidden bg-white border-t border-gray-100 px-8 pb-6 flex flex-col gap-4">
          <Link
            href="/"
            className={linkCls("/")}
            onClick={() => setMobileOpen(false)}
          >
            Home
          </Link>

          <div>
            <p className="text-sm text-gray-400 mb-2">Portfolio</p>
            {projects.map((p) => (
              <Link
                key={p.slug}
                href={`/projects/${p.slug}`}
                className="block text-sm pl-4 py-1 hover:opacity-60 transition-opacity"
                onClick={() => setMobileOpen(false)}
              >
                {p.title}
              </Link>
            ))}
          </div>

          <Link
            href="/contact"
            className={linkCls("/contact")}
            onClick={() => setMobileOpen(false)}
          >
            Contact
          </Link>
        </div>
      )}
    </nav>
  );
}
```

- [ ] **Step 2: Verify it compiles**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/Nav.tsx
git commit -m "feat: add Nav client component with portfolio dropdown and mobile hamburger"
```

---

## Task 6: Update root layout

**Files:**
- Modify: `app/layout.tsx`

- [ ] **Step 1: Replace app/layout.tsx**

```tsx
import type { Metadata } from "next";
import { Geist } from "next/font/google";
import "./globals.css";
import Nav from "@/components/Nav";
import { Analytics } from "@vercel/analytics/react";
import { getProjects } from "@/lib/projects";

const geist = Geist({
  variable: "--font-geist-sans",
  subsets: ["latin"],
});

export const metadata: Metadata = {
  title: "Isabella Gomez Studios",
  description: "Design, Architecture, & Everything In Between",
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  const projects = getProjects();

  return (
    <html lang="en" className={`${geist.variable} antialiased`}>
      <body className="min-h-screen">
        <Nav projects={projects} />
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

- [ ] **Step 2: Verify dev server loads without errors**

```bash
npm run dev
```

Visit http://localhost:3000 — expect a mostly-blank page with the Nav visible at top right showing "Home · Portfolio ▾ · Contact". Hover Portfolio — expect dropdown with 3 project titles.

Stop the server.

- [ ] **Step 3: Commit**

```bash
git add app/layout.tsx
git commit -m "feat: wire up Nav, Analytics, and metadata in root layout"
```

---

## Task 7: Build the homepage

**Files:**
- Modify: `app/page.tsx`

- [ ] **Step 1: Replace app/page.tsx**

```tsx
import Image from "next/image";

export default function HomePage() {
  return (
    <main className="pt-16">
      {/* Hero image */}
      <section className="relative w-full" style={{ minHeight: "60vh" }}>
        <Image
          src="https://images.unsplash.com/photo-1486325212027-8081e485255e?w=1600&q=80"
          alt="Architecture exterior"
          fill
          className="object-cover object-center"
          priority
        />
      </section>

      {/* Name strip */}
      <section className="flex items-start justify-between gap-8 px-8 py-6 md:px-16 border-b border-gray-200 bg-white">
        <h1 className="font-bold text-3xl md:text-4xl tracking-tight shrink-0">
          Isabella Gomez
        </h1>
        <p className="text-xs uppercase tracking-widest leading-relaxed text-gray-700 text-right">
          DESIGN,
          <br />
          ARCHITECTURE,
          <br />& EVERYTHING IN BETWEEN
        </p>
      </section>

      {/* About section */}
      <section className="bg-[#6b7356] px-8 py-16 md:px-24">
        <div className="flex flex-col md:flex-row items-start gap-12 md:gap-20 max-w-5xl mx-auto">
          {/* Circular photo with dot grid */}
          <div className="relative flex-shrink-0 w-48 h-48">
            {/* Dot grid decoration */}
            <div
              className="absolute -top-6 -left-6 w-56 h-56 rounded-full"
              style={{
                backgroundImage:
                  "radial-gradient(circle, #4a5240 1px, transparent 1px)",
                backgroundSize: "12px 12px",
              }}
            />
            {/* Photo */}
            <div className="relative w-48 h-48 rounded-full overflow-hidden ring-4 ring-[#4a5240]">
              <Image
                src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=400&q=80"
                alt="Isabella Gomez"
                fill
                className="object-cover grayscale"
              />
            </div>
          </div>

          {/* Bio text */}
          <div className="max-w-lg">
            <h2 className="text-4xl font-light text-black mb-6">About Me</h2>
            <p className="text-base leading-relaxed text-gray-900 mb-4">
              <strong>Isabella Gomez</strong> is a 5<sup>th</sup>-year
              architecture student at the City College of New York. Raised in
              Brooklyn, NY, where the melting pot of architecture ignited her
              interest in the career.
            </p>
            <p className="text-base leading-relaxed text-gray-900">
              Throughout her time at City College, she has discovered a passion
              for{" "}
              <strong>
                design-build projects, sustainability, and adaptive reuse
              </strong>
              , which she translates into her academics and practice.
            </p>
          </div>
        </div>
      </section>
    </main>
  );
}
```

- [ ] **Step 2: Verify in browser**

```bash
npm run dev
```

Visit http://localhost:3000. Check:
- Nav visible at top right
- Hero image fills width below nav
- Name strip shows "Isabella Gomez" left, tagline right
- Sage green about section with circular photo and bio text

Stop the server.

- [ ] **Step 3: Commit**

```bash
git add app/page.tsx
git commit -m "feat: build homepage with hero, name strip, and about section"
```

---

## Task 8: Build the contact page

**Files:**
- Create: `app/contact/page.tsx`

- [ ] **Step 1: Create app/contact/page.tsx**

```tsx
export default function ContactPage() {
  const experience = [
    {
      company: "NYC School Construction Authority",
      role: "Construction Management Intern",
      dates: "10/25 – Present",
    },
    {
      company: "STUDIOS Architecture",
      role: "Architecture Design Intern",
      dates: "06/25 – 09/25",
    },
    {
      company: "City College Digital Fabrication and Woodshop",
      role: "Teaching Assistant",
      dates: "09/24 – 12/24",
    },
    {
      company: "Department of City Planning",
      role: "Urban Design Intern",
      dates: "06/24 – 08/24",
    },
    {
      company: "TallerKEN – Fundamental Design Build Initiative",
      role: "Design Intern",
      dates: "06/23 – 08/23",
    },
  ];

  const rightColumn = [
    {
      heading: "skills",
      items: [
        "Rhino",
        "Adobe Suite",
        "Revit",
        "Autocad",
        "Bluebeam",
        "Twinmotion",
        "Lumion",
        "Laser cutting",
        "3D Printing",
        "Sefaria",
      ],
    },
    {
      heading: "extracurriculars",
      items: [
        "CCNY Green Club — President & Beekeeper",
        "NOMAS — Secretary & Graphics",
        "AIAS — FBD Project Manager",
        "CCNY Track & Field",
      ],
    },
    {
      heading: "awards",
      items: [
        "AIA Staten Island College Scholarship",
        "NAMC NY Tristate Award",
        "Dean's List ×6",
      ],
    },
    {
      heading: "certificates",
      items: ["OSHA 10-hour construction safety", "LEED GA (in progress)"],
    },
  ];

  return (
    <main className="min-h-screen pt-16" style={{ backgroundColor: "#e8e8e8" }}>
      <div className="px-8 py-16 md:px-16">
        <div className="grid grid-cols-1 md:grid-cols-[1fr_2fr_1.5fr] gap-12 md:gap-8">

          {/* Left: CV title + contacts */}
          <div>
            <h1 className="text-6xl font-light text-gray-400 mb-12">CV</h1>
            <p className="text-sm text-gray-400 tracking-widest uppercase mb-4">
              contacts
            </p>
            <ul className="space-y-3">
              <li className="flex items-center gap-3">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  className="w-4 h-4 text-gray-500 shrink-0"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  strokeWidth="2"
                  strokeLinecap="round"
                  strokeLinejoin="round"
                >
                  <rect x="2" y="4" width="20" height="16" rx="2" />
                  <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
                </svg>
                <span className="text-sm text-gray-700">
                  isabellag7802@gmail.com
                </span>
              </li>
              <li className="flex items-center gap-3">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  className="w-4 h-4 text-gray-500 shrink-0"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  strokeWidth="2"
                  strokeLinecap="round"
                  strokeLinejoin="round"
                >
                  <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12a19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 3.6 1.18h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L7.91 8.7a16 16 0 0 0 6 6l.95-.95a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z" />
                </svg>
                <span className="text-sm text-gray-700">(718) 644 - 3630</span>
              </li>
              <li className="flex items-center gap-3">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  className="w-4 h-4 text-gray-500 shrink-0"
                  viewBox="0 0 24 24"
                  fill="currentColor"
                >
                  <path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z" />
                  <rect x="2" y="9" width="4" height="12" />
                  <circle cx="4" cy="4" r="2" />
                </svg>
                <a
                  href="https://linkedin.com/in/isabellagomez"
                  target="_blank"
                  rel="noopener noreferrer"
                  className="text-sm text-blue-600 hover:underline"
                >
                  LinkedIn
                </a>
              </li>
            </ul>
          </div>

          {/* Middle: Experience */}
          <div>
            <p className="text-xs text-gray-400 tracking-widest uppercase mb-6">
              Experience
            </p>
            <ul className="space-y-6">
              {experience.map(({ company, role, dates }) => (
                <li key={company} className="flex items-start justify-between gap-4">
                  <div>
                    <p className="font-semibold text-sm text-gray-800">
                      {company}
                    </p>
                    <p className="italic text-sm text-gray-500">{role}</p>
                  </div>
                  <span className="text-sm text-gray-500 whitespace-nowrap">
                    {dates}
                  </span>
                </li>
              ))}
            </ul>
          </div>

          {/* Right: Skills, extracurriculars, awards, certificates */}
          <div className="space-y-8">
            {rightColumn.map(({ heading, items }) => (
              <div key={heading}>
                <p className="text-sm text-gray-400 tracking-widest lowercase mb-2">
                  {heading}
                </p>
                <ul className="space-y-1">
                  {items.map((item) => (
                    <li key={item} className="text-sm text-gray-700 flex gap-2">
                      <span className="text-gray-400 shrink-0">•</span>
                      {item}
                    </li>
                  ))}
                </ul>
              </div>
            ))}
          </div>

        </div>
      </div>
    </main>
  );
}
```

- [ ] **Step 2: Verify in browser**

```bash
npm run dev
```

Visit http://localhost:3000/contact. Check:
- Gray background fills the page
- "CV" in large light gray text top-left
- Contacts section below CV with email, phone, LinkedIn icons
- Experience column shows 5 jobs with company, role, dates
- Right column shows skills, extracurriculars, awards, certificates with bullet points
- Layout stacks to single column on mobile (resize browser)

Stop the server.

- [ ] **Step 3: Commit**

```bash
git add app/contact/
git commit -m "feat: build contact/CV page with experience and skills layout"
```

---

## Task 9: Production build check

**Files:** none

- [ ] **Step 1: Run production build**

```bash
npm run build
```

Expected: `✓ Compiled successfully`. No type errors, no missing image domain warnings.

- [ ] **Step 2: Smoke-test production server**

```bash
npm start
```

Visit http://localhost:3000 and http://localhost:3000/contact. Verify both pages render correctly.

Visit http://localhost:3000/projects/adaptive-reuse-brooklyn — expect a Next.js 404 page (correct, no page.tsx exists yet).

Stop the server.

- [ ] **Step 3: Final commit**

```bash
git add -A
git commit -m "chore: verify production build passes"
```
