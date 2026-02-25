# Jalanea.dev — Complete Project Context

Everything discussed and decided across all planning sessions. This document is the single source of truth for the entire project.

---

## Table of Contents

1. [The Person Behind the Project](#the-person)
2. [Product Definition](#product-definition)
3. [Phase 1: Research — Key Findings](#phase-1-research)
4. [Phase 2: Analysis — Locked Decisions](#phase-2-analysis)
5. [Phase 3: Content Definition — All Written Copy](#phase-3-content)
6. [Phase 4: Design Direction — Visual Identity](#phase-4-design)
7. [Phase 5: Layout & Wireframes](#phase-5-layout)
8. [Phase 6: Component Design](#phase-6-components)
9. [Visual Personality Layer — In Progress](#visual-personality)
10. [HTML Prototypes — Built](#html-prototypes)
11. [Project Roadmap — Full 10 Phases](#project-roadmap)

---

## 1. The Person Behind the Project <a name="the-person"></a>

**Alexus Jalanea Jenkins** — Artist, builder, mirror maker.

She has an AS in Interactive Design and a BAS in Computing Technology and Software Development. She's built two production sites with Next.js (Scaffold Builder and Jalanea ATS). She's a tutor who works with kids with ADHD, autism, and learning differences. She coaches people using NVC (Nonviolent Communication) and emotional intelligence.

Her core methodology is called **Depth Through Iteration** — building products, teaching, and coaching through cycles that increase specificity and elevate consciousness. Each iteration reveals something deeper, moving from confusion to clarity to intentional action.

Her name means "defender of light" — and that's not a coincidence. She defends people's agency. She refuses to take it away. She builds tools that empower instead of exploit.

**Key quote from her:** "Me choosing to be honest with myself" — that's the root of everything she builds.

---

## 2. Product Definition <a name="product-definition"></a>

### What This Is

**jalanea.dev** is not just a portfolio. It's a personal platform — a digital home. The portfolio is one room in a bigger house.

**The structure:**
- **jalanea.dev** (Homepage) — Bold landing page. Makes an impression. Shows all paths. Serves everyone: hiring managers, freelance clients, students, TikTok followers.
- **jalanea.dev/portfolio** (The Mirror Room) — Immersive story experience. Universal proof — serves all audiences. This is where the depth lives.
- **Future pages:** Tools marketplace, freelance services, courses/coaching (coming later)

### The Story Framework

The portfolio tells a story with a clear arc:
- **Who you are** → Someone who builds tools that help people see clearly enough to be free
- **Why you do this** → Because the things standing in people's way are things they can overcome — they just can't see that yet
- **How you do it** → By building mirrors — websites that reflect who someone already is, organized so they can see it
- **The proof** → Three projects, each showing the same thread: the person was always capable, the problem was never them

### Design Philosophy

The site should feel like **a coffee shop** — warm enough, safe enough, open enough that someone can just *be*. It doesn't demand anything. It doesn't say "you must be here for THIS reason." It just creates space.

The site is also **a mirror** — not performing, not selling, just reflecting truth clearly enough that whoever visits can connect with themselves.

**Core metaphor:** "A room that says come in, sit down, you're safe here."

### The Three Projects

Each project is framed as a confusion → clarity transformation. Not "here's what I built" but "here's the confusion that existed, here's what I did about it."

**Thread across all three:** The person had the capability all along. The mirror didn't add anything — it reflected what was already there. The competence was always theirs.

---

## 3. Phase 1: Research — Key Findings <a name="phase-1-research"></a>

### Portfolio Research

Studied 7+ portfolios across three categories (minimal, narrative-led, immersive). Key reactions:

**Matt Farley** — Trust. Felt like meeting a real person. White background, simplicity, tone said "I have nothing to hide, here I am." This is the emotional benchmark for trust.

**Brittany Chiang** — Tool. Impressive, functional, well-made. But felt like a product demo, not meeting a person. Beautiful but cold.

**Sage East** (sageeast.com) — The emotional benchmark. User said she was "taken into a whole other world." Noticed when she left. Made her want to get to know Sage. The portfolio created a feeling of being inspired — wanting to learn from this person.

### Key Discovery

**"Showing" vs. "Inviting"** — Most portfolios show work and hope you're impressed. The best ones invite you into how someone sees. Sage East doesn't show you photography — she invites you into how she sees. That's the difference between a portfolio that displays and one that connects.

**Philosophy-led portfolios are extremely rare.** Almost everyone leads with credentials or projects. Leading with truth about how you see the world is the differentiator.

### Visual Preferences Identified
- Light backgrounds (trust, openness, nothing to hide)
- Generous white space (room to breathe)
- Serif + sans-serif font pairing (warmth + clarity)
- Minimal navigation (quiet, not cluttered)
- Personal warmth over corporate polish
- Inspired by: Sage East's immersive world-building, Matt Farley's honest simplicity

### Tech Stack Decision

**Next.js + Vercel** — Locked.

Rationale: She has an AS in Interactive Design and a BAS in Computing Technology. Her portfolio should reflect her actual skill level. Plain HTML would be like a carpenter showing work in a shoebox. Next.js is what she already uses (built Scaffold Builder and ATS with it). File-based routing supports the platform vision (adding /tools, /clients, /courses later). Codex (Claude Code) handles execution — the planning phases become even more valuable.

### Accessibility Standard

**WCAG 2.2 Level AA** — semantic HTML, color contrast, keyboard navigation, screen reader support, focus states, responsive design.

### Hosting

**Vercel** — already using it for other projects. Root domain jalanea.dev. File-based routing supports future expansion.

---

## 4. Phase 2: Analysis — Locked Decisions <a name="phase-2-analysis"></a>

### Decision 1: Homepage + Portfolio Structure
- **jalanea.dev** = Bold landing page. Shows all paths. Quick and bold energy.
- **jalanea.dev/portfolio** = Immersive story. Slow and deep energy.
- Same visual world throughout (same colors, fonts, mood)
- Portfolio is not just for hiring managers — it's universal proof that backs up everything

### Decision 2: Emotional Requirements
The site must feel like:
1. A coffee shop — warm, safe, open, no demands
2. A mirror — reflecting truth, not performing
3. "Come in, sit down, you're safe here"

Eight emotional qualities the site must embody:
1. **Warm** — feels like a person, not a product
2. **Honest** — nothing performed or polished beyond truth
3. **Spacious** — room to breathe, think, just be
4. **Intentional** — every element has a reason
5. **Accessible** — indiscriminately welcoming (Andrew Carnegie's library)
6. **Grounded** — philosophy backed by real work
7. **Inviting** — creates pull, not pressure
8. **Clear** — easy to navigate, no confusion

### Decision 3: Narrative Structure
**Homepage:** Headline moment → Brief introduction → Clear paths → Contact
**Portfolio:** The Hook → The Philosophy → The Evidence → The Close

### Decision 4: Project Framing
All three projects framed as confusion → clarity transformations:
- **Scaffold Builder:** Ambition without direction → organized clarity → the person could move
- **Jalanea ATS:** Competence invisible to systems → translated into readable format → the gate opened
- **Sunshine Method:** Information buried in chaos → organized so people could see → mental strain dropped, clarity cascaded

### Decision 5: Non-Negotiables vs. Nice-to-Haves

**Must ship (non-negotiable):**
1. Clean, functional, deployed site
2. All written content from Phase 3
3. Responsive design (mobile + desktop)
4. WCAG 2.2 AA accessibility
5. Fast load time
6. Portfolio with all three project stories
7. Contact method (email or booking link)
8. Domain on jalanea.dev

**Nice-to-have (can add later):**
- Scroll animations / entrance effects
- Blog / writing section
- Interactive mirror experience at portfolio close
- Advanced page transitions
- Case study deep-dives for each project

---

## 5. Phase 3: Content Definition — All Written Copy <a name="phase-3-content"></a>

### HOMEPAGE CONTENT

**Section 1: The Headline**

```
Alexus Jalanea Jenkins

Artist. Builder. Mirror maker.

My name means defender of light — and it's not a coincidence.
```

**Section 2: Brief Introduction**

```
I build websites that work like mirrors — tools that reflect who you already are,
so you can see clearly enough to move forward.

I believe everyone is capable. Everyone is worthy. Sometimes the only thing missing
is a clean mirror and enough light to see by.

This is my home on the internet. Look around. Stay as long as you need.
```

**Section 3: Clear Paths**

Each section of jalanea.dev is a room. Path names and descriptions (updated during Phase 5 for clarity):

```
The Mirror Room
My portfolio. The work, the thinking, the philosophy behind it.
Status: open (with Nightstand Flower dot)

The Shelf
Tools I've built. Ready to use when you need them.
Status: coming soon

The Workshop
Freelance web development. I'll build your website.
Status: coming soon

The Studio
Courses and coaching. Learn to build your own website.
Status: coming soon
```

Note: Original poetic descriptions ("See how I see — my philosophy, my process, my proof" etc.) were archived. Grounded descriptions chosen during Phase 5 for clarity — the poetic room names already carry enough personality.

**Section 4: Contact**

```
Hey — thanks for stopping by.

Whether you're here to explore, to work on something, or just because you were
curious — you're welcome here. Pull up a chair.

Want to talk? I'd love to get to know you.

[Say hello] (button)
```

---

### PORTFOLIO CONTENT

**The Hook**

```
I craft mirrors in the form of websites.
So when you're uncertain, you have access to possibility.
```

**The Philosophy**

```
I believe everyone is capable. Everyone is worthy. And most of the time,
the only thing standing between someone and what they want
is a mirror that's too dirty to see through.

So I clean mirrors.

Not literally. I build websites — tools, platforms, experiences.
But every single one is designed to do the same thing:
reflect who you already are, clearly enough that you can move forward.

A mirror doesn't add anything. It shows what's there.
And when what's there has been invisible — buried under mental fatigue,
under other people's expectations, under systems that weren't built for you —
seeing it clearly for the first time can feel like freedom.

That's what I build toward. Not features. Not interfaces. Freedom.

The kind of freedom that comes from looking at your own idea
and suddenly seeing it organized.
The kind that comes from knowing your resume actually says who you are.
The kind that comes from walking into a new job
and having everything you need in one clear place.

I'm not here to tell anyone what to do.
I'm here to make mirrors clean enough that when you look,
you see yourself. And from that place — you choose what's next.
```

**The Evidence — Project 1: Scaffold Builder**

```
Label: Project 01

Someone had ambition but no direction. The energy was there. The intention was
there. But without a clear path, they kept putting time into things and not making
progress. The world might call that laziness. It wasn't. It was the absence of
structure, not the absence of effort.

I built a tool that takes someone's idea — messy, half-formed, full of potential —
and reflects it back as organized components with clear next steps. Not my
interpretation of their idea. Their idea, structured so they can actually see it.

The mental strain lifts. The fatigue eases. And what's left is clarity and momentum.
Not because something was added — but because what was already there finally became
visible.
```

**The Evidence — Project 2: Jalanea ATS**

```
Label: Project 02

Someone had a degree, the skills, and the drive. They applied for jobs — and got
rejected. Over and over. Not because they couldn't do the work, but because their
resume didn't get past a filter. A bot was deciding their future, and they didn't
even know the rules it was playing by.

Meanwhile, the tools that claimed to help cost $15 to $50 a month — aimed at people
who were applying for jobs because they needed to survive. That's not help. That's a
toll booth in front of someone who's already struggling.

I built a tool where someone can see exactly how the bots read their resume — for
free, in their browser, with nothing uploaded anywhere. The competence was always
theirs. The resume just needed to say it in a language the system could read.
```

**The Evidence — Project 3: Sunshine Method Tutoring Hub**

```
Label: Project 03

You start a new job as a tutor. You've never taught before. They hand you a Google
Drive full of materials — diagnostics, lesson plans, first meeting protocols, payroll
information, tax details. Everything you need is technically there. But it's buried.
You're digging through dirt trying to figure out where to plant your seed.

And the whole time, the students who need you most are waiting. Kids with ADHD,
autism, learning differences — kids who need you to show up clear and present. But
you can't be clear for them if you're drowning in confusion yourself.

I reorganized the entire system. Same information, new structure. Everything a new
tutor needs, in the order they need it, accessible from one clear place. The mental
strain dropped. The path became visible. And when the tutor could see clearly, they
could show up fully for the students who needed them.
```

**The Close**

```
If something here resonated — let's talk.

Not a pitch meeting. Not an interview. Just a conversation. I'd love to hear what
you're working on, what you're thinking about, or what mirror you might need.

[Let's craft something together →] (button linking to booking/email)
```

Note: The arrow in the button uses the Nightstand Flower color (#D4A0A0) — one of the 2-3 intentional uses of pink on the entire site. Found, not forced.

---

## 6. Phase 4: Design Direction — Visual Identity <a name="phase-4-design"></a>

### Color Palette

| Name | Hex | CSS Variable | Role |
|------|-----|-------------|------|
| Cloud | #FDFBF8 | --cloud | Primary background. Warm off-white. The room itself. |
| Faint Sky | #E8F0F5 | --faint-sky | Secondary background. Cool, quiet. Walking between rooms. |
| Soft Sky | #B8CCD8 | --soft-sky | Buttons, accents. Muted blue. The invitation. |
| Soft Sky Hover | #A3BDCC | --soft-sky-hover | Button hover state. Deepened blue. |
| Sandstone | #C9B8A8 | --sandstone | Subtle accents, dividers, labels. The shelf edge. |
| Distant Leaf | #8FA88F | --distant-leaf | "Open" status, life indicators. Green through a window. |
| Nightstand Flower | #D4A0A0 | --nightstand-flower | Tiny pink accents (used 2-3x total). A flower you noticed. |
| Charcoal | #3A3A3A | --charcoal | Headlines, primary text. Warm dark, not harsh black. |
| Body Text | #5A5A5A | --body-text | Paragraph text. Softer than charcoal. |
| Light Divider | #EDE8E0 | --light-divider | Separator lines. Barely there. |

**Color philosophy:** Soft blues and warm neutrals. Grounded, not corporate. Pink appears only 2-3 times — like noticing a flower on a nightstand. It's found, not placed.

### Typography

**Two fonts = two voices:**
- **Lora** (serif) — The poetic voice. Headlines, the hook, the philosophy, emotional moments. Weights: 400, 500, 600. Italic for intimacy.
- **Sora** (sans-serif) — The grounded voice. Body text, descriptions, labels, navigation. Weights: 300, 400, 500.

Loaded via Google Fonts CDN.

---

## 7. Phase 5: Layout & Wireframes <a name="phase-5-layout"></a>

### Navigation Pattern
- **Homepage:** "Jalanea" top-left, "menu" top-right
- **Portfolio:** "Jalanea" top-left with "Portfolio" underneath, "menu" top-right
- **Future pages:** "Jalanea" + page name
- Not sticky — scrolls with content
- Poetic room names (The Mirror Room) live in the paths section where they have context; nav stays functional

### Homepage Layout (top to bottom)

1. **Generous Welcome** — Name and tagline take ~70% viewport height. Intro peeks below. Creates natural pull to scroll.
2. **Brief Introduction** — Three paragraphs, centered, max-width 500px, Sora font, line-height 1.8
3. **Thin divider** — 50px wide, Sandstone, 35% opacity
4. **Clear Paths** — "One at a Time" layout. Each path in its own vertical section, separated by dividers. Centered, max-width 480px. Mirror Room full opacity, others dimmed (0.45 opacity).
5. **Thin divider**
6. **Contact** — Centered warmth, no form, just text and link

### Portfolio Layout (top to bottom)

1. **The Hook** — Centered statement on Faint Sky (#E8F0F5) background. Lora italic, 1.9rem, generous padding (120px top/bottom). Only section with different background — signals entering a new space.
2. **The Philosophy** — Cloud background, centered, max-width 620px, all Lora serif. Opening line larger/bolder. Remaining paragraphs 1.08rem, line-height 1.85. Feels like a journal page.
3. **The Evidence** — Distinct Sections layout. Each project gets own visual space with background alternation: Cloud → Faint Sky → Cloud. Creates gentle rhythm. Consistent format ×3 makes the thread visible.
4. **The Close** — Cloud background, centered. Lora italic for lead, Sora for body, Soft Sky button.

### Spatial Principles (Locked)

- **Air Is Content** — White space is the open window. Generous padding everywhere. When in doubt, add space not content.
- **One Thing at a Time** — One idea per scroll position. Homepage shows one path at a time, portfolio shows one project at a time.
- **Centered Column** — All text in centered column: ~500px homepage, ~540-620px portfolio. Never exceeds 640px.
- **Transitions Are Soft** — Background shifts Cloud ↔ Faint Sky. Dividers thin, low-opacity. No hard breaks.
- **Hierarchy Through Scale** — Important text larger (Lora 1.3-1.9rem), supporting smaller (Sora 0.85-0.95rem). Emphasis from size/font, never bold highlights or colored backgrounds.

---

## 8. Phase 6: Component Design <a name="phase-6-components"></a>

### Primary Button (Filled Pill)
- Background: Soft Sky (#B8CCD8)
- Text: Charcoal (#3A3A3A), Sora 0.88rem, weight 400, letter-spacing 0.02em
- Padding: 14px top/bottom, 32px left/right
- Border-radius: 100px (full pill shape)
- Hover: Background deepens to #A3BDCC, translateY(-2px), box-shadow 0 6px 20px rgba(184,204,216,0.35)
- Transition: all 0.35s ease
- Active: translateY(0), shadow reduces
- Philosophy: "Feels like a door already open. Lifts gently on hover like wind caught it."

### Path Cards
**Live path (The Mirror Room):**
- Opacity 1.0
- Name: Lora 1.2rem, weight 500
- Description: Sora 0.82rem, weight 300
- Status: "open" with Nightstand Flower dot (5px circle, #D4A0A0, 70% opacity) + Distant Leaf text
- Hover: rgba(184,204,216,0.06) background wash
- Padding: 40px top/bottom, centered text

**Coming soon paths:**
- Opacity 0.45, same structure
- Status: "coming soon" in Sandstone color, no dot
- No hover interaction
- Separator: 1px solid light divider between each

### Project Sections
- Label: "Project 01/02/03" — Sora 0.65rem, uppercase, letter-spacing 0.15em, Sandstone color
- Title: Lora 1.35rem, weight 500, Charcoal, left-aligned within centered column
- Body: Sora 0.9rem, weight 300, line-height 1.8, body text color, left-aligned
- Content max-width: 540px centered
- Padding: 56px top/bottom, 32px left/right
- Background alternation: Project 01 Cloud → Project 02 Faint Sky → Project 03 Cloud
- Spacing: 14px between paragraphs, 10px label-to-title, 16px title-to-body

### Inline Links
- Text color: Charcoal (same as surrounding)
- Underline: 1px solid Soft Sky
- Hover: underline darkens to Charcoal, text stays same
- Transition: all 0.3s ease

### Dividers
- **Thin accent:** 50px wide, Sandstone 35% opacity, centered. Between major sections.
- **Full-width separator:** 1px, light divider color. Between items within sections.

### Mobile Responsive Behavior
Same room, smaller window. Key adjustments:
- Hero name: 1.8rem (down from 3.2rem desktop)
- Body text: stays 0.9rem (readability non-negotiable)
- Content padding: 20px horizontal (down from 32px)
- Path card padding: 20px vertical (down from 40px)
- Buttons: full width on mobile, same padding, pill stays
- Touch targets: minimum 44px height all interactive elements
- **Principle:** Stacks tighter, air never disappears. If it can't breathe on mobile, the design failed.

### Interaction Principles (Locked)
- **Everything Moves Like Wind** — All transitions ease or ease-in-out. 0.3s color changes, 0.35s transforms. Nothing snaps or bounces.
- **Hover = Deepening Not Highlighting** — Slightly deeper shade, gentle lift, shadow suggesting depth. Never new colors/outlines/noise.
- **One Transition Per Element** — Lift OR color OR shadow, not all three. Exception: primary button uses lift + shadow because it's the most important interactive element.
- **No Motion on Load** — Content simply present for v1. Entrance animations are nice-to-have for future.

---

## 9. Visual Personality Layer — In Progress <a name="visual-personality"></a>

### The Problem

The HTML prototypes are structurally correct — right skeleton, right posture, right colors. But they're missing personality. In the owner's words: **"I like it as a base but it's missing personality. It's nice but it's like the site without any clothes on."**

The base needs a visual richness layer without losing the clean structure underneath.

### What's Missing
- **Texture** — grain, subtle patterns, warmth in backgrounds instead of flat color
- **Visual elements** — illustrations, shapes, organic forms, botanical touches
- **Photography/imagery** — real photos, lifestyle images, visual storytelling

### Three Directions Being Explored

**Direction 1: Paper & Grain**
- Subtle paper/linen texture on backgrounds instead of flat color
- Very slight grain overlay — site feels handmade (like a zine or a beautifully printed card)
- Botanical touches subtle — faint watermark-style leaf shapes, barely visible
- Texture does the heavy lifting, not illustrations
- Vibe: "Your room, but you can feel the walls"

**Direction 2: Organic Shapes & Illustration**
- Soft flowing blob shapes in palette colors (cloud, sky blue, sandstone) floating behind content sections
- Hand-drawn botanical line illustrations placed intentionally (like a plant on a shelf)
- Personality from visual elements that feel organic and alive, not geometric or corporate
- Vibe: "Your room, but you can see the plants"

**Direction 3: Lifestyle Photography & Editorial**
- Real photos woven into layout (hands on keyboard, coffee cup, window with light, plants)
- Site feels like a magazine spread / lookbook — editorial, curated, personal
- Personality from visual presence, not just words
- Vibe: "Your room, but you can see the person who lives there"

**Status:** Owner wants to see all three applied to the skeleton before choosing. This is the current open decision.

---

## 10. HTML Prototypes — Built <a name="html-prototypes"></a>

Two complete, pixel-perfect HTML prototypes exist:

- **jalanea-homepage.html** — Complete homepage with all locked decisions from Phases 2-6
- **jalanea-portfolio.html** — Complete portfolio page with all locked decisions

Both are self-contained single HTML files with embedded CSS. No dependencies beyond Google Fonts (Lora + Sora loaded via CDN). Fully responsive. Real hover states. Accessibility markup (ARIA labels, focus states, semantic HTML). They link to each other.

These represent the "skeleton" — structurally complete but missing the visual personality layer described above.

---

## 11. Project Roadmap — Full 10 Phases <a name="project-roadmap"></a>

| Phase | Name | Status |
|-------|------|--------|
| 1 | Research | ✅ Complete |
| 2 | Analysis | ✅ Complete |
| 3 | Content Definition | ✅ Complete |
| 4 | Design Direction | ✅ Complete |
| 5 | Layout & Wireframes | ✅ Complete |
| 6 | Component Design | ✅ Complete |
| 7 | Technical Planning | Not started |
| 8 | Build | Not started |
| 9 | Testing & Polish | Not started |
| 10 | Launch | Not started |

**Current position:** Between Phase 6 and Phase 7. The visual personality layer (texture/illustrations/photography direction) needs to be chosen before technical planning begins. HTML prototypes need to go to Figma for visual iteration.

**Next steps:**
1. Get HTML prototypes into Figma (via Code to Canvas)
2. Explore three visual directions visually
3. Lock visual personality direction
4. Phase 7: Technical Planning
5. Phase 8: Build (using Claude Code / Codex with Next.js)

---

## Key Principles to Remember

These came up organically throughout all sessions and should guide every future decision:

1. **"If we don't have clarity, we don't have anything."** — Don't move forward until the current phase is truly clear.
2. **The portfolio doesn't need to perform. It needs to be honest.** — If it tells the truth, the right people connect. The wrong people passing was never a loss.
3. **"Showing" vs. "Inviting"** — Don't show work and hope for impressment. Invite someone into how you see.
4. **The person was always capable. The problem was never them.** — This thread runs through every project and should be felt in the design itself.
5. **Add precision, not features.** — When iterating, go deeper not wider.
6. **Ship clean and functional first.** — Nice-to-haves come after non-negotiables are met.
7. **Air is content.** — White space is deliberate, not empty.
8. **Everything moves like wind.** — Gentle, natural transitions. Nothing snaps or bounces.
