# ELI LAB — Minimal Cover Visual System

**Status:** active research prototype  
**Purpose:** develop a minimal, visibly authored alternative to dense photocopy-collage thumbnails.

## Design thesis

A cover can be minimal without becoming generic. The goal is not a smooth AI illustration or a universal thumbnail template. It is a repeatable art-direction system built from actual frames, careful cropping, precise typography, negative space and restrained image treatment.

A minimal cover should feel like a still from the same artwork, re-authored as a small poster.

## Core rules

1. **One image:** use a genuine video frame or a crop from original artwork.
2. **One focal point:** a face, gesture, silhouette, object or spatial detail.
3. **One typographic gesture:** Japanese title first; English translation is secondary or omitted.
4. **Large negative space:** avoid label clusters, decorative UI and excessive frames.
5. **Restrained palette:** one image palette plus one ink accent where needed.
6. **Real texture:** preserve original grain, blur, noise and surface imperfections.
7. **Consistent system:** fixed margins, title scale, alignment logic and a small type family across a series.
8. **Work-specific variation:** let the source artwork determine crop, palette and placement.

## Candidate modes

### M-01 — Single-frame still
- Actual frame, near full-bleed.
- Tonal adjustment only.
- Small Japanese title anchored in one quiet corner.
- No extra graphics unless the source requires them.

### M-02 — Negative-space composition
- Crop a real frame to isolate the subject and remove baked-in captions / interface graphics where practical.
- Place the subject off-centre.
- Set a small title into naturally dark or empty space.
- Do not reconstruct missing subject details with generative filling.

### M-03 — Symbolic fragment
- One verifiable object or location from the video.
- Very small title and discreet project mark.
- Use only if the symbol is genuinely important to the work.

## Typography
- Japanese title is primary.
- Use a deliberate Japanese typeface or existing authored lettering.
- Typeset text after image processing; never trust generated image text for kanji accuracy.
- English is optional and smaller.
- Maintain legibility at 160px preview width.

## Production workflow
1. Select real candidate frames and retain their timestamps.
2. Crop non-destructively; document what was cropped out.
3. Make restrained tonal / grain adjustments without changing character design.
4. Compose with editable SVG / vector text where possible.
5. Export at 1280×720; preserve source and checksum.
6. Inspect at 320px and 160px.
7. Compare against the actual video and source character proportions.

## Current EXP-002 prototypes

See [EXP-002 record](../experiments/2026/EXP-002-minimal-cover/README.md).

Initial prototypes were generated from supplied stills:
- Single-frame still at 162s.
- Clean negative-space composition from the back-turned gesture at 54s.

The single-frame option is a reasonable early direction. The clean negative-space variant is more promising as an authored system because it removes baked-in frame graphics and creates a quiet field for typography. Neither has been tested on YouTube; no performance claim is made.

## Evaluation
- Is the focal point understood at a glance?
- Can the image be identified as belonging to the actual video?
- Is the Japanese title legible at small size?
- Does it feel art-directed rather than AI-generated?
- Is the visual distinct without relying on generic anime key art?
- Does it work alongside, rather than erase, the channel's collage identity?

## Anti-patterns
- AI-generated or garbled Japanese lettering.
- AI-redrawn character face, costume, proportions or hands.
- Invented props or fabricated message interfaces.
- Glossy plastic surfaces unlike the actual footage.
- Excessive sharpen, bloom, artificial smoothness or random overlays.
- Tiny credits / metadata blocks and generic template styling.
- Calling a cover successful solely from CTR without checking watch time and traffic-source mix.

## Testing
Do not combine minimal-style research with EXP-001's collage test for the same video. Test one minimal variant against a collage cover on a later suitable upload or a separate test window. Keep the title and metadata constant. Compare impression count, CTR by traffic source, watch-time share, average view duration, average percentage viewed and subscribers gained. Treat low-volume outcomes as inconclusive.


## Owner-supplied archive-plate direction (2026-12-18)

The owner supplied a monochrome draft with a central figure, heavy rectangular frame, dashed focus box, a white field, and vertical Japanese text in the left margin. This is the current preferred minimalism direction for design discussion. It is less like a generic negative-space portrait and more like an archive / specimen / scan plate. See [EXP-002](../experiments/2026/EXP-002-minimal-cover/README.md) for the design assessment and refinement paths.
