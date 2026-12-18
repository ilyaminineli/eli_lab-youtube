# eli_lab — Minimal Cover Visual System

**Status:** Archive Plate selected; implementation established with first cover  
**Purpose:** provide a repeatable minimal visual language that feels authored, source-faithful and recognizably eli_lab without looking AI-generated.

## Design thesis

Minimalism for eli_lab is not merely fewer elements. It is a stricter relationship between the source image, the frame, typography and empty space. The cover should feel like an archival plate, a scanned image or a page from an artist's visual notebook—not a generic YouTube thumbnail template.

## Selected direction — Archive Plate

The selected visual system is based on the owner's monochrome draft and the first finished cover for `さよならもなく`.

### Core geometry

- 16:9 landscape plate.
- One heavy outer rectangular border.
- One left-side vertical divider / marginal column.
- One dashed focus rectangle around the main subject.
- Four restrained registration brackets.
- The central field remains mostly empty.
- Small title / index labels remain secondary.

### Image treatment

- One authentic video still or original artwork.
- One figure, object or gesture.
- High-contrast black / white / neutral-grey treatment.
- Preserve real grain, blur, material texture and edge breakup.
- Use crop, thresholding and tonal mapping to create the archive-plate appearance.
- Do not generate or reconstruct the subject, costume, hands, face or anatomy.
- Do not use generative fill to invent missing details.

### Typography

- Japanese lyric / annotation may run vertically in the left marginal column.
- The lyric is an authored annotation and may differ from the song title.
- The Japanese song title can appear as a small identifier, subordinate to the subject.
- English is optional and smaller.
- Typeset all text after image treatment using editable SVG / vector text.
- Never use image-model lettering for Japanese text.
- Prefer one clear primary text element plus one subordinate identifier; remove ambiguous overlapping text.

### Palette

- Warm paper / near-white.
- Ink black.
- Neutral grey for secondary indexing.
- No default red. Red remains associated with the COLLAGE family unless the source artwork itself requires it.

## First implementation

**Work:** `さよならもなく — Without Farewell`  
**Frame:** 01:12 (72 seconds), source frame supplied by the owner  
**Vertical lyric:** `渡せないまま`  
**Export:** 1280×720 PNG  
**Editable master:** SVG with embedded source-derived figure and paper texture

The character is extracted from the genuine still. No AI-generated replacement character was used. The overlapping grey vertical type in the user's original draft was removed; the lyric and title hierarchy were separated.

## Other visual families remain distinct

- **COLLAGE:** layered paper, multiple stills, photocopy texture, cutouts and red accents.
- **ARCHIVE PLATE:** single source frame, monochrome treatment, archive geometry and generous negative space.
- **DOCUMENT:** photographic record, restrained captions and provenance.

Share typography standards, margins and editorial discipline across families, but do not force every work into Archive Plate.

## Production workflow

1. Select a genuine frame and preserve its timestamp.
2. Crop non-destructively; document what is removed.
3. Use restrained tonal / threshold treatment without changing character design.
4. Add frame geometry and Japanese typography deterministically.
5. Export at 1280×720.
6. Preserve PNG export and editable SVG master.
7. Inspect at 320px and 160px.
8. Verify the image against the original video and check Japanese text.

## Evaluation

- Does the silhouette / object read immediately?
- Does the cover feel like an authored archival object?
- Is the lyric legible at small size without dominating the image?
- Does the frame structure feel purposeful rather than decorative?
- Is the image recognizably sourced from the actual work?
- Does it avoid generic AI polish and fabricated visual details?
- Can it sit beside COLLAGE and DOCUMENT covers without flattening their differences?

## Anti-patterns

- AI-generated or garbled Japanese lettering.
- AI-redrawn character face, costume, proportions or hands.
- Invented props or fabricated interface graphics.
- Glossy plastic surfaces unlike the actual footage.
- Excessive sharpening, bloom, artificial smoothness or random overlays.
- Tiny metadata clusters and generic template styling.
- Calling a cover successful solely from CTR without checking watch time and traffic-source mix.

## Testing

The first Archive Plate cover is a design asset, not a reported performance winner. For EXP-001, compare the current live collage thumbnail with the Archive Plate candidate while keeping title / description / tags fixed. If sample size is too small, leave the test inconclusive. On future uploads, choose the family that fits the actual work rather than applying a universal style.
