# N19 — Remaining unassigned catalogue and keyword review

**Date:** 26 December 2026  
**Source:** Windsor.ai YouTube account `220317`  
**Fetch timestamp:** `2026-12-26T15:28:00` UTC  
**Repository branch:** `main`

## Inventory reconciliation

The public-video query returned 249 playlist-dimension rows / 118 unique public video IDs. Playlist dimensions create multiple rows for multi-playlist videos; deduplicate by video ID. Twelve unique records had no playlist membership at fetch time. The channel-level aggregate still reports 116 public videos, so the 116 vs 118 count discrepancy remains unresolved and must not be normalized.

## Seven prior playlist actions — verified

A targeted follow-up query returned seven rows, each containing the expected playlist membership, with `data_fetched_at=2026-12-26T15:28:17` and no cache-age indicator:

| Video ID | Playlist ID | Playlist |
|---|---|---|
| `73vCFQFnsBs` | `PLdqz7NYK4oF4` | Music / UTAU / Vocal Synth |
| `OJjkh9s5bpw` | `PLaxbt4XxsbdY` | ELIAS ADAMS Archive |
| `iegoR8KeFcc` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `3VlOyJrGz9I` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `w5zqAkpGa_c` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `4iDHaZ6RXg4` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `GdSdsJz1VAc` | `PLTqyN8Eyoqjs` | Sound Art / Experimental Audio |

All seven are now independently verified. Do not repeat their writes.

## Remaining unassigned records

Twelve current items were reviewed by title, description, category, duration, views, tags and existing playlist taxonomy:

| Video ID | Video | Decision |
|---|---|---|
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! | Hold for source-media review; legacy footer means description cleanup would leave no synopsis. Existing tags are coherent. |
| `yb2z2YfJYy8` | Khlopko's Uprising | Hold playlist/category; detailed bilingual history tags are already coherent, but actual audiovisual form is unclear. |
| `25iX75ntROo` | Muscarine 421N Synthesizer Review & Unboxing | No playlist fit. Propose narrow spelling / product keyword additions only. |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | Hold; short description and mixed Dogma 95 / new-wave / humour tags do not establish form or series. |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 | Hold; description is product-history context, while tags mix food, horror and unrelated topics. Inspect before pruning. |
| `lq6aIPjuTcw` | Magnetic Demon — cclhxn1 | Hold; title-only description and one Cakelink tag do not support genre or instrument keyword inference. |
| `-0PSfYzfCto` | tensh1 | Hold; preserve symbol-rich title and Countdown 9 description pending source-media review. |
| `B610CDVHkJY` | Trurly Fierndship | Strong CGI / 3D placement and narrow keyword-variant candidate. |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | Hold; preserve opaque title / description; creepypasta and synthesizer tags need source inspection. |
| `RRhBiiKcAIE` | How to Prepare Mushrooms | Hold; preserve Polish-language and Kraina Grzybow / Amazing School of Mr. Magnet terms until provenance review. |
| `zmMRJ03uvOI` | CAKELINK! | Hold; zero reported duration / views and boilerplate-only description. |
| `kzXCImPNeTk` | ASMR Nuggets | Hold; zero reported duration / views and boilerplate-only description. |

## Batch C — exact proposals, not executed

1. Add `B610CDVHkJY` to `PLOhCOszzwHGo` — `CGI / 3D / Computer Art`.
2. Append tags `caracal` and `CGI music video` to `B610CDVHkJY`, preserving all current tags (`3D cat animation, CG videoclip, cgi, floppa, friendship, karacal, meme, wild cats`).
3. Append tags `Muscarin`, `Muscarin synthesizer`, `kNoB Technology`, `drone synthesizer`, and `noise synthesizer` to `25iX75ntROo`, preserving all current tags:
   `4 operator fm, Additive, Cakelink, FM-synthesis, FM-синтез, Formant Shaping, Subtractive, analog, elias adams, fm, frequency modulation, intellijel, knob, knobtech, modular, perfect circuit audio, semi-modular, synth, synthesis, tutorial, vca matrix, Аддитивный, Субтрактивный, Субтрактивный синтез (Subtractive Synthesis), Формантный, Частотная модуляция, аналог, музыка, синтез, синтезатор`.

No title / description rewrite, category adjustment, visibility, caption, thumbnail, new playlist or removal is proposed. The user has not yet approved Batch C.

## Keyword rationale / evidence

YouTube says tags play a minimal role except for common spelling variants; titles, thumbnails and descriptions carry more weight, and Search considers the actual video content. Therefore changes are narrow and only where a verified spelling / subject term is missing. Official guidance: https://support.google.com/youtube/answer/146402 and https://support.google.com/youtube/answer/141805.

For the instrument, independent product sources use the spelling **Muscarin** and describe the instrument family as semi-modular analogue synthesizer equipment for drone / noise sound generation:
- MusicRadar, 22 October 2018: https://www.musicradar.com/news/its-time-to-get-experimental-with-the-knob-technology-muscarin-semi-modular-analogue-synth
- ModularGrid: https://modulargrid.net/e/knob-technology-muscarin
- MATRIXSYNTH reference for “Muscarin 421 black”: https://www.matrixsynth.com/2017/02/

These sources do not establish the exact `421N` sub-variant. Preserve the creator's title; use only the canonical family spelling / supported product category as additional tags.

## Execution constraints

Batch C was approved and submitted. The playlist addition for `B610CDVHkJY` → `PLOhCOszzwHGo` is independently verified. The two tag-update actions returned success but fresh read-back still returned the pre-update lists; persisted tag status remains pending. Do not repeat either tag write. Full details: `audits/changes/2026-12-26-n19-batch-c-execution.md`.


## Batch C execution status

Approved and submitted. Trurly Fierndship playlist membership verified; Trurly Fierndship and Muscarine 421N tag updates accepted by the write endpoint but not yet reflected in fresh read-back. Do not repeat the tag updates. See `audits/changes/2026-12-26-n19-batch-c-execution.md`.
