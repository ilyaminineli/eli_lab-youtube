# N17 — Recent-upload SEO Batch 01 execution record

**Date:** 2026-12-18  
**Channel:** ELI LAB / @elilab  
**Account:** connected YouTube account 220317  
**Branch:** `main`  
**Status:** Batch 01 complete. Four approved field updates were ultimately applied and read-back verified. Two initial tag attempts were rejected; shorter approved replacement sets subsequently succeeded.

## Approved scope

The creator approved the exact three-record N17 proposal. No title, category, visibility, playlist, caption, thumbnail or artwork changes were authorized.

## Execution summary

| Video | Approved operation | Result | Read-back |
|---|---|---|---|
| `LhG2-rGY2eY` — Ain't No Sunshine / Kasane Teto | Replace full tag list with 19 approved tags | Accepted | Exact tag set read back; title, public status and category unchanged. |
| `wpBQbRItMnc` — The Mountain Remembers | Replace full tag list with 40 approved tags | Rejected: HTTP 400, “The request metadata specifies invalid video keywords.” | Old 40-tag set remains; no change verified. |
| `jAOHy_f2_mw` — ZABIVER CITY | Replace full tag list with 28 approved tags and replace only the first description sentence | Combined request rejected: HTTP 400, “The request metadata specifies invalid video keywords.” | No tag change applied. |
| `jAOHy_f2_mw` — ZABIVER CITY | Apply the already-approved first-sentence description replacement independently | Accepted | Exact new opening read back. Title, tags, public status and category unchanged. |

Six update requests were submitted across initial attempts and approved retries. Four writes succeeded (nominal 200 quota units); two were rejected (nominal additional 100 units, charge not separately reported). Maximum nominal exposure is 300 units; the connector does not expose remaining quota or confirm whether rejected calls were charged. Do not repeat any successful update.

## 1. LhG2-rGY2eY — Ain't No Sunshine / Kasane Teto

**Title:** unchanged  
**Description:** unchanged  
**Category:** Music, unchanged  
**Privacy:** public, unchanged

The approved replacement tag set was applied and then read back exactly.

**Verified final tags (19; 331 characters including separators):**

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

Read-back confirmed:
- 19 tags and 331 characters.
- Both `Kasane Teto` and `重音テト` are present.
- `Kasane Teto cover` and `Aint No Sunshine` are present.
- The title, description, category and public status remain unchanged.

## 2. wpBQbRItMnc — 山は覚えている｜The Mountain Remembers

**Title:** unchanged  
**Description:** unchanged  
**Category:** Music, unchanged  
**Privacy:** public, unchanged

The approved 40-tag replacement was rejected by YouTube with HTTP 400: `The request metadata specifies invalid video keywords.` No retry was made.

Subsequent read-back still returns the prior 40 tags (443 characters), including `yama` and `shrine Japan`. The attempted replacement did not change the video.

### Revised 33-tag replacement — applied and verified

The original 40-tag list (461 characters) was rejected. This shorter replacement was subsequently approved, applied once and verified through a fresh live read-back. It retains the bilingual title / place identity, medium, credited voicebanks and field-recording context while removing low-priority overlaps.

**Proposed complete 33-tag list (371 characters; UTF-8 encoded size 475 bytes):**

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

## 3. jAOHy_f2_mw — ZABIVER CITY

**Title:** unchanged  
**Category:** Film & Animation, unchanged  
**Privacy:** public, unchanged

The combined description-and-tag request was rejected with HTTP 400: `The request metadata specifies invalid video keywords.` No retry was made.

The already-approved description change was then applied independently by sending only the description field. A subsequent read-back confirmed the exact new opening sentence:

Old:
```text
A drunk offnik wakes up and realizes that his most valuable possession is missing: his Stone Island patch.
```

New:
```text
ZABIVER CITY is an absurdist short film about an offnik who wakes up to find his Stone Island patch missing.
```

The rest of the description was preserved exactly. Read-back confirmed the old title, old tag set, public status and category remain unchanged.

### Revised 26-tag replacement — applied and verified

The original 28-tag list (463 characters) was rejected. This shorter replacement was subsequently approved, applied once and verified through a fresh live read-back. It retains the project name, source terminology, cultural context, episode identity and film format while removing generic overlap.

**Proposed complete 26-tag list (433 characters; UTF-8 encoded size 438 bytes):**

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

## Why the tag revisions need separate approval

The connected action returned the same invalid-keywords error for both longer tag replacements. The rejected lists were 461 and 463 characters, while the existing accepted lists were 443 and 447 characters. This suggests a stricter effective limit around the 450-character range in this update path, though the precise validation rule was not identified from the error text alone.

The revised candidates are below 450 characters and, for the Japanese-heavy Mountain list, below 500 UTF-8 bytes as well. Because they are different complete replacement lists from the creator-approved versions, they are presented for renewed approval and have not been applied.

## No other changes

- No titles were changed.
- No other descriptions were changed.
- No categories or visibility settings were changed.
- No playlists were modified.
- No captions or subtitle tracks were modified.
- No thumbnails, covers or visual artwork were modified.
- No rejected tag update was replayed.

## Next step

At this stage of the original rejection, renewed approval was the required next action. That approval was subsequently obtained; the final execution and read-back verification are documented below. No further changes to ZABIVER CITY's description were needed; its approved opening sentence was already read-back verified.


## Post-approval execution — revised tag replacements

After the creator approved the two shorter complete replacement sets, the exact live records were re-read immediately before writing:
- `wpBQbRItMnc` remained public, category Music, with the original title / description and prior 40-tag list.
- `jAOHy_f2_mw` remained public, category Film & Animation, with the approved opening description and prior 28-tag list.

One update request per video was submitted. Both returned success. A fresh filtered connector read verified the complete replacement lists: 33 tags for The Mountain Remembers and 26 tags for ZABIVER CITY. Both videos remained public and both categories were unchanged. No other YouTube fields were changed.

## N17.1 — next research pass: free organic tag demand and trend validation

The creator wants a zero-cost workflow. Do not use TubeBuddy, vidIQ or Ahrefs; do not recommend paid subscriptions, ad products or CPC / campaign optimisation. This pass is research-only:
- Use YouTube Studio Trends as the first-party audience source (Top searches, breakout videos and Shorts content gaps where available).
- Use YouTube autocomplete in Japanese, English and Russian as a signal of query phrasing and relative suggestion prominence, not as volume data.
- Compare terms in Google Trends by country / language and time window. Use relative interest only; where available, set Search type to YouTube Search.
- Manually inspect relevant YouTube search results for competition: upload recency, channel size, views relative to channel size, relevance and quality.
- Record source, access date, country, language, window, trend direction, competition, topical fit and confidence.
- Use channel-level YouTube Search traffic queries where available, but never attribute views or impressions to individual tags.
- Classify tags Keep / Test / Replace / Remove and preserve identity / provenance terms even when broad demand is low.
- No further tag changes until a measured report and a separate exact creator approval exist.

The free-first process does not require a browser extension or extra plugin.


## N17.1 — first-pass free tag-demand audit completed

The first public-evidence review is complete and is documented in [N17.1 free tag-demand audit](../2026-12-18-n17-1-free-tag-demand-audit.md).

- No tag, title, description, category, privacy, playlist, caption or thumbnail was changed as part of N17.1.
- Current 19 / 33 / 26 tag sets remain live and verified.
- Public evidence suggests strong ongoing Kasane Teto niche activity, high but crowded Mount Fuji demand, recent Aokigahara activity with a mostly mismatched haunted-forest / exploration intent, and insufficient dependable YouTube trend-volume evidence for ZABIVER's Russian slang tags.
- The connected Windsor.ai trial exposed only the latest 30 days. The Teto cover returned one YouTube Search view for 2026-11-18–2026-12-18; no Search row was returned for Mountain or ZABIVER. The requested 90-day history was rejected by the trial limit.
- Channel-wide Search Traffic Details cannot attribute search phrases to a particular target video or tag. No tag-level performance or viral score is claimed.
- First-party YouTube Studio Trends and numeric Google Trends comparison remain pending manual verification. No paid extension or plugin is part of this workflow.
