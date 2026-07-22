---
name: Birrificio Ugliancaldo
description: Birrificio artigianale e agriturismo nel cuore delle Alpi Apuane — l'estensione digitale delle etichette woodcut delle birre.
colors:
  label-black: "#1c1a16"
  alpine-green: "#2f5c34"
  alpine-green-light: "#4a7f45"
  paper: "#f2f2ec"
  ink: "#211e19"
  ink-soft: "#4a463f"
  stone-200: "#e4e1d8"
  stone-100: "#f7f6f1"
  salvan-red: "#a83a2c"
  mazzolesa-green: "#5fa668"
  canalata-gold: "#dfb63c"
  cambra-orange: "#d2702f"
typography:
  display:
    fontFamily: "'BirrificioBrand', Georgia, serif"
    fontSize: "clamp(2rem, 4.5vw, 3.5rem)"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "normal"
  body:
    fontFamily: "system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "'BirrificioBrand', Georgia, serif"
    fontSize: "0.8rem"
    fontWeight: 700
    letterSpacing: "0.08em"
rounded:
  sm: "6px"
  md: "10px"
  badge: "999px"
spacing:
  sm: "0.75rem"
  md: "1.5rem"
  lg: "3rem"
  xl: "6rem"
components:
  button-primary:
    backgroundColor: "{colors.alpine-green}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "0.9rem 2.25rem"
  button-primary-hover:
    backgroundColor: "{colors.alpine-green-light}"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.alpine-green}"
    rounded: "{rounded.sm}"
    padding: "0.9rem 2.25rem"
---

# Design System: Birrificio Ugliancaldo

## Overview

**Creative North Star: "The Bottle Label, Scaled Up"**

The brewery already has a real, confirmed visual identity: a woodcut mountain badge (birds over a jagged Apuane skyline), a vintage typewriter display face doing duty as the brand font, and honest product photography — bottles laid on lichen-covered granite, standing against the stone village of Ugliancaldo, propped in an old millstone. The labels themselves are not cream-and-kraft-paper rustic; they're graphic and confident — black label ground, a saturated alpine-green mountain illustration, a white-on-navy cloud sky, and one bold color ring per variety (red, green, gold, orange). The site's job is to be that label at browser scale: dark, graphic, photographic, never a generic "craft beer" template of chalkboards and hop icons.

This is a redesign that inherits an incomplete-but-real brand: keep the logo, the typewriter face, the per-beer color coding, and the real photography; build the web-native system (nav, cards, forms, grid) that was missing around them.

**Key Characteristics:**
- Dark, label-black grounding on hero/nav/footer; a cool, ink-neutral paper (not cream) for reading sections.
- One deep alpine green as the site's single committed accent; the four beer colors are identity, not decoration.
- Real photography everywhere a photograph belongs; clearly labeled placeholders where content (agriturismo rooms, trekking routes) doesn't exist yet.
- The vintage typewriter face carries every heading and label; body copy stays in a plain system sans for long-form legibility.

## Colors

The palette is lifted directly from the labels and the woodcut mark, not from a generic "rustic brand" preset.

### Primary
- **Alpine Green** (`#2f5c34`): the brewery's one committed accent — primary buttons, links, active nav state, icons, the mountain motif. Used deliberately, not spread thin.
- **Alpine Green Light** (`#4a7f45`): hover/active state for green surfaces only.

### Secondary — Beer Identity Colors
- **Salvan Red** (`#a83a2c`): Salvan (birra alle castagne) — label ring, tag, card accent wherever Salvan is referenced.
- **Mazzolesa Green** (`#5fa668`): Mazzolesa (IPA) — same role for Mazzolesa. Distinct enough from Alpine Green to avoid collision; never used as the site's general accent.
- **Canalata Gold** (`#dfb63c`): Canalata (bionda).
- **Cambra Orange** (`#d2702f`): Cambra (APA ambrata).

### Neutral
- **Label Black** (`#1c1a16`): hero backdrops, nav-at-top, footer, page-hero bands — the site's "label ground."
- **Paper** (`#f2f2ec`): reading-section background. A true neutral with a whisper of green, not a warm cream — matches the labels' cool cloud-white, never the AI-default sand/parchment band.
- **Ink** (`#211e19`): primary text color on Paper.
- **Ink Soft** (`#4a463f`): secondary text, captions, metadata.
- **Stone 200 / Stone 100** (`#e4e1d8` / `#f7f6f1`): card backgrounds, dividers, subtle section banding on Paper.

### Named Rules
**The One Accent Rule.** Alpine Green is the only color used for interactive/navigational meaning (links, active states, primary CTAs). The four beer colors identify a specific beer and nothing else — never repurposed as generic decoration or a second brand accent.

## Typography

**Display Font:** 'BirrificioBrand' (the brewery's own vintage typewriter face), with Georgia serif fallback
**Body Font:** system-ui stack (`-apple-system`, 'Segoe UI', sans-serif)

**Character:** A stamped, hand-labeled display face against a plain, highly legible body sans — the same contrast the actual bottle label uses (bold typewriter beer name over a clean informational strip).

### Hierarchy
- **Display** (700, `clamp(2rem, 4.5vw, 3.5rem)`, 1.05): Hero title, page-hero H1s. Reserved for the biggest single statement per page.
- **Headline** (700, `clamp(1.5rem, 3.2vw, 2.25rem)`, 1.15): Section titles.
- **Title** (700, 1.25–1.75rem, 1.2): Card titles (beer names, room names, route names).
- **Body** (400, 1rem–1.05rem, 1.7–1.8): Paragraphs, max 70ch.
- **Label** (700, 0.75–0.85rem, uppercase, 0.08em tracking): ABV/IBU stats, badges, nav links, form labels — the "printed strip" text from the label.

### Named Rules
**The Stamped Heading Rule.** Every heading uses the display face at full weight; never a lighter weight or a different family, even at small sizes — the typewriter stamp is the brand's one recognizable typographic gesture.

## Layout

Content sits in a 1200px max-width container (existing convention, unchanged). Section rhythm alternates Label Black (hero, page-hero bands, footer) and Paper (reading sections) — never two dark or two card-heavy sections back to back. Two-column layouts (`.two-col`, image + text) remain the working pattern for storytelling sections; they collapse to one column under 900px. Grids of cards use `repeat(auto-fit, minmax(260px, 1fr))` where the item count is open-ended (rooms, trails); fixed `repeat(4, 1fr)`/`repeat(2, 1fr)` stay for the four beers, which are a closed, known set.

## Elevation & Depth

Flat by default; a soft, ink-tinted shadow (not pure black) lifts cards and photography off Paper backgrounds to read as physical objects (a photo print, a bottle) rather than UI panels. No shadows on Label Black surfaces — depth there comes from the photography and the woodcut motif, not from card chrome.

### Shadow Vocabulary
- **Card** (`box-shadow: 0 4px 14px -2px rgb(28 26 22 / 0.14), 0 2px 6px -2px rgb(28 26 22 / 0.10)`): beer cards, room cards, the contact form, the hours card.
- **Lifted** (`box-shadow: 0 16px 32px -8px rgb(28 26 22 / 0.22)`): hover state on interactive cards, the featured photography frame.

### Named Rules
**The Ink Shadow Rule.** Shadows are tinted from Ink (`#211e19`), never pure black — keeps the site feeling warm and printed rather than digital-flat.

## Shapes

Cards, photos, and inputs use an 10px corner radius (`--radius-md`) — soft enough to feel handled, not soft enough to feel like a mobile app. The woodcut badge's oval silhouette is reserved as a signature shape for the logo mark itself, the section-divider motif, and small beer-variety swatches — never stretched over full photographs, which stay rectangular so the real documentary photography reads on its own terms. Badges/stat pills use full pill radius (`999px`).

## Components

### Buttons
- **Shape:** 6px radius, generous horizontal padding (`0.9rem 2.25rem`).
- **Primary:** Alpine Green background, Paper text; hover shifts to Alpine Green Light with a 1px lift.
- **Outline:** transparent fill, Alpine Green border + text; hover fills solid Alpine Green with Paper text.
- **On Label Black:** outline buttons use Paper as the border/text color instead of Alpine Green, since green-on-black reads muddy.

### Beer Variety Chip
- **Style:** small pill, Label Black background, colored 2px border in that beer's identity color, uppercase Label type in the same identity color.
- **Use:** the only place decoration is allowed to be purely a color swatch — always paired with the beer's name, never standalone.

### Cards / Containers
- **Corner Style:** 10px radius.
- **Background:** Stone 100 on Paper sections; never a second dark card floating on a dark section.
- **Shadow Strategy:** Card → Lifted on hover (see Elevation).
- **Border:** none by default; a 2px identity-color top border only on beer cards.

### Inputs / Fields
- **Style:** 1px Stone 200 border, Stone 100 fill, 10px radius.
- **Focus:** border shifts to Alpine Green with a soft 3px Alpine-Green-at-15%-opacity ring.
- **Error:** border shifts to a clear red (`#ef4444`, unchanged from incumbent), inline message below the field.

### Navigation
- Display-face nav links, uppercase-free (title case, matching existing convention). Transparent-over-hero at page top on the homepage only; solid Label Black elsewhere and after scroll. Active route gets a green underline that grows from the left. Mobile collapses to a full-width Label Black panel.

### Placeholder Content Card (signature — new)
Used for agriturismo rooms and trekking routes where no real content exists yet. Visually distinct from a finished card: a dashed Stone 200 border, a small "Contenuto di esempio" / "Sample content" label-face tag in Ink Soft, and no fabricated photography — a flat Stone 100 fill with the woodcut mountain mark watermarked at low opacity instead of a stock photo. Never uses the solid card shadow of real content, so it reads as provisional at a glance.

## Do's and Don'ts

### Do:
- **Do** pull every color from the real labels and the woodcut mark (see Colors) — no invented "craft beer" palette.
- **Do** use real photography (village, rock, ivy, millstone, per-beer bottle shots) for every section that can take one.
- **Do** mark unfinished content (rooms, trails) with the Placeholder Content Card, never a stock photo standing in for reality.
- **Do** keep IT/EN parity — no new copy ships in only one language.

### Don't:
- **Don't** introduce a cream/parchment background — the brand's own paper tone is cool, not warm.
- **Don't** use hop icons, chalkboard textures, or distressed "craft" lettering — the real brand assets already do this job better.
- **Don't** stretch the oval badge silhouette over full photographs; reserve it for the mark, dividers, and swatches.
- **Don't** let a beer's identity color leak into general site decoration — it means that beer, specifically, or nothing.
