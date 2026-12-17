# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Next.js (App Router, latest stable) + TypeScript, plain CSS with brand tokens as CSS variables, self-hosted Noto Sans / Noto Sans Display via @fontsource. No UI kits. Two concept apps (`/concept-a`, `/concept-b`), each deployed to its own Vercel project and GitHub repo, and since 7 Dec 2026 the combined first draft (`/website`), which the client asked for. Pinned by the brief in CLAUDE.md §7.

## Users

B2B yarn buyers at knitting, weaving and home-textile mills, who need to know the range, the end use, which unit supplies it and how to enquire. Alongside them: technical / QA teams who test and approve yarn (specifications, quality parameters, process control); brand sourcing and compliance teams who need cotton origin, traceability and certificates with validity dates; existing customers who need documents and regional contacts. Most visits are evaluative and arrive from sales emails, trade fairs and search, on desktop and on phones.

## Product Purpose

veola.co for Veola, Indorama's premium combed compact cotton yarn, covering all three Indorama spun yarn units (Indonesia, Uzbekistan, Turkey). The site turns technical yarn buyers into qualified enquiries and gives them the evidence they need to approve Veola. Success: qualified enquiries per month by region and unit, spec sheet and certificate downloads, enquiry completion rate, organic search for compact cotton yarn terms. The old veola.co (2011, Flash, stock models) is offline and is replaced completely.

## Positioning

Compact spinning condenses fibres before twist, so they are bound into the core: visibly fewer loose fibres than conventional ring yarn. Combined with optical + ultrasonic contamination detection in the blowroom and documented raw cotton origin, under Indorama, whose first business (1975) was spun yarn.

Country positioning, as Indorama markets it to global clients (client email, 6 Dec 2026; `content/client-feedback-2026-12-06.md`):
- Indonesia leads: Veola is produced in plants in Indonesia; largest capacity and product portfolio; head office; where Indorama started its operations.
- Uzbekistan: a farm-to-yarn story; mechanised farming; OEKO-TEX and regenagri certifications.
- Turkey: strategically located; relatively smaller production, third of the three.
Nothing may claim Veola is spun in Uzbekistan or Turkey. Units appear in that order of prominence.

## Operating Context

Buyers compare yarn against fabric specs (single jersey, rib, interlock; poplin, chambray, oxford). Knitting yarn is waxed, weaving yarn unwaxed. Evaluation runs through spec sheets, certificates, samples and quotes routed to regional sales teams. Units: PT Indo-Rama Synthetics Tbk, Purwakarta, West Java (first Veola compact plant 2008, second 2016); Indorama Kokand Textile, Kokand, Fergana Valley; Indorama İplik, Çorlu, Tekirdağ.

## Capabilities and Constraints

- Every route in CLAUDE.md §2 exists in both concepts; enquiry form posts to `/api/enquiry` (validates, logs, no email yet).
- Missing data (counts, CSP, U%, IPI, hairiness, packing, capacity, spindles, years per unit, certificate names/PDFs, inboxes, full addresses, legal entities) renders as neutral "To be confirmed by Indorama" placeholders from one typed `/content/data.ts` per app.
- Concepts are noindex, nofollow; old-URL redirects kept in config but disabled.
- Undecided: final photography per unit, video, inboxes, response time, certificate list.

## Brand Commitments

Veola Brand Guidelines v1.0 and Website Guidelines v2.0 are binding (see CLAUDE.md §4). Endorsed product: standalone logo in header, endorsed lock-up in footer, so Indorama appears once per page. Fixed colour tokens; Veola Teal never for text. Noto Sans Display + Noto Sans only, sentence case. Indorama Pattern 1 only, very subtle. Voice: specific, proven, plain; every claim checkable. Square-ish corners (2 px), underlined Deep Teal links, no arrows on links.

## Evidence on Hand

- Copy: `content/site-content.md` (approved draft copy).
- Logos: `brand/logos/` (SVG set). Pattern tiles: `brand/patterns/`. Strand reference: `brand/patterns/yarn_strand.svg`.
- Photos: `images/source/edited/` (full-resolution Purwakarta shoot, _RIO series), `images/source/drone/`, `images/source/video/` (IKT film: mechanised cotton picking, bales, Kokand mill). Indorama is shooting new photos and video. A third-party ring vs compact macro photo was sent as reference only and must not be used.
- Certifications known by name only: OEKO-TEX and regenagri (Uzbekistan). Scope, documents and validity dates are not supplied.
- Absent and never to be fabricated: any figure, other certification, customer, award, percentage, test result, address beyond city, contact inbox.

## Product Principles

1. Evidence over adjectives: every claim links to a spec, a process step or a certificate.
2. One enquiry path from every page.
3. Show the mechanism: the difference between compact and ring yarn is visible, so show it.
4. Placeholders are honest and designed, never invented values.
5. Editable later without a developer: all data in one place.

## Accessibility & Inclusion

WCAG 2.2 AA; keyboard navigation; visible 2 px Deep Teal focus ring with 2 px offset; 44 px tap targets; body ≥ 16 px; alt text on every image; prefers-reduced-motion respected. Mobile-first (390 px) through 1440 px, confirmed by the user.
