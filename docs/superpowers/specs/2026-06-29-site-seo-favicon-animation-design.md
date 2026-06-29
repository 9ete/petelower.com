# petelower.com — SEO, favicon, and avatar roll-in

Date: 2026-06-29
Status: Approved design (pending user spec review)

## Goal

Three independent improvements to the personal site:

1. **SEO** — reposition from "freelance WP dev" to **Senior Software Engineer** (hireability focus, recruiter inbound) while keeping the personal/musician brand. Sourced from `Brain/career/` (resume + site review, 2026).
2. **Favicon** — replace the `PL` mark with a fresh **serif `9`** in a green / black / gold / white palette (specific combo confirmed separately).
3. **Avatar roll-in** — the circular Gravatar rolls in from off-screen right, bounces off the left edge, and settles into its header slot. Reduced-motion safe, once per load.

Each ships as its own atomic commit. Scope is deliberately bounded: this does NOT include the larger site restructure (case-studies pages, /resume page, portfolio un-hide, nav reorder) planned in `Brain/career/petelower-site-review.md` — those are separate future PRs.

## 1. Favicon — fresh serif "9"

A serif `9` glyph (Georgia / Times-style) on a rounded square, using the green / black / gold / white palette. Palette applies to the **favicon only** — the site's existing `#646cff` indigo accent is NOT rethemed in this change.

Palette hexes: green `#1f7a52`, gold `#d4af37`, black `#111111`, white `#ffffff`.
Chosen combo: **green · white** — green `#1f7a52` background, white `#ffffff` serif `9`.

Deliverables:
- `public/favicon.svg` — rewrite the existing 32×32 SVG: `rx="6"` rect filled `#1f7a52`, serif bold `9` filled `#ffffff`.
- `public/apple-touch-icon.png` — 180×180 PNG of the same mark (iOS home-screen / better link unfurls). Generated from the SVG.
- `public/site.webmanifest` — `name`, `short_name`, `theme_color: #1f7a52`, `background_color: #1f7a52`, icon references.
- `src/layouts/Base.astro` `<head>` — add `<link rel="apple-touch-icon" href="/apple-touch-icon.png">` and `<link rel="manifest" href="/site.webmanifest">` alongside the existing SVG icon link.

No new build dependency if the PNG is committed as a static asset; SVG→PNG conversion done once at authoring time.

## 2. SEO — reposition to Senior Software Engineer

Source of truth: `Brain/career/PeteLower-Resume-2026-base.md` and `Brain/career/petelower-site-review.md`. All changes in `src/layouts/Base.astro`, `src/components/Footer.astro`, plus per-page front-matter. No new dependencies.

### Per-page metadata
Give each page a distinct title + description using the corrected senior-engineer positioning. Core keywords: Laravel, WordPress/WooCommerce, multi-tenant SaaS, enterprise SSO (SAML/OIDC), PHP 8.3+, REST APIs, CI/CD, AWS ECS, accessibility, technical SEO, performance.
- Home: `Pete Lower · Senior Software Engineer` / "Senior software engineer with 14+ years building production web platforms — multi-tenant Laravel SaaS, enterprise SSO, WordPress. Seattle, WA · Remote, US."
- Portfolio / Music / Contact / Now: page-specific titles in the form `<Page> — Pete Lower` with tailored descriptions.

Title pattern: render `<title>` as `{title}` on home and `{title} — Pete Lower` elsewhere (or pass a distinct title per page). Contract: each page has a unique, keyword-aware title + description.

### Structured data (JSON-LD `Person`)
Inject a single `<script type="application/ld+json">` in `Base.astro` `<head>`:
- `@type: Person`, `name: Pete Lower`, `alternateName: 9ete`
- `jobTitle: Senior Software Engineer`
- `address` / `homeLocation`: Seattle, WA, US
- `knowsAbout`: `PHP`, `Laravel`, `WordPress`, `WooCommerce`, `multi-tenant SaaS architecture`, `SAML 2.0 / OIDC SSO`, `REST APIs`, `CI/CD`, `AWS ECS`, `web accessibility`, `technical SEO`, `web performance`
- `sameAs`: `https://github.com/9ete`, `https://www.linkedin.com/in/9ete`, `https://kadillacblack.com`, `https://lowermedia.net`
- `url`: site canonical (`https://petelower.com`)

### Supplemental meta
- `<meta name="author" content="Pete Lower">`
- `<meta name="robots" content="index, follow">`
- `<meta property="og:image:alt" ...>` and `og:site_name`
- Keep existing canonical, OG, Twitter tags.

### Copy reposition (light, in-scope)
- `src/pages/index.astro`: fix typo `enginner` → `engineer`. Reword the existing single-page bio from the freelance-WP framing to the Senior Software Engineer framing — lead with 14+ years, multi-tenant Laravel SaaS, enterprise SSO. Keep the musician identity (Kadillac Black / LowerMedia) as the second paragraph. No new pages, no new CTAs, no broken links. Current `h1`/`h2`/structure preserved; only copy changes.

### Footer LinkedIn fix
- `src/components/Footer.astro`: update LinkedIn href from `linkedin.com/in/pete-l-39448a42` to `https://www.linkedin.com/in/9ete` so it matches the JSON-LD `sameAs`.

### Deferred (out of scope — see career site review for the full plan)
- Larger restructure: case-studies pages, /resume page, portfolio un-hide/anonymize, nav reorder.
- Branded OG image redesign (skyline still works for now).

## 3. Avatar roll-in animation

Self-contained in `src/components/Gravatar.astro`. Pure CSS, no JS.

Behavior:
- On page load the `.gravatar` element starts off-screen to the right and **rotates clockwise** as it translates left (rolling like a wheel).
- It overshoots slightly to the left edge, then **bounces** back and settles into its natural header position.
- Single play on load (`animation-fill-mode: both`, no infinite).
- The animation drives `transform` only (`translateX` + `rotate`) so it never triggers layout reflow.

Accessibility:
- Entire animation wrapped in `@media (prefers-reduced-motion: no-preference) { ... }`. Reduced-motion users see the avatar in its final position with no motion.

Implementation notes:
- Keyframes: start `translateX(<off-screen right>) rotate(0)`, travel to an overshoot point near the left edge with cumulative clockwise rotation, then a damped bounce back to `translateX(0) rotate(<final>)`. Easing chosen to read as a roll + bounce (e.g. a custom `cubic-bezier` for the travel, a short reverse segment for the bounce).
- Guard against horizontal scrollbar flash during the off-screen phase: ensure an ancestor (`body` or the header) constrains `overflow-x` for the animation duration, or keep the start offset within `100%`-relative bounds. Verify in the dev server.
- Keep the existing `.gravatar` sizing/border/shadow untouched; only add the animation + a wrapper if needed for the rolling transform origin.

## Testing / verification

No automated test runner in this project. Manual verification via `npm run dev` (http://localhost:4321):
- Favicon: tab icon shows the `9`; `/apple-touch-icon.png` and `/site.webmanifest` resolve; manifest validates.
- SEO: view source — unique title/description per page, JSON-LD present and valid (paste into Google Rich Results test or a JSON-LD linter), no typo.
- Animation: avatar rolls in and bounces on load; no horizontal scrollbar; with OS "reduce motion" enabled, avatar is static.
- `npm run build` succeeds.

## Commits (atomic, conventional)

1. `feat: replace PL favicon with serif 9 mark + apple-touch-icon and webmanifest`
2. `feat: reposition SEO to Senior Software Engineer (metadata, Person JSON-LD, bio, footer LinkedIn, typo)`
3. `feat: roll-in bounce animation for header avatar (reduced-motion safe)`
