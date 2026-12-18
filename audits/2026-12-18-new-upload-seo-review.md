# N17 — recent-upload SEO review

**Date:** 2026-12-18  
**Channel:** ELI LAB / @elilab  
**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**Status:** N17 Batch 01 is complete and read-back verified. N17.1's first-pass free public-evidence audit is complete; no tag changes are recommended. First-party Studio Trends validation remains outstanding because Studio Trends is not available through the connector and the analytics trial exposes only 30 days. See [N17.1 audit](2026-12-18-n17-1-free-tag-demand-audit.md).

## Purpose and editorial rule

Shift the active work from older playlist coverage to metadata quality for new and recently published videos. The goal is accurate entry points into each new work: a clear title, an informative first description passage, accurate creators / performers / software / source credits, useful links, and a small set of relevant tags.

Do not rework items already covered by verified batches. Do not rewrite good descriptions for the sake of length. Preserve canonical titles, Japanese and English source forms, artist identities, collaborators, work provenance, deliberate stylistic choices and the actual medium.

YouTube's own guidance says titles and descriptions are more important to discovery than tags, which play a limited role except where they help with common misspellings. It also recommends unique descriptions, clear main terms near the beginning, and useful chapters / links / credits. This review therefore prioritizes the title and opening description, then uses tags only to close genuine gaps.

## Inventory and source quality

The 2026-12-18 creator export contains 119 public records. Its 15 latest uploads were published between 2026-09-01 and 2026-11-13. A nearby 2026 upload, `wpBQbRItMnc`, from 2026-08-18 is included as an additional metadata candidate.

The connected connector did not return a complete matching set when asked for recent metadata: its latest broad metadata read returned only six video rows, while other requests returned playlist-expanded / partial records. The creator export snapshot is therefore used for this read-only review. **Before any approved write, re-read the exact current video record and full tag list through the connector or YouTube Studio.** Do not treat absence from a connector response as proof that a video is absent.

## Recent-upload cohort — 15 records

The view counts and tag counts below are from the dated creator export snapshot, not a live analytics report. Tag counts are historical baseline values, not the current live counts after N17 Batch 01.

| Published | Video ID | Work | Views in snapshot | Tags in export snapshot | Review disposition |
|---|---|---|---:|---:|---|
| 2026-11-13 | `J6QFkuIf070` | さよならもなく — Japanese-first Short | 377 | 18 | Already updated; do not repeat. |
| 2026-11-13 | `5KgM4310Gp8` | Without Farewell — English-first Short | 344 | 16 | Already updated; do not repeat. |
| 2026-11-13 | `rVqvWdMbQkU` | さよならもなく — full video | 284 | 22 | Metadata already updated / verified; EXP-001 measurement continues. |
| 2026-10-31 | `CLRwBV_G_l8` | 指切りげんまん — Japanese-first Short | 1,475 | 20 | Already updated; do not repeat. |
| 2026-10-31 | `8JsnPTdw2Gk` | 指切りげんまん — full video | 157 | 24 | Existing full description and credits are already detailed; leave unchanged in this pass. |
| 2026-10-31 | `035UFa0JQvI` | Yubikiri Genman — English-first Short | 1,266 | 20 | Already updated; do not repeat. |
| 2026-10-07 | `jAOHy_f2_mw` | ZABIVER CITY — Episode 1 | 25 | 28 (baseline) | N17 Batch 01: opening sentence + revised 26-tag list applied and read-back verified. |
| 2026-10-05 | `yKywhBjlUKI` | くらやみのまちかどで — SPIDER full video | 138 | 31 | Existing contextual description / credits; no new change proposed. |
| 2026-10-05 | `RsLUl5OTRu8` | SPIDER — Short | 1,138 | 20 | Already enriched / linked to full version; do not repeat. |
| 2026-10-05 | `2hTLy8KKLQE` | 落ちる — Short | 166 | 29 | Short metadata already updated; do not repeat. |
| 2026-10-05 | `T50f0zznDXk` | 落ちる — full video | 231 | 29 | Existing synopsis / credits; no new change proposed. |
| 2026-10-05 | `cigN6qriaNU` | まだ笑える — Short | 228 | 22 | Short metadata already updated; do not repeat. |
| 2026-10-05 | `Zu42BeA9NsE` | まだ笑える — full video | 277 | 22 | Existing long-form description / credits; no new change proposed. |
| 2026-09-17 | `LhG2-rGY2eY` | Ain't No Sunshine — Kasane Teto cover | 325 | 15 (baseline) | N17 Batch 01: revised 19-tag list applied and read-back verified. |
| 2026-09-01 | `sVuzaGUlmkY` | Happy birthday, Hatsune Miku! | 133 | 17 | Earlier metadata correction / enrichment already recorded; do not repeat. |

## Additional 2026 work

| Published | Video ID | Work | Views in full-catalogue audit | Tags in export snapshot | Review disposition |
|---|---|---|---:|---:|---|
| 2026-08-18 | `wpBQbRItMnc` | 山は覚えている｜The Mountain Remembers | 183 | 40 (baseline) | N17 Batch 01: revised 33-tag list applied and read-back verified; title and description preserved. |

## Exact N17 Batch 01 metadata proposals

The following sections preserve the original reviewed proposal and its rationale for audit history. The longer Mountain and ZABIVER tag sets were rejected by YouTube; their shorter revised replacements are recorded as the current live sets later in this document and in the execution log. No title change was made.

### 1. Ain't No Sunshine — Kasane Teto cover

**Video:** `LhG2-rGY2eY`  
**Current title:** `Ain't No Sunshine (Bill Withers Cover) — Kasane Teto / Experimental MV | Ilya Minin (Eli)`  
**Decision:** keep title and description unchanged.

The opening description already identifies Bill Withers as the original songwriter, Kasane Teto as the vocal, and Ilya Minin as arranger / visual artist. It also contains chapters and relevant companion-work links. The material gap is in the tags: the title and description name Kasane Teto, but the tag set does not include either the English stage name or Japanese alias.

**Applied and read-back verified complete 19-tag list** (15 existing + 4 targeted additions):

```text
Ain't No Sunshine cover
Bill Withers cover
dark cover
experimental arrangement
ambient soul cover
Experimental MV
video art
surreal animation
liminal space aesthetic
psychological horror music video
found footage aesthetic
conceptual video art
Ilya Minin
Ilya Minin Eli
Eli Minin
Kasane Teto
重音テト
Kasane Teto cover
Aint No Sunshine
```

The four additions cover the named performer, Japanese search form, cover relationship and a common apostrophe-free spelling. No UTAU / Vocaloid label is added beyond the existing terms without checking the exact synthesis method used on this recording.

### 2. 山は覚えている｜The Mountain Remembers

**Execution note:** The initial 40-tag replacement (461 characters) was rejected by YouTube. After renewed creator approval, the shorter 33-tag replacement was applied and read-back verified. See the current verified list in the N17 execution section below.

**Video:** `wpBQbRItMnc`  
**Current title:** `山は覚えている｜The Mountain Remembers — Experimental MV | Ilya Minin (Eli)`  
**Decision:** keep title and description unchanged.

The description is already a strong model: it identifies the work as an experimental audiovisual piece, distinguishes the imagined soundscape from a documentary, names the actual journey locations, credits the music / sound design / concept / editing and lists the voicebanks and special thanks. Preserve its poetic text and Japanese source lines.

The initial review identified `yama` as ambiguous and `shrine Japan` as unnatural. The final approved 33-tag set also removed redundant and secondary terms to stay within the write-path validation; the exact current list appears below.

**Initial rejected 40-tag proposal** (preserved here for audit history; not the current live list):

```text
山は覚えている
The Mountain Remembers
山は覚えている MV
富士山
Mount Fuji
Fuji Five Lakes
富士五湖
青木ヶ原
青木ヶ原樹海
Aokigahara
Aokigahara Forest
西湖
Lake Saiko
河口湖
Lake Kawaguchi
本栖湖
Lake Motosuko
精進湖
Japan
Japanese experimental music
Japanese music
experimental music
ambient music
audiovisual art
experimental film
UTAU
UTAU original
UTAU music
UTAUloid
Vocal Synth
茜音イーライ
Akane Iirai
友人 Eugene
Eugene UTAU
Ilya Minin
イリヤミニン
ELI LAB
Japanese folklore
Japan field recordings
Lake Shojiko
```

The Japanese and English place names are intentionally retained as bilingual search paths, not treated as duplicate noise.

### 3. ZABIVER CITY — Episode 1

**Execution note:** The initial 28-tag replacement (463 characters) was rejected by YouTube. The description opening was applied separately, and the shorter 26-tag replacement was later applied after renewed creator approval and read-back verified. See the current verified tag set below.

**Video:** `jAOHy_f2_mw`  
**Current title:** `ZABIVER CITY — EP. 1: IN SEARCH OF THE PATCH. 2018`  
**Decision:** keep the title unchanged. The uppercase series name and original episode / year structure are retained as project identity and provenance.

**Approved description-opening change — applied and read-back verified:**

Current:
```text
A drunk offnik wakes up and realizes that his most valuable possession is missing: his Stone Island patch.
```

Proposed:
```text
ZABIVER CITY is an absurdist short film about an offnik who wakes up to find his Stone Island patch missing.
```

Keep the remainder of the description unchanged. The new lead surfaces the project name, medium and central search terms before the synopsis while preserving the original narrative, terminology glossary, disclaimer, English / Japanese subtitle note, and credits to Ilya Minin and Nerual (2018).

**Initial rejected 28-tag proposal** (preserved here for audit history; not the current live list):

Remove:
- `Russian football fans`
- `soccer hooligan`
- `football fan culture`

Add:
- `Zabiver City Episode 1`
- `In Search of the Patch`
- `Russian absurdist short film`

Full proposed list:

```text
Zabiver City
Zabiv
zabiv culture
offnik
офник
Russian football hooligan
Russian hooligans
Russian ultras
football hooligan culture
Stone Island patch
Stone Island
Russian slang
Russian dark comedy
Russian comedy
absurdist comedy
surreal short film
Russian short film
Moscow
Moscow football culture
casual culture
hooligan comedy
offnik culture
zabiv film
Russian street culture
Ilya Minin
Zabiver City Episode 1
In Search of the Patch
Russian absurdist short film
```

The glossary's culturally specific terms remain. The proposal narrows the repeated general football-fan phrasing and adds phrases tied to the actual series, episode and medium.

## Approval and execution gate

**Historical gate — superseded:** the approved Batch 01 edits have now been published and read-back verified. For any new change, keep the approval sequence below.

Before any approved metadata update:
1. Re-read the exact current video record, privacy status, title, description and complete tag set.
2. Confirm no creator edits have superseded this snapshot.
3. Show the exact final replacement values and obtain approval for this batch.
4. Apply only the approved fields; do not change thumbnails, categories, captions, visibility, playlists or other Studio settings.
5. Read back every modified field and record exact before / after values and verification.
6. Do not replay a successful write because a cached read is stale.

No playlist changes are part of N17. This is the active priority instead of N10 Batch 02.

## Working rule for future uploads

For every new public upload, use this sequence:

1. **Identity:** confirm canonical title, language order, medium, work / series identity and release year where relevant.
2. **First lines:** make the opening description identify the work, medium and one or two meaningful search concepts without losing the artistic voice.
3. **Credits and provenance:** verify performer, voicebank / engine, composer / original source, collaborators, software, location and recording context. Do not infer.
4. **Navigation:** add only confirmed full-work, related-project, archive or creator links.
5. **Tags:** use a focused set for genuine entity names, spelling variants and terms not already obvious from the title / description. Do not fill a count target.
6. **Language and captions:** preserve existing human-authored lyrics / translations and caption provenance. A boolean captions flag is not a caption-quality review.
7. **Final check:** verify the title / description preview, links, credits and actual public metadata before sign-off.

Recommended default workflow: prepare a metadata sheet and exact tags / description for review before publication, then perform one post-publication read-back. Avoid repeated full-catalogue pulls when a focused video-ID read is sufficient.

## References

- YouTube Help — [Add tags to your YouTube videos](https://support.google.com/youtube/answer/146402)
- YouTube Help — [Tips for video descriptions](https://support.google.com/youtube/answer/12948449)
- YouTube Help — [Thumbnail & title tips](https://support.google.com/youtube/answer/12340300)


## N17 Batch 01 — execution result and applied tag replacements

The creator approved the initial three-record proposal. The Teto cover tag replacement and ZABIVER opening-description change succeeded and were read-back verified. The first longer tag replacements for the Mountain and ZABIVER videos were rejected with HTTP 400 invalid-keyword errors and were not replayed. The creator then approved shorter full replacement sets; both were applied once and their complete current tag lists were verified through a fresh connector read. The exact current lists appear below and the full chronology is in the execution record.

Six update requests were submitted: four accepted writes (nominal 200 quota units) and two rejected attempts (nominal 100 additional units, charge not separately confirmed). Maximum nominal exposure was 300 units; the connector did not disclose whether rejected calls consumed quota.

### Applied and verified live tag list — wpBQbRItMnc (33 tags)

**33 tags; 371 characters / 475 UTF-8 bytes.** This preserves the bilingual title and key place terms while removing redundant or secondary tags.

```text
山は覚えている
The Mountain Remembers
山は覚えている MV
富士山
Mount Fuji
Fuji Five Lakes
富士五湖
青木ヶ原樹海
Aokigahara
西湖
Lake Saiko
河口湖
Lake Kawaguchi
本栖湖
Lake Motosuko
精進湖
Lake Shojiko
Japan
Japanese experimental music
experimental music
ambient music
audiovisual art
experimental film
UTAU
Vocal Synth
茜音イーライ
Akane Iirai
友人 Eugene
Eugene UTAU
Ilya Minin
イリヤミニン
ELI LAB
Japan field recordings
```

### Applied and verified live tag list — jAOHy_f2_mw (26 tags)

**26 tags; 433 characters / 438 UTF-8 bytes.** This keeps project, football-culture terminology, episode and film-intent terms while reducing generic overlap.

```text
Zabiver City
Zabiv
zabiv culture
offnik
офник
Russian football hooligan
Russian hooligans
Russian ultras
football hooligan culture
Stone Island patch
Stone Island
Russian slang
Russian dark comedy
absurdist comedy
surreal short film
Russian short film
Moscow
Moscow football culture
hooligan comedy
offnik culture
zabiv film
Russian street culture
Ilya Minin
Zabiver City Episode 1
In Search of the Patch
Russian absurdist short film
```

Full before / after values, action responses and read-back evidence are in [N17 Batch 01 execution record](changes/2026-12-18-n17-recent-upload-seo-batch-01-execution.md). The revised tag lists were subsequently approved, applied and read-back verified. They are the current live lists; demand / trend validation is tracked in N17.1 below.


## N17.1 — tag demand, trend and competitive validation

**Status:** first-pass public evidence review complete; first-party validation pending. Current findings: Kasane Teto has a strong active niche signal; Mount Fuji has measurable but crowded travel-topic demand; Aokigahara has recent search attention with a largely mismatched haunted-forest / exploration intent; ZABIVER's specific Russian slang terms have no reliable public YouTube volume series in this pass. The connected analytics trial returned only 30 days; per-video YouTube Search activity was 1 view for the Teto cover and no returned Search rows for the other two. No public edit is recommended. Full evidence and limitations: [N17.1 tag demand audit](2026-12-18-n17-1-free-tag-demand-audit.md).

### What to measure

For each applied tag and a small number of relevant alternatives:

1. **YouTube search interest:** exact phrase and sensible language variants. Record language, geography, source, access date and measurement window. Compare a recent 28–90 day window with a 12-month baseline where available.
2. **Trend direction:** rising, stable, seasonal, declining or insufficient data. A large historical volume is not proof of current momentum.
3. **Competition:** inspect the first 10 relevant YouTube results: channel size, recency, exact phrase placement in title / description, result quality, and whether the ELI LAB work genuinely satisfies the search intent.
4. **Channel fit:** score relevance to the actual work separately from popularity. Preserve Japanese / English / Russian work names, proper names, voicebank names, collaborators, locations and provenance, even when search volume is low.
5. **Observed channel evidence:** use YouTube Studio Search traffic and search queries where available. Combine with impressions, CTR, watch time and retention at the video level. Do not claim that a particular tag produced a particular view; YouTube does not expose per-tag attribution.

### Decision categories

- **Keep:** accurate identity, proper noun / spelling variant, or a phrase with demonstrable audience relevance.
- **Test:** relevant phrase with promising demand and manageable competition, but incomplete evidence.
- **Replace / remove:** misleading, off-topic, ambiguous or redundant phrase, or a low-fit term displaced by a demonstrably better one.

Do not remove unique archival or identity terms only because their general search volume is modest. Do not add unrelated trending phrases. Do not call a keyword “viral” based solely on an SEO-tool score.

### Recommended research stack — organic discovery only

- **YouTube Studio → Analytics → Trends:** first-party audience-oriented discovery. Its Trends tab includes top searches based on the channel audience and saved searches over the last 28 days, breakout videos from similar creators and, for Shorts, content-gap queries. Availability varies by country, language and device.
- **Google Trends → Search type: YouTube Search:** free comparison of relative interest over time and geography. This is an index, not absolute search volume.
- **YouTube search predictions:** use autocomplete for seed phrases in relevant languages / regions. YouTube says predictions reflect popularity or similarity, plus trending searches and other context; treat them as discovery clues, not exact volume figures.
- **Manual YouTube results review:** inspect the first 10 relevant results for recency, audience response, channel size and whether the result actually answers the query. Record view counts alongside channel size rather than ranking by raw views alone.
- **No paid extension or subscription is required.** Do not use TubeBuddy, vidIQ or Ahrefs for this project. Paid advertising and campaign optimisation are outside this project's goal.

### Research output

For every term record: current tag; language / geography; source + date; demand estimate / relative interest; trend window and direction; competition; top-result observations; semantic fit; confidence; Keep / Test / Replace / Remove recommendation. The first public-evidence pass is documented in [N17.1 audit](2026-12-18-n17-1-free-tag-demand-audit.md); manual YouTube Studio Trends review remains the next validation step.

Cross-check important findings with at least two sources. Label estimates clearly. Any suggested tag replacement must be presented as a complete list and receive separate creator approval before changing YouTube.

References:
- YouTube tag guidance: https://support.google.com/youtube/answer/146402
- YouTube Studio Trends: https://support.google.com/youtube/answer/11962757
- YouTube Search predictions: https://support.google.com/youtube/answer/9872296
- Google Trends help: https://support.google.com/trends/answer/6248105
- Google Trends comparison: https://support.google.com/trends/answer/4359550
