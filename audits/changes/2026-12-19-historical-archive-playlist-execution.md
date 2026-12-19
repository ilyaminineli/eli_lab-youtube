# Historical archive playlist execution — 19 December 2026

**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**YouTube account:** Windsor.ai `220317`  
**Approval:** creator approved the exact ten-video ELIAS ADAMS Archive proposal and the separate Fight With Demon → geztålt placement.  
**Result:** all 11 add actions returned success.

## Pre-write checks

Immediately before writing, the filtered video read returned all 11 target records as Public and with no playlist membership. The target playlists were confirmed as:

- `ELIAS ADAMS Archive` — `PLaxbt4XxsbdY`
- `geztålt` — `PLdASvbNS2CXA`

No title, description, tag, category, privacy, caption, thumbnail, artwork or existing playlist membership was changed.

## Applied additions

| Video ID | Title | Playlist | Playlist ID |
| --- | --- | --- | --- |
| `ZmDWPp12Pak` | ELIAS ADAMS - 1nsects (Single) | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `_9U7qgEkcpA` | ELIAS ADAMS - Idiopathic (with age-dependent debut) | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `QR332-HNIPU` | elias adams -- arctic (2019) | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `Z85lawGhz7c` | elias adams -- receiver (2019) | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `WZVXwfq9-GM` | elias adams -- balance 2020 | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `m5F8hrWrmro` | elias adams -- m3adows (2018) | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `Vs-0XkFOY_c` | PTICESS — ELIAS ADAMS / Experimental Video Work | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `nWsUhtZun9g` | FRR — ELIAS ADAMS / Experimental Audiovisual Work | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `qn902QYS6ik` | 35 — ELIAS ADAMS / Experimental Ambient Film (2018) | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `155inL5YMjI` | HEHD (High End Hard Dead) | ELIAS ADAMS Archive | `PLaxbt4XxsbdY` |
| `55Hi5qjUAto` | GEZTÅLT - Fight With Demon | geztålt | `PLdASvbNS2CXA` |

## Verification and connector limitation

All 11 `add_video_to_playlist` actions returned success and a YouTube playlist-item ID. The post-write video-filtered read returned all 11 IDs with the expected destination `playlist_id` and `playlist_title`; all remained Public. Its rows carried `data_fetched_at=2026-12-19T01:27:34Z`.

The connector also returned a cache notice and the plan does not allow an on-demand force refresh. The separate playlist-filtered aggregate read remained at its earlier cached snapshot (`2026-12-19T01:26:58Z`) and therefore did not contain these additions. Accordingly, the action responses and matching per-video read-back confirm the writes, but a fresh independent playlist-centric read is still pending once the connector cache refreshes. No write was replayed.

## Coverage after the batch

A subsequent public-catalogue query returned 249 membership rows representing 118 unique Public videos:

| Measure | Result |
| --- | ---: |
| Public videos | 118 |
| Public videos with at least one playlist | 95 |
| Public videos without playlist membership | 23 |

This moves the unplaced count from 34 to 23. The query returned all 11 target records under their expected playlist IDs. Do not confuse this archive tranche with N10 Batch 02: Batch 02 remains parked and unchanged.

## Quota

11 playlist additions × 50 units = **550 YouTube API quota units**.

## Unchanged approval gates

- Winter Story and Spring Story description drafts remain unapproved and were not applied.
- The Tetopocalypsis description remains held pending reconciliation of the archive-source status conflict.
- Other sparse descriptions and artistic fragments remain unchanged.
- The creator continues to handle covers / thumbnails and subtitle tracks personally.
- Continue excluding vidIQ.
