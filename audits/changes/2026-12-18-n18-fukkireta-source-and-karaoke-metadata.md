# N18 — Fukkireta source and karaoke metadata corrections

**Date:** 2026-12-18  
**Channel account reference:** `220317`  
**Branch:** `main`  
**Status:** 2 video records updated and fresh-read verified.

## Source review

The two videos are a main music-video upload and its linked karaoke version:

- [Kasane Teto - Fukkireta | geztålt – 吹っ切れた](https://www.youtube.com/watch?v=yrhaxUmj_3A) — main video.
- [Kasane Teto - Fukkireta | geztålt – 吹っ切れた | Karaoke Version](https://www.youtube.com/watch?v=cK57_pyetCY) — karaoke video; its description links back to the main video.

The karaoke description already identified the source as Ochame Kinou by Gojimaji P. Public song references corroborate:
- The song title is `おちゃめ機能` / `Ochame Kinou`, also translated as “Mischievous Function”.
- It is an original song by `ゴジマジP` / Gojimaji-P featuring Kasane Teto.
- Gojimaji-P is a pseudonym used by LamazeP (`ラマーズP`).
- The Fukkireta (`吹っ切れた`) meme is associated with this song.

The Fukkireta dance meme and the underlying song title are related but not identical concepts; the metadata now preserves both names rather than incorrectly treating them as separate songs.

References:
- [VocaDB — おちゃめ機能 -Full ver.-](https://vocadb.net/S/4322): original song, Kasane Teto vocalist, producer ゴジマジP, alternative title Fukkireta, and LamazeP pseudonym note.
- [Original YouTube song upload — Ochame Kinou (Mischievous Function)](https://www.youtube.com/watch?v=IlWsgtsWwY4): title and credit to Gojimaji-P feat. Kasane Teto.
- [Know Your Meme — Fukkireta](https://knowyourmeme.com/memes/fukkireta-%E5%90%B9%E3%81%A3%E5%88%87%E3%82%8C%E3%81%9F): explains the Fukkireta meme's relationship with Ochame Kinou.

The creator clarified that these ELI LAB videos feature **Kasane Teto only**, with no Hatsune Miku. Therefore all Miku / Teto-and-Miku composite aliases and Triple Baka references were removed from both.

## 1. Main video — `yrhaxUmj_3A`

**Video:** [Kasane Teto - Fukkireta | geztålt – 吹っ切れた](https://www.youtube.com/watch?v=yrhaxUmj_3A)

Description change:
- Preserved the complete existing artistic description, hashtags, emojis and follow links.
- Added a source credit:
  `Original song: おちゃめ機能 (Ochame Kinou / “Mischievous Function”) by ゴジマジP (Gojimaji-P, also known as LamazeP).`

Tag replacement:
- Removed 12 Miku / Teto-and-Miku / Triple Baka aliases.
- Preserved the 25 other relevant tags, including Teto, Tetoris, creator identity and visual / artistic format.
- Added 11 source / format terms: `Fukkireta`, `吹っ切れた`, `Ochame Kinou`, `おちゃめ機能`, `Mischievous Function`, `Gojimaji P`, `ゴジマジP`, `LamazeP`, `ラマーズP`, `Kasane Teto cover`, `vocal synth`.

Verified complete current tags (36):
```text
Eli
Fukkireta
Gojimaji P
Ilya Minin
Kasane Teto
Kasane Teto cover
Kasane Teto song
LamazeP
Mischievous Function
Ochame Kinou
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
vocal synth
Касане Тето
Песня Касане Тето
Тето
Тето Касане
Теторис
おちゃめ機能
かさねテト
かさねテトの歌
ゴジマジP
テト
テトかさね
テトリス
ラマーズP
吹っ切れた
```

Fresh independent read:
- `data_fetched_at`: `2026-12-18T16:04:39`
- 36 tags; zero Miku / Triple Baka terms.
- New source credit present in description.
- Privacy remained Public.

## 2. Karaoke video — `cK57_pyetCY`

**Video:** [Kasane Teto - Fukkireta | geztålt – 吹っ切れた | Karaoke Version](https://www.youtube.com/watch?v=cK57_pyetCY)

Description change:
- Preserved the karaoke-to-main-video link.
- Normalized the original-song credit to:
  `Original song: おちゃめ機能 (Ochame Kinou / “Mischievous Function”) by ゴジマジP (Gojimaji-P, also known as LamazeP).`
- Preserved hashtags, emojis and follow links.

Tag replacement:
- Removed the same 12 Miku / Teto-and-Miku / Triple Baka aliases.
- Preserved the other 25 tags.
- Added the same 11 source / format terms as the main video.
- Added four karaoke-specific terms: `Karaoke`, `Karaoke Version`, `カラオケ`, `おちゃめ機能 カラオケ`.

Verified complete current tags (40):
```text
Eli
Fukkireta
Gojimaji P
Ilya Minin
Karaoke
Karaoke Version
Kasane Teto
Kasane Teto cover
Kasane Teto song
LamazeP
Mischievous Function
Ochame Kinou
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
vocal synth
Касане Тето
Песня Касане Тето
Тето
Тето Касане
Теторис
おちゃめ機能
おちゃめ機能 カラオケ
かさねテト
かさねテトの歌
カラオケ
ゴジマジP
テト
テトかさね
テトリス
ラマーズP
吹っ切れた
```

Fresh independent read:
- `data_fetched_at`: `2026-12-18T16:04:39`
- 40 tags; zero Miku / Triple Baka terms.
- Updated source credit present.
- Karaoke-to-main-video link preserved.
- Privacy remained Public.

## Scope and constraints

- Both update actions returned success.
- The first combined read was stale. Individual fresh reads were used to verify the actual records; neither write was replayed.
- No title, thumbnail, category, privacy, playlist membership or caption changes.
- The original video description's artistic text and the karaoke version's link were preserved.
- `UTAU` and `Vocaloid` engine tags were not added. While the source song is a UTAU original featuring Teto, that fact alone does not establish the exact synthesis engine used for these ELI LAB renditions.
- These two videos are now Teto-only in tag metadata and identify the actual song / producer relationship.
