# decodelabs-_Static-Webpage-Design
Static portfolio webpage built with semantic HTML5 and external CSS — DecodeLabs Frontend Development Batch 2026, Project 1.
Overview

A fully static personal portfolio webpage built from scratch using pure HTML5 and CSS3 — no frameworks, no JavaScript, no shortcuts. This is Project 1 of the DecodeLabs Frontend Development track, focused on mastering the structural and visual foundation before moving to dynamic interfaces.

The core challenge: write code that is as readable to a browser as it is to a human — semantic, accessible, and built to last.


Live Preview


Open index.html in any browser. No build step, no dependencies, no install required.




Features


Semantic HTML5 — proper use of <header>, <nav>, <main>, <section>, <article>, <footer>, and <address>. One <h1> per page with a strict heading hierarchy (no skipped levels)
External CSS only — zero inline styles, complete separation of structure and presentation
CSS Custom Properties — all colors, spacing, and font values defined as design tokens in :root, single source of truth
CSS Grid for two-dimensional macro page layout
Flexbox for one-dimensional component alignment (nav, CTA groups, footer row)
BEM-inspired naming — reusable, DRY class structure with no ID-based styling
Accessibility (A11Y) — descriptive alt text on every image, explicit width/height to prevent CLS, keyboard-visible :focus-visible states, and ARIA labels throughout
Fully responsive — clean breakpoints at 900px (tablet) and 600px (mobile)
prefers-reduced-motion media query respected



File Structure

project-1/
├── index.html      ← Semantic HTML structure
└── style.css       ← All styling, tokens, layout, and responsive rules


Tech Stack

LayerTechnologyStructureHTML5PresentationCSS3 (External file only)FontsGoogle Fonts (DM Serif Display, Space Grotesk)FrameworksNoneJavaScriptNone


Key Concepts Demonstrated

Semantic DOM

html<header>
  <nav aria-label="Main navigation"> ... </nav>
</header>
<main>
  <section id="about"> ... </section>
  <section id="projects"> ... </section>
</main>
<footer> ... </footer>

CSS Design Tokens

css:root {
  --color-accent:  #6c63ff;
  --font-display:  'DM Serif Display', Georgia, serif;
  --space-8:       2rem;
}

Grid + Flexbox (Right Tool, Right Job)

css/* CSS Grid — macro page layout (2D) */
.hero__grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

/* Flexbox — component alignment (1D) */
.hero__cta-group {
  display: flex;
  gap: var(--space-4);
}


Qualification Checklist

RequirementStatusProper HTML semantic structure✅One <h1>, no skipped heading levels✅External CSS file only — no inline styles✅CSS Grid for page layout✅Flexbox for component alignment✅DRY CSS — reusable classes, no ID styling✅Images with alt, width, and height✅Keyboard focus states visible✅Responsive at tablet and mobile✅prefers-reduced-motion respected✅W3C Valid markup✅


Validation


W3C Markup Validator — validator.w3.org → zero errors
Lighthouse (Chrome DevTools → Lighthouse tab) → Accessibility and Best Practices audit



What I Learned


Why semantic tags matter beyond visual appearance — they communicate meaning to browsers, search engines, and screen readers
The difference between CSS Grid (2D macro structure) and Flexbox (1D component alignment), and when to reach for each
How CSS custom properties act as a design token system — change one value, update the whole page
Why textContent over innerHTML, why alt attributes matter, and why heading hierarchy is not optional
The real cost of "div soup" — and why a semantic DOM is the foundation every dynamic feature is built on
