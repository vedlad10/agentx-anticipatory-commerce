# Design Standards & Visual Guidelines

## Core Design Philosophy: Human-Crafted over AI-Generated

This document establishes the UI, UX, and copy standards for the AgentX project. The interface must look and feel engineered by a disciplined software team, completely avoiding generic AI templates, decorative gimmicks, and aesthetic clichés.

---

## 1. Antislop UI Rules

Every visual technique must pass a purpose test: it must serve **hierarchy**, **identity**, or **readability**. Any technique lacking a functional purpose must be removed.

### Prohibited Patterns
- **No Rainbow / Conic Gradient Spinners:** Remove `@property --a` spinning conic gradients, glowing border chases, and multicolor cycling animations.
- **No Glitch or Holographic Effects:** Remove cyan/magenta chromatic aberration, text splitting (`glitch`, `gl1`, `gl2`), and scanline CRT overlays.
- **No Global Glows & Excessive Shadows:** Avoid `drop-shadow` or `box-shadow` on every card or element. Limit glow accents to at most 1–2 critical state indicators (such as an active commit lock).
- **No Glassmorphism on Every Layer:** Do not use `backdrop-filter: blur(...)` across the entire layout. Keep surfaces opaque or subtly elevated with defined border contrast.
- **No Fixed Resolution Stages:** Avoid fixed 1600x900 viewport scaling via JavaScript transforms. Build fluid, modern responsive layouts using CSS Grid and Flexbox that adapt cleanly to any laptop, desktop, or projector viewport.
- **No Pill Dominance:** Use a unified corner radius system (e.g., 6px for controls, 8px for containers/cards, 12px for prominent surface panels) rather than wrapping every button and badge in 9999px pills.

### Visual Architecture & Palette
- **Palette Constraint:** Strictly 2–3 core structural colors (e.g., dark slate/charcoal backgrounds, neutral white/light-gray text, subtle muted borders) plus 1 primary accent (e.g., precise industrial blue or emerald green) and semantic status colors (green = locked/safe, amber = warm/pending, rose = hold/correction).
- **Surface Elevation:** Use subtle contrast in background tones (`#090d16`, `#111827`, `#1f2937`) paired with hairline borders (`1px solid rgba(255, 255, 255, 0.08)`) to establish depth.
- **Typography:**
  - Data / Monospace: High-legibility monospaced font stack (`ui-monospace`, `"SF Mono"`, `"Cascadia Code"`, Menlo, monospace) for tokens, latencies, product IDs, and confidence stats.
  - Interface / Headings: Clean, modern sans-serif (`system-ui`, `-apple-system`, `"Segoe UI"`, Inter, sans-serif).
  - Clear hierarchy: Bold concise titles, structured metadata labels with uppercase tracking, and legible tabular numbers (`font-variant-numeric: tabular-nums`).

---

## 2. Accessibility & Quality Mandates

- **WCAG AA Compliance:** Text contrast must achieve at least 4.5:1 for body copy and 3.0:1 for large text across all light/dark backgrounds.
- **Focus Rings:** Never remove outlines without providing a crisp `:focus-visible` replacement (`outline: 2px solid var(--accent); outline-offset: 2px`).
- **Keyboard Navigation:** All interactive elements (presets, buttons, toggles, text fields) must be fully navigable and operable via Tab, Enter, Space, and Escape.
- **Interactive State Integrity:** Every button, tab, and link must be functional. Remove non-functional buttons or placeholders masquerading as features.
- **Information Density:** Prioritize functional data density. Show the shelf narrowing, token classification, slot updates, and state transitions clearly without clutter.

---

## 3. Humanized Copy Rules

- **Direct Technical Copy:** Write precise, concise descriptions. State what the agent is doing factually (e.g., `Deciding filter: brand -> Strydo`, `1 search executed`, `Committed 2 words early`).
- **Zero AI Buzzwords:** Completely avoid marketing fluff such as:
  - "AI-Powered", "Next-Gen", "Seamless", "Revolutionary", "Cutting-edge", "Game-changing"
- **Zero Generic CTAs:** Avoid generic labels like "Get Started", "Learn More", "Explore Now". Use precise action labels: `Stream Request`, `Listen (Mic)`, `Reset`, `Run Dev Set`.
- **No Em Dashes:** Never use the em dash (`—`) character. Use standard punctuation or hyphens with spaces.
- **Explicit Ownership:** Use active, direct attribution. Say "We measured 0% error rate on dev set", not "An error rate was observed".
