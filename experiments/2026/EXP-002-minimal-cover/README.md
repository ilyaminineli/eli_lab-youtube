# EXP-002 — Archive Plate Minimalism

**Status:** direction selected; first cover created; not applied to YouTube  
**Owner decision:** 2026-12-18  
**Purpose:** establish a distinctly authored eli_lab minimal cover language built from genuine source frames rather than AI-generated character art.

## Decision

**Archive Plate is now the selected minimalism direction for eli_lab.**

The user-supplied monochrome draft establishes the visual grammar: one isolated figure, a heavy rectangular frame, a dashed focus box, a white paper field, a vertical Japanese lyric annotation, and restrained archive-like indexing. This is not a generic clean thumbnail or a simplified collage. It treats the image as a recorded / observed fragment.

The COLLAGE family remains valid for works whose visual language benefits from density, layering, photocopy textures and red accents. Archive Plate is a separate minimal family, not a replacement template for every upload.

## First finished cover — さよならもなく

**Asset:** `Archive_Plate_さよならもなく_1280x720.png`  
**Format:** 1280 × 720 PNG, 16:9  
**Editable source:** `Archive_Plate_さよならもなく_editable.svg`  
**Source frame:** original video frame at 01:12 (72 seconds), `frame_0004_72_000s.webp`  
**Primary vertical text:** `渡せないまま` — transcribed from the actual frame  
**Small title lockup:** `さよならもなく`

The figure was extracted and processed from the real video still. The character was not redrawn or generated. Japanese lettering and frame geometry were typeset / drawn deterministically after image processing. The previously generated AI-assisted A1/A2 character mockups are superseded as visual targets and must not be used as final assets.

The new cover was checked at 320×180 and 160×90 preview sizes. At 160px, small index labels naturally recede; the primary silhouette, border geometry and vertical lyric remain the main composition.

**Important:** the cover is a finished local asset, but it has **not** been uploaded to YouTube and has not replaced the current thumbnail. No Test & Compare test has been started.

## Visual specification

### Composition

- One genuine frame / one central figure.
- Outer rectangular plate border.
- Left-side vertical divider and lyric annotation.
- One dashed inner focus rectangle.
- Four registration brackets around the focus area.
- Broad paper field / negative space.
- Small title identifier, subordinate to the image.
- No collage insets, no production-credit blocks, no fabricated message UI.

### Palette

- Warm off-white paper.
- Near-black ink.
- Neutral grey for secondary indexing only.
- Red is not a default Archive Plate color; reserve red for COLLAGE works unless the work itself calls for it.

### Texture and source integrity

- Preserve actual frame grain, blur and tonal breakup.
- Do not invent or reconstruct the character.
- Do not alter costume, anatomy, face, hands or pose.
- Use threshold / tonal mapping / crop / scale only.
- Do not use generative fill to rebuild missing subject areas.

### Typography

- Primary Japanese phrase can be a lyric / annotation, not necessarily the song title.
- Japanese glyphs must be typeset after image processing.
- Use one principal text element and one subordinate title or index.
- English is optional and should not compete with Japanese.
- Keep text editable in SVG / vector source.

## Initial draft assessment

The 692×432 draft received on 2026-12-18 had a strong archive-plate idea but two issues:

- The grey vertical lettering crossing the figure was ambiguous and competed with the silhouette.
- The canvas was not 16:9 and required recomposition rather than stretching.

The finished cover resolves these by removing the overlapping grey lettering, using a 1280×720 canvas, keeping `渡せないまま` as the vertical lyric, and adding a small `さよならもなく` identifier.

## Historical prototypes

The earlier single-frame and clean-negative-space prototypes remain useful research artefacts, but they are no longer the selected direction:

- `EXP-002_single_frame_minimal.png`
- `EXP-002_clean_negative_space.png`
- `EXP-002_negative_space_minimal.png`

## Testing

No YouTube experiment is running.

For EXP-001, the next thumbnail comparison should be:

- Control: current live collage thumbnail.
- Candidate: the finished Archive Plate cover.

Keep the already-updated title, description and tags fixed during this thumbnail test. Do not test A1/A2 AI-assisted collage mockups. If test traffic is too low, leave the result inconclusive and consider applying the visual system to a future suitable upload.

Compare impressions and CTR by traffic source, watch-time share, average view duration, average percentage viewed and subscriber gains. Always show sample sizes and do not declare a winner from a tiny impression pool.

## Asset handoff

The PNG, editable SVG, source-derived figure cutout, 320px / 160px previews, original source frame and a README are included in the downloadable Archive Plate package. Binary assets are not committed to this repository yet; the GitHub connection used for this update wrote the design record only.
