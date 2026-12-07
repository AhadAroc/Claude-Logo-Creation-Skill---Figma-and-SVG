---
name: figma-logo-craft
description: Use whenever crafting, iterating on, critiquing, or presenting logo concepts, brand marks, wordmarks, monograms, or app icons in Figma, even if the user only says "brand", "identity", "icon", or "make me a logo". Includes an annotated index of 25 reference logos (you add the images locally) to study before drawing. Covers choosing a logo type, applying current tech/SaaS conventions (with data), color and typography rules, structured geometry, clean Figma layer organization, optical spacing, a small-size/monochrome audit, and honest handoff notes for manual vector refinement.
---

# Figma Logo Craft

A logo is a recognition tool: it lets people link a product or service to a company and carries the brand's core idea at a glance. Everything below serves that. When a rule conflicts with the brief, the brief wins, but say so out loud and explain why.

## Workflow

1. **Brief & direction check.** Before drawing, lock down:
   - Core message / metaphor (one sentence).
   - Audience and brand personality (playful, serious, sophisticated).
   - Industry and competitors (see "Industry conventions" so you know what to match or avoid).
   - Use cases: app icon, favicon, wordmark, lockup, signage, animation, 3D/motion.
2. **Study the reference gallery** (see "Reference gallery"): open `references/index.md`, view 3-5 matching previews, and note which technique you will borrow. Do this before sketching.
3. **Pick the logo type deliberately** (see "Logo types"). State which type(s) you're exploring and why.
4. **Explore before specifying.** Produce 3+ structurally different approaches on separate frames (different type, not just different color). Only then build a construction/grid sheet for the chosen one.
5. **Build cleanly in Figma** (see "Figma hygiene").
6. **Mandatory quality & handoff audit** (see "Audit"). Never present a logo as final without it.

## Reference gallery

`references/` holds an annotated index of real logos to learn from. The logo images themselves are not distributed with this skill, because they belong to their brands. Each user builds a local copy (see the README). Use it deliberately:

1. Read `references/index.md` first (one entry per logo: type, tone, technique to borrow, caution). Do not open all 25 files.
2. Choose 3-5 entries that match the brief's logo type, tone, or industry. View `references/previews/<id>.png` to actually see them. If the file is not there, ask the user to save it from the source listed in `index.md`, or work from the index notes alone and say so.
3. For entries that have one locally, read `references/svg/<id>.svg` as text to study construction (curve structure, how letters share strokes). Previews are the only visual; SVGs are for geometry, not viewing.
4. Read `references/techniques.md` for the technique catalog (one-letter surgery, ligatures, ink traps, shaped lockups, etc.) and name the technique you are applying in your concept notes.

Rules:
- Study technique, never copy. These are other brands' trademarks; do not reproduce or lightly rework them in deliverables, and never commit the image files to a public repo (the bundled `.gitignore` keeps them out).
- The gallery is wordmark-led and mostly Latin script. It has no pictorial marks, emblems, mascots, or Arabic examples, so do not generalize from it to those types.
- The index notes are unverified first-pass observations. If the user corrects one, trust the user.

## Logo types (choose, don't drift)

| Type | What it is | Strong fit | Watch out |
|---|---|---|---|
| Wordmark | Name set in distinctive type | Tech, professional services, media, retail, nonprofits | Long names get unreadable small; needs a compact variant |
| Lettermark / monogram | Initials | Luxury, family/legacy, studios, long names | Initials must be distinctive, not just two letters in a font |
| Letterform | One stylized letter as the mark | Startups, agencies, media, food | Needs to work as both letter and symbol |
| Pictorial mark | Literal symbol (Apple, Target) | Food, retail, nonprofits, tech | Needs recognition before it can stand alone |
| Abstract mark | Geometric, non-literal (Pepsi, Toyota) | Tech, finance, consulting, wellness | Meaning must be supplied by brand; no built-in clue |
| Line-drawing | Minimal stroke(s), often continuous | Fashion, creative agencies, tech | Stroke weight must survive scaling |
| Combination mark | Symbol + wordmark | Almost anything | Design the symbol-only and text-only states too |
| Emblem / badge | Text inside a frame or crest | Heritage, education, luxury, clubs | Fine detail dies at small sizes; needs a simplified version |
| Mascot | Character | Food, kids, sports, gaming | Needs a flat, simplified variant for small use |
| Animated | Logo with motion | Tech, media, gaming, agencies | Design a static frame that still works alone |
| 3D | Depth, lighting, render | Tech/gaming, automotive, luxury, studios | Must always have a flat 2D master; 3D is a variant, not the source |
| Dynamic / responsive | Adapts by context or platform | Media, social, platforms | Define the fixed core and the variable parts explicitly |

Abstract marks pair well with a wordmark for context and versatility.

## Industry conventions: tech / SaaS (data-informed defaults)

Source: an analysis of 128 tech/SaaS logos (Medium / Design Bootcamp, roughly 2025). It is one author's sample, so treat the numbers as the *default expectation to match or deliberately break*, not law.

- **Structure:** 72% are icon + text, 21% text only, 6% icon only. Default to a combination mark with a standalone-capable icon.
- **Icons:** about 30% of icons use the brand's first letter; 33% use basic shapes (square, circle, triangle) while 67% use more complex forms (arrows, waves). Letter-in-shape is common, so differentiate with a concrete idea.
- **Typeface:** 93% use a sans-serif. Serif, slab, and script are common in DTC brands but rare in tech. Choosing one is a real positioning decision.
- **Case:** title case 48%, all-lowercase 42%, all-uppercase 10%. The industry-wide drift is away from all-caps (Walmart, Target, AT&T, and Staples dropped it; Mastercard moved to lowercase). Default to title case or lowercase; justify all-caps.
- **Two-word names:** 100% in the sample are closed up with no space (e.g. NetSpring). Default to joining them or using case/weight changes instead of a gap.
- **Color:** 51% are black. When color is used, blue leads (18%), then orange (10%), then green (8%). A distinctive hue is a cheap differentiator in a blue sea.
- **Direction:** forward/rightward motion (italic, angled shapes) signals progress and is common in tech.

## Color rules

- Choose color from brand personality, then verify it doesn't collide with direct competitors.
- Rough associations (starting points, with exceptions): red = energy, urgency, overwhelms if not balanced; blue = trust, productivity, finance/business; green = nature, growth, calm; black = power, premium (overuse turns negative); yellow = playful, attention-grabbing, use sparingly; white = space and clarity.
- Shoppers form judgments about a brand quickly and largely on color, so the logo palette usually becomes the website palette. Check they work together.
- Limit the palette to 1-3 colors. Strong contrast between mark and background is non-negotiable; light-on-light looks flat.
- Always design the one-color version first. Color is an addition, not the foundation.

## Typography rules

- Custom or modified letterforms beat an untouched default font. Change something purposeful (a cut, a joined pair, a distinctive terminal) and keep it systematic across the word.
- Readability beats ornament: ornate or highly stylized letters collapse at small sizes.
- Pair a wordmark with a symbol only if each has a job. Many brands use a tagline version for large formats and a cleaner version without it for small ones.
- Multi-script brands (e.g. Latin + Arabic): design both lockups together, match stroke contrast and optical weight, and check baseline and x-height alignment in each direction. Don't just translate and drop in.

## Lessons from logo evolution

Pattern across long-lived brands (Shell, Apple, Nike, Pepsi, Mastercard, Mercedes-Benz, Firefox, Microsoft):

- Marks trend toward **simplification**: literal illustrations (a clamshell, Newton under a tree, a phoenix) become flat, ownable shapes.
- Strong marks eventually **drop the name** and stand alone (Shell, Nike, Apple, Pepsi). Design the symbol so it could survive that, even if it won't today.
- Successful redesigns are **evolutions that keep the core equity** (the three-pointed star, the lion, the swoosh, the arch of circles), changing finish, color, or weight rather than the idea.
- Ornament is gradually shed; flat, flexible, screen-first versions win.
- Redesign cadence matters: frequent overhauls erode recognition. When iterating a client's existing mark, identify the equity (shape, color, idea) before touching anything.

## Lessons from e-commerce / retail logos

- A single small detail can carry the story (Amazon's arrow doubling as a smile and an A-to-Z promise; Alibaba's hidden smiling face inside a lowercase "a"). Prefer one clever, legible idea over several.
- Balance a heavy, authoritative element with one light accent (black wordmark plus an orange arrow).
- Retail tends toward friendlier lowercase and a simple accent shape over aggressive caps.
- Older case studies are dated. Use them for reasoning patterns, not as current trend evidence.

## Figma hygiene

- Name every frame and layer semantically: `Mark / Primary`, `Mark / Mono Black`, `Grid / 96u`, `Notes / Construction`, `Lockup / Horizontal`, `Lockup / Stacked`.
- Build on a unit grid (e.g. 96u) and keep stroke weights consistent or tied to a clear ratio.
- Keep primary, mono, reversed, and small-size variants as sibling frames, not hidden layers.
- Use color styles/variables for every fill; no stray hex values.
- Outline text only in final delivery frames. Keep a live-text version for editing.
- Avoid clutter and micro-details that break at small sizes.

## Audit (mandatory before presenting)

Run each check and record the result in `Notes / Audit`:

1. **Silhouette:** solid black on light and solid white on dark. Still recognizable?
2. **Small size:** view at 16px (favicon), 32px, and ~48px (app icon). Do counters stay open, strokes survive, details stay readable?
3. **One-color and low-contrast:** works without gradients, shadows, or effects?
4. **Large size:** still has quality up close (no sloppy joins)?
5. **Lockups:** symbol alone, wordmark alone, horizontal, and stacked all balanced and legal?
6. **Differentiation:** side by side with 3-5 competitors, is it distinct, and not an accidental lookalike?
7. **Timelessness:** does it depend on a trend that will date quickly?
8. **Context mockup:** tested on a site header, app icon, and social avatar, not just on a blank canvas.

## Handoff notes (be honest)

State plainly what Figma output is not: a concept, not final production vectors. List every spot a human designer must refine with the pen/Bezier tools:

- Curves with uneven tension or kinks.
- Intersections, overlaps, and boolean seams.
- Optical alignments (round shapes need slight overshoot; triangles and diagonals need visual centering instead of mathematical centering).
- Stroke-to-outline conversion and joins.
- Kerning pairs, especially in custom wordmarks.

Also deliver: the type choice and rationale, color values, clear-space and minimum-size recommendations, and which variants are included.
