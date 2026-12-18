# N18 — Teto-only video tag corrections

**Date:** 2026-12-18  
**Channel account reference:** `220317`  
**Branch:** `main`  
**Status:** 2 tag replacements applied and independently read-back verified.

## Creator-provided media clarification

The creator confirmed that the following videos contain **Kasane Teto only** and do not include Hatsune Miku. The old tag lists contained Miku-specific aliases and Triple Baka references. Those tags were inconsistent with the actual visual contents described by the creator.

Scope: remove Miku / Teto-and-Miku composite terms, transliterations and Triple Baka references. Preserve the Teto-specific names, Tetoris references and unrelated creator / medium / format tags. Do not infer or change the synthesis engine.

## 1. Teto? — `oEGjDnbaNYk`

**Video:** [Kasane Teto – Teto? (Official Video)](https://www.youtube.com/watch?v=oEGjDnbaNYk)

Removed 12 tags:
```text
Kasane Teto Miku
Hatsune Miku
Teto and Miku
tripple baka
Касане Тето Мику
Хацунэ Мику
Тето и Мику
тройной бака
かさねテトミク
初音ミク
テトとミク
トリプルバカ
```

Preserved the other 27 tags, including `Kasane Teto`, `Teto`, `Teto Kasane`, `Tetoris`, Cyrillic and Japanese Teto terms, creator identity, visual-medium terms, `vocaloid` and `cutup`.

Verified complete current tags (27):
```text
Eli
Ilya Minin
Kasane Teto
Kasane Teto song
Teto
Teto Kasane
Tetoris
abstract video art
audiovisual performance
computer graphics art
cutup
digital art
eli_lab
experimental animation
multimedia art
vocaloid
Касане Тето
Песня Касане Тето
Тето
Тето Касане
Тето касане
Теторис
かさねテト
かさねテトの歌
テト
テトかさね
テトリス
```

The initial read-back returned the previous values. A fresh read with `data_fetched_at` = `2026-12-18T15:21:52` confirmed 27 tags and no Miku / Triple Baka variants. Privacy remained Public.

## 2. Tetopocalypsis (Gallery Version) — `LqmzfxUYRPI`

**Video:** [Kasane Teto - Tetopocalypsis (Gallery Version)](https://www.youtube.com/watch?v=LqmzfxUYRPI)

Removed 12 tags:
```text
Hatsune Miku
Kasane Teto Miku
Teto and Miku
tripple baka
Касане Тето Мику
Тето и Мику
Хацунэ Мику
тройной бака
かさねテトミク
テトとミク
トリプルバカ
初音ミク
```

Preserved the other 25 tags, including the exact Teto / Tetoris terms, creator identity, video-art / audiovisual / computer-graphics terms, and Cyrillic / Japanese Teto spellings.

Verified complete current tags (25):
```text
Eli
Ilya Minin
Kasane Teto
Kasane Teto song
Teto
Teto Kasane
Tetoris
abstract video art
audiovisual performance
computer graphics art
digital art
digital soundscape
eli_lab
experimental animation
multimedia art
Касане Тето
Песня Касане Тето
Тето
Тето Касане
Теторис
かさねテト
かさねテトの歌
テト
テトかさね
テトリス
```

The first post-write read returned the previous 37-tag list. A second independent read with `data_fetched_at` = `2026-12-18T15:22:08` confirmed 25 tags and no Miku / Triple Baka variants. Privacy remained Public. The write was not replayed.


## 3. Final targeted refresh after cache inconsistency

A later combined four-video catalogue request returned an older cached snapshot, so it was not treated as evidence of rollback. Each Teto-only video was then requested independently with `data_fetched_at` and an additional video metric to obtain a fresh per-record read:

- `oEGjDnbaNYk`: `2026-12-18T15:23:50`; 27 tags; zero Miku / Triple Baka terms.
- `LqmzfxUYRPI`: `2026-12-18T15:23:51`; 25 tags; zero Miku / Triple Baka terms.

These targeted reads confirm the tag replacements remain live. The earlier cached response was ignored; neither write was repeated.

## Verification and scope

- Both update actions returned success.
- Both videos were subsequently read with new fetch timestamps.
- The two final tag lists contain no Miku names, no Teto-and-Miku composite aliases and no Triple Baka references.
- Teto, Tetoris and unrelated descriptive / creator tags were preserved.
- No titles, descriptions, thumbnails, categories, privacy settings, playlists or captions were changed.
- `vocaloid` was retained on `oEGjDnbaNYk` because this pass corrected character presence only; it did not determine or revise the video's production engine / audience vocabulary.
- The Fukkireta original / karaoke pair remains outside this execution because its source / visual relationship has not been reviewed in this pass.
