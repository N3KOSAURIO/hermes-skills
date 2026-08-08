---
name: web-landing-adaptation
description: Use when adapting an HTML template into a branded landing.
category: software-development
---

# Web Landing Page Adaptation

Use this when converting an existing HTML/CSS/JS template into a branded landing page.

## Trigger
- User wants to rebrand an HTML template from GitHub/ThemeForest
- User says "usa este diseño" or "adapta esta landing"

## Two modes — pick the right one

### Mode A — Preserve & Patch (clean templates, the default)
Use when the template structure is good and you only need text/content changes.
The design stays; you're just rebranding the copy.

### Mode B — Strip & Rebuild (bloated templates)
Use when the template is a bloated multi-page ThemeForest/Influtics download (15+ HTML pages,
7 vendor libs, 50+ template images) and the user wants a radical simplification to a
single-page vanilla landing. This is the OPPOSITE of Mode A: delete everything, rebuild clean.

**Triggers for Mode B:**
- User says "no me gustó el diseño" and gives you a template to modify
- Template has login, register, checkout, pricing, blog, video-shop pages (e-commerce bloat)
- Template pulls Bootstrap + Swiper + Splide + Plyr + SlimSelect + noUiSlider + FsLightbox
- The vault CONTEXT.md already defines the target design (palette, sections, typography)
- User wants HTML+CSS puro, mobile-first, single page, no frameworks

**Mode B step-by-step:**
1. **Read vault first** — CONTEXT.md has the authoritative design spec (palette, sections, typography, real data)
2. **Delete everything unnecessary** — all extra HTML pages, ALL vendor libs, ALL SCSS/JS/fonts, ALL template images. Keep only a bare index.html.
3. **Write new index.html** from scratch with the vault's spec. Single page with the required sections. Use real data from vault (name, social links, bio, phrase, etc.).
4. **Write new styles.css** from scratch using the vault's color palette. CSS custom properties on `:root`, mobile-first, vanilla, zero dependencies.
5. **Use emoji + CSS gradients as placeholders** when real photos aren't available — looks professional without fake stock photos.
6. **Copy to project repo, commit, push, update vault.**

**Mode B result:** ~22KB total (index.html + styles.css) vs. 5+ MB bloated template. No frameworks, no dead code, no English leftovers.

## Golden rules (Mode A)
1. Never rewrite HTML from scratch with write_file — read→replace→write is safe when you match exact strings
2. Use patch() for 1-5 targeted changes. For 10+ changes, use execute_code with Python str.replace + assert guards (see landing-page-from-template skill for the pattern)
3. Preserve 100% of CSS/JS — only change index.html text
4. Leave "#" placeholders for unfinished links
5. Use Spanish by default

## Workflow (Mode A)
1. Audit: grep sections, map Nav/Hero/Features/Pricing/FAQ/Footer
2. HEAD+NAV first: title, meta, logo, nav links, CTA text
3. Bulk content changes: use execute_code with Python str.replace + assert for every old_string (see landing-page-from-template skill for full pattern). For small changes (≤5), use patch().
4. Pricing: local currency, 1-3 plans, CTAs → #contacto
5. IDs: add id="servicios", id="beneficios", id="precios"
6. Cleanup: delete unused sections, fix footer, deploy Vercel
## Pitfalls

- **Mode B: vault CONTEXT.md IS the design spec.** Before touching any code, read the project's CONTEXT.md from the Obsidian vault. It has the authoritative palette, section list, typography, and real data (name, bio, social links). Never guess these — the vault is the source of truth.
- **Mode B: plan before code (Regla #4).** Present the plan to the user and get approval before writing a single line. The plan should reference the vault spec explicitly so the user can verify it matches their intent.
- **Mode B: emoji + CSS gradients as placeholders** when real photos aren't available. A colored circle with 🎬 looks intentional. A missing `<img src="...">` returning 404 looks broken. Don't ship broken image links.
- **Design bar is HIGH for influencer/creator pages.** If the user shares a reference URL, analyze it FIRST with browser_vision before coding. The user expects premium aesthetics: gradient hero sections, dark contrast sections, card shadows (8-16px radius), floating badges, professional typography, coral/pink/purple gradients for creator/influencer niches. A basic single-column page gets rejected. When in doubt, match the reference's visual density — not just its content structure.
- Reading → replacing known strings → writing back via execute_code is safe for HTML. The danger is writing HTML from scratch — that destroys design. With assert-guarded str.replace, every byte you don't intentionally change is preserved.
- Batching patches in execute_code fails silently when an old_string doesn't match — use assert for every replacement to catch mismatches immediately.
- Deleting large sections: verify boundaries with terminal first (grep -n to confirm line ranges)
- Keep pristine template copy in /tmp for quick restore
- Never modify CSS or JS files
- After bulk edits, grep for English leftovers (see landing-page-from-template skill for the comprehensive grep command)
- **Social media profile photos (Instagram/Facebook) are blocked** behind login walls — web_extract and browser_navigate both fail. Don't spend multiple attempts. Ask the user to provide screenshots or download photos manually.

## Extracting Design from a Reference Site (Browser-Based Cloning)

When the user shares a live URL as a design reference and expects pixel-level fidelity, don't guess the CSS. Extract it directly from the browser:

### 1. Get the full HTML source
```js
// In browser_console:
document.documentElement.outerHTML
```
Returns the complete rendered DOM. Save this to understand section structure, class names, and component hierarchy.

### 2. Find the main CSS file
```js
// In browser_console:
Array.from(document.styleSheets)
  .filter(s => s.href && s.href.includes('style.css'))
  .map(s => s.href)
```
Then `web_extract()` that URL to get the raw CSS. Extract the exact CSS custom properties from `:root` and use them verbatim.

### 3. Extract key design tokens
From the CSS, pull these exact values:
- `:root` custom properties (colors, gradients, font stacks)
- `font-family`, `font-weight`, `letter-spacing` from headings
- `backdrop-filter`, `box-shadow`, `border-radius` values
- Button patterns (height, padding, border-radius, gradient direction)

### 4. Strip JS, keep the design
For pure HTML+CSS (GitHub Pages):
- Keep extracted CSS values exactly — don't approximate
- Replace JS carousels with CSS `scroll-snap-type: x mandatory` + `overflow-x: auto`
- Replace JS video players with static thumbnail placeholders
- Replace JS modals with anchor links

### Influtics-specific tokens (common reference template)
- `--pink: #F820A3` + `--gold: #FFA945` → `linear-gradient(90deg, pink, gold)`
- Inter font, `font-weight: 700` headings, `-0.02em` letter-spacing
- `.jo-btn`: 42px height, 6px border-radius, gradient bg
- `.jo-section-title`: `clamp(26px, 2.08vw, 40px)`
- Header: `backdrop-filter: blur(75px)`, `border-radius: 0 0 20px 20px`
- `.jo-container`: `margin: 0 13.281vw` (responsive)

## Reference
- references/audit-prompt-template.md

After deploying the adapted landing, run a 3-agent parallel review to catch issues invisible to code-level checks:

1. **Browser review agent** (`delegate_task` → leaf, navigates the live URL): Acts as a real customer from the target market. Reviews first impression, copy credibility, flow, pricing clarity, trust signals. Returns brutally honest findings (e.g. wrong-language video placeholders, fake testimonials, formatting bugs in pricing).

2. **Content verification agent** (leaf, works on local index.html with `patch()`): Checks FAQ answers aren't empty or duplicated, verifies all nav links point to existing `id` anchors, confirms no English leftovers survived the rewrite.

3. **Design enhancement agent** (leaf, `patch()` only on index.html, never touches CSS/JS externos): Adds subtle color accents matching the brand, micro-interactions (count-up animations, hover shadows), and fixes visual polish without changing structure.

All three run in parallel via `delegate_task(tasks=[...])`. The consolidated result identifies both code bugs (missing content, broken links) and UX flaws (credibility-killing placeholders, confusing pricing). Apply critical fixes (video removal, text corrections) yourself, then redeploy.

## Common template traps

- **Video/modals in Hero**: Templates often embed a hidden YouTube iframe with a random tutorial. Remove the entire `<div id="video-container-bg">...</div>` block. Check `index.js` for `openVideo()`/`closeVideo()` references tied to play-button icons and remove those too.
- **Fake testimonials with tiny disclaimer**: Replace with an honest pitch: "Estamos buscando nuestros primeros clientes. Sé uno de ellos." A tiny "(simulados)" tag erodes trust more than no testimonials at all.
- **Brand logo carousels** (Google, Microsoft, Adobe SVGs): These are template decoration, not real clients. Replace with actual metrics or remove entirely.
- **Pricing "times" bug**: Templates from English sources sometimes render "COP times" instead of "COP /mes" after find-replace. Verify with a live browser check.
- **Section that says "Ver servicios" but links nowhere**: If the services section is just a paragraph + button, change the CTA to "Ver planes y precios" linking to `#precios`.

## Reference
- references/audit-prompt-template.md
