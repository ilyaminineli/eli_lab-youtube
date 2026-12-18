# N18.2 — non-Vocal-Synth catalogue family audit (first pass)

**Date:** 2026-12-18  
**Channel account reference:** `220317`  
**Branch:** `main`  
**Status:** initial inventory and 32-video channel-name cleanup completed and verified. A follow-up read-only family review is now recorded in [the N18.2 catalogue-family follow-up log](changes/2026-12-18-n18-2-catalogue-family-follow-up-review.md). The Showreel 2024 20-tag replacement has since been approved, applied and read-back verified; see [Showreel execution log](changes/2026-12-18-n18-2-showreel-2024-tags-execution.md). Other media/source cases remain held.

## 1. Scope and inventory

A fresh YouTube connector read returned 202 classified records. After deduplication by video ID and filtering to public, the catalogue contains **119 unique public videos**.

The initial family scan used current title, description and tag text to locate candidate records. These categories overlap and are not mutually exclusive; the counts below indicate a first-pass candidate search, not definitive taxonomy totals.

| Search family | Candidate count |
|---|---:|
| Experimental film | 22 |
| CGI / computer graphics | 19 |
| Sound art / sound design | 18 |
| Audiovisual performance | 11 |
| Animation / video art | 58 |
| Archive / historical context | 48 |

The review preserves cross-disciplinary works. A single record can legitimately be experimental film, video art, performance documentation and sound art at once.

## 2. Global identity-tag correction

The creator confirmed that the space-separated / concatenated channel-name phrase `ELI LAB` is erroneous. The scan found 32 public videos with an exact tag variant:
- `ELI LAB` (21 videos)
- `Eli Lab` (8 videos)
- `Eli LAB` (2 videos)
- `EliLab` (1 video)

All 32 full tag lists were replaced with the previous list minus only that erroneous variant. The valid `eli_lab` handle was not targeted. No other tags were removed or added.

**Verification:** fresh non-aggregated read of all 32 target IDs with `data_fetched_at = 2026-12-18T16:11:18` returned 32/32 records, all still Public, with zero remaining space / concatenated variants. Exact record list and final tag counts are recorded in [N18.2 channel-name variant cleanup](changes/2026-12-18-n18-channel-name-variant-cleanup.md).

## 3. First-pass sample review

| Video | Family / evidence | First-pass disposition |
|---|---|---|
| `_KpvIF-fgs8` — Bogorodskoye (2022) | Description includes collaborators, local-history source, 2022 creation date, comedy / performance / historical reconstruction, credits and cast. Existing 24 tags already cover locality, language, film, history, performance and video art. | No change recommended from metadata-only pass. Strong provenance and factual coverage already present. |
| `sFDSXxvOOHw` — REBIRTH | Experimental CGI film; description outlines conceptual structure and credits Art & Motion. Existing tags include software names and broad aesthetic descriptors. | Hold software / tool tags for creator verification. Do not infer tools from the CGI label alone. Removed one mistaken channel-name tag in the global cleanup; other tags preserved. |
| `uYuEx85d8s0` — Vova Lilo mockumentary | Russian-language description clearly establishes mockumentary, St Petersburg underground, modern myth, absurdism and PARAZIT ART GROUP. Existing 26 tags align closely. | No change recommended. Preserve Russian cultural wording and project identity. |
| `5YdNlRgHuuk` — W | Description calls it an early-study video collage and identifies archive materials from web.archive.org. Existing 23 tags include broad emotional / narrative descriptors. | Candidate for a source-aware archival / collage tag review after direct media inspection. No speculative edits yet. |
| `kUCLW8sF78U` — Showreel 2024 | Description identifies CG / animation, contemporary art, exhibitions, performances, teaching, collaboration and a personal portfolio. The former 8-tag set included `controversial content`, unsupported by the supplied description. | **Applied and verified.** Replaced the complete set with the approved 20-tag showreel / CGI / contemporary-art / portfolio list. See [execution log](changes/2026-12-18-n18-2-showreel-2024-tags-execution.md). |
| `YavJ8I_g74I` — Agonal Machines Afterparty | Description identifies event, venue, date, participating acts, camera / visuals / sound credits and an archive playlist. 21 original tags were already fairly specific. | The only change in this record was global removal of the erroneous `ELI LAB` tag. Current 20-tag set is retained. |
| `wvOA4AV6ytU` — linearna zaležnosť | Description has credits, model attribution, sonic sections, timestamps and related-work links; 19 tags include title variants, sound art and electroacoustic terms. | No edit recommended from metadata-only read. Preserve diacritics and title transliteration variants. |
| `InpJyuAuIyM` — Taming the Serpent | Description identifies authors, camera, place, date, performance theme and detailed chapter times. 23 existing tags are specific to performance / Winzavod / contemporary art. | The only change was global removal of the erroneous `Eli Lab` tag. Current 22 tags retained. |
| `B610CDVHkJY` — Trurly Fierndship | Short video description contains a detailed artistic statement; the current 9 tags include cats / Floppa / caracal and `mushorts`. | Hold `mushorts` for verification; do not assume it's a typo or remove it without checking the source / video. |
| `pqX2p3AFLTM` — Fighting Postmodernism (Official Basil Anniversary Video) | 10-second anniversary video with description limited to a one-sentence premise. Its tag list matches much of the previous generic upload-default set. | Hold. Need actual medium / context before replacing the inherited generic tags with specific terms. |
| `4Z-8Cek0qP4` — Evocation Turtur | Long ritual-performance description includes location, date, performers, sources of inspiration, stages and timestamps; 26 existing tags cover ritual, ambient, mythology and video art. | No immediate edit recommended. Preserve its authored esoteric / performance framing. |
| `MK1-yavSP3k` — Triple Baka conceptual 3D art film | Description explicitly names the source song and the characters Teto, Miku and Neru; credits Blender 4.4.3 and the creator's pipeline. The current 8-tag list is sparse. | Candidate for a separate source / character / 3D film review. Do not apply the previous Teto-only correction here; the description names Miku and Neru in this distinct work. |

## 4. Showreel 2024 — approved replacement and execution

**Video:** [Showreel 2024 - Ilya Minin (Eli)](https://www.youtube.com/watch?v=kUCLW8sF78U)  
**ID:** `kUCLW8sF78U`

### Previous complete tags (8)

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

### Approved complete replacement — applied and read-back verified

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

Rationale:
- Remove `controversial content`, which is unsupported by the title and description.
- Preserve the existing topic, creator and Russian contemporary-art terms.
- Add only media / practice / portfolio terms directly supported by the description.
- `eli_lab` is the valid channel handle; do not substitute the erroneous space-separated channel name.

**Creator approval and execution:** The creator approved this exact complete replacement. It was applied on 2026-12-18 with a tags-only update and independently read back as 20 unique tags with exact set equality. The first post-write read returned a stale cached list; no retry was issued. Details and fetch timestamps: [Showreel execution log](changes/2026-12-18-n18-2-showreel-2024-tags-execution.md). The video's title, description, Public visibility, thumbnail, playlists and category were not changed. Its current category remains `Music`, a separate review item outside the approved tags-only scope. The exact replacement requires creator approval before it is applied.

## 5. Guardrails

- This pass is not an invitation to maximize tag count. Keep accurate existing tags, and change only demonstrably misleading or missing high-specificity terms.
- Do not add software names to CGI work without evidence that the tools were actually used.
- Do not infer whether a person / character / collaborator appears in the visuals from adjacent music or meme source material alone.
- Preserve titles, original-language naming, diacritics, creator credits, collaborator names, archival sources, date / location and historically accurate project context.
- Existing legacy tags are not proof of current identity or brand positioning. The exact phrase variants removed in Section 2 were explicitly rejected by the creator.
- All new video-level replacements require a complete proposed tag list and specific creator approval. Public writes must be read back using a fresh non-aggregated record.

## 7. Connected YouTube plugin inventory and continuation routing

The creator asked that the next chat use all currently connected YouTube-capable plugins except vidIQ. Current inventory checked on 2026-12-18:

| Integration | State | Verified connection | Best use in this project |
|---|---|---|---|
| **Windsor.ai YouTube** | Installed and connected | YouTube connector account `220317` | Primary live catalogue and video metadata read / write. Supports video details (title / description / tags / privacy as exposed by action schema), thumbnails, uploads, playlists and comment actions. |
| **Metricool** | Installed and connected | Brand `9017699`; YouTube channel `UCHGQDGcefrKtPa1kgjX20xw`; timezone `Europe/Moscow` | Independent YouTube analytics, scheduled-content review, publishing-time research and supported post scheduling / review workflows. |
| **Supermetrics Marketing Agent** | Available in plugin directory; not installed | No connected account verified | YouTube analytics source only if the creator chooses to install / connect it. Do not assume access. |
| **vidIQ** | Installed, but explicitly excluded by creator | Do not use | Never call its tools, scores, recommendations or keyword estimates. |
| **TubeBuddy** | No separate plugin surfaced in the directory searches | No connection verified | Do not invent or assume a TubeBuddy integration. |

Ahrefs / OpenSEO are not part of the connected YouTube operations stack and are not installed. The creator's free-first preference remains in force; do not introduce paid SEO tools or services unless explicitly requested.

### Windsor.ai YouTube actions present

`get_connectors`, `get_fields`, `get_data`, `show_data_report`, `get_options`, plus write actions:
`update_video_details`, `update_video_thumbnail`, `upload_video`, `add_video_to_playlist`, `remove_video_from_playlist`, `reply_to_comment`, `moderate_comment`, `delete_comment`.

The connector does not expose Channel Keywords or Upload defaults read / write.

### Metricool YouTube capabilities present

`getBrandSettings`, `getAnalyticsAvailableMetrics`, `getAnalyticsDataByMetrics`, `getScheduledPosts`, `getBestTimeToPostByNetwork`, `createScheduledPost`, `createScheduledPostForReview`, `updateScheduledPost`, `sendScheduledPostForReview`, `getBrandTags`, `createBrandTags`, `getConnectionsUrl`.

Metricool's YouTube metric catalog currently includes channel evolution, subscribers, video views, revenue, published video count, published-video and all-video views / watch minutes / average view duration / likes / comments / shares, traffic source, country and demographic metrics, and competitor / competitor-video metrics. Discover live metric IDs first; avoid deprecated fields.

**Prompt for the next chat:** [N18.2 YouTube continuation prompt — all connected plugins except vidIQ](../prompts/2026-12-18-n18-2-youtube-continuation-no-vidiq.md).

## 6. Next steps

1. Showreel 2024 tag replacement is complete and read-back verified. Review its separate `Music` category only as a distinct proposal requiring separate approval.
2. Inspect `W` and `Triple Baka` directly before proposing archive / source / character tags.
3. Verify the `mushorts` term on Trurly Fierndship before changing it.
4. Review additional performance, sound-art and CGI records in batches, preserving existing credits and technical provenance.


## 7. Follow-up review — 18 December 2026

A second read-only sweep of the 119 unique public videos was completed across experimental film, CGI / computer graphics, sound art / sound design, audiovisual performance, animation / video art and archive / historical context. The original candidate counts in Section 1 remain the baseline; the narrower follow-up text screen is not directly comparable and does not supersede them.

No further public tag replacement is recommended from the text-only records alone. Several candidates already have precise, work-specific metadata: Industrial Sanitation, RAVD Tower, Bored of Contemporary Art, Baron, Minin-Serval, linearna zaležnosť, Taming the Serpent, Bogorodskoye and Vova Lilo. Other candidates remain held where media inspection is necessary, including W, Trurly Fierndship, Triple Baka, DVAR – Ko Ki Ki and Fighting Postmodernism (Official Basil Anniversary Video). REBIRTH / Minin-Serval software tags also need production-record verification rather than inference.

**Read-only follow-up details:** [N18.2 catalogue-family follow-up review](changes/2026-12-18-n18-2-catalogue-family-follow-up-review.md). It records the dated cached Windsor.ai inventory, secondary screen counts and limitations, all additional record-level dispositions, the Metricool independent check, and public-source cross-check for the Triple Baka source song. Windsor.ai could not provide an on-demand refresh on the connected trial; its cached timestamp must not be used as an immediate pre-write read. Frame-level media review was not possible in this session.

The Showreel 2024 20-tag complete replacement was approved, applied and read-back verified after this follow-up; see [execution log](changes/2026-12-18-n18-2-showreel-2024-tags-execution.md). Its live record still reports category `Music`; that is a separate category-review question and was not changed. The follow-up review itself made no writes. N17.1's manual YouTube Studio Trends validation remains pending.


## 8. Media-access continuation — 18 December 2026

A fresh non-aggregated per-video read at `2026-12-18T17:56:21` supersedes the earlier cached metadata snapshot for current-state checks. The refreshed W record contains **22 tags** (the prior follow-up described 23); Trurly Fierndship has 9 and Triple Baka has 7. All three remain public and report no captions. The descriptions now directly establish W's `web.archive.org` material provenance and Triple Baka's use of Blender 4.4.3, but no frame-level review was possible: the source watch pages could not be opened through the available session, and Windsor.ai exposes metadata / thumbnail URLs rather than playable source media. Do not describe any of these works as visually inspected.

**The three media gates remain open.** W's archival source and Triple Baka's software are description-supported leads, not approval to update tags. Trurly's `mushorts` and `karacal` remain unresolved. Preserve the title spelling and the separation between Triple Baka's song-source cast and the characters actually depicted. Exact current tag sets, video lengths, publication dates, category, privacy and the per-video fetch timestamp are recorded in the [media-access and N17.1 Studio Trends checkpoint](changes/2026-12-18-n18-2-media-access-and-n17-1-studio-trends-check.md).

The same checkpoint records why **N17.1 remains open**: neither Windsor.ai's available fields nor Metricool exposes the logged-in YouTube Studio → Analytics → Trends cards. The first-party validation requires creator-supplied Studio screenshots or transcribed card values. No YouTube writes were made.


## 9. Creator-supplied media review — 18 December 2026

The creator supplied 12 stills (3 W / 2 Trurly Fierndship / 7 Triple Baka) with direct clarification. A fresh non-aggregated metadata read at `2026-12-18T18:35:00` confirmed the three exact live tag sets and public records; cache age was empty. Visual evidence resolved the three media questions sufficiently to prepare exact tag proposals. At the time of this review, no YouTube write had yet been made; the creator subsequently approved all three proposals and their execution is recorded in Section 10.

- **W `5YdNlRgHuuk`:** creator confirms the archival source materials are assembled into an associative montage. Propose adding only `archival footage` and `Internet Archive`, preserving the existing 22 tags. This yields 24 tags.
- **Trurly Fierndship `B610CDVHkJY`:** supplied frames show the stylised 3D cat; creator identifies it as a caracal. The proposal removes `mushorts` as the misspelled term identified by the creator and preserves `karacal` verbatim as the model identifier. This yields 8 tags. The description's separate `#frienship` typo is not part of the tags proposal; preserve title spelling.
- **Triple Baka `MK1-yavSP3k`:** supplied stills show the Teto / Miku / Neru source imagery projected within the artist's distinct 3D narrative. The creator confirms the soundtrack is an ambient cover of Lamaze-P's track. Propose adding the three characters in Latin and Japanese, `ambient cover`, `ambient music`, `Blender 4.4.3` (already explicitly credited in the description), and the source title `Triple Baka`, while preserving the existing seven tags. This yields 17 tags. The blue-haired in-story character is not Miku; no private contextual identity is proposed as a public tag.

All three complete replacement lists are recorded in [creator-supplied media review](changes/2026-12-18-n18-2-creator-supplied-media-review.md). The Telegram post links supplied for Triple Baka were inaccessible in the available web session, so the additional audio / personal context is attributed to the creator's direct explanation in this conversation. External source references support the source song's canonical trio and Lamaze-P credit. The creator subsequently approved all three lists; each was preceded by a fresh immediate per-video read and successfully applied, as documented in Section 10.

N18.2's status for these cases is now **visual review complete / creator-approved tag replacements applied and verified**, not “awaiting media”. N17.1 remains independently open for first-party YouTube Studio → Analytics → Trends cards.


## 10. Creator-approved media tags — execution complete

All three complete replacement sets were approved and written as tags-only changes. The action responses returned success; first post-write reads were stale and were not retried. Alternate non-aggregated per-video queries returned the exact approved sets with later fetch timestamps and empty cache-age results:

- W `5YdNlRgHuuk`: 24 / 24 unique tags, exact set match.
- Trurly Fierndship `B610CDVHkJY`: 8 / 8 unique tags, exact set match; `mushorts` is absent and `karacal` preserved.
- Triple Baka `MK1-yavSP3k`: 17 / 17 unique tags, exact set match.

See the [media tag replacements execution log](audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md) for full before / after sets, pre-write fetch timestamps, stale-read handling, independent verification and quota accounting. Only tags changed. Titles, descriptions, categories, visibility, playlists and thumbnails remained untouched. **N18.2's three media-dependent tag cases are now complete at the metadata level.** N17.1's Studio Trends validation remains open.
