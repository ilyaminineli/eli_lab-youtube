# N09 — contextual tag relevance review, batch 01

**Date:** 2026-12-18  
**Channel:** ELI LAB / @elilab  
**Repository branch:** `main`  
**Repository baseline:** `9977abb394e212c8c642a38f62c478599690c571`  
**YouTube account:** `220317`  
**Status:** metadata-side triage complete for the first nine priority candidates; two duplicate-only proposals await creator approval. No YouTube writes were issued.

## Scope and sources

This first N09 pass covers the nine records listed first in the milestone register. It used:

- A fresh live YouTube read for video ID, title, description, tags, privacy, publish date, category and duration.
- The creator's 2026-12-18 CSV snapshot in `data/snapshots/2026-12-18-eli-lab-channel-export.csv`. The CSV contains 119 public-channel rows and is treated as a historical snapshot; live YouTube data remains authoritative.
- The milestone register, full-catalogue audit, Shorts / caption reviews and relevant N05, N06 and content-upgrade execution logs.
- The creator's editorial rubric, `remove_ai(20261218-022928).txt`.

The live read returned all nine records as public. The CSV also contains all nine IDs. No previously successful YouTube write was repeated.

## Media-inspection limitation

The connected YouTube integration exposes metadata, not the actual video or audio. The YouTube watch pages were not accessible through the available web reader. The thumbnail URLs in the CSV are references only; no artwork was modified or replaced.

Consequently, this pass distinguishes metadata-supported observations from content-dependent judgements. Suspicious tags are not deleted merely because they do not appear in a short description. Media-dependent removals remain deferred until the work itself or reliable archive material can be inspected.

## Candidate review

| Video ID | Current title | Live tag count | Context and decision |
|---|---|---:|---|
| `zLqJ2I8nlPg` | The Doshirak Thief 2 (Доширачный вор 2) | 49 | The description is an encyclopaedic Doshirak brand-history paragraph rather than a description of the work. The tags mix Doshirak / Rollton, Russian film and comedy terms, horror / screamer references, and named cultural references. The title establishes a Doshirak connection, but not which film, internet or character references actually appear. No tags proposed for removal without viewing the work. The description issue belongs in a later contextual description pass as well. |
| `m5F8hrWrmro` | elias adams -- m3adows (2018) | 48 | The description confirms a 2018 single, BAOS credit and ambient / experimental / analog framing. ASMR, relaxation, trigger and hardware terms may describe the sound or production; individual hardware use is not confirmed by the text. Preserve pending audio review. |
| `qn902QYS6ik` | 35 — ELIAS ADAMS / Experimental Ambient Film (2018) | 49 | The description explicitly records ELIAS ADAMS, album R11Я, BAOS, release date, Helsingborg and track 35, with ambient / experimental / analog framing. Preserve those identifiers and the broad sonic tags pending audio review. The live list contains both `Cakelink` and `cakelink`; a duplicate-case-only proposal is provided below. |
| `QR332-HNIPU` | elias adams -- arctic (2019) | 47 | The description supports new-age / ambient music, synths, ambient guitars, VHS / DVD-like imagery and experimental harmonies. The Polish-language terms and `kraina grzybów` / `tribute` cluster may encode a specific cultural or visual reference; do not remove them without inspecting the sequence. The live list contains both `Cakelink` and `cakelink`; a duplicate-case-only proposal is provided below. |
| `155inL5YMjI` | HEHD (High End Hard Dead) | 49 | The description documents ELIAS ADAMS, the HEHD album, BAOS, release date, track listing and ambient / experimental / analog genre tags. ASMR, relaxation, hardware and sound-description terms are not proven irrelevant by the metadata. No replacement proposed pending audio review. |
| `55Hi5qjUAto` | GEZTÅLT - Fight With Demon | 44 | The description is the first-person line “I'm scared”; retain it as intentional minimal wording unless the creator indicates otherwise. Tags refer to demonology, Helltaker, breakbeat / braindance, named artists, Russian meme language, LGBTQ terms and #MeToo. These may refer to the work's subject, influences or context. Do not infer irrelevance from the title alone. |
| `Vs-0XkFOY_c` | PTICESS — ELIAS ADAMS / Experimental Video Work | 42 | The description contains an older profile / support template. Tags include synth / music / ASMR terms alongside breakfast, recipes and related food words. Those food terms are strong review candidates, but the actual video has not been inspected. No tags proposed for removal yet. |
| `nWsUhtZun9g` | FRR — ELIAS ADAMS / Experimental Audiovisual Work | 43 | The description contains the same older profile / support template as PTICESS. The tag list shares the breakfast / recipes cluster and adds `physician` / `healthcare`. This looks like possible tag-set contamination, but media inspection is still required before a replacement can be justified. |
| `oEGjDnbaNYk` | Kasane Teto – Teto? (Official Video) | 39 | The 12-second description identifies Kasane Teto. Tags contain Japanese, Russian and English name variants, plus Teto / Miku, Tetoris and Triple Baka references. Multilingual name variants are useful archive / discovery terms; whether the neighboring character and work references are accurate depends on the actual clip. Preserve pending inspection. |

## Exact proposals — approval required

These are the only two proposed YouTube tag changes in batch 01. Each replacement removes one case-variant duplicate while retaining the canonical `Cakelink` spelling and every other current tag in its existing order. No other tag is being removed or normalized.

### 1. `qn902QYS6ik` — 35 / ELIAS ADAMS

**Current list (49 tags):**

```text
Cakelink, cakelink, asmr, асмр, relaxation, hypnosis, sleep, relax, sounds, layered sounds, layered, synthesizer, sequential circuits, synth, moog, electronic, electronic music, experimental, ambient music, elias adams, experimental music, clip, movie, analog synth, музыка, синтезатор, лсд, lsd, pre sonus, korg, kurzweil, polysix, tascam, trigger, triggers, extreme, soft, strange asmr, real sounds, психическое, триггер, триггеры, asmr music, asmrmusic, modern art, современное искусство, композитор, музыкант, musician
```

**Proposed replacement list (48 tags):**

```text
Cakelink, asmr, асмр, relaxation, hypnosis, sleep, relax, sounds, layered sounds, layered, synthesizer, sequential circuits, synth, moog, electronic, electronic music, experimental, ambient music, elias adams, experimental music, clip, movie, analog synth, музыка, синтезатор, лсд, lsd, pre sonus, korg, kurzweil, polysix, tascam, trigger, triggers, extreme, soft, strange asmr, real sounds, психическое, триггер, триггеры, asmr music, asmrmusic, modern art, современное искусство, композитор, музыкант, musician
```

**Exact difference:** remove only the lowercase `cakelink`; preserve `Cakelink`.

### 2. `QR332-HNIPU` — arctic

**Current list (47 tags):**

```text
Cakelink, performance, ambient music, music, asmr, sounds, relaxing, background music, relaxation, trigger, synthesizer, synth, electronic, micen, elias adams, cakelink, knowledge, psychedelic, audio lsd, lsd music, lsd, асмр, музыка, эмбиент, синтезатор, vhs, analog, bajka, wiewiórka, Guide, Poradnik, Małgosia, Funny, jabłko, Uśmiech, Tutorial, agatka, Agata, kraina, Polish Language (Human Language), uśmiechu, smile, smiling, jak, skutecznie, kraina grzybów, tribute
```

**Proposed replacement list (46 tags):**

```text
Cakelink, performance, ambient music, music, asmr, sounds, relaxing, background music, relaxation, trigger, synthesizer, synth, electronic, micen, elias adams, knowledge, psychedelic, audio lsd, lsd music, lsd, асмр, музыка, эмбиент, синтезатор, vhs, analog, bajka, wiewiórka, Guide, Poradnik, Małgosia, Funny, jabłko, Uśmiech, Tutorial, agatka, Agata, kraina, Polish Language (Human Language), uśmiechu, smile, smiling, jak, skutecznie, kraina grzybów, tribute
```

**Exact difference:** remove only the lowercase `cakelink`; preserve `Cakelink`, all Polish-language terms, `kraina grzybów` and `tribute`.

## Deferred work

- No tag changes are proposed for the other seven records in this batch.
- The food / healthcare cluster on PTICESS and FRR should be checked against the actual video content before any removal.
- The ASMR / relaxation / trigger clusters on the ELIAS ADAMS music records should be checked against audio, not treated as generic filler.
- Preserve the Doshirak Thief 2 cultural / film-reference cluster, Fight With Demon identity and culture references, and Teto multilingual / related-work terms until the content is inspected.
- Continue with the remaining 38 of the 47 tag-heavy public videos after this initial priority batch.

## Execution update — creator-approved duplicate cleanup

**Approval:** The creator approved both exact duplicate-only replacements on 2026-12-18.

**Write calls:** Both update actions returned success messages for YouTube account `220317`:
- `qn902QYS6ik`: submitted the 48-tag replacement list above.
- `QR332-HNIPU`: submitted the 46-tag replacement list above.

**Read-back limitation:** The immediate post-write read returned the old 49-tag and 47-tag lists. A second read with `force_refresh=true` also returned the old lists and explicitly stated that the Windsor.ai plan does not include on-demand refresh; the returned YouTube cache age was 11 minutes. Therefore these writes are **submitted successfully but not read-back verified**. The current live state cannot be established from this cached result.

Do not replay these successful write calls. Verification must be completed after the connector cache refreshes or through YouTube Studio / another genuinely live read.

## Verification and action status

- Live baseline read completed for all nine IDs using account `220317`.
- Historical CSV snapshot parsed: 119 rows; all nine IDs matched.
- Current tag counts agree with the handoff inventory for the nine candidates.
- Exact old and creator-approved replacement lists are recorded above.
- Both YouTube update actions returned success messages.
- Post-write verification remains open because the connector read-back returned its cached pre-update values and on-demand refresh is unavailable on the connected plan.
- No title, description, category, playlist, privacy, caption or artwork changes were made.
- No further YouTube write calls should be issued for these two IDs unless a fresh read proves the previous updates did not take effect.
