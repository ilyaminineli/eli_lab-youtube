# EXP-001 — さよならもなく / Without Farewell

**Video:** https://www.youtube.com/watch?v=rVqvWdMbQkU  
**Video ID:** `rVqvWdMbQkU`  
**Published:** 2026-11-13  
**Duration:** 3:13  
**Status:** metadata applied and verified; thumbnail experiment pending  
**Owner:** ELI LAB

## Executive decision

Keep the existing character-led photocopy collage as the visual language for this work. The current cover is artistically coherent but overloaded at small sizes: several character insets, production labels, credits, crosshairs, and a large title compete in the same visual field.

The initial collage experiment remains documented, but the owner has supplied a different monochrome / archive-plate minimal direction for discussion. Do not treat A1/A2 AI-assisted mockups as final assets. The next thumbnail work should use the real video stills and deterministic typography, following EXP-002's design rules.

## Additional visual research: Ultra-minimal cover system

Treat minimalism as a distinct creative direction, not an automatic replacement for the collage language. Explore it on a separate variant or a later suitable upload, so its effect is not confused with the collage test.

Proposed visual language:

- One still / one subject / one gesture.
- Large negative space; no decorative frame stacks.
- One small Japanese title lockup, preferably integrated into the composition rather than a generic YouTube text banner.
- Restrained 1–2 ink colors sampled from the artwork; preserve natural texture, luminance falloff and film grain.
- No gradients, glossy AI polish, synthetic typography, random UI elements or invented details.
- Use crop, scale, contrast, paper texture and small typography to make the image feel authored and connected to the actual MV.
- Keep the visual system recognizable across works through consistent title placement, margin, type scale and texture rules—not by forcing every work into the same image or palette.

Minimal candidate concepts to explore:
1. **Single frame:** a nearly full-bleed still of the figure in the open-arm gesture, small title in one corner, subtle grain.
2. **Negative-space portrait:** close crop of the beret / face and hair, subject off-centre, broad black negative space, tiny title.
3. **Object / trace:** an actual video still with a single meaningful environmental detail (rainy street, platform, message motif) and minimal title. Use only details verifiably present in the video.

Avoid adding the red `既読` stamp unless it is a deliberate conceptual variant; it is not required for the character-led direction.

## Hypothesis

The current low aggregate CTR is disproportionately affected by related-video impressions. Earlier Studio reporting showed 774 impressions and 1.29% CTR overall, with 546 related-video impressions at 0.92% CTR. A more immediately legible cover may improve clicks from viewers who do not already know the project.

This is a hypothesis, not proof that the artwork itself is the problem. Low sample sizes and audience/context differences must be accounted for.

## Scope

1. Thumbnail asset and mobile-scale hierarchy.
2. Title and title localizations.
3. Description structure and bilingual search context.
4. Tags and hashtags, with accurate software / voicebank naming.
5. Video language and subtitles/captions.
6. Category, playlist placement, cards and end screen.
7. Baseline and post-change measurement by traffic source.

## Experiment separation

Native YouTube Test & Compare evaluates thumbnail and/or title variants using watch-time share. It does not randomize tags, description, language, playlist placement, cards or other settings. On 2026-12-18, title, description and tags were updated directly using the connected YouTube connector; that is a metadata intervention, not a randomized experiment. See [metadata update execution record](changes/2026-12-18-metadata-update.md).

Therefore:
- Stage 1: thumbnail test, current cover vs A1 vs A2; keep title, description and settings unchanged.
- Stage 2: separate title test, using the winning thumbnail.
- Stage 3: apply one approved metadata package (description, tags, language/captions, playlists/end screen) and record the exact change date.
- Stage 4: compare subsequent 28-day performance with the baseline, separating Search, Related, Browse, Channel and Playlist traffic wherever sample sizes permit.
- Ultra-minimal style: conduct as a separate visual experiment, preferably on a subsequent upload or separate test window, not mixed into the first three-way collage test.

## Current known facts

- Current verified public title (after 2026-12-18 update): `さよならもなく — Without Farewell | Chis-A (知声) Original Song`.
- Vocal: `知声 (Chis-A) — VoiSonа`.
- Video: original song and experimental music video by Ilya Minin (Eli).
- The description was rewritten on 2026-12-18 as a shorter Japanese-first bilingual synopsis, preserving all supplied credits and the SongAward link.
- The exact song-title keyword shows very low/insufficient vidIQ indexed search volume; broader related terms may provide discovery context, but do not justify keyword stuffing.
- Do not mislabel this performance as Synthesizer V or Vocaloid. The voice is Chis-A on VoiSona.
- Studio read on 2026-12-18 found no existing Test & Compare experiment. Advanced features and Made for Kids declaration still need checking in Studio before test launch.

## Decision gates

- Never replace the live thumbnail or metadata without explicit per-change approval.
- Inspect generated images at mobile scale and verify Japanese text.
- Check that the visual represents the real video and does not invent props, faces, or typography.
- Preserve the original thumbnail file so restoration is possible.
- Record the date and exact values of every public change.
- Do not claim a winning variant from a small or inconclusive sample.


## Latest review

- [Weekly review — 2026-12-18](reviews/2026-12-18.md): 9 views, 55 thumbnail impressions, reported CTR 0%; no Test & Compare experiment running at time of review. The later metadata update is documented separately.
- [Metadata update — 2026-12-18](changes/2026-12-18-metadata-update.md): title, description and 22 tags updated and read-back verified; thumbnail and other settings unchanged.
