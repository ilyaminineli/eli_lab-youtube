# N18.2 — Showreel 2024 tag replacement execution

**Date:** 2026-12-18  
**Channel account reference:** `220317`  
**Branch:** `main`  
**Video:** [Showreel 2024 - Ilya Minin (Eli)](https://www.youtube.com/watch?v=kUCLW8sF78U)  
**Video ID:** `kUCLW8sF78U`  
**Status:** approved tag replacement applied successfully and independently read-back verified.

## Creator approval

The creator explicitly approved the exact complete 20-tag replacement proposed in the N18.2 audit. Because YouTube replaces the entire tag list, the update passed the complete list as one `tags` value.

## Pre-write record

Windsor.ai YouTube account `220317` returned the following per-video record immediately before the update:

- Title: `Showreel 2024 - Ilya Minin (Eli)`
- Current complete tags (8):
  ```text
  showreel
  animation
  современное искусство
  cgi
  Ilya Minin
  controversial content
  digital performance
  animation showcase
  ```
- Privacy: `public`
- Category: `Music`
- Description: unchanged; it identifies CG, animation, contemporary art, exhibition programs, teaching, collaborations, performances and the artist's portfolio / working practice.

The read returned `data_fetched_at = 2026-12-18T17:36:59Z`. Windsor's response noted that the connected trial returns cached data and does not permit on-demand refresh. The pre-write read was the latest available connector record; no alternate live metadata-read route was exposed by the connected integration.

## Applied complete replacement (20)

The update action was called once with only the `tags` field:

```text
Showreel
Showreel 2024
Ilya Minin
Eli
eli_lab
CG
CGI
computer graphics
animation
animation showcase
contemporary art
digital art
digital performance
experimental animation
art exhibitions
artist portfolio
портфолио художника
современное искусство
компьютерная графика
анимация
```

The action returned:

`Updated tags of YouTube video kUCLW8sF78U of account 220317.`

No second write was issued.

## Read-back verification

The first post-write read returned the previous cached 8-tag list and was treated as stale, not as evidence of failure. The write was **not** replayed.

A second, independent per-video non-aggregated query used a distinct date window and included `video_view_count` plus `data_fetched_at`. It returned:

- `data_fetched_at = 2026-12-18T17:37:31Z`
- 20 tags returned.
- 20 unique tags.
- Exact set equality with the approved 20-tag list: no missing or unexpected terms.
- Title remained `Showreel 2024 - Ilya Minin (Eli)`.
- Privacy remained `public`.
- Category remained `Music`.

The connector returned tags in alphabetical order on read-back; comparison was therefore performed as a set, not as an order-sensitive array. The independent read response still marked the data as cached, so the fetch timestamp is preserved here as the verification timestamp rather than claiming an uncached API response.

## Scope

- Changed: tags only.
- Removed: the unsupported `controversial content` tag and the lowercase-only `showreel` variant, replacing them with the creator-approved precise showreel / portfolio / medium list.
- Preserved: title, description, privacy, category, thumbnail, playlist memberships, captions and all other fields.
- The category `Music` remains a separate review item; it was not modified under this tags-only approval.
- No thumbnails or cover artwork were changed.

## Quota and completion

One video-details update action was executed (50 units according to the connector schema). The successful write was not replayed after the stale first read-back. The second non-aggregated per-video read confirmed the exact approved tag set.

