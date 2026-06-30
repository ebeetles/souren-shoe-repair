# Souren Master Shoe Repair — Design Spec

## Business facts (verified)
- **Name:** Souren Master Shoe Repair (also listed as "Souren Master Shoe & Luggage Repair")
- **Owner:** Souren Bagdasaryan — confirmed directly via BBB business registration AND his own Yelp Business Owner account (not inferred from reviews — safe to use)
- **Address:** 165 S Murphy Ave, Ste A, Sunnyvale, CA 94086 (Heritage District, near S Murphy Ave & Murphy Ave Station)
- **Phone:** (408) 992-0666
- **Established:** 2002 (24 years in business). Souren came to the shop after 25 years of cobbling experience in Armenia, took over as manager in 2002, ~19+ years at this specific bench since.
- **Rating:** 4.5 stars, 135 Yelp reviews
- **Hours (confirmed, unusual — design around these honestly, don't normalize them):**
  - Tue–Fri: 12:30 PM – 6:00 PM
  - Mon, Sat, Sun: Closed
- **Services:** All leather repair — dress/casual shoes, boots, Birkenstock repair, luggage repair, handbag repair, belts, all zipper work. Authorized Heys luggage repair center. Sells Spenco/Pedaq insoles, shoe care products (polish, laces, cremes, stain remover), and Rioni Italian handbags.
- **Payment:** Zelle, Cash App, Apple Pay, credit cards, cash

## The honest brand truth (this is the design's spine)
Souren is not a polished customer-service operation — he's a one-man, old-school craftsman who is *in demand because he's good*, not because he's convenient. Real Yelp Q&A quotes from his own account capture the voice perfectly:

> "Hello sound everything no problem. Please bring my shop Tuesday to Saturday after 1 o'clock please before visit."

> "Hi Rebecca Yes, Please visit my shop I like to check. the condition in a bag Text me before visit"

This is warm, direct, slightly broken English, zero corporate gloss — and customers love him anyway. A Checkbook.org review even warns: "Because he's very good, he's also very popular and busy. It could take a long time to get your item repaired." That's not something to hide. **The design should treat slowness-because-of-craft as a badge, not an apology.** Think: a tailor's shop, not a dry cleaner's express counter.

Review highlights worth designing the page around (paraphrase these in actual site copy, never copy verbatim — these are for tone reference only):
- A customer's Chanel bag handle was fixed in under an hour for $20 after he found two additional missing screws she hadn't noticed
- A Briggs & Riley suitcase got new wheels and a new zipper, "like new"
- Multiple reviewers say they thought an item was beyond saving and he made it "look brand new again"
- He's an authorized repair center for Heys luggage and handles overpronation/orthotic advice for shoes, not just patching

## Why a template won't work here
The first two specs (A&L Pure Water, M&S Watch Repair) succeeded by being typographically restrained and text-forward. Applying that same playbook a third time risks exactly what you flagged — the sites start to feel like the same site with different color variables swapped in. This business has a different problem to solve: it's not a clean retail counter (A&L) or a precise mechanical craft displayed like an invoice (M&S watch ledger) — it's a *messy, lived-in, decades-old workbench*. The design should look and feel like that bench, not like a nicely typeset brochure about it.

## Design concept: "The Repair Counter"

The governing metaphor is a cobbler's actual workbench and the claim-ticket system old repair shops use — not a typical "hero → services grid → testimonials carousel → footer" web template. Concretely, this means:

1. **No traditional testimonials carousel.** Reviews are laid out as a loose, slightly overlapping stack of claim tags / repair tickets — like the paper tags shops staple to items when you drop them off. Each "ticket" has a torn/punched edge (CSS clip-path, not an image), a customer's review paraphrased in 1-2 sentences, a star rating drawn as small hand-stamped-looking marks, and what was repaired. This is the visual and informational centerpiece of the page — bigger and more prominent than the services list, because reviews are what convince a stranger to trust their $400 boots to a guy in a strip mall unit.

2. **No traditional hero image with overlaid text.** Instead, the top of the page is a **workbench surface**: a textured, warm dark wood/leather background (CSS gradient + grain texture, no photo needed) with 3-4 photo placeholders scattered at slight rotations like physical items laid on a bench — a boot, a tool, a swatch of leather, a bag. Each placeholder is clearly labeled in an HTML comment and on-page dev note (see Image Placeholder spec below) so you can drop in real photos later without restructuring.

3. **Hours treated as a physical object, not a text line.** Render the Tue–Fri 12:30–6:00 schedule as a small punch-card or shop-sign graphic (CSS/SVG, not an image) — like the flip signs old shops hang in the window. Closed days are visibly, deliberately struck through or flipped to a "closed" face. This makes the unusual hours feel intentional and characterful rather than apologetic.

4. **Services as a "drop-off slip."** Instead of a grid of icon+label cards (which is what both prior sites used in different forms), render services as a carbon-copy repair ticket / receipt — monospace or typewriter-style font, itemized list with a hand-checked box aesthetic next to each, like the paper slip you'd actually get handed over the counter. This is the one truly novel "signature moment" for this site, analogous to A&L's pricing section and M&S's ledger, but executed in a completely different visual language (paper/ticket vs. clean grid vs. ledger table) so the three sites don't start rhyming.

5. **Photo gallery is structural, not decorative.** A dedicated mid-page section — "From the Bench" — holds 6-8 image placeholders in an irregular, slightly imperfect grid (varying sizes/rotations, like photos pinned to a corkboard), not a uniform 3-column grid. This is the section you asked to center the design around. Build it first, design everything else to support it.

## Visual language

**Palette:** Warm, worn leather and brass — not the cool near-black of M&S, not the bright off-white of A&L. Think saddle tan, espresso brown, aged brass/copper accent, and a cream paper color for the "ticket" elements.
- Background base: `#2B1D14` (espresso leather) for the workbench/hero zone; `#F5EDE0` (aged paper cream) for ticket/content zones
- Accent: `#B8773F` (saddle tan) and `#8B6914` (tarnished brass) for stitching lines, borders, stamp marks
- Text on dark: `#F5EDE0`; text on cream: `#2B1D14`

**Typography:** A pairing that feels hand-stamped and workmanlike, not elegant.
- Headers: **Special Elite** or **Courier Prime** (typewriter/stamp feel) — evokes the carbon-copy ticket aesthetic, distinct from both prior sites' serif headers
- Body: **Libre Franklin** or **Work Sans** — plain, legible, slightly industrial sans-serif
- Avoid any script/cursive font — Souren's actual voice (per his Yelp Q&A) is plain and direct, not fancy

**Texture, not photography, does the heavy lifting until real photos arrive:** leather-grain CSS background texture (subtle noise/gradient), stitched borders (dashed border mimicking saddle-stitching) around ticket elements, a subtle paper-grain texture behind review tickets.

## Page structure

1. **Workbench hero** — dark leather-texture background, shop name in stamped typewriter type, 3-4 photo placeholders scattered at angles (see placeholder spec), tagline in Souren's own voice register: plain, direct, no marketing fluff (e.g., "Leather repair since 2002. Shoes, boots, bags, luggage — if it's leather, bring it in.")
2. **From the Bench (photo gallery)** — 6-8 irregular image placeholders, corkboard-style, captions describing what should go there
3. **Drop-off Slip (services)** — itemized repair ticket listing all services, monospace/typewriter styling, hand-checked-box look
4. **What People Bring Him (reviews)** — the claim-tag review stack, 6-8 reviews, most prominent section on the page
5. **The Shop (hours + location)** — punch-card hours graphic + embedded-map-style placeholder + payment method icons (Zelle, Cash App, Apple Pay, cards)
6. **Footer** — phone, address, plain sign-off

## Image placeholders — REQUIRED, design around these explicitly

Claude Code cannot pull real images from Yelp/Google automatically in this environment. Every image slot must be:
- A clearly bounded `<div>` with a distinct placeholder ID/class (e.g., `data-image-slot="bench-hero-1"`)
- Styled to look intentional even empty (textured fill color, dashed border, small centered caption text describing exactly what photo belongs there, e.g. "Photo: worn leather boots on the repair bench")
- Sized and positioned so dropping in a real photo later requires zero layout changes — just swapping a `background-image` or `<img src>`

Required placeholder list (minimum):
- Hero workbench scatter: 3-4 slots — a boot/shoe, a tool (awl, hammer, or thread spool), a leather swatch or bag corner, optionally Souren's hands working
- From the Bench gallery: 6-8 slots — shop exterior/sign, interior counter, Souren at work, before/after pairs if available, finished products (a repaired bag, resoled boot, fixed luggage), shelves of products (Spenco insoles, polish tins)
- Optional: a small "before/after" pair slot near 1-2 of the review tickets if specific repair stories are paired with photos later

## What NOT to do (avoiding repeat of prior specs' patterns)
- No clean serif display font for headers (used on both prior sites)
- No icon+label services grid (used in some form on prior sites)
- No symmetric, evenly-spaced layout grid as the dominant structure — embrace irregularity here specifically because the business itself is irregular (odd hours, one craftsman, decades of accumulated trust)
- Don't sanitize the "closed most of the week, can be slow to respond" reality — design it as authentic craftsman behavior, not a UX flaw to apologize for
- Don't invent reviews, photos, or pricing that weren't in the research — flag every placeholder clearly

## Tone of written copy
Plain, warm, slightly old-world — mirroring Souren's actual Yelp Q&A voice without parodying his English. Short sentences. No "elevated craftsmanship" marketing language. Example hero line: "Bring it in. If it's leather, Souren can probably fix it." Example services intro: "Twenty-four years on Murphy Ave. Shoes, boots, bags, luggage, belts — anything leather."
