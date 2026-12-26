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
| `yb2z2YfJYy8` | Khlopko's Uprising (Восстание Хлопка) | 0:22 / 388 | Comedy | `cotton-uprising` | Archive candidate exists but is not canonical. Live title and description are English/Russian; archive context preserves a longer Russian source text. Historical sources reveal a factual nuance: I. I. Smirnov says the leader's identity is unknown and that attaching the name “Kosolap” to Khlopko is an unsupported, mistaken Karamzin hypothesis. R. G. Skrynnikov documents disagreement over the nature, scale and social composition of the 1602–1603 “robber” movements. | Current tags are already specific in Russian and English. Do not add generic history tags. The live description should not state “Khlopko Kosolap” as an established identity; after checking the exact wording, propose a concise historical note that distinguishes the documented Khlopko from the disputed Kosolap identification. Keep the title's established “uprising” wording unless the creator wants a historiographical title change. |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | 0:30 / 99 | Entertainment | none | Archive row is source-only. Old Russian title contains a Latin `c` at the start of `cбывшиеся`, while the Russian description uses Cyrillic `с`. Current English title/description are semantically aligned. | The script-mixing typo is a plausible correction candidate, but it is historical source text and should not be silently normalized. Current tags mix Dogma 95, new wave, experimental cinema, DVAR, humour, action and Щукино; source footage is needed to distinguish intentional cross-reference from inherited noise. Add no tags until viewed. |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 (Доширачный вор 2) | 2:41 / 87 | Comedy | `doshirachny-vor-2` | Archive candidate slug only; no canonical work record or external corroborating page found. Live description is a product-history paragraph about Doshirak rather than a synopsis of the video. | Clear description/content mismatch. Tags span instant noodles, DVAR, Dogma 95, horror/screamers, VHS, unrelated names and other terms. Do not mass-delete: some may identify the actual short's references. Watch before writing a synopsis or pruning tags. |
| `lq6aIPjuTcw` | Magnetic Demon - cclhxn1 | 5:10 / 77 | Music | `magnetic-demon` | Archive candidate slug only; title/description are repeated and there are no source credits or external links identifying `cclhxn1`. | Highest metadata gap after the description-only cases. Do not infer genre, artist, instrument or alias from the title. Listen to the full track and check the original project/session or release record before adding keywords or playlist placement. Preserve the historical `Cakelink` tag pending identity reconciliation. |
| `-0PSfYzfCto` | ↹➑∑∷ᆰ⇝ tensh1 | 0:23 / 71 | Comedy | `tensh1` | Archive has a dedicated 19 Dec 2026 ID-correction audit: the correct video ID is `-0PSfYzfCto`; the malformed leading apostrophe was corrected in CSV and derived JSON. The work remains a candidate, not canonical. | Keep the symbol-rich title and `Countdown 9` description. Tags suggest ambient / experimental music and Prophet-5, but the 23-second source must establish whether it is a musical teaser, performance or countdown piece. Comedy category is unverified. No title rewrite. |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | 14:17 / 55 | Music | none | Archive source row preserves an encoded-looking title and description; no canonical work or candidate relation. | Current tags split between creepypasta characters/reaction content and Yamaha workstation / Motif / DX7 / FM-X / AWM2 terms. Could be a keyboard performance, sound work, creepy-media experiment or hybrid. Preserve the title; inspect the full video and audio before choosing a primary search topic or removing either tag family. |
| `RRhBiiKcAIE` | How to Prepare Mushrooms (Jak przygotować grzyby) | 7:16 / 46 | Education | `jak-przygotowac-grzyby` | Archive context labels it `Niesamowita Szkoła Pana Magnesa — Jak przygotować grzyby`; tags preserve Polish-language, Kraina Grzybów, parody and psychedelic context. This is not evidence of a real cooking tutorial. Exact external searches did not establish an official series page. | Search phrase “How to Prepare Mushrooms” collides with ordinary Polish cooking content. Keep the Polish source title and series identity visible in the opening description; do not add recipe/cooking tags. After viewing, clarify that this is a surreal/parodic audiovisual work if the footage supports it. |
| `zmMRJ03uvOI` | CAKELINK! | 0:00 / 0 | Comedy | `cakellink` | Archive has a provisional `cakellink` candidate, but no canonical work record. Current public API row reports zero duration and zero views; current description is mostly legacy contact/support boilerplate. | Treat as a media-integrity / availability check, not SEO cleanup. Confirm in Studio whether a playable video exists and whether the zero duration is a connector anomaly, empty upload or unavailable source. Do not remove `Cakelink` as an assumed spam tag. |
| `kzXCImPNeTk` | ASMR Nuggets (АСМР НАГГЕТСЫ) | 0:00 / 0 | Comedy | none | Archive row has no candidate/canonical work. Current public API row reports zero duration and zero views; description is legacy contact/support boilerplate. | Title suggests ASMR / food, but the source media is not verified. Treat as media-integrity / availability check. Do not add food or ASMR keywords solely from the title. |

### Khlopko historical source note

The current live English description should be revisited before any SEO rewrite. Smirnov's 1951 study explicitly states that the leader's personal identity is unknown and that “Kosolap” was an unsupported Karamzin hypothesis, not a documented epithet for Khlopko. Skrynnikov's 1985 monograph reviews competing interpretations of the movement and later source discoveries that complicate a single unified “peasant uprising” account.

- I. I. Smirnov, *Восстание Болотникова. 1606–1607. Документы и материалы* (1951): https://djvu.online/file/d0UFCBycTMwRm — relevant text around printed pp. 81–82.
- R. G. Skrynnikov, *Социально-политическая борьба в Русском государстве в начале XVII века* (1985): https://djvu.online/file/kVRGylYr8Q5uO — discussion around printed pp. 64–66 and later synthesis around pp. 86–88.

This is a factual correction opportunity, not a reason to change the video's creative framing or title automatically.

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
