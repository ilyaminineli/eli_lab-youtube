# Full-channel editorial and metadata audit — 2026-12-18

**Channel:** ELI LAB / @elilab  
**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**Audit source:** creator-provided editorial rubric in `remove_ai(20261218-022928).txt`, adapted to YouTube titles, descriptions, tags and archive metadata.  
**Status:** full indexed catalogue reviewed; a limited, source-supported correction batch was applied and read back.

## A. Scope

A fresh catalogue read covered all **202 indexed video records**:
- Public: **119**
- Unlisted: **44**
- Private: **39**

The audit read each record's title, description, tags, category, visibility, publish date, duration, lifetime views / likes / comments and caption-availability flag. A separate pull inspected **321 playlist-membership rows**.

The review covered language and translation consistency; generic / inflated / repetitive phrasing; formulaic promotional copy; title / description duplicates; weak descriptions; tag relevance; Shorts and full-version navigation; playlist coverage; and preservation of canonical names, collaborators and archive context.

**Limitations:** the connector exposes metadata, not the video image / audio itself. This pass does not claim to have watched all 202 videos, inspected the codebase's UI copy, verified every external destination, or read actual caption tracks. Where the media itself is necessary to determine a description or companion relationship, the item remains in the review queue. The caption flag does not reveal caption text, language, timing or manual / automatic provenance.

## B. Main findings

### Catalogue-level counts

| Finding | Current result |
|---|---:|
| Public videos with empty descriptions | **0 / 119** |
| All videos with empty descriptions | **22** — all unlisted / private |
| Public descriptions under 100 characters | **13** |
| Public videos in no detected playlist | **55 / 119** |
| Public videos with 25 or more tags | **51 / 119** |
| Public videos 60 seconds or shorter with no explicit YouTube watch link in the description | **12** |
| Public titles / descriptions containing Cyrillic | **17** |
| Public descriptions matching at least one wording-pattern heuristic | **35** |
| Exact duplicate title groups | **4** |
| Exact repeated-description groups | **7** |
| YouTube URLs found in descriptions | **35** |
| URL targets absent from this catalogue | **1** |

The phrase-pattern count is a **manual-review signal, not an AI-authorship detector**. Words such as “memory”, “journey”, “explores”, “transformation”, “atmosphere” or “connection” can be appropriate in this archive. The supplied rubric explicitly warns against removing them mechanically.

### Language and localization

The earlier English-localization pass was re-read. The 17 public records below still contain Cyrillic, but the remaining instances are original work / artist / release names, track labels with an English gloss, the stylized release code `R11Я`, or Russian slang terms already paired with English definitions. No untranslated Russian narrative paragraph was identified in the remaining public-description scan.

| Video ID | Title | Remaining source-language text |
|---|---|---|
| `YavJ8I_g74I` | Agonal Machines Afterparty — Lachesis, Moscow (2023) | 00:08 — Соседские Дети (Neighbourhood Children) — “Songs for the People” / 01:06 — Geztålt — K ᵒ҉O꙲ ᴾB ᴬ҉ ℓԾℒ |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 (Доширачный вор 2) | Cyrillic appears in title only |
| `C3VIPDPRKlg` | Insomnia (Бессоница) — Experimental Video / Digital Folklore \| Ilya Minin (Eli) | Cyrillic appears in title only |
| `HSd6hCtQogI` | Performative Agonal Machines at Lachesis, Moscow 05.02.2023 | 03:09 — Соседские Дети (Neighbourhood Children) — Songs for the People |
| `kzXCImPNeTk` | ASMR Nuggets (АСМР НАГГЕТСЫ) | Cyrillic appears in title only |
| `P-SJO5ZmFTo` | A Winter Fairy Tale (Зимняя Сказка) | Cyrillic appears in title only |
| `qn902QYS6ik` | 35 — ELIAS ADAMS / Experimental Ambient Film (2018) | Album: R11Я |
| `GdSdsJz1VAc` | Micen — Breakfast (Завтрак) | Album: Breakfast (Завтрак) — Single / 01. Breakfast (Завтрак) [07:16] |
| `XKdVkUc8q80` | The Kuleshov Effect (Эффект Кулешовой) | Cyrillic appears in title only |
| `JchqmZXJ6vQ` | Baron (Баронъ) — Unfinished Video Art / Digital Folklore \| Ilya Minin (Eli) | Cyrillic appears in title only |
| `HZJoPfHkqTU` | Vegetables (Овощи) — Igor Yanovsky, Ilya Minin (Eli) \| Experimental Video Art | Cyrillic appears in title only |
| `iegoR8KeFcc` | The Postman (Почтальон) | Cyrillic appears in title only |
| `xTysVDBJwpE` | A Spring Fairy Tale (Весенняя Сказка) | Cyrillic appears in title only |
| `6I0punPLvZE` | Kill Nozi (Убить Нози) — Experimental Video Art | Cyrillic appears in title only |
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! (DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!) | Cyrillic appears in title only |
| `jAOHy_f2_mw` | ZABIVER CITY — EP. 1: IN SEARCH OF THE PATCH. 2018 | Offnik (Russian: офник) — slang associated with a Russian football hooligan or aggressive football fan. / Zabiv (Russian: забив) — slang for an organized collec |
| `yb2z2YfJYy8` | Khlopko's Uprising (Восстание Хлопка) | Cyrillic appears in title only |

Canonical names and original titles are preserved. This is deliberate localization, not a demand to romanize or erase source language.

### Descriptions under 100 characters

These are review candidates, not automatic failures. Several are short-form clips or deliberate taglines.

| Video ID | Title | Views | Duration | Current description |
|---|---|---:|---:|---|
| `a-ml9PY4dRg` | geztålt — Never (Unreleased Music Video) | 833 | 0:00:15 | An unreleased music-video work for “Never”, a track by geztålt. |
| `pqX2p3AFLTM` | Fighting Postmodernism (Official Basil Anniversary Video) | 451 | 0:00:10 | It’s finally here! Watch the new video on the channel! |
| `c9MV8CoR-Ls` | geztålt — Sergaj (Official Video) | 399 | 0:01:30 | Serval? Margaj? Sergaj! |
| `oEGjDnbaNYk` | Kasane Teto – Teto? (Official Video) | 294 | 0:00:12 | New video uploaded! Watch it on the channel! |
| `xpfjvoySHk8` | geztålt — Sergaj (Music Video) | 233 | 0:00:55 | A music video for “Sergaj”, a track by geztålt. |
| `DoYyGbaN1tE` | 20-s (二 十 歳) \| Akane Iirai \| UTAU Original #vocaloid #haveitoldyoulatelythatiloveyou #歌ってみた | 155 | 0:00:15 | It’s finally here! Watch the new music video on the channel. |
| `P-SJO5ZmFTo` | A Winter Fairy Tale (Зимняя Сказка) | 132 | 0:01:33 | Eli 2021 |
| `xTysVDBJwpE` | A Spring Fairy Tale (Весенняя Сказка) | 118 | 0:01:33 | Eli 2022 |
| `55Hi5qjUAto` | GEZTÅLT - Fight With Demon | 117 | 0:02:21 | I'm scared |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | 99 | 0:00:30 | Sometimes our fulfilled wishes can leave us disappointed. |
| `4iDHaZ6RXg4` | 1 — Experimental Video Study \| Ilya Minin (Eli) | 88 | 0:03:16 | 1_01 |
| `5Zc2ybLKIzE` | Bored of Contemporary Art | 74 | 0:00:28 | An old, ironic short about getting bored with contemporary art and deciding to try something else. |
| `-0PSfYzfCto` | ↹➑∑∷ᆰ⇝ tensh1 | 71 | 0:00:23 | Countdown 9 |

Editorial judgement:
- `c9MV8CoR-Ls` — “Serval? Margaj? Sergaj!” is a deliberate hook; preserve.
- `a-ml9PY4dRg` — the short description accurately labels an unreleased 15-second work. No matching full upload was found; do not invent a destination.
- `P-SJO5ZmFTo` / `xTysVDBJwpE` — “Eli 2021” / “Eli 2022” are not enough to describe the works, but any fuller description requires viewing the pieces.
- `55Hi5qjUAto` — “I'm scared” may be a deliberate minimal statement; inspect the video before replacing it.
- `4iDHaZ6RXg4` — `1_01` may be an archival sequence marker. Preserve until its meaning is confirmed.

### Playlist coverage

**55 public uploads have no detected playlist membership.** This is a navigation gap, not proof that every item needs a playlist; some works are deliberately isolated, private in spirit, short-lived or standalone.

| Video ID | Title | Views | Duration |
|---|---|---:|---:|
| `_fpZ53gjZJ0` | ｒｅａｌ　ＴＥＴＳＴＥＲ | 1,816 | 0:00:25 |
| `f6sq_xcMmpQ` | Is this the real love? — Kaai Yuki (Vocaloid) | 1,380 | 0:00:18 |
| `73vCFQFnsBs` | 銀河に紡ぐラブレター～ — Kasane Teto Cooking Performance \| ELI LAB | 1,067 | 0:02:47 |
| `zHZmUDA9Yao` | nature (2019) — Experimental Video Art / Haiku Structure \| Ilya Minin (Eli) | 1,021 | 0:12:00 |
| `a-ml9PY4dRg` | geztålt — Never (Unreleased Music Video) | 833 | 0:00:15 |
| `4Z-8Cek0qP4` | Evocation Turtur — The Great Turtle Summoning Ritual | 813 | 0:44:40 |
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! (DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!) | 684 | 0:02:45 |
| `MK1-yavSP3k` | Triple Baka (LamazeP) \| Conceptual 3D Art Film by Ilya Minin | 544 | 0:04:36 |
| `pqX2p3AFLTM` | Fighting Postmodernism (Official Basil Anniversary Video) | 451 | 0:00:10 |
| `ypP4UKUWvpw` | Serval Man – Ilya Minin (Eli), servaldays (Official Reel) | 428 | 0:00:53 |
| `yb2z2YfJYy8` | Khlopko's Uprising (Восстание Хлопка) | 388 | 0:00:22 |
| `oEGjDnbaNYk` | Kasane Teto – Teto? (Official Video) | 294 | 0:00:12 |
| `25iX75ntROo` | Muscarine 421N Synthesizer Review & Unboxing | 285 | 0:11:40 |
| `XKdVkUc8q80` | The Kuleshov Effect (Эффект Кулешовой) | 239 | 0:03:32 |
| `xpfjvoySHk8` | geztålt — Sergaj (Music Video) | 233 | 0:00:55 |
| `cigN6qriaNU` | まだ笑える feat. 友人RE (Official Video) | 228 | 0:00:17 |
| `6I0punPLvZE` | Kill Nozi (Убить Нози) — Experimental Video Art | 188 | 0:04:42 |
| `ZmDWPp12Pak` | ELIAS ADAMS - 1nsects (Single) | 182 | 0:04:04 |
| `_9U7qgEkcpA` | ELIAS ADAMS - Idiopathic (with age-dependent debut) | 175 | 0:04:54 |
| `2hTLy8KKLQE` | 落ちる feat. 茜音イーライ・暁 (Official Video) | 166 | 0:00:18 |
| `oNOWJwHAuuo` | ELIAS ADAMS — coryx tetraque (Max/MSP Oscilloscope Video) | 165 | 0:02:47 |
| `DoYyGbaN1tE` | 20-s (二 十 歳) \| Akane Iirai \| UTAU Original #vocaloid #haveitoldyoulatelythatiloveyou #歌ってみた | 155 | 0:00:15 |
| `sFDSXxvOOHw` | REBIRTH — Experimental CGI Film \| ELIAS ADAMS | 150 | 0:20:43 |
| `OJjkh9s5bpw` | Creative Search for ELIAS ADAMS | 147 | 0:04:16 |
| `sVuzaGUlmkY` | Happy birthday, Hatsune Miku! — 初音ミク | 133 | 0:02:02 |
| `P-SJO5ZmFTo` | A Winter Fairy Tale (Зимняя Сказка) | 132 | 0:01:33 |
| `iegoR8KeFcc` | The Postman (Почтальон) | 129 | 0:01:24 |
| `xTysVDBJwpE` | A Spring Fairy Tale (Весенняя Сказка) | 118 | 0:01:33 |
| `55Hi5qjUAto` | GEZTÅLT - Fight With Demon | 117 | 0:02:21 |
| `QR332-HNIPU` | elias adams -- arctic (2019) | 107 | 0:13:16 |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | 99 | 0:00:30 |
| `Z85lawGhz7c` | elias adams -- receiver (2019) | 90 | 0:05:45 |
| `4iDHaZ6RXg4` | 1 — Experimental Video Study \| Ilya Minin (Eli) | 88 | 0:03:16 |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 (Доширачный вор 2) | 87 | 0:02:41 |
| `5YdNlRgHuuk` | W — Experimental Video Collage \| Ilya Minin (Eli) | 83 | 0:02:18 |
| `WZVXwfq9-GM` | elias adams -- balance 2020 | 80 | 0:30:01 |
| `lq6aIPjuTcw` | Magnetic Demon - cclhxn1 | 77 | 0:05:10 |
| `5Zc2ybLKIzE` | Bored of Contemporary Art | 74 | 0:00:28 |
| `GdSdsJz1VAc` | Micen — Breakfast (Завтрак) | 72 | 0:07:17 |
| `-0PSfYzfCto` | ↹➑∑∷ᆰ⇝ tensh1 | 71 | 0:00:23 |
| `m5F8hrWrmro` | elias adams -- m3adows (2018) | 69 | 0:04:07 |
| `3VlOyJrGz9I` | Afterparty | 63 | 0:04:50 |
| `B610CDVHkJY` | Trurly Fierndship (Official Video) | 58 | 0:02:54 |
| `Vs-0XkFOY_c` | PTICESS — ELIAS ADAMS / Experimental Video Work | 57 | 0:13:41 |
| `nWsUhtZun9g` | FRR — ELIAS ADAMS / Experimental Audiovisual Work | 57 | 0:04:04 |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | 55 | 0:14:17 |
| `JchqmZXJ6vQ` | Baron (Баронъ) — Unfinished Video Art / Digital Folklore \| Ilya Minin (Eli) | 48 | 0:07:49 |
| `RRhBiiKcAIE` | How to Prepare Mushrooms (Jak przygotować grzyby) | 46 | 0:07:16 |
| `C3VIPDPRKlg` | Insomnia (Бессоница) — Experimental Video / Digital Folklore \| Ilya Minin (Eli) | 38 | 0:06:56 |
| `qn902QYS6ik` | 35 — ELIAS ADAMS / Experimental Ambient Film (2018) | 33 | 0:03:35 |
| `w5zqAkpGa_c` | Found Tape | 30 | 0:04:24 |
| `155inL5YMjI` | HEHD (High End Hard Dead) | 27 | 0:06:55 |
| `wPzSisEuKkY` | Depeche Mode — A Pain That I'm Used To (Cover) | 19 | 0:01:01 |
| `zmMRJ03uvOI` | CAKELINK! | 0 | 0:00:00 |
| `kzXCImPNeTk` | ASMR Nuggets (АСМР НАГГЕТСЫ) | 0 | 0:00:00 |

Prioritize higher-view items where an existing category clearly fits. Do not add everything to “Selected Works” or “Shorts / Micro Works” just to raise the count.

### Shorts without explicit full-video links

A short duration alone does not prove that a full version exists. This is a navigation-review queue, not a set of links to invent.

| Video ID | Title | Views | Duration | Description |
|---|---|---:|---:|---|
| `_fpZ53gjZJ0` | ｒｅａｌ　ＴＥＴＳＴＥＲ | 1,816 | 0:00:25 | A short cosplay video featuring Ilya Minin (Eli) as Kasane Teto (重音テト).  Camera: artbasil Music: “銀河 |
| `f6sq_xcMmpQ` | Is this the real love? — Kaai Yuki (Vocaloid) | 1,380 | 0:00:18 | Is this the real love?  A short vocal-synth piece featuring Kaai Yuki (Vocaloid).  #KaaiYuki #Vocalo |
| `a-ml9PY4dRg` | geztålt — Never (Unreleased Music Video) | 833 | 0:00:15 | An unreleased music-video work for “Never”, a track by geztålt. |
| `pqX2p3AFLTM` | Fighting Postmodernism (Official Basil Anniversary Video) | 451 | 0:00:10 | It’s finally here! Watch the new video on the channel! |
| `ypP4UKUWvpw` | Serval Man – Ilya Minin (Eli), servaldays (Official Reel) | 428 | 0:00:53 | #officialmusicvideo #serval #geztalt 🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥🎶🔥  Leptail |
| `yb2z2YfJYy8` | Khlopko's Uprising (Восстание Хлопка) | 388 | 0:00:22 | Khlopko's Uprising is a term used in Soviet historiography, and still used today, to describe a wave |
| `oEGjDnbaNYk` | Kasane Teto – Teto? (Official Video) | 294 | 0:00:12 | New video uploaded! Watch it on the channel! |
| `xpfjvoySHk8` | geztålt — Sergaj (Music Video) | 233 | 0:00:55 | A music video for “Sergaj”, a track by geztålt. |
| `DoYyGbaN1tE` | 20-s (二 十 歳) \| Akane Iirai \| UTAU Original #vocaloid #haveitoldyoulatelythatiloveyou #歌ってみた | 155 | 0:00:15 | It’s finally here! Watch the new music video on the channel. |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | 99 | 0:00:30 | Sometimes our fulfilled wishes can leave us disappointed. |
| `5Zc2ybLKIzE` | Bored of Contemporary Art | 74 | 0:00:28 | An old, ironic short about getting bored with contemporary art and deciding to try something else. |
| `-0PSfYzfCto` | ↹➑∑∷ᆰ⇝ tensh1 | 71 | 0:00:23 | Countdown 9 |

Resolved in this pass:
- `DoYyGbaN1tE` — confirmed as a 15-second companion to `OcFF8Med9fQ` (二十歳 / In Her 20-s); title and description now point to the full work.
- `2hTLy8KKLQE` and `cigN6qriaNU` — already link to their corresponding full videos; titles now explicitly say “Short”.

Not resolved:
- `f6sq_xcMmpQ` — no matching full Kaai Yuki upload found in the indexed catalogue.
- `a-ml9PY4dRg` — no full “Never” upload found; description says it is an unreleased music-video work.
- `xpfjvoySHk8` — a second Sergaj upload exists, but the relationship between the 55-second and 90-second versions remains unconfirmed.
- Other entries may be standalone clips or reels; media inspection is required before making companion assignments.

### Tag relevance and size

51 public videos have 25 or more tags. Size alone is not a defect; the review looked for duplicated keywords, broad unrelated SEO blocks and tags that do not describe the named work.

| Video ID | Title | Views | Tag count |
|---|---|---:|---:|
| `mGKYctn7TOo` | geztålt – Mudak — Experimental MV / Video Art \| Ilya Minin (Eli) | 1,583 | 26 |
| `zHZmUDA9Yao` | nature (2019) — Experimental Video Art / Haiku Structure \| Ilya Minin (Eli) | 1,021 | 33 |
| `yrhaxUmj_3A` | Kasane Teto - Fukkireta \| geztålt – 吹っ切れた | 845 | 38 |
| `4Z-8Cek0qP4` | Evocation Turtur — The Great Turtle Summoning Ritual | 813 | 26 |
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! (DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!) | 684 | 41 |
| `qxnTJGDGPWc` | The Last Day of Kasane Teto — Experimental Animation \| Ilya Minin (Eli) | 608 | 27 |
| `2fLbsIePb-U` | Kasane Teto - Dymohod \| geztålt (Official Video) | 473 | 38 |
| `K9z59T5WcG0` | しあわせがこわい — I’m Afraid of Happiness \| Original UTAU feat. Eugene | 461 | 27 |
| `yb2z2YfJYy8` | Khlopko's Uprising (Восстание Хлопка) | 388 | 46 |
| `RgT3XGULiKA` | Man Depression — Ilya Minin & sasha e b \| Video Art | 310 | 25 |
| `oEGjDnbaNYk` | Kasane Teto – Teto? (Official Video) | 294 | 39 |
| `cKYk2ivIVfE` | elias adams -- estetish tape (single) | 289 | 40 |
| `25iX75ntROo` | Muscarine 421N Synthesizer Review & Unboxing | 285 | 32 |
| `997vBAqNjm0` | EWP Project — Experimental CG Animated Short \| Original Cut \| 2023 | 250 | 29 |
| `XKdVkUc8q80` | The Kuleshov Effect (Эффект Кулешовой) | 239 | 37 |
| `uYuEx85d8s0` | Who is Vova Lilo  The Myth of a Man — Mockumentary | 234 | 26 |
| `i-LO9ksv9MQ` | Get Hit Below — Kasane Teto (Synthesizer V) \| geztålt × Ilya Minin (Eli) | 234 | 29 |
| `T50f0zznDXk` | 落ちる feat. 茜音イーライ・暁 (Official Video) | 231 | 29 |
| `Z5YlhWNQC58` | かごめかごめ (Kagome Kagome) — イーライ (Iirai) \| UTAU / Experimental Music | 210 | 29 |
| `HZJoPfHkqTU` | Vegetables (Овощи) — Igor Yanovsky, Ilya Minin (Eli) \| Experimental Video Art | 203 | 27 |
| `ckv0rXGN2L0` | geztålt – Pjesma pro Ljubov (Official Video) | 200 | 25 |
| `T4N2ELKcowI` | 子供の空 (Child's Sky) — Kasane Teto & Akane Iirai \| Original UTAU | 197 | 29 |
| `Bv-4aHjHbf0` | Kasane Teto's 2026 Manifesto \| Ilya Minin (Eli) | 193 | 27 |
| `wpBQbRItMnc` | 山は覚えている｜The Mountain Remembers — Experimental MV \| Ilya Minin (Eli) | 183 | 40 |
| `ZmDWPp12Pak` | ELIAS ADAMS - 1nsects (Single) | 182 | 39 |
| `_9U7qgEkcpA` | ELIAS ADAMS - Idiopathic (with age-dependent debut) | 175 | 39 |
| `2hTLy8KKLQE` | 落ちる feat. 茜音イーライ・暁 (Official Video) | 166 | 29 |
| `LqmzfxUYRPI` | Kasane Teto - Tetopocalypsis (Gallery Version) | 166 | 38 |
| `sFDSXxvOOHw` | REBIRTH — Experimental CGI Film \| ELIAS ADAMS | 150 | 27 |
| `cK57_pyetCY` | Kasane Teto - Fukkireta \| geztålt – 吹っ切れた \| Karaoke Version | 143 | 38 |
| `yKywhBjlUKI` | くらやみのまちかどで feat. SPIDER (Official Video) | 138 | 31 |
| `55Hi5qjUAto` | GEZTÅLT - Fight With Demon | 117 | 44 |
| `QR332-HNIPU` | elias adams -- arctic (2019) | 107 | 47 |
| `X1lK-y6ms2o` | 富士山六大妖怪 — Six Yokai of Mount Fuji \| Saikoneon | 105 | 34 |
| `OcFF8Med9fQ` | 二十歳 (In Her 20-s) — Original UTAU / Experimental Video Art \| Ilya Minin (Eli) | 96 | 29 |
| `Z85lawGhz7c` | elias adams -- receiver (2019) | 90 | 35 |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 (Доширачный вор 2) | 87 | 49 |
| `5YdNlRgHuuk` | W — Experimental Video Collage \| Ilya Minin (Eli) | 83 | 25 |
| `GdSdsJz1VAc` | Micen — Breakfast (Завтрак) | 72 | 44 |
| `m5F8hrWrmro` | elias adams -- m3adows (2018) | 69 | 48 |
| `TJROlmgboT8` | だれかの声 (Someone's Voice) — feat. Akane Iirai (茜音イーライ) \| Original UTAU | 65 | 31 |
| `O0JdFj6ZYUQ` | Fighting Postmodernism — A Surreal Journey \| Ilya Minin (Eli) | 62 | 25 |
| `B610CDVHkJY` | Trurly Fierndship (Official Video) | 58 | 27 |
| `Vs-0XkFOY_c` | PTICESS — ELIAS ADAMS / Experimental Video Work | 57 | 42 |
| `nWsUhtZun9g` | FRR — ELIAS ADAMS / Experimental Audiovisual Work | 57 | 43 |
| `gL7di-eXDmE` | EWP Project — Experimental CG Animated Short \| 2023 | 47 | 29 |
| `RRhBiiKcAIE` | How to Prepare Mushrooms (Jak przygotować grzyby) | 46 | 27 |
| `qn902QYS6ik` | 35 — ELIAS ADAMS / Experimental Ambient Film (2018) | 33 | 49 |
| `w5zqAkpGa_c` | Found Tape | 30 | 25 |
| `155inL5YMjI` | HEHD (High End Hard Dead) | 27 | 49 |
| `jAOHy_f2_mw` | ZABIVER CITY — EP. 1: IN SEARCH OF THE PATCH. 2018 | 25 | 28 |

Obvious cleanup cases corrected:
- `2fLbsIePb-U` — removed repetitive Kasane Teto keyword variants and broad unrelated terms; retained the work, cast and medium.
- `GdSdsJz1VAc` — removed ASMR / relaxation / healthcare / recipe keywords from the Micen / BAOS ambient release.
- `LKpVG9MCpA8` — removed generic video-game / torrent SEO terms from the DVAR drawing upload.
- `yb2z2YfJYy8` — removed unrelated political / current-affairs / generic culture terms from the Khlopko historical entry.

Still requires contextual inspection:
- `55Hi5qjUAto`, `QR332-HNIPU`, `zLqJ2I8nlPg`, `m5F8hrWrmro`, `155inL5YMjI`, `oEGjDnbaNYk`, `cKYk2ivIVfE` and several older ELIAS ADAMS releases.
- `4iDHaZ6RXg4` contains five 32-character hexadecimal strings in its tag field. They look machine-generated, but may be archive identifiers; left untouched pending confirmation.
- Tags mentioning DVAR, Dogme 95, Ringu, ASMR, queer culture or other influences were not removed merely because they are unusual. Their relevance depends on the actual video and the creator's intent.

### AI-style language and repetitive wording

The phrase-pattern pass returned **35 public candidates**. This is not a claim that these descriptions were AI-generated.

| Video ID | Title | Views | Wording that merits a human look |
|---|---|---:|---|
| `KpAnmELow2I` | Kagome Kagome — Iirai (UTAU) \| 20s Short | 2,219 | The full version explores the song’s circular melody and mysterious imagery through Iirai’s unusually deep bass voice. |
| `zEs_ET6rTkk` | Kasane Teto — Mudak (Asshole) \| Experimental VocalSynth & Art Video | 1,893 | An experimental audiovisual exploration of identity, projection, and psychological distortion. |
| `lVFrJuRRFgQ` | かごめかごめ — イーライ (Iirai) \| 20s Short | 1,031 | The full version explores the song’s circular melody and mysterious imagery through Iirai’s unusually deep bass voice. |
| `yrhaxUmj_3A` | Kasane Teto - Fukkireta \| geztålt – 吹っ切れた | 845 | She embodies both light and shadow, and as a Slavic muse, she challenges my understanding of connection, blending depth and distance. |
| `kUCLW8sF78U` | Showreel 2024 - Ilya Minin (Eli) | 683 |  🔺Experience in teaching and collaborations in computer-aided design, animation, and CG |
| `qxnTJGDGPWc` | The Last Day of Kasane Teto — Experimental Animation \| Ilya Minin (Eli) | 608 | Through Kasane Teto's final journey, the film turns an iconic virtual character into a vessel for questions about connection, isolation, inner demons, suffering and trans |
| `MK1-yavSP3k` | Triple Baka (LamazeP) \| Conceptual 3D Art Film by Ilya Minin | 544 | If you find yourself immersed, please like, comment, and share to support this creative journey. |
| `2fLbsIePb-U` | Kasane Teto - Dymohod \| geztålt (Official Video) | 473 | "Dymohod" is not just a music video, but a statement about friendship, loyalty and the importance of appreciating loved ones, especially in difficult moments.  |
| `K9z59T5WcG0` | しあわせがこわい — I’m Afraid of Happiness \| Original UTAU feat. Eugene | 461 | しあわせがこわい (I’m Afraid of Happiness) is an original UTAU song featuring 友人 (Eugene), an androgynous voicebank built from restored fragments, preserved phonemes, and heavily |
| `4VDlmj1DYJo` | しあわせがこわい — I’m Afraid of Happiness \| UTAU feat. 友人 (Eugene) | 336 | “I’m Afraid of Happiness” is an original Japanese UTAU song featuring 友人 (Eugene), an androgynous voicebank built from restored fragments and heavily processed memory. |
| `RgT3XGULiKA` | Man Depression — Ilya Minin & sasha e b \| Video Art | 310 | “Man Depression” (2022) is a video art work by Ilya Minin (Eli) and sasha e b about depression, emotional isolation, and the loss of connection with the world. / Rather t |
| `997vBAqNjm0` | EWP Project — Experimental CG Animated Short \| Original Cut \| 2023 | 250 | Rather than presenting a conventional linear narrative, EWP Project uses metaphorical storytelling, surreal environments and subconscious imagery to explore belonging, me |
| `uYuEx85d8s0` | Who is Vova Lilo  The Myth of a Man — Mockumentary | 234 | In this mockumentary, Ilya Minin (Eli) investigates the phenomenon of one of the most mysterious figures of the St. Petersburg underground. Wife-mushroom, an avoska bag f |
| `i-LO9ksv9MQ` | Get Hit Below — Kasane Teto (Synthesizer V) \| geztålt × Ilya Minin (Eli) | 234 | The song moves through absurdity, repetition and blunt social observations, turning the phrase into a strange mantra about fate, vulnerability and the uneven ways people  |
| `Z5YlhWNQC58` | かごめかごめ (Kagome Kagome) — イーライ (Iirai) \| UTAU / Experimental Music | 210 | Have you ever felt a voice penetrate your skin and touch not only your ears, but the deeper layers of your memory? / This work is part of the eli_lab exploration of Japan |
| `ckv0rXGN2L0` | geztålt – Pjesma pro Ljubov (Official Video) | 200 | Love appears here as a delightful paradox: something deeply human that can feel simultaneously intimate and unreachable. Passion becomes routine, desire becomes uncertain |
| `T4N2ELKcowI` | 子供の空 (Child's Sky) — Kasane Teto & Akane Iirai \| Original UTAU | 197 | The song moves through fragments of pain, voices, wind, fire, butterflies, white fingers, abandoned paths and a strange white trunk growing from a river. What begins as a |
| `O6SqS3W7WIU` | geztålt – Story of One Temptation — Experimental Video Art \| Ilya Minin (Eli) | 197 | An experimental conceptual audiovisual work exploring liminal isolation, surreal narratives, and psychological atmosphere. |
| `Bv-4aHjHbf0` | Kasane Teto's 2026 Manifesto \| Ilya Minin (Eli) | 193 | 0:00 — Intro & Atmosphere |
| `wpBQbRItMnc` | 山は覚えている｜The Mountain Remembers — Experimental MV \| Ilya Minin (Eli) | 183 | 山は覚えている｜The Mountain Remembers is an experimental audiovisual work created from a journey through Mount Fuji, the Fuji Five Lakes, Aokigahara, and Lake Saiko. / The film  |
| `5xEy5C2iNIY` | Industrial Sanitation and Occupational Hygiene — Experimental Video Art / Collage | 173 | To see the dynamics and spirituality of industrial sanitation and occupational hygiene, to understand the theme and realize the connection between industrial sanitation a |
| `HSd6hCtQogI` | Performative Agonal Machines at Lachesis, Moscow 05.02.2023 | 171 | The concluding fragments of Agonal Machines at Lachesis Club, Moscow, on 5 February 2023. |
| `sFDSXxvOOHw` | REBIRTH — Experimental CGI Film \| ELIAS ADAMS | 150 | “REBIRTH” is a visual exploration of the cycle of transformation. Through abstract forms and digital aesthetics, the work immerses the viewer in the destruction of an old |
| `wvOA4AV6ytU` | linearna zaležnosť — Sound Art & CG Videoart \| Ilya Minin (Eli) | 110 | Understanding the concept of linear dependency allows sound artists to craft immersive experiences by controlling the progression, development, and interplay of sounds to |
| `OcFF8Med9fQ` | 二十歳 (In Her 20-s) — Original UTAU / Experimental Video Art \| Ilya Minin (Eli) | 96 | The piece moves through fragments of hospitals, ambulances, two moons, medication, red throats, silence and a girl who has become impossible to reach. Rather than telling |
| `InpJyuAuIyM` | Taming the Serpent — Live at Winzavod, 2022 \| Performance Art | 85 | The performance explores the boundary between the physical and the digital through movement, interaction, and the architecture of Winzavod’s “underground world.” The spac |
| `5YdNlRgHuuk` | W — Experimental Video Collage \| Ilya Minin (Eli) | 83 | If you find yourself immersed, please like, comment, and share to support this creative journey. |
| `YavJ8I_g74I` | Agonal Machines Afterparty — Lachesis, Moscow (2023) | 81 | Fragments: |
| `TJROlmgboT8` | だれかの声 (Someone's Voice) — feat. Akane Iirai (茜音イーライ) \| Original UTAU | 65 | The song explores the quiet moment when your thoughts stop feeling like your own — when overthinking makes words lose their shape, your reflection begins to feel slightly |
| `xM8jVXDDoa8` | RAVD Tower (Floor 211) — Surreal Video Art \| Ilya Minin (Eli) | 63 | A conceptual audiovisual gathering set on the 211th floor of RAVD Tower. A surreal journey through late-night dialogue, atmospheric urban liminality, and existential frag |
| `O0JdFj6ZYUQ` | Fighting Postmodernism — A Surreal Journey \| Ilya Minin (Eli) | 62 | Fighting Postmodernism is a surreal audiovisual journey through the evolution of an eli_lab project about searching for meaning within chaos. / This video works as both a |
| `B610CDVHkJY` | Trurly Fierndship (Official Video) | 58 | Friendship is a delicate matter, involving the choice of a companion to share the journey of life, which can often lead to moments of confusion and misunderstanding. Thos |
| `gL7di-eXDmE` | EWP Project — Experimental CG Animated Short \| 2023 | 47 | Rather than presenting a conventional linear narrative, EWP Project uses metaphorical storytelling, surreal environments and subconscious imagery to explore belonging, me |
| `_KpvIF-fgs8` | Bogorodskoye (2022) — Experimental Short Film \| Ilya Minin (Eli), Julia Baranyuk | 43 | Set against the cultural world of late-19th-century Bogorodskoye, the project explores a place remembered through carnival, absurdity, performance, and chaotic everyday l |
| `jAOHy_f2_mw` | ZABIVER CITY — EP. 1: IN SEARCH OF THE PATCH. 2018 | 25 | What begins as a simple search quickly turns into a ridiculous journey through Moscow, involving drunken phone calls, football lads, threats, dubious directions, Nizhny M |

Editorial decisions:
- **Removed where clearly generic:** the repeated “not just a music video, but a statement…” line in Dymohod; the industrial-sanitation paragraph that repeated its title without adding information; the generic “liminal isolation / surreal narratives / psychological atmosphere” line in Story of One Temptation; generic subscribe / “creative journey” copy in W and Lupen.
- **Preserved where it carries the work:** SPIDER's character lore; the Great Turtle summoning text; the Vova Lilo mockumentary's deliberately absurd vocabulary; the Mountain Remembers landscape language; the Mudak lyrics; the Triple Baka first-person statement; and the quoted concept text in Greater Than Lesser.
- **Needs a separate source-led review:** Showreel 2024, REBIRTH, The Last Day of Kasane Teto, Man Depression, EWP Project, Pjesma pro Ljubov, True Friendship, RAVD Tower and Fighting Postmodernism. Some are abstract by design; this rubric does not justify flattening them into neutral copy.

### Duplicate and variant review

No public exact-title collision remains after the Short-title corrections. The remaining exact-title groups are archive-only:

- `2hTLy8KKLQE` 落ちる feat. 茜音イーライ・暁 (Official Video) (public, 0:00:18); `T50f0zznDXk` 落ちる feat. 茜音イーライ・暁 (Official Video) (public, 0:03:18)
- `cigN6qriaNU` まだ笑える feat. 友人RE (Official Video) (public, 0:00:17); `Zu42BeA9NsE` まだ笑える feat. 友人RE (Official Video) (public, 0:06:09)
- `wF6ZJOejkt0` Happy New Year! (unlisted, 0:03:11); `vujTlLgsP-w` Happy New Year! (unlisted, 0:02:56); `Kc2H8_F-qaw` Happy New Year (unlisted, 0:03:51); `qlAJTTFCdhE` Happy New Year! (unlisted, 0:03:52); `lNwHvr4mgug` Happy New Year! (unlisted, 0:03:59)
- `D277PaNCYRs` 4 июля 2022 г. (unlisted, 0:00:45); `alNXs-P0jJE` 4 июля 2022 г. (unlisted, 0:00:28); `KjQANhm6Rn0` 4 июля 2022 г. (private, 0:00:44); `YyF0NBUhh8E` 4 июля 2022 г. (private, 0:00:24)

These were left unchanged:
- Five unlisted “Happy New Year” versions with different durations and publish times.
- Four “4 July 2022” date-labelled archive clips, two unlisted and two private.

Repeated descriptions are a separate signal; some are archive boilerplate or parallel releases:

- `JGa2pfoiXMM` Das Geschick (unlisted); `VRd9Dh6FRrc` Die Mutter (unlisted)
- `hTRcCMXkBrs` САНАТОРИЙ 2. ЧАСТЬ 1 (private); `0lyHd0E2YW8` Дать Уважения Каравайчуку (private); `05u0eJ2BHpg` СПАСИБО ЗА ВАШИ 100 ПОДПИСЧИКОВ! (private)
- `wF6ZJOejkt0` Happy New Year! (unlisted); `eE0GsvP0Xl4` Happy New 2024, Rodchenko! (unlisted)
- `kzXCImPNeTk` ASMR Nuggets (АСМР НАГГЕТСЫ) (public); `LKpVG9MCpA8` DVAR Was Drawn for the First Time! (DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!) (public)
- `Kc2H8_F-qaw` Happy New Year (unlisted); `qlAJTTFCdhE` Happy New Year! (unlisted); `lNwHvr4mgug` Happy New Year! (unlisted)
- `6vnZK2D4fkg` IDIOTS' VLOG: Часть 0 - "Сон Робота" (private); `E1eQS9ifqrA` IDIOTS' VLOG: Часть 2 - "За час до смерти Робота. Про любовь" (private); `wvcZE6jYHW4` IDIOTS' VLOG: Часть 3 - "За два часа до смерти Робота. Знакомство" (private)
- `KpAnmELow2I` Kagome Kagome — Iirai (UTAU) \| 20s Short (public); `lVFrJuRRFgQ` かごめかごめ — イーライ (Iirai) \| 20s Short (public)

No records were merged or deleted. The two Kagome Shorts share the same full-version description but may benefit from Japanese-first / English-first ordering in a future pass. The Sergaj versions remain unresolved.

### Internal links

The descriptions contain **35** YouTube video links. One target is not in the current catalogue:
- `ZT5Ay9JY_gA` → `fvtQYsckLxk`

This may be an external, private, deleted or unindexed video; it is not declared broken without checking the destination.

## C. Changes made in this audit

All updates below were accepted by YouTube and returned in a subsequent filtered read-back.

| Video ID | Before | After | Reason |
|---|---|---|---|
| `2hTLy8KKLQE` | `落ちる feat. 茜音イーライ・暁 (Official Video)` | `落ちる feat. 茜音イーライ・暁 (Short)` | Distinguishes the 18-second Short from the 3:18 full video. |
| `cigN6qriaNU` | `まだ笑える feat. 友人RE (Official Video)` | `まだ笑える feat. 友人RE (Short)` | Distinguishes the 17-second Short from the 6:09 full video. |
| `DoYyGbaN1tE` | Hashtag-heavy `20-s (二 十 歳)` title and “It's finally here” description | English/Japanese work title, UTAU credit, and link to `OcFF8Med9fQ` | Same-day full work and vocalist confirmed in the catalogue. |
| `pqX2p3AFLTM` | “It's finally here! Watch the new video on the channel!” | “A short anniversary video for Basil, titled ‘Fighting Postmodernism’.” | Replaced launch copy with the context supported by the title. |
| `oEGjDnbaNYk` | “New video uploaded! Watch it on the channel!” | “A 12-second video featuring Kasane Teto.” | Literal description without invented context. |
| `2fLbsIePb-U` | Formulaic “not just...but...” interpretation and generic subscribe CTA; 38 tags | Direct account of the chimney-cleaning premise, lyrics and credited cast; 14 focused tags | Removed abstraction / CTA and broad tag repetition. |
| `5xEy5C2iNIY` | Paragraph repeated “industrial sanitation and occupational hygiene”; 24 tags | One concrete sentence naming the collage, techniques and credits; 14 tags | Replaced SEO repetition with the documented process. |
| `O6SqS3W7WIU` | Generic “liminal isolation / surreal narratives / psychological atmosphere” line | Direct work identification, credits, rendering and chapter list | Kept project-specific chapter names; removed generic descriptors. |
| `5YdNlRgHuuk` | Generic “immersed / creative journey / exclusive content” CTA block | Brief description, Archive.org provenance, and actual social links | Removed promotional filler; preserved archive source. |
| `GdSdsJz1VAc` | 44 tags including unrelated ASMR, healthcare and recipe terms | 13 release / genre / artist tags | Kept the Micen / BAOS release and ambient-vocal context. |
| `LKpVG9MCpA8` | 41 broad game / torrent / ranking tags | 13 DVAR / drawing / artist / video-art tags | Removed unrelated gaming SEO terms. |
| `yb2z2YfJYy8` | 46 tags including unrelated current-affairs / lifestyle terms | 17 historical / event / period tags | Kept the historical subject and names in the description. |
| `YavJ8I_g74I` | Same event summary, credits and longer-video link repeated twice | One concise event summary with one set of credits and links | Removed the duplicate paragraph while preserving timestamps, collaborators and archive routes. |
| `qsCjrhffYjY` | Generic subscription prompt and emoji banner above Interslavic lyrics | Lyrics and creator contact only | Removed boilerplate; preserved the lyrics and artist links. |

No captions, thumbnails, covers, category values, visibility settings or video assets were changed in this audit batch. No unlisted or private record was modified.

## D. Intentionally preserved language

The following styles were retained because they carry project identity or source meaning:
- SPIDER's digital-ghost lore and the Great Turtle ritual language.
- The deliberately absurd phrasing in the Vova Lilo mockumentary and Baron script.
- Original lyrics and repeated vocal syllables in Mudak, Minin-Serval and other music works.
- The imagery and place references in The Mountain Remembers.
- The creator's first-person account in Triple Baka.
- Canonical Russian / Japanese titles, artist aliases, collaborators, labels, stylized text and release codes.

The audit does not equate unusual language with AI-generated language.

## E. Remaining uncertainties and review queue

1. Watch the remaining top Shorts and reels before writing descriptions or assigning companion links. No full version was found for Kaai Yuki “Is this the real love?” or the unreleased “Never” clip.
2. Confirm whether `xpfjvoySHk8` is a Short, alternate cut or separate music video related to `c9MV8CoR-Ls` (both use Sergaj in the title).
3. Inspect the five Happy New Year uploads and four 4 July date clips only if archive organization is being changed; do not merge them on title match alone.
4. Inspect the actual videos behind the remaining sparse descriptions (“Eli 2021”, “Eli 2022”, “I'm scared”, “1_01”, “Countdown 9”) before adding detail.
5. Confirm the five hash-like tags on `4iDHaZ6RXg4` are not meaningful archive identifiers before replacing them.
6. Verify the target `fvtQYsckLxk` externally or in Studio.
7. Inspect actual caption tracks for the 36 `video_has_captions=true` records; the connector exposes only availability.
8. Manually review the 47 high-tag-count public records and remaining phrase-pattern candidates in context. Tag count / phrase matches are not proof of irrelevance or AI authorship.

## F. Verification

- [x] Read all 202 indexed title / description / tag records.
- [x] Read all 321 playlist membership rows.
- [x] Re-read all 14 updated video records; titles, descriptions and tags match the submitted values.
- [x] Confirm public exact-title collisions were removed for the two N01 Short / full-version pairs.
- [x] Confirm no public video has an empty description.
- [x] Re-run language, description-length, tag-size, playlist, Shorts-link, duplicate-title and phrase-pattern scans.
- [ ] Watch all video assets.
- [ ] Inspect actual caption tracks.
- [ ] Verify the one unindexed YouTube link.
- [ ] Review all 47 high-tag-count public records manually; tag count alone is not evidence of irrelevance.

This is a metadata and editorial review of the full indexed catalogue. It is not a claim that all media content, caption tracks or the wider website / codebase has been inspected.
