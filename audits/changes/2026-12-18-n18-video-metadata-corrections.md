# N18 — video metadata corrections

**Date:** 2026-12-18  
**Channel account reference:** `220317`  
**Branch:** `main`  
**Status:** 2 corrections applied and read-back verified. No other public video fields changed in this tranche.

## 1. Dymohod — Kagamine Rin spelling

**Video:** [Kasane Teto - Dymohod | geztålt (Official Video)](https://www.youtube.com/watch?v=2fLbsIePb-U)  
**ID:** `2fLbsIePb-U`

The creator confirmed that the correct spelling is **Kagamine Rin**. The previous description contained the typo twice: in the plot paragraph and the Credits block. The tag list also contained the typo.

One update call replaced both description occurrences and replaced the complete tag list. Its initial connector read-backs were stale, so no retry was issued. A later fresh read confirmed the correction had persisted.

Verified description excerpts:
- `Kagamine Rin plays drums`
- `Drums: Kagamine Rin`

Verified complete current tags (14):
```text
Dymohod
Hatsune Miku
Kagamine Rin
Kasane Teto
Megurine Luka
chimney
electronic music
experimental music video
geztaltlab
geztålt
music video
vocal synth
Дымоход
重音テト
```

The title, lyrics, other credits, privacy and category were not changed.

## 2. 二十歳 — remove the incorrect Vocaloid tag

**Video:** [二十歳 (In Her 20-s) — Akane Iirai (UTAU) | Short](https://www.youtube.com/watch?v=DoYyGbaN1tE)  
**ID:** `DoYyGbaN1tE`

The current title and description identify the upload as a 15-second excerpt from an original UTAU audiovisual work featuring Akane Iirai. The tag `Vocaloid` did not accurately identify the synthesis platform in this context.

Action:
- Removed only `Vocaloid`.
- Preserved the other 14 tags.
- Left title, description, credits, links, visibility, category and all other fields unchanged.

The first immediate read returned a stale 15-tag list. A second, non-aggregated read requested with `data_fetched_at` returned the updated record at **2026-12-18 15:15:35 UTC**.

Verified complete current tags (14):
```text
Abstract Art
Akane Iirai
Art Pop
Cinematic Animation
Eli
Experimental Music
Found Footage Aesthetic
Ilya Minin
Japanese UTAU
Liminal Spaces
Psychological Horror
Surrealism
UTAU Original
conceptual art
```

Read-back confirms:
- `Vocaloid` is absent.
- 14 tags remain.
- Privacy is still Public.
- The description still identifies the work as an original UTAU piece.

## 3. Settings status

The creator confirmed that both approved Studio settings were manually updated:
- Channel → Basic info → Keywords: the approved 454-character set.
- Upload defaults → Basic info → Tags: `Ilya Minin, Eli, eli_lab, Ilya Minin Eli`.

The connected YouTube integration does not expose those settings for independent read-back, so this is recorded as creator-confirmed rather than connector-verified.

## 4. Held cases — no edits

The following records remain unchanged because metadata alone does not establish whether their Miku / Vocaloid references are inaccurate:

- `oEGjDnbaNYk` — Kasane Teto – Teto? (Official Video). The description is minimal; Miku / Triple Baka tags may relate to visual content not described in text.
- `LqmzfxUYRPI` — Kasane Teto - Tetopocalypsis (Gallery Version). The Teto / Miku / Triple Baka references remain plausible but need direct media review.

The Fukkireta original / karaoke pair also remains unchanged pending source / media review.

## 5. Scope and verification

Successful video-detail writes in this tranche:
- `2fLbsIePb-U`: description + complete 14-tag replacement; later read-back verified.
- `DoYyGbaN1tE`: complete 14-tag replacement (one tag removed); non-aggregated read-back verified.

No video title, thumbnail, category, privacy, playlist membership, captions or unrelated description fields were changed. Neither successful write was replayed.
