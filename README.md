# MASCO302 — New Product Development for Growth
## Course website · MARTI301-style with SVG shapes, interactive modals, search and content protection

Prof.: Dr. Hildegard Haas, EU Business School, AY 2025/26
Level: Masters Level 7 · 6 ECTS · Project-based
Structure: **6 Units × 4 Slibraries × 5 Frameworks = 120 frameworks**

---

## What's in this build

### Visual language (NEW)
Every one of the 120 frameworks is now rendered with a clean SVG iconographic symbol —
pyramid, matrix 2×2, loop, funnel, curve, tree, target, staircase, venn, and so on —
instead of text acronyms. The shape telegraphs the framework's structural archetype at
a glance, matching the MARTI301 visual style (see e.g. the EU AI Act Risk Pyramid modal).

### Interactive framework modal (NEW)
Clicking any framework card opens a detail modal with:
- **Slibrary breadcrumb** at the top
- **Framework title** (h2)
- **Academic definition** in red (the authoritative one-paragraph definition)
- **Subtitle** in grey (the short descriptor)
- **Large SVG visual** in a soft-grey panel
- **How and when to apply** — 3 bullet points with the green dot, prescribing
  the situations in which the framework is the right tool
- **Reference** in Harvard style

Esc or clicking the backdrop closes the modal. Works on all gallery pages
(unit1.html through unit6.html, plus complete.html).

### Search (NEW)
A live search box appears on the landing page, every unit page, and the Complete
Gallery. It indexes all 120 frameworks by name and description. Typing two or more
characters shows up to 8 hits, grouped by unit and Slibrary, clickable to jump
directly to the relevant gallery page (and then open the modal via the card).

### Content protection (NEW)
Multiple layers of deterrence against casual copy/print/save:
- Global `user-select: none` (text cannot be selected or highlighted)
- `oncopy`, `oncut`, `oncontextmenu` blocked on `<body>`
- Keyboard shortcuts intercepted: Ctrl+C, Ctrl+X, Ctrl+P, Ctrl+S, Ctrl+U, F12, Ctrl+Shift+I/J/C
- `@media print` overrides the document with a copyright notice — the course content
  does not print, only "MASCO302 — © 2026 Dr. Hildegard Haas · EU Business School.
  Content is protected; printing is not permitted." appears on any print attempt
- `<meta name="robots" content="noindex,nofollow">` discourages search-engine indexing

These are client-side deterrents, not cryptographic protection — a determined user
can view HTML source — but they block 99%+ of casual copying and printing and
establish that the material is proprietary.

---

## Files

```
site/
├── index.html                         Landing — 6 collapsible unit cards + search
├── complete.html                      Complete Gallery Wall (120 cards + search + modal)
├── facilitator.html                   FACILITATOR-ONLY — Bostelaar's Storyline Canvas
├── units/unit{1-6}.html               Framework Gallery per unit (cards + search + modal)
├── activities/Unit{1-6}_Activities.html   7-phase session guide
├── cases/Unit{1-6}_Case.html          Real-world case narrative (2022–2025)
├── prereading/Unit{1-6}_PreReading.html   Academic pre-reading with Harvard refs
├── reflections/Unit{1-6}_Reflection.html  3 reflection prompts per unit
└── assets/styles.css                  Single stylesheet

Total: 33 HTML files + 1 CSS
```

---

## The 6 units (aligned to the 6-week course outline)

| Unit | Week | Topic | Slibraries | Pedagogy |
|------|------|-------|------------|----------|
| 1 | Week 1 | Course Intro & Project Setup | 1–4 | Presentation + Guided Discovery |
| 2 | Week 2 | NPD Approaches & Lean Startup Core | 5–8 | Case Study |
| 3 | Week 3 | Problem to MVP | 9–12 | Role Play + Mini-Hackathon |
| 4 | Week 4 | Product–Market Fit & Value Proposition | 13–16 | Case Study (deep dive) |
| 5 | Week 5 | Go-to-Market & Financial Model | 17–20 | Role Play + Mini-Hackathon |
| 6 | Week 6 | Capstone — Funding, Story & Pitch | 21–24 | Business Challenge · Capstone |

---

## The Bostelaar separation (unchanged)

Bostelaar's Storyline Canvas remains a **facilitator-only** tool. It appears
only on `facilitator.html`, which is linked from a discreet grey "Facilitator"
link in the landing-page footer. Students never see it on any other page.

---

## Publishing on GitHub Pages

1. Create a public repository `masco302` under your `drhaas-eubs` account
2. Upload the contents of `site/` to the repository root
3. Repo → Settings → Pages → Deploy from `main` branch, `/ (root)`
4. Live at `https://drhaas-eubs.github.io/masco302/`

---

**© 2026 Dr. Hildegard Haas · EU Business School · All rights reserved.**
