# DESIGN.md — Sabir Lalahiane Portfolio

> Single source of truth for how this site looks and feels.
> `AGENTS.md` tells an agent *how to build*; this file tells it *how it should look and why*.
> Last updated: 2026-12-13

---

## 1. The brief

| | |
|---|---|
| **Who** | Sabir Lalahiane — digital marketer / performance marketer (Morocco) |
| **Audience** | Business owners and marketing leads who buy paid media, funnels and growth |
| **Primary job of the site** | Convince a skeptical owner in <30s that Sabir turns ad spend into profit, then get them to the contact section |
| **Secondary job** | Give recruiters/agencies a credible CV-quality timeline and proof of results |
| **Feeling we want** | Precise, numbers-first, calm confidence — a trader's dashboard, not a creative agency showreel |

**Anti-brief (what this must never look like):** a generic template. No purple "AI startup" gradients, no stock handshake photos, no glassmorphism everywhere, no icons-in-circles feature grid with lorem copy.

---

## 2. Brand mark

- Logo file: `assets/images/sabir-s-logo.webp` (gradient "S"), used in navbar and footer.
- Source logo: `Desktop\X1.png` — colors sampled from it drive the whole palette.
- **The gradient is the signature element.** Use it on: logo, brand wordmark, footer wordmark, key CTA accents, and one hero highlight. Nowhere else.

### Gradient
```css
--brand-gradient: linear-gradient(90deg, #0676DC 0%, #3BA2FF 55%, #39C4FF 100%);
```

---

## 3. Color tokens

```css
:root{
  /* surfaces */
  --bg:              #FAFAFA;   /* page */
  --card:            #FFFFFF;
  /* text */
  --text-primary:    #0F172A;   /* headings, body strong */
  --text-secondary:  #64748B;   /* body, meta, captions */
  /* lines */
  --border:          #E5E7EB;
  /* action */
  --primary:         #0676DC;   /* was #2563EB — align with the logo */
  --primary-hover:   #055CB0;
  --accent:          #39C4FF;
  /* state */
  --success:         #10B981;
}
```

### Rules
- **One accent per view.** If the gradient appears, no second accent color on that screen.
- Text on `--primary` is always white. Never put `--accent` text on white for anything under 18px (contrast).
- Section background alternation: `--bg` → subtle tint `rgba(6,118,220,0.02)` → `--bg`. Never a third tint.
- **Do/Don't:** do keep the palette to blue-cyan + neutrals. Don't introduce green/purple except `--success` for real metrics.

---

## 4. Typography

- **Family:** Inter (Google Fonts), system fallback `-apple-system, BlinkMacSystemFont, sans-serif`.
- Body 16px / 1.6. Never below 14px for reading text.

| Role | Size (desktop → mobile) | Weight | Tracking |
|---|---|---|---|
| Hero H1 | 56 → 34 px | 800 | -0.03em |
| Section H2 | 40 → 28 px | 800 | -0.02em |
| Card H3 | 20 → 17 px | 700 | -0.01em |
| Body | 16 px | 400 | 0 |
| Meta / label | 13 → 10 px | 600 | 0.02em, uppercase allowed only for labels |

- Max 2 lines for H1/H2 on desktop. If it needs 3, the copy is too long.
- Numbers that prove results (ROAS, %, revenue) get the **gradient** and are one weight step heavier than their label.

---

## 5. Space, radius, elevation

```css
--space-1: 8px;  --space-2: 16px; --space-3: 24px;
--space-4: 32px; --space-5: 48px; --space-6: 64px; --space-7: 80px;

--radius:    16px;   /* cards */
--radius-sm: 8px;    /* inputs, chips */
--radius-pill: 100px;/* buttons, filters */

--shadow-sm: 0 1px 2px rgba(15,23,42,.05);
--shadow-md: 0 4px 6px -1px rgba(15,23,42,.05);
--shadow-lg: 0 10px 15px -3px rgba(15,23,42,.05);
--shadow-xl: 0 20px 25px -5px rgba(15,23,42,.05);
```

- Section vertical rhythm: 80px desktop / 56px mobile. Consistent across every section — no exceptions via inline `style`.
- Cards: 1px `--border` + `--shadow-md`, `--radius`. Hover lifts to `--shadow-xl` + `translateY(-4px)`.
- **No inline styles for layout.** All section spacing/backgrounds belong to classes.

---

## 6. Motion

- Global transition: `all .4s cubic-bezier(.4,0,.2,1)`.
- Entrance: `fade-up` on scroll, 40px travel, staggered 100ms, **once** per element.
- Hover: max `translateY(-4px)` + `scale(1.02)`. No bounce, no spin.
- Respect `prefers-reduced-motion: reduce` → disable transforms and delays, keep opacity.
- Nothing animates longer than 600ms except the hero Lottie.

---

## 7. Components — the rules that keep it consistent

- **Navbar:** sticky, blurs background on scroll, logo + wordmark left, links right, one primary CTA. Mobile = full-screen sheet with 44px tap targets.
- **Buttons:** primary = `--primary` fill, white text, pill radius, 44px min height. Secondary = 1px border, text-primary. One primary per section.
- **Cards:** eyebrow label → title → 1-sentence body → optional stat row → optional link. Same order everywhere.
- **Timeline:** date column aligns to card top (32px) on desktop; stacks above card on mobile.
- **Filters (cases):** pill buttons, active = primary fill. Always keep a visible "All".
- **Footer:** logo + gradient wordmark, socials 44×44, one copyright line.

---

## 8. Accessibility (non-negotiable)

- WCAG 2.2 AA: body text ≥ 4.5:1, large text ≥ 3:1.
- `--text-secondary` on `--bg` passes — do not lighten it.
- Visible `:focus-visible` ring on every interactive element: 2px `--primary` + 2px offset.
- All images have real `alt`; decorative SVGs `aria-hidden="true"`.
- Tap targets ≥ 44×44px. No hover-only affordances.
- Section landmarks: one `<h1>` per page, sequential `<h2>`/`<h3>`, `<nav>`, `<main>`, `<footer>`.

---

## 9. Performance budget

| Metric | Budget |
|---|---|
| HTML | < 200 KB |
| Total page weight | < 800 KB |
| Images | WebP, `loading="lazy"` below the fold, explicit width/height |
| LCP (mobile, 4G) | < 2.5s |
| CLS | < 0.1 |
| JS | no framework; inline<script> under 60 KB |

Heavy animation (Lottie) is fetched after first paint, never blocks the hero headline.

---

## 10. Content voice

- Short, specific, numbers-first. "3.4x ROAS in 90 days" beats "proven results".
- First person for the person, second person for the visitor.
- No hype words: *revolutionary, game-changing, cutting-edge*. 
- Every case study shows: industry → problem → action → number.
- CTA is a verb + outcome: "Get a free growth audit", not "Contact me".

---

## 11. Known inconsistencies to fix

1. `--primary` (#2563EB) ≠ logo blue (#0676DC) → unify on #0676DC.
2. Certificates section exists but is `display:none` while a nav link may still point to it.
3. Inline `style=""` on sections bypasses the spacing system.
4. `main/` and `v3/` are near-duplicate trees — one source of truth needed before v4.
5. `favicon.ico` missing (only `favicon-32.png`), older browsers 404.
