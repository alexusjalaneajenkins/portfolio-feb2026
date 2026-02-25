# Jalanea.dev — Design Briefing for Figma

## What This Is

A personal portfolio website for Alexus Jalanea Jenkins (jalanea.dev). The site is a calm, intentional space — not a flashy portfolio, more like a thoughtfully arranged room. The design philosophy: "a room that says come in, sit down, you're safe here."

Two pages are designed so far: **Homepage** and **Portfolio** (called "The Mirror Room").

The HTML prototypes are complete and structurally locked. They need to be sent to Figma for visual review and iteration.

---

## Files to Send to Figma

- `jalanea-homepage.html` — Complete homepage prototype
- `jalanea-portfolio.html` — Complete portfolio page prototype

Both are self-contained single HTML files with embedded CSS. No external dependencies besides Google Fonts (Lora + Sora).

---

## Design System (Locked Decisions)

### Color Palette
| Name | Hex | Usage |
|------|-----|-------|
| Cloud | `#FDFBF8` | Primary background — warm off-white |
| Faint Sky | `#E8F0F5` | Secondary background — cool, quiet |
| Soft Sky | `#B8CCD8` | Buttons, accents — muted blue |
| Soft Sky Hover | `#A3BDCC` | Button hover state |
| Sandstone | `#C9B8A8` | Subtle accents, dividers, labels |
| Distant Leaf | `#8FA88F` | "Open" status, life indicators |
| Nightstand Flower | `#D4A0A0` | Tiny pink accents (used 2-3x total) |
| Charcoal | `#3A3A3A` | Headlines, primary text |
| Body Text | `#5A5A5A` | Paragraph text |
| Light Divider | `#EDE8E0` | Separator lines |

### Typography
- **Headlines / Poetic voice:** Lora (serif) — weights 400, 500, 600; italic for emotional moments
- **Body / Grounded voice:** Sora (sans-serif) — weights 300, 400, 500
- Two fonts = two voices. Lora speaks from the heart, Sora keeps feet on the ground.

### Key Typography Specs
- Hero name: Lora 400, clamp(2.2rem, 5vw, 3.4rem)
- Hero tagline: Lora 400 italic, ~1.15rem
- Intro paragraphs: Sora 300, 0.98rem, line-height 1.82
- Path names: Lora 500, 1.2rem
- Path descriptions: Sora 300, 0.84rem
- Buttons: Sora 400, 0.88rem, letter-spacing 0.02em
- Labels/status: Sora 400, 0.62rem, uppercase, letter-spacing 0.12em

### Spatial Principles
- Content column: max-width ~520px, centered
- Generous vertical padding everywhere (40-80px between sections)
- "Air Is Content" — white space is deliberate, not empty
- "One Thing at a Time" — one idea per scroll position

### Components
- **Primary Button:** Filled pill (border-radius: 100px), Soft Sky background, Charcoal text. Hover: deepens color, lifts 2px, soft shadow.
- **Path Cards:** Centered text, separated by 1px dividers. Live path = full opacity with Nightstand Flower dot. Coming soon = 0.45 opacity.
- **Dividers:** Thin accent (50px wide, Sandstone 35% opacity) between major sections. Full-width 1px between items.
- **Inline Links:** Charcoal text with 1px Soft Sky underline. Hover: underline darkens to Charcoal.

### Interaction Principles
- All transitions: ease or ease-in-out, 0.3-0.35s
- Hover = deepening, not highlighting (no new colors or outlines)
- No motion on load for v1
- Everything moves like wind — gentle, natural

---

## Homepage Structure (top to bottom)

1. **Navigation** — "Jalanea" top-left, "menu" top-right. Simple, minimal.
2. **Hero** — Name + tagline + pull text. Takes ~70% viewport height. Creates natural scroll pull.
3. **Introduction** — Three paragraphs, centered, Sora font.
4. **Thin Divider** — 50px, Sandstone, centered.
5. **Paths** — Four items shown one at a time (vertically stacked, separated by dividers). "The Mirror Room" is live (full opacity, flower dot). Others dimmed at 0.45.
6. **Thin Divider**
7. **Contact** — Warm greeting, invitation text, "Say hello" pill button.
8. **Footer** — Copyright, very subtle.

---

## Portfolio Page Structure (top to bottom)

1. **Navigation** — "Jalanea" top-left with "Portfolio" underneath, "menu" top-right.
2. **The Hook** — Centered statement on Faint Sky (#E8F0F5) background. Lora italic, generous padding. Only section with different background.
3. **The Philosophy** — Cloud background, centered, all Lora serif. Opening line larger/bolder. Remaining paragraphs 1.08rem. Feels like a journal page.
4. **The Evidence** — Three project sections with alternating backgrounds (Cloud → Faint Sky → Cloud). Each has: project label (01, 02, 03), title (Lora), body text (Sora). Same format ×3 makes a thread visible.
5. **The Close** — Cloud background, centered. Lora italic lead, Sora body, Soft Sky button with pink arrow accent.

---

## What's Being Explored (Not Yet Locked)

The base skeleton is clean but needs a visual personality layer. Three directions are being considered. The owner wants to SEE them to decide:

### Direction 1: Paper & Grain
- Subtle paper/linen texture on backgrounds instead of flat color
- Very slight grain overlay — makes site feel handmade
- Botanical touches subtle — faint watermark-style leaf shapes, barely visible
- Texture does heavy lifting, not illustrations
- **Vibe:** "Your room, but you can feel the walls"

### Direction 2: Organic Shapes & Illustration
- Soft flowing blob shapes in palette colors floating behind content sections
- Hand-drawn botanical line illustrations placed intentionally (like a plant on a shelf)
- Personality from visual elements that feel alive, not geometric/corporate
- **Vibe:** "Your room, but you can see the plants"

### Direction 3: Lifestyle Photography & Editorial
- Real photos woven into layout (hands on keyboard, coffee cup, window light, plants)
- Site feels like a magazine spread / lookbook — editorial, curated, personal
- Personality from visual presence, not just words
- **Vibe:** "Your room, but you can see the person who lives there"

---

## Notes for Implementation

- Both HTML files are fully self-contained with embedded CSS
- Google Fonts (Lora + Sora) are loaded via CDN links in the `<head>`
- All colors use CSS custom properties (variables) defined in `:root`
- Pages link to each other (homepage links to portfolio.html, portfolio links back)
- Responsive breakpoint at 640px with mobile adjustments
- Accessibility: ARIA labels, focus states, semantic HTML throughout
