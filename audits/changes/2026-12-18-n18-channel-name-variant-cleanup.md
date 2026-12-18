# N18.2 — legacy channel-name tag cleanup

**Date:** 2026-12-18  
**Channel account reference:** `220317`  
**Branch:** `main`  
**Status:** 32 public-video tag replacements applied and read-back verified.

## Creator direction

The creator clarified that the uppercase / spaced channel-name phrase `ELI LAB` is erroneous and should not be used. The valid channel handle `eli_lab` is distinct and must be preserved.

The public catalogue was scanned for exact tag variants matching the phrase with or without a space:
- `ELI LAB`
- `Eli Lab`
- `Eli LAB`
- `EliLab`

The scan found 32 affected videos out of 119 public videos. Each complete tag list was replaced with the same list minus only the erroneous phrase variant. No other tags were removed, renamed, reordered intentionally or added. The correct handle `eli_lab`, where present, was not targeted.

## Affected videos

| Video ID | Video title | Removed exact tag variant | Final tag count |
|---|---|---|---:|
| `ckv0rXGN2L0` | geztålt – Pjesma pro Ljubov (Official Video) | `Eli Lab` | 24 |
| `035UFa0JQvI` | Yubikiri Genman — 指切りげんまん | `ELI LAB` | 19 |
| `YavJ8I_g74I` | Agonal Machines Afterparty — Lachesis, Moscow (2023) | `ELI LAB` | 20 |
| `ciWH5ykUfW8` | Get Hit Below — Kasane Teto (SynthV) | 10s Short | `ELI LAB` | 16 |
| `Bv-4aHjHbf0` | Kasane Teto's 2026 Manifesto | `Eli Lab` | 26 |
| `sFDSXxvOOHw` | REBIRTH — Experimental CGI Film | ELIAS ADAMS | `Eli Lab` | 26 |
| `wpBQbRItMnc` | 山は覚えている｜The Mountain Remembers — Experimental MV | `ELI LAB` | 32 |
| `wPzSisEuKkY` | Depeche Mode — A Pain That I'm Used To (Cover) | `ELI LAB` | 9 |
| `cigN6qriaNU` | まだ笑える feat. 友人RE (Short) | `Eli LAB` | 21 |
| `oo4p0jtRk9c` | Get Hit Below — Kasane Teto (SynthV) | 8s Short | `ELI LAB` | 16 |
| `RsLUl5OTRu8` | くらやみのまちかどで — SPIDER (UTAU) | Original Song | `ELI LAB` | 19 |
| `73vCFQFnsBs` | 銀河に紡ぐラブレター～ — Kasane Teto Cooking Performance | `ELI LAB` | 20 |
| `4Z-8Cek0qP4` | Evocation Turtur — The Great Turtle Summoning Ritual | `Eli Lab` | 25 |
| `j9xO-KKy3uU` | Get Hit Below — Kasane Teto (VoiceChanger) | 8s Short | `ELI LAB` | 14 |
| `5YdNlRgHuuk` | W — Experimental Video Collage | `EliLab` | 22 |
| `Zu42BeA9NsE` | まだ笑える feat. 友人RE (Official Video) | `Eli LAB` | 21 |
| `MK1-yavSP3k` | Triple Baka (LamazeP) | Conceptual 3D Art Film | `Eli Lab` | 7 |
| `KpAnmELow2I` | Kagome Kagome — Iirai (UTAU) | 20s Short | `ELI LAB` | 16 |
| `sVuzaGUlmkY` | Happy birthday, Hatsune Miku! — 初音ミク | `ELI LAB` | 16 |
| `J6QFkuIf070` | さよならもなく — Chis-A (知声) | Japanese Original Song | `ELI LAB` | 17 |
| `InpJyuAuIyM` | Taming the Serpent — Live at Winzavod, 2022 | Performance Art | `Eli Lab` | 22 |
| `O0JdFj6ZYUQ` | Fighting Postmodernism — A Surreal Journey | `ELI LAB` | 23 |
| `rXnb3Y-orC8` | Get Hit Below — Kasane Teto (Original Version with VoiceChanger) | `ELI LAB` | 20 |
| `lVFrJuRRFgQ` | かごめかごめ — イーライ (Iirai) | 20s Short | `ELI LAB` | 16 |
| `X1lK-y6ms2o` | 富士山六大妖怪 — Six Yokai of Mount Fuji | Saikoneon | `Eli Lab` | 33 |
| `CLRwBV_G_l8` | 指切りげんまん — Pinky Promise | Akane Iirai (UTAU) | `ELI LAB` | 19 |
| `8JsnPTdw2Gk` | 指切りげんまん — Yubikiri Genman | Original UTAU | `Eli Lab` | 23 |
| `f6sq_xcMmpQ` | Is this the real love? — Kaai Yuki (Vocaloid) | `ELI LAB` | 9 |
| `4VDlmj1DYJo` | しあわせがこわい — I’m Afraid of Happiness | UTAU feat. Eugene | `ELI LAB` | 22 |
| `rVqvWdMbQkU` | 知声 (Chis-A) — さよならもなく (Official Music Video) | `ELI LAB` | 24 |
| `ivePQpesR0w` | Geztålt — Minin-Serval | Experimental Music Video | `ELI LAB` | 17 |
| `5KgM4310Gp8` | Without Farewell — さよならもなく | Chis-A (知声) | `ELI LAB` | 15 |

## Verification

A fresh read of all 32 exact video IDs used `data_fetched_at` and a video-level metric to confirm non-aggregated records:
- Returned 32/32 target videos.
- Every target remains Public.
- Zero affected records contain a tag matching the erroneous phrase variants.
- Other tags were retained.
- No titles, descriptions, thumbnails, categories, privacy statuses, captions or playlist memberships were changed.
- The scan intentionally did not target `eli_lab` (underscore). That handle was left untouched.

No successful update was replayed. The first action run hit the connector's per-run call limit after part of the batch; the current catalogue was read again, only the 13 remaining records were updated, and all 32 were verified together after completion.
