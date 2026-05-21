Northern Beaches (NBC) — Theme notes for Watercraft Second Brain

Source: https://www.northernbeaches.nsw.gov.au/

Summary
- Goal: Adopt a coastal, civic look inspired by Northern Beaches Council for the Second Brain documentation and UI prototypes.
- Note: I attempted to extract exact CSS from the live site but the public HTML didn't expose a single consolidated stylesheet via the page fetch. The palette and tokens below are carefully chosen approximations that match the NBC visual language (blues, sea-tones, sand neutrals). If you want exact values, provide the site's stylesheet or I can fetch specific asset URLs and extract precise hex values.

Design tokens (recommended)
-- Primary (project theme): #C7D600 — the bright "Create account" green from the site (this repo's main brand color)
-- Primary Light: #D9E84A — lighter green for hovers/accents
-- Secondary: #9AAE21 — greenish secondary that matches NBC's green-first palette
-- Accent (Watercraft CTA pink): #FF2E8D — Watercraft-style pink used for prominent CTAs/buttons
- Sand / Background: #F6F3EE — warm off-white background
- Surface / Card: #FFFFFF
- Text (dark): #0F2540
- Text (muted): #6B7280
- Border / Divider: #E6E9EB
- Shadow (soft): rgba(15,37,64,0.06)

Typography
- Recommended system + web stack: `Source Sans 3`, fallback `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial`.
- Google Fonts quick link: https://fonts.google.com/specimen/Source+Sans+3
- Scale: 16px base (1rem). H1 2rem, H2 1.5rem, H3 1.25rem, body 1rem, small 0.875rem.

Spacing & shape
- Spacing scale: 4 / 8 / 12 / 16 / 24 / 32 px
- Border radius: 6px (buttons/cards), 4px (inputs)

Accessibility
- Ensure primary text vs background meets WCAG AA (contrast with #0F2540 on #FFFFFF or #F6F3EE is acceptable). Check button text on primary colors; for low contrast, use white text on primary.

Patterns & components to add to Second Brain
- Global tokens file: `northern-beaches-theme.css` (created alongside this document)
- Typography guide: font families, weights, scale
- Header / nav notes: prominent left logo, stacked quick-links grid under hero, large search/utility area
- Hero carousel: large imagery, full-width with content overlay (use dark gradient overlay for readability)
- Cards: image top, summary text, subtle shadow, border radius 6px
- CTA buttons: primary (filled), secondary (outline), ghost (text)
- Project specifics:
	- Project primary color is the green used in the page header's `Create account` control. Use `--nbc-primary: #C7D600` for brand UI elements and emphasis where a civic/green identity is desired.
	- Watercraft-style CTAs (the bright pink/select buttons in the screenshot) are implemented as `.btn-watercraft` and use `--nbc-accent: #FF2E8D`.
	- Use `.btn-primary` for green theme buttons and `.btn-watercraft` for the Watercraft magenta CTAs.
- Footer: dark muted background, multi-column links, social icons, contact info, accessibility/privacy links
- Images: use full-bleed photography with generous whitespace and 4:3 or 16:9 crops for news tiles

Integration notes (Angular / static docs)
- Add `08_Design/northern-beaches-theme.css` into repo and import it into the global stylesheet (e.g. `styles.scss`) or include in the docs layout head.
- Example SCSS import for Angular `styles.scss`:

```scss
@import './08_Design/northern-beaches-theme.css';
``` 

- Use CSS variables in components: `var(--nbc-primary)` etc.

Usage examples

- Green primary button:

```html
<button class="btn-nbc btn-primary">Continue</button>
```

- Watercraft pink CTA:

```html
<button class="btn-watercraft">Select</button>
```

Files added
- `08_Design/00_NorthernBeaches_Theme.md` — this document
- `08_Design/northern-beaches-theme.css` — token file with example variables and a few utility classes (created with this change)

Next steps
1. If you want exact color and font values, allow me to fetch the site's compiled stylesheet(s) or provide them.
2. I can convert tokens to SCSS variables or Tailwind config if you prefer.
3. I can also apply the theme to example pages in `03_Pages/` to preview.

If you'd like me to proceed with any of steps 1–3, tell me which one.