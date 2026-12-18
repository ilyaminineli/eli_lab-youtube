# eli_lab — 2026 Public Catalogue Content Audit

**Retrieved:** 2026-12-18  
**Source:** connected Windsor.ai YouTube connector (read-only)  
**Scope:** public uploads with published date on or after 2026-01-01  
**Rows returned:** 53  
**Unique video IDs:** 29  
**Why rows exceed videos:** the connector can return one row per playlist membership. The audit deduplicated by video ID for per-video findings.

**Changes after audit:** the three approved Shorts metadata records described below were updated on 2026-12-18 and read-back verified. Thumbnail / cover artwork is creator-owned and explicitly out of scope. See [Shorts metadata batch execution record](changes/2026-12-18-shorts-metadata-batch.md).

## Executive summary

The channel's 2026 catalogue has a reasonably developed metadata style for several long-form releases, but supporting Shorts and a few standalone uploads have less complete descriptions and inconsistent platform terminology.

The best next work is not a blanket rewrite. Prioritize clear factual corrections and missing content pathways, then review older / lower-priority uploads in batches.

## Priority findings

### P0 — factual metadata correction — resolved 2026-12-18

**`さよならもなく` Shorts**

- `J6QFkuIf070` — 376 views, 16 seconds.
- `5KgM4310Gp8` — 344 views, 16 seconds.
- Both descriptions identify Chis-A, but their tag lists include `Synthesizer V`, `SynthV` and `Vocaloid`.
- The full song uses `知声 (Chis-A) — VoiSona`; these platform terms are inaccurate for this release.
- Their descriptions have a generic opening and say to watch the full video, but do not include a direct full-video URL in the retrieved description.

**Applied:** removed the inaccurate platform labels, replaced tags with focused Chis-A / VoiSona terms, created distinct Japanese-first and English-first titles, and added direct links to `rVqvWdMbQkU` in both descriptions.

### P1 — missing description / weak content context

**Execution note:** On 2026-12-18, metadata was applied to `f6sq_xcMmpQ` and `sVuzaGUlmkY`. See [the next Shorts metadata batch](changes/2026-12-18-next-shorts-metadata-batch.md). The original source-work identity for `f6sq_xcMmpQ` remains only partially known; no companion link was added.

**`Is this the real love?` — `f6sq_xcMmpQ`**

- 1,380 views, 18 seconds.
- No description returned.
- Three tags: `Vocaloid`, `Kaai Yuki`, `Ppp sounds`.

**Recommendation:** identify the source work, vocalist / voicebank, creator and whether this is a teaser, excerpt or standalone short before drafting description and adding a route to the corresponding full work. Do not infer those details from the title alone.

**`Happy birthday, Miku!` — `sVuzaGUlmkY`**

- 133 views, 2:02.
- No description and no tags returned.
- Title currently includes three hashtags in the title field.

**Recommendation:** move hashtags out of the title; add a short description identifying the birthday work, the music / visuals and credits once verified. Use a few relevant tags, not a generic catalogue-wide set.

### P1 — Short-to-full-video pathway

**Execution note:** On 2026-12-18, both Yubikiri Shorts were updated with separate Japanese-first / English-first titles and direct links to the full version `8JsnPTdw2Gk`. See [the next Shorts metadata batch](changes/2026-12-18-next-shorts-metadata-batch.md).

**`くらやみのまちかどで feat. SPIDER` Short — `RsLUl5OTRu8`**

- 1,138 views, 10 seconds.
- Title includes `#art #歌ってみた #horror`.
- Description is only: “It’s finally here! Watch the new music video on the channel.”
- 31 tags returned.

**Applied:** removed title hashtags, rewrote the description in Japanese and English, linked directly to `yKywhBjlUKI`, and reduced the tag set to focused SPIDER / UTAU / CVVC / song terms.

**`しあわせがこわい` Short — `4VDlmj1DYJo`**

- 336 views, 29 seconds.
- Description is generic: “It’s finally here! Watch the new music video on the channel.”
- Tag set contains 31 phrases.

**Applied on 2026-12-18:** the Short now has a bilingual description, direct link to `K9z59T5WcG0`, correct 友人 (Eugene) / UTAU attribution and 23 focused tags. See [content upgrade batch 03](changes/2026-12-18-content-upgrade-batch-03.md).

**`指切りげんまん` Shorts**

- `CLRwBV_G_l8` — 1,475 views, 15 seconds.
- `035UFa0JQvI` — 1,266 views, 20 seconds.

**Recommendation:** inspect their descriptions and related-video settings; their public titles are consistent, but the Shorts should provide a direct path to the full version `8JsnPTdw2Gk` and a distinct excerpt / hook label if the clips are not identical.

### P2 — metadata normalization / review

**`銀河に紡ぐラブレター～` — `73vCFQFnsBs`**

- 1,067 views, 2:47.
- 48 tag phrases returned across Japanese, Russian and English.
- Description is a long in-character Kasane Teto monologue and includes a music-use credit.

**Recommendation:** preserve the multilingual search coverage where meaningful, but audit for duplicates, irrelevant associations and the YouTube total tag-character limit. Consider a concise factual opening before the in-character copy, with exact source-work and contributor links if available. Do not delete multilingual variants merely because the count is high.

**`しあわせがこわい` full release — `K9z59T5WcG0`**

- 456 views, 5:00.
- Description / tags appeared complete in the retrieved record.
- Current playlist placement returned as `Sketches / Experiments`.

**Recommendation:** review whether this should also appear in the main Original Songs / UTAU playlist, while preserving the experiment/archive grouping. This is a navigation decision; verify actual playlist memberships before making changes.

## Strong metadata examples to preserve

- `rVqvWdMbQkU` — さよならもなく: concise Japanese-first bilingual description, accurate Chis-A / VoiSona identity, credits and focused tags. This is the current standard for original song metadata.
- `yKywhBjlUKI` — くらやみのまちかどで: useful story / voicebank context, credits, UTAU / CVVC positioning and project lore. Reuse its verified factual details for the Short.
- `wpBQbRItMnc` — 山は覚えている: title has Japanese and English identities and a clear experimental MV descriptor; playlist grouping is present.

## Captions note

The connector's `video_has_captions` flag returned false for a number of short-form uploads and some full videos. This is a useful verification queue, not proof that every upload needs manually authored subtitles. Check Studio for existing / auto-generated caption tracks, original language, lyrics accuracy and translation availability before recommending any caption changes.

## Catalogue-level observations

1. Several Shorts are discoverable by views, but their descriptions do not reliably route viewers to the corresponding full work.
2. The channel has strong long-form context on some releases; companion Shorts should reuse exact credits and project terminology, not invent separate SEO labels.
3. Japanese and English coexist naturally in the channel's identity. Keep Japanese work titles primary when that is the original language, and use accurate English localization.
4. Voicebank / synthesis platform accuracy is more important than broad generic tags. Chis-A on VoiSona must not be labelled Synthesizer V or Vocaloid.
5. Do not assume a high number of tag phrases is automatically a problem. Check relevance, duplication and total character length.
6. The connector returns duplicated rows for videos in multiple playlists; all catalogue reports must deduplicate by video ID for video-level counts, while retaining the complete playlist membership list separately.
7. The audit did not include CTR, retention or traffic-source analytics for all 29 videos. View counts are a prioritization signal only, not evidence that a particular metadata choice caused performance.

## Recommended execution order

1. Review the post-update performance of the two Chis-A Shorts and SPIDER Short; verify Shorts related-video links in Studio if available.
2. Inspect the two Yubikiri Shorts and add a direct route to `8JsnPTdw2Gk` where appropriate.
3. Write metadata for `Is this the real love?` and `Happy birthday, Miku!` only after identifying the exact source work / credits.
4. Refine the `しあわせがこわい` Short and the Teto cooking video description / tags.
5. Review playlist memberships and captions for the selected group.
6. Continue the rest of the catalogue in descending priority based on clear factual issues, audience signal and search / navigation opportunity.

## Approval boundary

This report began as an observational audit. The three Shorts edits above were subsequently approved, applied and read-back verified. Remaining recommendations are not public edits until separately approved. **All thumbnails and cover artworks are supplied and managed by the channel owner; no cover generation, redesign, upload or replacement is part of this workflow.**

## Subsequent content upgrades — 2026-12-18

- [Content upgrade batch 03](changes/2026-12-18-content-upgrade-batch-03.md): `4VDlmj1DYJo` now links directly to the full `しあわせがこわい` release; `73vCFQFnsBs` now has a clearer Kasane Teto cooking-performance title, bilingual description, explicit music credit to えぬぃ and a reduced 21-tag set.
- [Shorts navigation review](2026-12-18-shorts-navigation-review.md): native Related video assignments cannot be read or written by the connected connector. Six exact Short → full-video assignments are documented for manual Studio verification. A 30-day traffic baseline is also recorded.
