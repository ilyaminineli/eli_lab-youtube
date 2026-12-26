# N19 — Held-video provenance and catalogue-wide SEO fit review

**Date:** 26 December 2026  
**YouTube account:** connected channel ELI LAB  
**Metadata snapshot:** `2026-12-26T15:40:08Z`  
**Branch:** `main`  
**Public metadata writes:** none

## Executive status

- Reviewed all ten held videos against current YouTube metadata and the source-level archive records in `eli_lab-archive`.
- Checked exact-title / distinctive-phrase web searches. Only the Khlopko historical topic produced substantial independent source material; the other exact video titles did not yield reliable external provenance.
- **Actual audiovisual inspection remains incomplete.** The connected YouTube metadata source exposes title, description, tags, category, duration, captions availability, thumbnail URL and views, but not playable source media. Direct YouTube watch and embed pages were inaccessible to the web reader. All ten videos currently report no caption track. Do not present this as a completed visual/audio review.
- No titles, descriptions, tags, categories, captions, thumbnails, privacy settings or playlist memberships were changed.

## Source archive findings

The archive source register classifies YouTube as `verified-incomplete`, and the 126-row CSV / derived context layer is a source-level record, not the canonical artwork manifest. The archive's `research/audit/video-unclassified.md` explicitly keeps these records source-only until project identity is established. In `data/video_relations.json`, all ten records have `canonicalWorkId: null`; six have only provisional `match` / `candidateWorkId` slugs. Those slugs are not canonical joins. The archive's `data/media.json` has no staged-media entries for these ten source-only records; none has a canonical media folder in that manifest.

References:
- [Archive source-only audit](https://github.com/ilyaminineli/eli_lab-archive/blob/main/research/audit/video-unclassified.md)
- [Video context](https://github.com/ilyaminineli/eli_lab-archive/blob/main/data/video_context.json)
- [Video candidates](https://github.com/ilyaminineli/eli_lab-archive/blob/main/data/video_candidates.json)
- [Video relations](https://github.com/ilyaminineli/eli_lab-archive/blob/main/data/video_relations.json)
- [Video catalogue map](https://github.com/ilyaminineli/eli_lab-archive/blob/main/VIDEO_CATALOG_MAP.md)

## Ten held videos — source/provenance and SEO fit

All ten are public and currently unassigned. The following snapshot is from the connected YouTube catalogue; view counts are lifetime totals at fetch time.

| Video ID | Current title | Duration / views | Category | Archive candidate | Source/provenance result | SEO / next check |
|---|---|---:|---|---|---|---|
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! (DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!) | 2:45 / 685 | Comedy | none | Archive row has only legacy contact/support boilerplate; no canonical work or confirmed collaborator record. Title and current tags identify a DVAR drawing/illustration subject, but the footage must establish whether this is a drawing process, character reveal, performance or short film. | Highest-priority media review by views. Existing DVAR / drawing / illustration / video-art tags are coherent. Main weakness is the description, not missing tags. Draft a factual synopsis only after viewing. Category Comedy is not confirmed by source media. |
| `yb2z2YfJYy8` | Khlopko's Uprising (Восстание Хлопка) | 0:22 / 388 | Comedy | `cotton-uprising` | Creator-confirmed: this is a humorous physical-comedy clip in which the creator claps and is then beaten by their brother. The title plays on Хлопок (a clap) and Восстание Хлопка; the long historical description is intentional humorous misdirection, not documentary framing. | Preserve title and description as an intentional joke. Do not add historical corrections or reclassify as a history video. Current Comedy category fits the creator's explanation. |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | 0:30 / 99 | Entertainment | none | Creator-confirmed: this is a short abstract CGI meme; the phrase “When Fulfilled Wishes Disappoint Us” is spoken in the video. | Keep the short meme framing. The Russian source title's Latin/Cyrillic character mix is archival source text; do not silently normalize it. Existing tags should be reviewed for fit, but do not assume a genre beyond abstract CGI/meme. |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 (Доширачный вор 2) | 2:41 / 87 | Comedy | `doshirachny-vor-2` | Creator-confirmed: this is a remake / iteration of The Doshirak Thief 1, not an unrelated food explainer. Part 1 is `WAwkahwQRYg` (`Доширачный вор`, published 2019-03-06; currently unlisted). | The current product-history description is a mismatch. The highest-value edit is a concise series-aware synopsis that identifies this as Part 2 / remake of Part 1, with a link to Part 1 if desired. Existing tags need a focused series/content review, not indiscriminate deletion. |
| `lq6aIPjuTcw` | Magnetic Demon - cclhxn1 | 5:10 / 77 | Music | `magnetic-demon` | Creator-confirmed: this is the music video for the creator's discontinued side musical project `Magnetic Demon`. | Project identity is now established. Prepare a minimal description identifying it as a Magnetic Demon music video; do not invent genre, release title, collaborator or production credits. `cclhxn1` remains part of the historical title until separately reviewed. |
| `-0PSfYzfCto` | ↹➑∑∷ᆰ⇝ tensh1 | 0:23 / 71 | Comedy | `tensh1` | Archive has a dedicated 19 Dec 2026 ID-correction audit: the correct video ID is `-0PSfYzfCto`; the malformed leading apostrophe was corrected in CSV and derived JSON. Creator-confirmed: this is a short musical demo / track fragment by ELI featuring the Muscarin synthesizer. | Keep the symbol-rich title. `Countdown 9` is not a sufficient content description; prepare a concise music-demo description and consider relevant Muscarin / synthesizer / experimental-music terms. Comedy category should be reviewed against the creator-confirmed musical context. |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | 14:17 / 55 | Music | none | Creator-confirmed: experimental audiovisual work consisting of a sequence of recorded eyes treated with different filters, accompanied by strange / experimental sound. | Preserve the unusual title as part of the work's identity. Existing creepypasta/reaction and keyboard tags do not match the creator's explanation; propose a focused description around experimental video, filtered eye imagery, sound art and audiovisual sequence. Retain the historical title string. |
| `RRhBiiKcAIE` | How to Prepare Mushrooms (Jak przygotować grzyby) | 7:16 / 46 | Education | `jak-przygotowac-grzyby` | Creator-confirmed: this is an homage to `Kraina Grzybów`, using the original Polish series title `Niesamowita Szkoła Pana Magnesa`. | Preserve the Polish title and make the homage explicit in the description. Do not optimize it as an ordinary mushroom-preparation tutorial; retain relevant Polish-language and Kraina Grzybów references. |
| `zmMRJ03uvOI` | CAKELINK! | 0:00 / 0 | Comedy | `cakellink` | Creator says `CAKELINK!` does not appear in videos; the exact meaning of this note is not yet clear. The current public API row reports zero duration and zero views and the description is legacy contact/support boilerplate. | Keep held. Clarify whether this is an empty/placeholder upload, a channel artefact, or a label not represented in the footage. Do not infer that it is an artwork or remove the `Cakelink` tag globally. |
| `kzXCImPNeTk` | ASMR Nuggets (АСМР НАГГЕТСЫ) | 0:00 / 0 | Comedy | none | Creator-confirmed: this is an unpublished video of eating nuggets with ASMR audio; it is no longer needed in the public collection. Current public API row reports public status but zero duration and zero views. | Exclude from selected/public archive presentation. YouTube privacy action is still pending: do not delete or change visibility until the creator confirms whether it should be private or unlisted. |

### Creator clarification — corrected provenance

The creator has now clarified the actual content and intent for eight held records. This supersedes earlier title/tag-based speculation and the previous historical-source interpretation.

- **Khlopko's Uprising:** humorous physical comedy: the creator claps, then their brother beats them. The wordplay depends on `хлопок` (clap); the long historical description is deliberate comic misdirection. The historical correction previously proposed is withdrawn.
- **When Fulfilled Wishes Disappoint Us:** an abstract CGI meme; the title phrase is spoken in the video.
- **The Doshirak Thief 2:** remake / iteration of Part 1, `WAwkahwQRYg` (`Доширачный вор`, currently unlisted). Preserve series continuity; replace the unrelated brand-history paragraph only after proposing exact copy.
- **Magnetic Demon — cclhxn1:** music video for the creator's discontinued side project `Magnetic Demon`.
- **tensh1:** short ELI track demo featuring the Muscarin synthesizer.
- **EYES SEQUE…:** experimental video of recorded eyes with different filters, sequential editing and strange sound.
- **How to Prepare Mushrooms:** homage to `Kraina Grzybów`, with original Polish series title `Niesamowita Szkoła Pana Magnesa`.
- **ASMR Nuggets:** unpublished nugget-eating ASMR video, no longer wanted in the public collection. Public visibility action is not yet applied.

The archive `data/video_context.json`, `data/video_relations.json` and `data/video_candidates.json` now preserve these creator-confirmed notes. The Doshirak Part 2 relation points to Part 1 by video ID. Canonical artwork joins remain unassigned unless separately established; creator-confirmed provenance does not automatically create a new canonical work dossier.

**Still unresolved:** the creator's note about `CAKELINK!` (“doesn't even appear in videos”) needs clarification before classifying that zero-duration record. Also, the requested removal of ASMR Nuggets from the public collection needs a specific YouTube privacy choice (private or unlisted); no privacy or deletion action has been taken.

## Catalogue-wide SEO fit check

A fresh public-video metadata query returned 249 playlist-dimension rows. Deduplicating by video ID gives **118 unique public videos**. This is a metadata-quality audit, not a keyword-volume study.

| Indicator | Result |
|---|---:|
| Unique public videos | 118 |
| Blank descriptions | 0 |
| Blank tag lists | 0 |
| Descriptions containing legacy contact/support boilerplate | 4 |
| Videos reporting zero duration | 2 |
| Videos without a caption track | 87 |
| Videos with a caption track | 31 |
| Titles longer than 70 characters | 13 |
| Descriptions shorter than 80 characters | 14 |
| Total tag entries | 2,658 |
| Average tag entries per video | 22.5 |

The exact-case tag `Cakelink` occurs on 23 public videos. Preserve this historical metadata label; it is not safe to classify it as spam or remove it globally. Prior audit conventions distinguish exact-case `Cakelink` from duplicate lowercase `cakelink`; no bulk removal is proposed.

The 13 long titles and 14 short descriptions are **review queues**, not automatic defects. Many titles deliberately carry bilingual titles, artist credits, work type and archive context. Do not truncate them mechanically to satisfy a generic character target. Description length is not a quality score by itself.

### Last-30-day Search evidence

The connected analytics trial allows only the last 30 days; requests for older history were rejected. The connector does not expose thumbnail impressions / CTR fields, so this review cannot make CTR claims.

Channel-wide YouTube Search detail returned eight terms:

| Search term | Views |
|---|---:|
| `指切りげんまん` | 10 |
| `fukkireta karaoke` | 4 |
| `ゆびきりげんまん` | 4 |
| `chis-a` | 2 |
| `who is vova` | 2 |
| `yubikiri genman` | 2 |
| `kagome kagome` | 1 |
| `ko ki ki` | 1 |

These terms currently point toward Japanese UTAU/Vocal Synth works and already indexed archive subjects. In the ten-video held set, only DVAR Was Drawn for the First Time! returned a last-30-day per-video Search row (5 views). No rows were returned for the other nine; do not interpret missing rows as confirmed zero views.

### SEO policy

YouTube's current guidance says title, thumbnail and description are more important than tags; tags mainly help with common misspellings. Search ranking also depends on how well title, description and actual video content match the query, plus engagement. Therefore:
- improve the first two description lines with a factual synopsis, medium, creator/collaborator credits and source-language context;
- use one or two accurate topic phrases, not a tag cloud;
- retain original-language titles, aliases, identifiers and meaningful historical labels;
- only add tags for missing canonical spellings or a demonstrably relevant subject;
- don't change a category, title, thumbnail or playlist based on metadata alone.

Official guidance:
- https://support.google.com/youtube/answer/146402
- https://support.google.com/youtube/answer/141805

## Next source-media pass

The next pass must inspect the actual picture and sound, not infer them from title or tags. Required evidence per video:
1. opening / representative stills and a short visual description;
2. audio / speech / music character, with credits or source track identified where possible;
3. whether the work is a standalone piece, a teaser, a repost, a collaboration, a tutorial, a performance or an archive fragment;
4. title and description accuracy against the source;
5. whether the existing category and tag families fit;
6. whether a canonical work ID can be established without inventing a new artwork record.

Until source media is available, the ten remain held. Priority order for playback review: DVAR drawing (highest existing views), Khlopko (historical fact correction), Doshirak Thief 2 (description/tag mismatch), Magnetic Demon (music identity), EYES SEQUE (mixed subject tags), Mushrooms (search ambiguity), Wishes (script typo / generic description), tensh1 (cryptic short), then the two zero-duration records (availability check).

## Execution status

No YouTube metadata or playlist writes were made during this review. The only changes from this pass are documentation updates in the ELI LAB YouTube repository on `main`.


## Creator-informed description drafts — not published

These are intentionally restrained. They add accurate context without overwriting the work's voice or historical quirks.

### When Fulfilled Wishes Disappoint Us — `NpxvC5esJHI`

> An abstract CGI meme built around the phrase “When Fulfilled Wishes Disappoint Us,” spoken in the video.

### The Doshirak Thief 2 — `zLqJ2I8nlPg`

> The Doshirak Thief 2 — a remake / new iteration of the original short Доширачный вор (2019). The second entry in ELI's absurd Doshirak Thief video series.
>
> Part 1: https://youtu.be/WAwkahwQRYg

### Magnetic Demon — `lq6aIPjuTcw`

> Music video for Magnetic Demon, a now-discontinued side musical project by ELI.
>
> Track: cclhxn1.

### tensh1 — `-0PSfYzfCto`

> A short demo fragment from an ELI track featuring the Muscarin synthesizer.

### EYES SEQUE — `3oamvbU_wmE`

> An experimental audiovisual sequence built from recorded eye footage, processed through different filters and paired with strange, experimental sound.

### How to Prepare Mushrooms — `RRhBiiKcAIE`

> An audiovisual homage to Kraina Grzybów, using the original Polish series title Niesamowita Szkoła Pana Magnesa — Jak przygotować grzyby.

### Khlopko's Uprising — `yb2z2YfJYy8`

**No description rewrite proposed.** The current long historical description is part of the creator-confirmed joke and should remain intact.

### ASMR Nuggets — `kzXCImPNeTk`

**No SEO copy proposed.** This unpublished work is to be excluded from the public collection. Privacy action is pending creator choice; no delete/private/unlisted action has been executed.

### CAKELINK! — `zmMRJ03uvOI`

**No proposal.** The creator's note that it “doesn't even appear in videos” is ambiguous against the connector's public, zero-duration row. Resolve what this record represents before touching it.



## Execution correction — 26 December 2026

This addendum supersedes the earlier execution-status and pending-action statements above. Creator-approved YouTube writes are now complete and independently read-back verified: ASMR Nuggets (`kzXCImPNeTk`) is **unlisted**; descriptions were updated for `NpxvC5esJHI`, `zLqJ2I8nlPg`, `lq6aIPjuTcw`, `-0PSfYzfCto`, `3oamvbU_wmE` and `RRhBiiKcAIE`. Exact payloads and read-back are in [the execution log](2026-12-26-n19-held-video-approved-metadata-execution.md). Khlopko's joke description was preserved. CAKELINK! remains a public zero-duration / zero-view record and requires creator clarification; no changes were made to it. The catalogue-wide SEO counts above are a 26 December baseline, not a newly refreshed post-write scan.
