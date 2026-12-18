# Next upgrades review — 2026-12-18

Channel: eli_lab / @elilab  
Branch: `main`  
Scope: playlists, caption availability, legacy metadata and channel navigation.  
Cover / thumbnail work remains creator-owned and out of scope.

**Current status authority:** See [the milestone register and continuation handoff](2026-12-18-milestone-register-and-handoff.md). This file is a chronological work log; where older sections still say an item is pending, use the milestone register and its latest read-back reconciliation for the current status. Do not repeat writes recorded as applied and verified.

## 1. Shorts playlist organization — applied and verified

The six Shorts were first matched to the thematic playlist memberships of their corresponding full videos. All 17 thematic placements succeeded. Each Short was also added to the existing `Shorts / Micro Works` playlist. Read-back verification confirmed every placement.

| Short                                            | Companion full video | Verified playlists                                                                                       |
| ------------------------------------------------ | -------------------- | -------------------------------------------------------------------------------------------------------- |
| `J6QFkuIf070` — さよならもなく (Japanese-first)  | `rVqvWdMbQkU`        | Shorts / Micro Works; CGI / 3D / Computer Art; Video Art / Experimental Film; Music / UTAU / Vocal Synth |
| `5KgM4310Gp8` — Without Farewell (English-first) | `rVqvWdMbQkU`        | Shorts / Micro Works; CGI / 3D / Computer Art; Video Art / Experimental Film; Music / UTAU / Vocal Synth |
| `CLRwBV_G_l8` — 指切りげんまん (Japanese-first)  | `8JsnPTdw2Gk`        | Shorts / Micro Works; Playground Rituals; Japanese Folklore; Music / UTAU / Vocal Synth                  |
| `035UFa0JQvI` — Yubikiri Genman (English-first)  | `8JsnPTdw2Gk`        | Shorts / Micro Works; Playground Rituals; Japanese Folklore; Music / UTAU / Vocal Synth                  |
| `RsLUl5OTRu8` — くらやみのまちかどで             | `yKywhBjlUKI`        | Shorts / Micro Works; Video Art / Experimental Film; Music / UTAU / Vocal Synth                          |
| `4VDlmj1DYJo` — しあわせがこわい                 | `K9z59T5WcG0`        | Shorts / Micro Works; Sketches / Experiments; Video Art / Experimental Film; Music / UTAU / Vocal Synth  |

The new memberships mirror the existing thematic grouping of each full work; they do not add each Short to unrelated playlists.

Native YouTube Shorts “Related video” assignments remain a separate Studio-only step. The connected integration cannot read or write that property. Recommended destinations remain recorded in [the Shorts navigation review](2026-12-18-shorts-navigation-review.md). Verify those six assignments manually in YouTube Studio → Content → Short → Related video. YouTube requires advanced feature access and a public or unlisted destination: https://support.google.com/youtube/answer/14075157

## 2. Captions — availability inventory complete; track inspection blocked

The connected YouTube data reports a caption-availability flag, but does not expose track language, caption text, timestamps, or the distinction between manually uploaded and automatically generated tracks.

| Work                          | Full video    | Full-video caption flag | Companion Short              | Short caption flag |
| ----------------------------- | ------------- | ----------------------: | ---------------------------- | -----------------: |
| Yubikiri Genman               | `8JsnPTdw2Gk` |               available | `CLRwBV_G_l8`, `035UFa0JQvI` |      not available |
| SPIDER — くらやみのまちかどで | `yKywhBjlUKI` |               available | `RsLUl5OTRu8`                |      not available |
| しあわせがこわい              | `K9z59T5WcG0` |               available | `4VDlmj1DYJo`                |      not available |

“Available” means only that the connector returned `video_has_captions=true`. It does not prove that a Japanese lyric track is published or accurate, nor that English subtitles exist.

**Required next check in YouTube Studio:** open Subtitles for each full video, record the published track languages and whether each is automatic or manual, download the source caption file, then compare Japanese lyrics line-by-line against the approved lyric source. Check the English translation separately for meaning, register and singable phrasing. Do not overwrite a published track until a corrected replacement has been reviewed.

For the six Shorts, determine whether the on-screen / sung lyric content warrants captions. Where useful, prepare timed Japanese and English caption files rather than assuming that the full video’s tracks carry over.

YouTube Studio supports adding a language and uploading a timed subtitle file or supplying transcript text for auto-sync; existing tracks can be edited and downloaded in Studio. Official guides:

- https://support.google.com/youtube/answer/2734796
- https://support.google.com/youtube/answer/2734705

The YouTube Data API exposes caption list, download, insert and update methods, but the current connected tool surface does not expose these operations or the actual tracks:

- https://developers.google.com/youtube/data/reference/rest/v3/captions
- https://developers.google.com/youtube/data/guides/implementation/captions

## 3. Older catalogue — read-only audit plus two applied repairs

Read-only scan covered **91 unique public videos published before 2026**.

Initial rule-based flags (overlapping categories):

- 8 videos have no description.
- 19 descriptions contain one of the legacy social / service destinations checked by the audit. These destinations need individual verification; do not blindly replace every occurrence.
- 27 videos mention the historical ELIAS ADAMS alias in their description or tags. Many mentions are period-correct artist credits and should be preserved where historically accurate.
- No remaining literal placeholder link was found after the Minin-Serval repair.

The eight missing descriptions, ranked by current view count at audit time:

| Video ID      | Title                                         | Views |
| ------------- | --------------------------------------------- | ----: |
| `a-ml9PY4dRg` | Never meme #meme #mushorts                    |   833 |
| `SzK9wA1_RqU` | 4 июля 2022 г.                                |   362 |
| `xpfjvoySHk8` | sergaj #meme #mushorts                        |   233 |
| `6I0punPLvZE` | Убить Нози                                    |   188 |
| `oNOWJwHAuuo` | elias adams - coryx tetraque                  |   165 |
| `5Zc2ybLKIzE` | Bored of #contemporaryart                     |    74 |
| `JchqmZXJ6vQ` | Баронъ — Experimental Film / Digital Folklore |    48 |
| `wPzSisEuKkY` | Depeche Mode cover                            |    19 |

The view counts are a prioritization snapshot, not a performance evaluation. Before drafting descriptions for these videos, inspect the actual content and preserve the original collaborators, source works and context.

### Applied repair A — Geztålt / Minin-Serval

Video: https://www.youtube.com/watch?v=ivePQpesR0w

- Replaced the placeholder `[Link]` / `[Link to your channel / music playlist]` section with working links to the existing Geztålt and Video Art playlists.
- Rewrote the introductory copy to identify the work as an early audiovisual experiment with video synthesizers and generative moving images.
- Preserved the supplied Russian lyrics and the creator credit for music, visuals and sound design.
- Replaced noisy tags with a focused list. Tag read-back was separately verified after the first metadata update had not changed the tags.

### Applied repair B — Agonal Machines short recap

Video: https://www.youtube.com/watch?v=YavJ8I_g74I

- Preserved the documented date, venue, timestamps, performer / work labels, camera, visuals and sound credit.
- Removed the obsolete `vk.com/eliasadams` footer.
- Added a link to the longer documentation of the same evening: https://www.youtube.com/watch?v=HSd6hCtQogI
- Added a link to the existing Performance / Installation playlist.
- Added the Short recap to Performance / Installation. Membership and metadata were read back successfully.

## 4. Channel navigation — proposed structure, not yet applied to the channel homepage

The existing playlist inventory already contains the main editorial categories: Music / UTAU / Vocal Synth; Video Art / Experimental Film; CGI / 3D / Computer Art; Sound Art / Experimental Audio; Performance / Installation; Selected Works; Japan / Field Recordings / Rituals; Playground Rituals; Japanese Folklore; Geztålt; ELIAS ADAMS Archive; Shorts / Micro Works; Sketches / Experiments.

Recommended homepage sequence:

1. **Featured / start here** — one current representative work that communicates eli_lab's audiovisual practice.
2. **Original music and vocal synthesis** — Music / UTAU / Vocal Synth; make the Yubikiri, SPIDER, Eugene and Chis-A works easy to enter.
3. **Shorts / Micro Works** — now includes the six Shorts in this batch; descriptions and native Related video links should lead onward to their full works.
4. **Experimental films and video art** — Video Art / Experimental Film.
5. **CGI, 3D and computer art** — CGI / 3D / Computer Art.
6. **Sound art and experimental audio** — Sound Art / Experimental Audio.
7. **Performance and installation** — Performance / Installation.
8. **Voicebank and UTAU projects** — currently discoverable through Music / UTAU / Vocal Synth; consider a dedicated voicebank-project playlist only if the catalogue has enough distinct demos, configuration material and downloadable / project links to justify a separate destination.
9. **Selected works / project archives** — Selected Works, Geztålt and ELIAS ADAMS Archive as deeper archive routes rather than the first things shown to new visitors.

This is a proposed editorial order, not a statement that the channel homepage has been changed. No channel-section read/write method is available in the connected integration, so homepage placement must be applied in YouTube Studio.

## 5. October 2026 vocal-synth Shorts — N01 applied and verified

On 2026-12-18, the creator approved and the channel applied title and description updates to:

- `2hTLy8KKLQE` — 落ちる feat. 茜音イーライ・暁. Direct destination: `T50f0zznDXk`.
- `cigN6qriaNU` — まだ笑える feat. 友人RE. Direct destination: `Zu42BeA9NsE`.

Both writes succeeded and were read back from YouTube. Only title and description were changed. Tags, category, visibility, publication dates, playlists, captions and thumbnails were preserved. The creator confirmed that the Shorts are promotional excerpts from the full releases, that `#歌詞動画` is appropriate to まだ笑える, and that the Official Video wording was inherited from the parent titles.

The exact before/after record is in [October vocal-synth Shorts metadata batch 04](changes/2026-12-18-october-vocal-synth-shorts-batch.md).

## 6. N02 — legacy empty-description videos: creator context received; drafts prepared

The live YouTube catalogue was rechecked on 2026-12-18. Eight videos had empty descriptions; seven remain public and the creator-approved corridor video (SzK9wA1_RqU) has since been changed to unlisted and read back. The creator supplied initial context for all eight entries on 2026-12-18, and first-pass factual description drafts are now recorded in the [N02 creator context worksheet](2026-12-18-empty-description-context-worksheet.md).

The drafts preserve unresolved credits, dates, source relationships and rights status instead of filling them by inference. The corridor upload is flagged for a visibility decision; the Depeche Mode cover is flagged for Studio restriction review; and the Sergaj version relationship remains unresolved. The only N02 platform change so far is the creator-approved visibility change of SzK9wA1_RqU from public to unlisted; it was subsequently read back. The creator subsequently approved all seven title changes and authorized descriptions / tags for all eight records. All eight update calls returned success, and a later filtered read returned the submitted values for all eight. N02 is now read-back verified. Exact values: [N02 legacy metadata batch](changes/2026-12-18-n02-legacy-metadata-batch.md).

## Next sequence

1. N02 — metadata is read-back verified. Remaining independent checks: determine whether the two Sergaj uploads are alternate cuts / companion versions; inspect the Depeche Mode copyright / restriction notice in Studio.
2. N03 — caption availability inventory is complete, but actual track languages, provenance, text and sync cannot be inspected through the current connector. Use Studio exports or creator-supplied SRT / VTT.
3. N04 — the approved two-line cleanup is complete: 14 public descriptions updated and read-back verified. The full catalogue scan found 49 records (22 public, 5 unlisted, 22 private); only the 14 public descriptions containing both confirmed targets were edited.
4. Apply the proposed homepage section order in YouTube Studio and manually verify the six native Shorts Related video assignments.

No thumbnail or cover work is part of these upgrades.


## 7. N03 — caption availability inventory prepared

A catalogue read returned 202 unique videos: 36 report captions available and 166 do not. The connector does not expose track languages, content, timing or manual / automatic provenance. The full list and safe Studio workflow are recorded in [caption availability inventory](2026-12-18-caption-availability-inventory.md). No caption track was changed.

## 8. N04 — legacy destination link audit prepared

A full-catalogue scan identified 49 records with legacy/social destination patterns: 22 public, 5 unlisted and 22 private. The 14 public descriptions containing both confirmed obsolete URLs have been edited and read-back verified. Other VK, Facebook and Galactikka routes remain unverified and untouched. See [legacy destination link audit](2026-12-18-legacy-link-audit.md).


## 9. N02 — legacy metadata requests submitted

The creator approved the seven proposed title changes and authorized descriptions / tags for all eight N02 videos. All eight YouTube metadata update calls returned success. The subsequent catalogue read remained stale and returned old values; the current plan cannot force-refresh the connector cache. Exact submitted values and verification caveat are in [N02 legacy metadata batch](changes/2026-12-18-n02-legacy-metadata-batch.md). No fresh read-back is claimed yet.


## 10. English metadata localization — public catalogue pass

The creator requested English translations wherever Russian descriptive prose appeared in video titles or descriptions. A scan identified 45 public videos with Cyrillic in those fields. Their public-facing Russian prose was translated into English, including work statements, performance credits, artist descriptions, archive boilerplate and lyric text. Where a Russian title is part of the work's identity, the English translation was paired with the original name rather than erasing it. Artist names, group names, canonical release identifiers, and Russian slang terms retained as glossary terms were preserved. The unlisted corridor title was translated to `4 July 2022` while retaining its date-archive meaning.

The catalogue read-back returned all 45 targeted public records. Remaining Cyrillic instances are original work names, collaborator / artist names, the stylized release code `R11Я`, and Russian source terms explicitly paired with English meanings—not untranslated descriptive paragraphs.

Exact record: [English localization batch](changes/2026-12-18-english-localization-batch.md).

## 11. N05 — five Shorts improved and playlisted

Five public Shorts with placeholder descriptions or weak metadata were upgraded:
- `oo4p0jtRk9c` — Get Hit Below, Synthesizer V, 8 seconds → `i-LO9ksv9MQ`
- `ciWH5ykUfW8` — Get Hit Below, Synthesizer V, 10 seconds → `i-LO9ksv9MQ`
- `j9xO-KKy3uU` — Get Hit Below, VoiceChanger, 8 seconds → `rXnb3Y-orC8`
- `KpAnmELow2I` — Kagome Kagome, Iirai, 20 seconds → `Z5YlhWNQC58`
- `lVFrJuRRFgQ` — Japanese-first Kagome Kagome, Iirai, 20 seconds → `Z5YlhWNQC58`

Titles distinguish versions and duration; descriptions now identify the excerpt, the correct full-video destination, and known credits. The unrelated VTuber keyword set was removed from the SynthV Short. All five metadata updates were read-back verified. All five are in `Shorts / Micro Works`; each also mirrors only the relevant thematic playlists of its corresponding full video. Playlist read-back confirms the expected memberships.

Exact record: [N05 Shorts enrichment batch](changes/2026-12-18-n05-shorts-enrichment-batch.md).

## 12. N06 — full-version tag cleanup

The full VoiceChanger version of `Get Hit Below` (`rXnb3Y-orC8`, 1,165 lifetime views at the current catalogue snapshot) contained a large unrelated tag block for VTuber channels and other vocal-synth works. A focused replacement tag set was submitted, limited to the actual track, performer, VoiceChanger method, project, creator and audiovisual technique. Title, description, lyrics, credits, category, visibility, playlists and thumbnail were not changed.

The write action was accepted. A later filtered read returned the final 21-tag set, with unrelated VTuber references removed. **N06 is read-back verified.** See [N06 tag cleanup](changes/2026-12-18-n06-get-hit-below-tags.md).

## Next substantive video pass

Prioritize videos where a concrete metadata issue is visible in the source:
1. Inspect duplicate / alternate Get Hit Below uploads and distinguish original, SynthV, VoiceChanger and teaser variants without collapsing distinct edits.
2. Review remaining high-view Shorts with placeholder descriptions or irrelevant keyword sets.
3. Audit playlist pathways and native Shorts Related video settings in Studio.
4. Keep thumbnails and cover artworks creator-owned; no generated or modified covers in this work.


## 13. N07 — real TETSTER description polish

Video: `_fpZ53gjZJ0` — `ｒｅａｌ　ＴＥＴＳＴＥＲ` (25 seconds; 1,816 lifetime views at the catalogue snapshot).

The original description was a raw credit list. It is now a short English description while preserving the stylized title and the original credits:
- Starring: Ilya Minin (Eli) as Kasane Teto (重音テト)
- Camera: artbasil
- Music: “銀河に紡ぐラブレター～” by えぬぃ

The metadata write was accepted and read back. Only the description changed; title, tags, category, visibility, playlist, captions and thumbnail were preserved.

Exact record: [N07 real TETSTER description polish](changes/2026-12-18-n07-real-tetster-description.md).


## 14. Full-channel editorial and metadata audit — 2026-12-18

The creator supplied an editorial rubric for removing generic / inflated / repetitive wording while preserving authorial voice, intentional fiction, factual limits and project terminology. The audit was applied to all 202 indexed YouTube records, not only higher-view public uploads: 119 public, 44 unlisted and 39 private. It also reviewed 321 playlist-membership rows.

A limited batch of 14 public records was corrected and read back:
- two Shorts now distinguish themselves from their same-titled full videos;
- the `二十歳` Short now links to its confirmed full work;
- two generic Short launch descriptions were replaced with literal descriptions;
- Dymohod, Industrial Sanitation, Story of One Temptation and W descriptions were tightened;
- Dymohod, Micen / Breakfast, DVAR and Khlopko's Uprising tag lists were narrowed to the documented subject;
- repeated text in the Agonal Machines Short and a generic subscribe banner in Lupen were removed.

**Final catalogue facts:** no public video has an empty description; 12 public descriptions are under 100 characters; 55 public videos are not in a playlist; 47 public records have 25+ tags; 11 short uploads have no explicit full-video URL; 31 descriptions match at least one phrase-level warning pattern. These are review queues, not automatic defects. No public exact-title collision remains; two exact duplicate-title groups remain in unlisted / private archive material (Happy New Year versions and 4 July 2022 clips).

The 17 remaining public records with Cyrillic contain canonical work / artist / track names, release codes or Russian source terms paired with English. No untranslated Russian narrative paragraph was identified. The phrase matches are heuristic signals only; intentional lyric, lore, first-person and poetic text was preserved.

Full scope, flagged record lists, before / after examples, preserved language, unresolved companion relationships and verification are in [the full-channel editorial audit](2026-12-18-full-catalogue-editorial-audit.md).

### Next sequence

1. Review the 47 public tag-heavy records individually, prioritizing clearly unrelated keyword blocks.
2. Check the 55 public videos without playlist placements, starting with higher-view works, and only place them where an existing category clearly fits.
3. Inspect the 11 short uploads without full-video URLs; add links only where the matching full work is confirmed.
4. Resolve the Sergaj pair and inspect the media behind remaining sparse descriptions.
5. Inspect actual caption tracks and the Depeche Mode restriction in Studio.


## N17 no-screenshot work — playlist / Shorts link refresh, 18 December 2026

- Live public playlist inventory is now 44 / 119 unassigned, down from the prior 55; 11 historical queue entries now have confirmed placements. Current list and approval-gated recommendations: [public playlist coverage review](changes/2026-12-18-public-playlist-coverage-review.md).
- Shorts companion-link recheck found two high-confidence missing links: `_fpZ53gjZJ0` → `73vCFQFnsBs`; `oEGjDnbaNYk` → `dMIQJYp796A`. Sergaj and Serval candidate pairs remain held. See [companion-link recheck](audits/changes/2026-12-18-shorts-companion-link-recheck.md). No description write made.
- The creator will manage subtitle tracks and covers personally. Do not ask for Studio Subtitles screenshots or perform caption / thumbnail changes in this workstream.
