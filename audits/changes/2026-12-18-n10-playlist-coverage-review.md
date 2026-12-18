# N10 — playlist coverage and archive navigation review

**Date:** 2026-12-18  
**Channel:** ELI LAB / @elilab  
**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**YouTube account reference:** `220317`  
**Status:** Batch 01 applied and verified: 21/21 successful write responses and 21/21 exact memberships confirmed by an independent playlist-centric read. The initial video-centric response was stale; no writes were replayed. Batch 02 exact proposal (40 additions across 27 videos) is parked at creator direction; no Batch 02 writes.

## Why this milestone exists

Playlists are not a quota to fill. They are an additional map into the ELI LAB archive: a way for a viewer who enters through one piece to find a meaningful next work, medium, series or historical thread. The right placement strengthens the archive's navigation; the wrong placement creates noise and misrepresents the work.

This milestone therefore favors an incomplete but truthful map over a complete but meaningless one. It reuses the 13 established playlists, creates no new category, does not put everything into Selected Works, and preserves distinctions between Shorts, full works, variants and collaborators.

## Live baseline

A current public-catalogue read returned 237 rows representing 119 unique public videos. Because videos appear once per playlist membership, all video-level totals are deduplicated by ID.

| Measure | Live result |
|---|---:|
| Unique public videos | 119 |
| Public videos with no playlist membership | 55 |
| Existing playlists | 13 |
| Unplaced videos reviewed | 55 |
| Exact Batch 01 proposal | 11 videos / 21 additions |
| Follow-up placement candidates | 28 |
| Held for stronger context | 16 |

All 55 unplaced video IDs were queried directly. Each returned as public and currently without a playlist membership at the time of review.

## Existing playlist vocabulary

| Playlist | ID | Role in the archive |
|---|---|---|
| Video Art / Experimental Film | `PLLDIWztQf_Co` | Experimental films, video art, moving-image studies |
| Music / UTAU / Vocal Synth | `PLdqz7NYK4oF4` | Vocal-synth works, original songs and related audiovisual releases |
| Selected Works | `PLf3gFiyCMHeA` | Curated entry points; not a default bucket |
| geztålt | `PLdASvbNS2CXA` | geztålt music / video project |
| Sketches / Experiments | `PLbbmYzBQYasE` | Studies, sketches and experiments |
| Shorts / Micro Works | `PLK-ILTz1XT-w` | Short-form and micro-duration works |
| Playground Rituals | `PLLFhiKVzrYDk` | Ritual, game, folklore and playful ritualized pieces |
| Japanese Folklore | `PLJJ5wIKiJNOE` | Japanese folklore / traditional-song material |
| Performance / Installation | `PLZz8HOB0uCSA` | Live, performative and installation-based works |
| Japan / Field Recordings / Rituals | `PLbZngzK95fkc` | Japan travel, field recordings and place-based work |
| CGI / 3D / Computer Art | `PLOhCOszzwHGo` | CGI, 3D animation and computer-generated visual art |
| ELIAS ADAMS Archive | `PLaxbt4XxsbdY` | Historical ELIAS ADAMS / Lab ADAMS MACHINE releases and archive material |
| Sound Art / Experimental Audio | `PLTqyN8Eyoqjs` | Sound-art, experimental audio, sonic methods and related music |

## Batch 01 — exact playlist-add proposal

**Proposal:** 11 public videos, 21 exact adds. All target playlist IDs were confirmed in the current playlist catalogue. The source videos were verified as currently unplaced. No YouTube write has been issued.

| Video ID | Work | Exact additions | Adds | Why this is a real fit |
|---|---|---|---:|---|
| `_fpZ53gjZJ0` | `ｒｅａｌ　ＴＥＴＳＴＥＲ` | Shorts / Micro Works (`PLK-ILTz1XT-w`) | 1 | 25-second character / cosplay video; credits and character identity are explicit. |
| `f6sq_xcMmpQ` | `Is this the real love? — Kaai Yuki (Vocaloid)` | Shorts / Micro Works (`PLK-ILTz1XT-w`); Music / UTAU / Vocal Synth (`PLdqz7NYK4oF4`) | 2 | 18-second Kaai Yuki vocal-synth piece; format and performer are explicit. |
| `a-ml9PY4dRg` | `geztålt — Never (Unreleased Music Video)` | Shorts / Micro Works (`PLK-ILTz1XT-w`); geztålt (`PLdASvbNS2CXA`) | 2 | 15-second unreleased music-video work for a geztålt track. Does not imply a public full version exists. |
| `pqX2p3AFLTM` | `Fighting Postmodernism (Official Basil Anniversary Video)` | Shorts / Micro Works (`PLK-ILTz1XT-w`) | 1 | 10-second anniversary video; no extra genre or project relationship inferred. |
| `ypP4UKUWvpw` | `Serval Man — Ilya Minin (Eli), servaldays` | Shorts / Micro Works (`PLK-ILTz1XT-w`) | 1 | 53-second reel with named animal subject and collaborator; no unsupported geztålt placement. |
| `oEGjDnbaNYk` | `Kasane Teto — Teto?` | Shorts / Micro Works (`PLK-ILTz1XT-w`) | 1 | 12-second Kasane Teto video; no unconfirmed companion destination added. |
| `xpfjvoySHk8` | `geztålt — Sergaj (Music Video)` | Shorts / Micro Works (`PLK-ILTz1XT-w`); geztålt (`PLdASvbNS2CXA`) | 2 | 55-second geztålt music video. No claim that this is the same cut as the separate 90-second Sergaj upload. |
| `cigN6qriaNU` | `まだ笑える feat. 友人RE (Short)` | Shorts / Micro Works (`PLK-ILTz1XT-w`); Video Art / Experimental Film (`PLLDIWztQf_Co`); Music / UTAU / Vocal Synth (`PLdqz7NYK4oF4`) | 3 | Mirrors the exact two thematic playlists of its confirmed full version `Zu42BeA9NsE`, plus the Shorts collection. |
| `2hTLy8KKLQE` | `落ちる feat. 茜音イーライ・暁 (Short)` | Shorts / Micro Works (`PLK-ILTz1XT-w`); Video Art / Experimental Film (`PLLDIWztQf_Co`); Music / UTAU / Vocal Synth (`PLdqz7NYK4oF4`) | 3 | Mirrors the exact two thematic playlists of its confirmed full version `T50f0zznDXk`, plus the Shorts collection. |
| `DoYyGbaN1tE` | `二十歳 (In Her 20-s) — Akane Iirai (UTAU) \| Short` | Shorts / Micro Works (`PLK-ILTz1XT-w`); Sketches / Experiments (`PLbbmYzBQYasE`); Video Art / Experimental Film (`PLLDIWztQf_Co`); Music / UTAU / Vocal Synth (`PLdqz7NYK4oF4`) | 4 | Mirrors the exact three thematic playlists of its confirmed full version `OcFF8Med9fQ`, plus the Shorts collection. |
| `5Zc2ybLKIzE` | `Bored of Contemporary Art` | Shorts / Micro Works (`PLK-ILTz1XT-w`) | 1 | 28-second ironic micro-work; this playlist already contains short-form works beyond a strict Shorts-only format. |

**Total: 21 additions across 11 videos.** The approved membership set does not add anything to Selected Works or to an unrelated thematic playlist.

### Companion relationship checks

The three companion full versions were re-read and their current playlist memberships confirmed:

- `Zu42BeA9NsE` — まだ笑える: Video Art / Experimental Film; Music / UTAU / Vocal Synth.
- `T50f0zznDXk` — 落ちる: Video Art / Experimental Film; Music / UTAU / Vocal Synth.
- `OcFF8Med9fQ` — 二十歳: Sketches / Experiments; Video Art / Experimental Film; Music / UTAU / Vocal Synth.

The Short additions above deliberately mirror those exact memberships. A URL in a description is not being used as evidence for the native Shorts Related video field; that is N11 and remains a separate Studio-only check.

## Follow-up placement candidates — reviewed in the Batch 02 proposal

These 28 records were reviewed as a separate tranche after Batch 01. The current candidate-filtered membership pull returned all 28 with no playlist membership. The exact, narrowed proposal is in [N10 Batch 02 exact playlist-add proposal](2026-12-18-n10-playlist-coverage-review-batch-02-proposal.md): 40 additions across 27 videos, with sVuzaGUlmkY deliberately deferred pending direct media review. This is a proposal only; no Batch 02 YouTube writes have been authorized or made. The candidate table below preserves the initial review evidence and possible fits.

| Video ID | Work | Possible existing fit | Evidence / caution |
|---|---|---|---|
| `oNOWJwHAuuo` | ELIAS ADAMS — coryx tetraque | ELIAS ADAMS Archive; Sound Art / Experimental Audio; Video Art / Experimental Film | Max/MSP oscilloscope music video is explicit in the title and description. |
| `sFDSXxvOOHw` | REBIRTH | ELIAS ADAMS Archive; Video Art / Experimental Film; CGI / 3D / Computer Art | Debut short film by ELIAS ADAMS; description identifies CGI / digital form. |
| `C3VIPDPRKlg` | Insomnia — Digital Folklore | Video Art / Experimental Film | Explicitly described as experimental video / digital folklore. Preserve fictional framing. |
| `B610CDVHkJY` | Trurly Fierndship | CGI / 3D / Computer Art | Verified tags and title establish a 3D cat / CGI video; no geztålt relation inferred from a hashtag alone. |
| `73vCFQFnsBs` | Kasane Teto Cooking Performance | Performance / Installation | Description explicitly frames staged cooking, dancing and character performance; inspect before treating it as an installation. |
| `4Z-8Cek0qP4` | Evocation Turtur | Performance / Installation; Playground Rituals; Sound Art / Experimental Audio | 44:40, nine-stage ritual with performers, music, dance, incantation and visual effects; consider whether all three add meaningful pathways. |
| `ZmDWPp12Pak` | ELIAS ADAMS — 1nsects | ELIAS ADAMS Archive; Sound Art / Experimental Audio | BAOS 2018 single, ambient / experimental / analog release context. |
| `5YdNlRgHuuk` | W — Experimental Video Collage | Video Art / Experimental Film | Experimental collage and archive-source context are explicit. |
| `m5F8hrWrmro` | ELIAS ADAMS — m3adows | ELIAS ADAMS Archive; Sound Art / Experimental Audio | BAOS single with ambient / experimental / analog framing; preserve any verified sonic-context distinctions. |
| `Vs-0XkFOY_c` | PTICESS | ELIAS ADAMS Archive | Historical ELIAS ADAMS project identity is explicit; no sonic or performance playlist assumption beyond current evidence. |
| `qn902QYS6ik` | 35 — ELIAS ADAMS | ELIAS ADAMS Archive; Sound Art / Experimental Audio | BAOS / R11Я release data and ambient / experimental / analog terms. |
| `GdSdsJz1VAc` | Micen — Breakfast | Sound Art / Experimental Audio | Single release with ambient, vocal, experimental and analog context; artist is Micen, not ELIAS ADAMS. |
| `_9U7qgEkcpA` | ELIAS ADAMS — Idiopathic | ELIAS ADAMS Archive; Sound Art / Experimental Audio | Historical release record with power electronics / ambient / noise / industrial descriptors. |
| `XKdVkUc8q80` | The Kuleshov Effect | Video Art / Experimental Film | Video artwork with named artist and exhibition / filming context. |
| `JchqmZXJ6vQ` | Baron — Unfinished Video Art / Digital Folklore | Video Art / Experimental Film | Explicit unfinished video-art and digital-folklore framing. |
| `MK1-yavSP3k` | Triple Baka — Conceptual 3D Art Film | Video Art / Experimental Film; CGI / 3D / Computer Art | 3D animated film, Blender and named source song / artist; distinct visual work. |
| `QR332-HNIPU` | ELIAS ADAMS — arctic | ELIAS ADAMS Archive; Sound Art / Experimental Audio | Historical ambient audiovisual release; description gives musical and video-form context. |
| `25iX75ntROo` | Muscarine 421N Synthesizer Review | Sound Art / Experimental Audio | Hardware review / unboxing and linked track made on the instrument. |
| `nWsUhtZun9g` | FRR — ELIAS ADAMS | ELIAS ADAMS Archive; Sound Art / Experimental Audio | Historical ELIAS ADAMS experimental audiovisual work; inspect audio before broadening beyond archive / sound. |
| `sVuzaGUlmkY` | Happy Birthday, Hatsune Miku! | Music / UTAU / Vocal Synth | Explicit Hatsune Miku and Kasane Teto tribute; inspect whether vocal-synth playlist meaning fits this tribute. |
| `Z85lawGhz7c` | ELIAS ADAMS — receiver | ELIAS ADAMS Archive | Historical release / label context is documented; don't add sound-art tags solely from store-distribution references. |
| `3VlOyJrGz9I` | Afterparty | Video Art / Experimental Film | A deliberate re-edit / reinterpretation of Charlie Chaplin's The Cure. |
| `WZVXwfq9-GM` | ELIAS ADAMS — balance 2020 | ELIAS ADAMS Archive; Sound Art / Experimental Audio | LP credited to ELIAS ADAMS / BEZDNA; ambient, drone, techno, noise, field-recording and sound-art language. |
| `6I0punPLvZE` | Kill Nozi (Убить Нози) | Video Art / Experimental Film | Creator describes a Rodchenko Art School video work; preserve DVAR-related connotations. |
| `55Hi5qjUAto` | GEZTÅLT — Fight With Demon | geztålt | Project / artist identity is explicit; sparse description means inspect before adding other categories. |
| `OJjkh9s5bpw` | Creative Search for ELIAS ADAMS | ELIAS ADAMS Archive | Describes work on a solo-project album and the ELIAS ADAMS project. |
| `zHZmUDA9Yao` | nature (2019) | Video Art / Experimental Film | Description explicitly defines it as video artwork structured around Japanese haiku. |
| `155inL5YMjI` | HEHD (High End Hard Dead) | ELIAS ADAMS Archive; Sound Art / Experimental Audio | BAOS / ELIAS ADAMS album track with ambient / experimental / analog release details. |

## Held — 16 records requiring stronger context

No playlist add is proposed for these records in this pass.

| Video ID | Work | Why held |
|---|---|---|
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time | Description is legacy boilerplate; inspect the actual drawing / format before assigning an art playlist. |
| `yb2z2YfJYy8` | Khlopko's Uprising | Historical explainer context is clear, but none of the 13 current playlists is a natural home. |
| `P-SJO5ZmFTo` | A Winter Fairy Tale | Description contains only “Eli 2021”; requires actual content / provenance. |
| `iegoR8KeFcc` | The Postman | Description is duplicated many times; inspect the work before interpreting format or series. |
| `xTysVDBJwpE` | A Spring Fairy Tale | Description contains only “Eli 2022”; requires actual content / provenance. |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | One-line text alone does not establish medium or a useful playlist pathway. |
| `4iDHaZ6RXg4` | 1 — Experimental Video Study | Description “1_01” is insufficient to characterize the work. |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 | Cultural / film / meme references should be verified against the work; no forced category. |
| `lq6aIPjuTcw` | Magnetic Demon — cclhxn1 | Historical alias is present but the work format / project relationship is not established by current metadata. |
| `-0PSfYzfCto` | tensh1 | “Countdown 9” does not establish whether this is performance, sound art, animation or something else. |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU… | Title / description are corrupted or opaque; actual media is necessary. |
| `RRhBiiKcAIE` | How to Prepare Mushrooms | Kraina Grzybów / Polish cultural references need context; none of the existing lists is an obvious fit from metadata alone. |
| `w5zqAkpGa_c` | Found Tape | Cursed-cassette premise is clear, but inspect format and series relationships before placement. |
| `wPzSisEuKkY` | Depeche Mode — A Pain That I'm Used To (Cover) | A cover is not automatically an UTAU / vocal-synth or experimental-audio playlist member; no dedicated cover list exists. |
| `zmMRJ03uvOI` | CAKELINK! | Zero-duration metadata does not establish a usable public work. |
| `kzXCImPNeTk` | ASMR Nuggets | Zero-duration metadata and legacy boilerplate do not establish a usable public work. |

## Execution protocol and approval gate

The exact Batch 01 list above was approved, applied and verified. A playlist-centric read confirmed all 21 exact memberships; see the execution record below.

Every add operation costs 50 units of YouTube API quota; 21 additions would use 1,050 units. Before applying an approved batch:

1. Re-read the exact video and its current playlist memberships.
2. Confirm it is still public and the proposed playlist is still absent.
3. The creator approved the exact video-to-playlist map.
4. All 21 approved adds were submitted once and returned success responses; see the execution record below.
5. The playlist-centric read returned all 21 exact memberships. The initial video-centric view remained stale; no successful call was replayed.
6. Record exact results in this file and the milestone register.

Do not remove existing memberships in N10. Do not create new playlists merely to place more videos. A video may properly remain unplaced when no existing playlist is an accurate fit.

## Next milestone dependencies

- **N11:** manually verify the six native Shorts Related video assignments in YouTube Studio; description links are not the same feature.
- **N12:** inspect actual caption tracks / source SRT and VTT, preserving human-authored Japanese lyrics and creator translations.
- **N13:** resolve sparse descriptions, unclear companion / alternate-cut relationships and held content-dependent metadata by inspecting the work.
- **N14:** verify external destinations and copyright / restriction status.
- **N15:** apply and verify channel homepage navigation in Studio.
- **N16:** measure discovery and viewer pathways with accurate reporting windows and sample-size caveats.



## Execution record — creator-approved Batch 01

**Approval:** explicit creator approval received for the exact 21 additions across the 11 videos listed above.

**Pre-write validation:** all 11 target videos were re-read immediately before writing; all remained public and all 21 target playlist memberships were absent. No unrelated playlist was modified.

**Write actions:** 21/21 add actions returned successful responses from the connected YouTube integration (account `220317`). The calls were submitted once each.

| Video ID | Approved playlist additions | Write responses |
|---|---|---:|
| `_fpZ53gjZJ0` | Shorts / Micro Works | 1/1 success |
| `f6sq_xcMmpQ` | Shorts / Micro Works; Music / UTAU / Vocal Synth | 2/2 success |
| `a-ml9PY4dRg` | Shorts / Micro Works; geztålt | 2/2 success |
| `pqX2p3AFLTM` | Shorts / Micro Works | 1/1 success |
| `ypP4UKUWvpw` | Shorts / Micro Works | 1/1 success |
| `oEGjDnbaNYk` | Shorts / Micro Works | 1/1 success |
| `xpfjvoySHk8` | Shorts / Micro Works; geztålt | 2/2 success |
| `cigN6qriaNU` | Shorts / Micro Works; Video Art / Experimental Film; Music / UTAU / Vocal Synth | 3/3 success |
| `2hTLy8KKLQE` | Shorts / Micro Works; Video Art / Experimental Film; Music / UTAU / Vocal Synth | 3/3 success |
| `DoYyGbaN1tE` | Shorts / Micro Works; Sketches / Experiments; Video Art / Experimental Film; Music / UTAU / Vocal Synth | 4/4 success |
| `5Zc2ybLKIzE` | Shorts / Micro Works | 1/1 success |
| **Total** | **21 exact additions** | **21/21 success** |

**Read-back chronology:**
- The immediate video-centric query returned all 11 videos but showed their pre-write playlist memberships. That response was stale and did not prove that the writes failed.
- A separate playlist-centric read, filtered to the five destination playlists, returned 129 membership rows and included **all 21 exact approved video-to-playlist pairs**. Every requested pair was present; no target pair was missing.
- A later video-centric query continued to return the old membership view. The successful playlist-centric read is the independent verification used for this batch; the stale response was not treated as a reason to replay writes.

**Final result:** 21/21 write responses successful; 21/21 approved memberships confirmed by the playlist-centric read; all 11 videos remain public. No write calls were replayed.

The 21 successful add calls used 1,050 YouTube API quota units at 50 units per addition. No existing memberships were removed. No new playlists were created. No titles, descriptions, tags, categories, privacy settings, captions, thumbnails or artwork were changed.


## Batch 02 proposal checkpoint

The exact Batch 02 proposal is documented in [2026-12-18-n10-playlist-coverage-review-batch-02-proposal.md](2026-12-18-n10-playlist-coverage-review-batch-02-proposal.md). Current candidate membership read: 28/28 returned with no playlist membership. Proposed scope: 40 adds across 27 videos; one of the 28 candidates is deliberately deferred. Approval remains pending. Revalidate current public status and every target membership immediately before any future write.


## Priority change — 2026-12-18

The creator has redirected active work toward recent-upload SEO and metadata improvements in N17. N10 Batch 02 remains documented for possible later resumption but is not the current execution queue. Do not spend its potential 2,000 quota units unless the creator explicitly returns to playlist coverage.
