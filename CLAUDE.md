# Veola website: two design concepts, live on Vercel

You are building **two complete, fully working website concepts** for **Veola**, a premium cotton yarn brand of **Indorama**, and deploying each to its own Vercel URL so the client can compare them. Read this whole file before writing code. Then read `docs/Veola Website Guidelines v2.0.pdf` and `docs/Veola Brand Guidelines v1.0.pdf`; they are the approved rulebook.

Agency: Zik Digital (Mumbai). Project lead: Ronak. Account owner: Seerat Soni.

---

## 1. The client and the brand (facts you can rely on)

- **Indorama Corporation**: global materials group. Spun yarn was its **first business (since 1975)**. Tagline: "Essential materials. Better lives."
- **Indorama Spun Yarns division**: units in **Indonesia, Uzbekistan and Turkey**. CEO Anil Tibrewal; export head Neeraj Gupta; marketing contact Sowrabh Saket (Jakarta).
  - Indonesia: PT Indo-Rama Synthetics Tbk, **Purwakarta, West Java**. First Veola compact cotton plant 2008; second Veola plant 2016.
  - Uzbekistan: **Indorama Kokand Textile (IKT)**, Kokand, Fergana Valley.
  - Turkey: **Indorama İplik**, Çorlu, Tekirdağ.
- **Veola**: Indorama's premium **combed compact cotton yarn**. Contamination-controlled (optical + ultrasonic contamination detection in the blowroom), raw cotton origin documented/traceable, for high-end **knitted and woven** fabrics. Waxed for knitting, unwaxed for weaving. Name from the violet (*Viola*) and the viola (string instrument): "harmony" for the fabric.
- In the Indorama Brand Guidelines (page 33) Veola is an **endorsed product** with two approved lock-ups: standalone, and with the line "An INDORAMA Product".
- The old site **veola.co is offline** (every page returns a 404 error). It dated from 2011, used Flash video and posed stock models. We are replacing it completely. **Scope: all three units.**

**Never invent facts.** No capacity, spindle counts, yarn counts, certification names, customer names, awards or percentages unless they are written in this folder. Where a figure is needed, render a neutral placeholder (see §6). This is a hard rule; the client is a listed company.

---

## 2. What to build

Two separate Next.js apps in this folder:

```
/concept-a   → "Strand"  (light, precise, technical)
/concept-b   → "Field to Fabric"  (cinematic, scroll-told journey)
```

Both concepts have the **same sitemap, same content, same brand rules**. They differ in **art direction, layout and the one signature moment**. Each must be a full website, not a homepage: every route below exists, is designed and works on mobile.

### Routes (both concepts)
| Route | Page |
|---|---|
| `/` | Home |
| `/yarns` | All yarns, filterable by end use (knitting/weaving) and unit |
| `/yarns/combed-compact-knitting` | Yarn detail (sample 1) |
| `/yarns/combed-compact-weaving` | Yarn detail (sample 2) |
| `/why-veola` | Compact vs conventional ring yarn; benefits in knitting, weaving, wet processing |
| `/manufacturing` | All units overview |
| `/manufacturing/indonesia` · `/uzbekistan` · `/turkey` | Unit pages (one template) |
| `/quality-traceability` | Bale-to-cone process, contamination control, testing, cotton origin, certificates |
| `/sustainability` | Only measured/certified items (placeholders for now) |
| `/about` | Veola story and name, Indorama, news and trade fairs |
| `/resources` | Spec sheets and certificates library (filter by type/yarn/unit) |
| `/enquire` | Enquiry / sample form, regional contacts, unit addresses |
| `/enquire/thank-you` | Confirmation |
| `/privacy`, `/terms`, `/cookies` | Short placeholder legal pages |
| `404` | Designed not-found page |

All page copy is in `content/site-content.md`. Use it as written; tighten only for layout.

---

## 3. The two concepts

### Concept A: "Strand"
Light, white, engineered. The difference between Veola and ordinary yarn is the whole idea.
- **Signature moment (the only bold thing):** the hero is one yarn strand crossing the full viewport width. Left half: grey and fuzzy (conventional ring yarn, loose fibres sticking out). Right half: clean, tight Veola teal (compact yarn). Labels above: "Conventional ring yarn" / "Veola compact yarn". Headline under the clean side: **"Cotton yarn, without the fuzz."** Build it as an SVG generated in code (see `brand/patterns/yarn_strand.svg` and `reference/mockups/home.png`). On first load the fuzz settles once (≤ 1.2 s), then everything is still. Respect `prefers-reduced-motion`.
- Homepage order: strand hero → "From bale to cone, every stage removes something." (6 stages on a teal line) → "Made for what you make" (knitting/weaving as large typographic fabric lists) → "Three units, one standard" (west to east: Turkey, Uzbekistan, Indonesia) → certificates strip → Deep Teal enquiry band "Send us your fabric spec. We'll tell you which Veola fits." with the white flower symbol → footer with the endorsed lock-up.
- Follow `docs/Veola Website Guidelines v2.0.pdf` pages 5–18 closely: it is effectively the spec for Concept A.

### Concept B: "Field to Fabric"
Immersive and photographic. The site is told as one journey of a single fibre: **Field → Mill → Yarn → Fabric**.
- **Signature moment:** a single thin thread runs down the left edge of the homepage for the whole scroll. It is grey and loose at the top (raw cotton) and becomes a tight Veola-teal yarn as the visitor scrolls through the chapters; scroll-linked, no other scroll effects. With reduced motion it is simply drawn complete.
- Homepage: full-bleed hero image (cotton/field or mill; video loop later if footage is supplied) with the headline **"From field to fabric, one fibre at a time."** → Chapter 1 *Field*: cotton origin and traceability → Chapter 2 *Mill*: contamination control, combing, compact spinning, the three units → Chapter 3 *Yarn*: the range, knitting/weaving → Chapter 4 *Fabric*: what buyers make with it, enquiry.
- More dark sections (Ink `#1F2A44` and Deep Teal `#0B6E6C` bands with white text) alternating with white; big photography, larger type, chapter numbers (they are a real sequence here).
- Range shown as **fabric swatches**: CSS-drawn knit/weave textures (use `brand/patterns/` tiles as base) for single jersey, rib, interlock, poplin, chambray, oxford.
- Units as a horizontal, swipeable strip on mobile.

The two concepts must look clearly different at first glance: A is light, quiet and diagrammatic; B is photographic, dark-and-light and narrative.

---

## 4. Brand rules (non-negotiable, both concepts)

**Logo** (`brand/logos/`)
- Header: `veola_standalone_fullcolour.svg`. Footer: `veola_endorsed_fullcolour.svg`. This way Indorama appears once per page.
- On Deep Teal / Ink / dark photos: the `_white` versions. Never place the full-colour logo on Veola Teal.
- Favicon / social icon: `veola_symbol_white.svg` on Deep Teal.
- Never redraw, recolour, stretch or retype any part of the logo. Minimum widths: endorsed 240 px, standalone 120 px.

**Colour tokens**: use only these.
```
--veola-teal        #14A8A6  logo, graphics, rules. NEVER text or behind text (2.9:1)
--veola-teal-deep   #0B6E6C  buttons, links, dark bands (white on it 6.1:1)
--veola-teal-hover  #095A58
--veola-teal-tint   #E8F6F6  light section background
--veola-violet      #7171B2  accents, text only ≥ 24 px
--veola-lavender    #AAAAD5  decorative; tint #E6E6F2 for tags
--veola-cream-tint  #FFF7E8  notices
--ink               #1F2A44  body text, dark sections
--slate             #5C6670  secondary text
--warm-grey         #DDDAD3  borders;  --warm-grey-30 #F5F4F2 alt sections
--indorama-blue     #263A7F  links to Indorama only
--error             #B3261E
```
Leaf green `#71B742` and Indorama red `#E62426` exist only inside the logos.

**Type:** Noto Sans Display (headings: Light 300, Regular 400, Medium 500) + Noto Sans (text: 400, 600). Self-host via `@fontsource/noto-sans` and `@fontsource/noto-sans-display`. No other fonts. Sentence case everywhere. Body ≥ 16 px, line length ≤ 72 characters.

**Pattern:** only Indorama Pattern 1 (warp/weft), very subtle (`brand/patterns/`). No Indorama arcs.

**Photography:** real Indorama mill/cotton photography only. No posed stock models, no AI-generated images, no generic stock factories.

**Avoid template tells:** no all-caps eyebrow labels above every heading, no "→" on links/buttons, no rows of identical rounded cards with soft shadows, no gradient blobs, no carousels, no scroll-fade on every section. Square-ish corners (2 px radius). Links are underlined Deep Teal text.

**Voice:** specific, proven, plain. Every claim must be checkable. See Brand Guidelines p.15.

---

## 5. Images and media

- `images/placeholders/` has three usable photos (ring frames, mill aisle, cotton bales). They are screen captures and fairly low-resolution. Use them for now.
- **If Ronak adds full-resolution photos to `images/source/`, use those instead** (optimise to AVIF/WebP via `next/image`). Recommended from the client's SharePoint "JPEG Edited" folder: `_RIO9722` (mill aisle), `_RIO0001` (ring frames), `_RIO9708` (cones), `_RIO9686` (spindle close-up), `_RIO0119` (head office), `_RIO9786` (carding), plus a few from the 2023 drone folder; and from the IKT video, cotton-field stills for Concept B.
- Each unit should eventually show its own photos; until then reuse placeholders and keep the code ready to swap per unit.
- No video files are supplied yet. Build Concept B's hero so a muted MP4 loop can be dropped in later (`images/source/hero.mp4`) with the image as poster.

---

## 6. Placeholders for missing data

Missing: yarn counts, quality parameters (CSP, U%, IPI, hairiness), packing, capacities, spindles, years established per unit, certificate names/PDFs, sales inboxes, addresses beyond city, legal entity details.

Render them as **designed, neutral placeholders**, never invented values: e.g. a light grey bar or the text "To be confirmed by Indorama" in Slate, 14 px. Keep all such data in one typed content file per app (`/content/data.ts`) so the real values drop in later in one place.

---

## 7. Technical requirements

- **Stack:** Next.js (latest stable, App Router) + TypeScript; Tailwind CSS or CSS Modules with the tokens above as CSS variables. No UI kits (no shadcn/MUI look).
- **Responsive:** 390 px mobile → 1440 px desktop; max content width 1200 px; 8 px spacing scale.
- **Accessibility:** WCAG 2.2 AA; keyboard navigation; visible focus ring (2 px Deep Teal, 2 px offset); 44 px tap targets; alt text on every image.
- **Performance:** Lighthouse mobile ≥ 90 on Performance, Accessibility, Best Practices and SEO for the homepage.
- **Enquiry form** (`/enquire` and the side form on yarn pages): fields Name*, Company*, Business email*, Country* (dropdown), Enquiry type* (Quote / Sample / Technical / Other), Yarn of interest (pre-filled on yarn pages), Monthly volume, Message, plus privacy consent. Client-side + server validation through a Next.js route handler (`/api/enquiry`) that validates and returns success. **Do not send email yet** (inboxes unknown); log the payload server-side and redirect to `/enquire/thank-you`.
- **SEO basics:** per-page title ("Topic | Veola by Indorama") and meta description, Open Graph image, sitemap.xml.
- **Concept deployments must NOT be indexed:** add `noindex, nofollow` (metadata robots + `robots.txt` disallow all). Add a small, discreet "Concept A: draft for review" (or B) label in the footer.
- Keep the old-URL redirects from Guidelines p.19 in a config file but **disabled** for the concepts (they apply only at the real launch on veola.co).

---

## 8. Deploy to Vercel

1. Make sure the Vercel CLI is available (`npx vercel --version`).
2. If not logged in, **stop and ask Ronak to run `npx vercel login`** himself. Never handle passwords or tokens.
3. Deploy each app as its own project: `concept-a` → project name `veola-concept-a`, `concept-b` → `veola-concept-b`, with `npx vercel --prod` from each folder.
4. After deploying, open both URLs, check every route on desktop and mobile widths, fix anything broken and redeploy.

---

## 9. Definition of done

- Both concepts live on Vercel, every route in §2 working, no console errors, no broken images or links.
- Visually checked at 390 px and 1440 px (take screenshots, review them, fix issues).
- No invented facts anywhere (search the built text for numbers and check each one against this folder).
- Finish with: the two live URLs, a one-paragraph summary of each concept for the client, and a list of the placeholders still waiting for Indorama's data.

## 10. Timeline context
Seerat Soni emailed Indorama on 3 Dec: design to be finalised first, then development, with the **first draft of the website by Tuesday 8 December EOD**. The two concepts are the "design options" step, so they are needed as early as possible.

## 11. Files in this folder
```
CLAUDE.md                     this brief
content/site-content.md       all page copy + verified facts + old site text
docs/                         Veola Website Guidelines v2.0, Veola Brand Guidelines v1.0,
                              Indorama Brand Guidelines (69 pp), Indorama patterns
brand/logos/                  Veola logo set (SVG + 2000 px PNG), master .ai, Indorama logo
brand/patterns/               teal weave pattern tiles, yarn_strand.svg (Concept A hero reference)
images/placeholders/          3 mill photos usable now
images/source/                drop full-resolution photos / video here
reference/mockups/            Concept A design references (home, yarn page, unit page, mobile)
```
