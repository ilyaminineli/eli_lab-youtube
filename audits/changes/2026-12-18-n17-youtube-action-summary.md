# N17.1 — YouTube action summary after Studio and live-metadata review

**Date:** 2026-12-18  
**Branch:** `main`  
**Scope:** exact next YouTube-side actions for the three N17.1 targets, using current Windsor.ai metadata, playlist membership, creator-supplied Studio Analytics exports and Trends landing-page screenshots.  
**Status:** editorial recommendations prepared; **no YouTube write made**.

## 1. Decision summary

**Do not change titles, descriptions, tags or categories on any of the three N17 targets based on current evidence.**

The existing complete tag lists remain appropriate:
- Ain't No Sunshine / Kasane Teto — 19 tags.
- The Mountain Remembers — 33 tags.
- ZABIVER CITY — 26 tags.

The creator is not targeting the Russian-speaking Vocaloid community. Use English and Japanese as the discovery comparison lanes. Preserve Russian source vocabulary in ZABIVER's metadata where it accurately explains the film, but do not use Russian-language community recommendations as the audience benchmark.

The next actionable YouTube maintenance candidates are:
1. One possible additional playlist placement for the Teto cover in `Video Art / Experimental Film`.
2. A manual Studio → Subtitles check for the Teto cover because the connected caption flag currently reports false.
3. Confirm the actual published caption languages and provenance for The Mountain Remembers and ZABIVER CITY, where the connector reports captions but cannot identify tracks / languages / manual vs automatic provenance.

These are proposals / verification tasks only. No write is authorized by this summary. N10 Batch 02 remains parked.

## 2. Current live YouTube state

A fresh metadata pull at `2026-12-18T19:23:11` and playlist-membership read at `2026-12-18T19:23:32` returned:

| Work | Current title | Tags | Category | Captions flag | Current playlists |
|---|---|---:|---|---|---|
| Ain't No Sunshine / Kasane Teto `LhG2-rGY2eY` | `Ain't No Sunshine (Bill Withers Cover) — Kasane Teto / Experimental MV | Ilya Minin (Eli)` | 19 | Music | false | Music / UTAU / Vocal Synth |
| The Mountain Remembers `wpBQbRItMnc` | `山は覚えている｜The Mountain Remembers — Experimental MV | Ilya Minin (Eli)` | 33 | Music | true | Playground Rituals; Japanese Folklore; Japan / Field Recordings / Rituals; Video Art / Experimental Film; Music / UTAU / Vocal Synth |
| ZABIVER CITY `jAOHy_f2_mw` | `ZABIVER CITY — EP. 1: IN SEARCH OF THE PATCH. 2018` | 26 | Film & Animation | true | ELIAS ADAMS Archive |

All three remain public. The category choices are coherent with the works and are not proposed for change.

## 3. Per-video YouTube recommendations

### A. Ain't No Sunshine / Kasane Teto — `LhG2-rGY2eY`

**Keep unchanged:**
- Title: includes the exact original song, Bill Withers, Kasane Teto, Experimental MV and creator name.
- Description: identifies original song, Vocal, Arrangement, Visuals & Video Art, timestamps and related works.
- All 19 current tags: includes `Kasane Teto`, `重音テト`, `Kasane Teto cover`, the exact song / artist terms and the experimental audiovisual framing.
- Category: `Music`.

**Playlist proposal — one additional placement:**
- Current playlist: `Music / UTAU / Vocal Synth` (`PLdqz7NYK4oF4`).
- Candidate additional playlist: `Video Art / Experimental Film` (`PLLDIWztQf_Co`).
- Rationale: the title and description explicitly identify the work as an Experimental MV / audiovisual reinterpretation, and the creator credits Video Art. The additional thematic placement would not remove its primary Vocal Synth / Music pathway.
- **Applied and verified:** creator explicitly approved this single placement. The add action succeeded; independent per-video read-back confirmed both the new Video Art / Experimental Film membership and the existing Music / UTAU / Vocal Synth membership. See [execution log](2026-12-18-n17-teto-video-art-playlist-add-execution.md). This does not reactivate N10 Batch 02.

**Subtitle check — first priority:**
- The current connector record reports `video_has_captions = false`.
- Open YouTube Studio → Subtitles for this video. Check whether an English or Japanese track exists, is unpublished / draft, or is absent.
- If a creator-authored / reviewed SRT or VTT exists, consider publishing that exact reviewed track. Do not auto-generate, translate lyrics or overwrite any track without inspection and approval.

### B. The Mountain Remembers — `wpBQbRItMnc`

**Keep unchanged:**
- Bilingual Japanese / English title.
- Full description: clearly distinguishes the film from a travel documentary and describes the journey, memory, folklore, field recordings and production credits.
- All 33 tags: already cover Mount Fuji / 富士山, Aokigahara / 青木ヶ原樹海, Fuji Five Lakes / 富士五湖, each relevant lake, Japan field recordings, UTAU / Vocal Synth and credited collaborators.
- Category: `Music`.

**Playlists:** current five placements already form a strong and unusually complete pathway across Japanese folklore, field recordings, experimental film, ritual and Vocal Synth. No additional placement recommended.

**Subtitles:** connector reports captions available, but actual languages / provenance / accuracy are unknown. Check Studio → Subtitles and preserve any human-produced Japanese / English work. Do not replace tracks.

Do not add tourism, climbing, haunted-forest or horror tags to chase unrelated Mount Fuji / Aokigahara trends.

### C. ZABIVER CITY — `jAOHy_f2_mw`

**Keep unchanged:**
- Canonical title and 2018 date.
- English description / glossary, authorship credits, English + Japanese subtitle note and fictional-comedy disclaimer.
- All 26 tags, which already cover `Russian football hooligan`, `Russian hooligans`, `Moscow football culture`, `offnik`, `offnik culture`, `Zabiv`, `zabiv culture`, film form and creator identity.
- Category: `Film & Animation`.

**Playlists:** currently in `ELIAS ADAMS Archive` only. This preserves the historical alias / archive route. Do not add it to a Russian-language Vocaloid community playlist. A possible `Selected Works` or `Video Art / Experimental Film` placement is an editorial-curation question, not an evidence-based search optimization; no placement is recommended here without the creator's selection.

**Subtitles:** connector reports captions available. Verify that the English and Japanese tracks referenced by the description are both actually published and inspect their provenance. Do not overwrite.

Do not add Russian-language tags merely to chase Russian recommendations. The current English-facing scene / subject terms plus original cultural vocabulary are already represented.

## 4. Why playlist navigation matters — but why this is not a bulk write

The creator-supplied Studio source report for 20 November–18 December shows:
- YouTube Search: 124 / 306 views (40.5%).
- Playlists: 44 / 306 views (14.4%) but 40.0% of watch time.

This supports maintaining both search identity and useful playlist journeys. It does not prove that a particular playlist addition will improve views, and the aggregate report does not attribute playlist watch time to these three videos.

Therefore only the Teto cover's `Video Art / Experimental Film` cross-placement is proposed for possible approval. No other playlist changes are proposed. N10 Batch 02 remains parked.

## 5. No platform changes in this pass

- No titles changed.
- No descriptions changed.
- No tags changed.
- No categories changed.
- No playlist membership changed.
- No caption / subtitle track changed.
- No thumbnails or artwork touched.

## 6. Remaining N17.1 Trends gate

The two Studio screenshots show the general niche recommendation feed, but not individual query results or Audience interest cards. The Language filter was closed, so the selected language is unknown. The creator explicitly confirmed that ELI LAB is not oriented toward the Russian-speaking community.

The remaining first-party validation is separate English and Japanese query review in Trends. It is research evidence, not a precondition for retaining accurate current titles / descriptions / tags.

**N17.1 recommendation:** do not make public metadata edits now. First resolve the Teto subtitle state; optionally approve one additional Video Art playlist placement; then finish per-query English / Japanese Studio Trends capture before considering any tag change.


## 7. Approved Teto playlist addition — execution complete

The creator approved the single cross-placement. Pre-write reads confirmed the exact target video and destination playlist; one add action returned success. An alternate independent per-video read at `2026-12-18T19:40:46` confirmed the video in both `Video Art / Experimental Film` and its original `Music / UTAU / Vocal Synth` playlist. No other membership or metadata was changed. See [execution log](2026-12-18-n17-teto-video-art-playlist-add-execution.md). N10 Batch 02 remains parked.


## 8. Latest caption / Research status

The N17.1 screenshot UI is the new Research tab. Use the `Watched by my viewers` filter, separate Videos / Shorts, and separate English / Japanese result-language views. The Language filter does not by itself establish the audience's language. See [Research and caption-status review](audits/changes/2026-12-18-n17-1-research-and-caption-status-review.md).

Fresh connector caption flags at `2026-12-18T19:50:47`: Teto false; The Mountain Remembers true; ZABIVER true. Track languages and provenance remain unknown because the API exposes only a boolean. Teto is the first Studio Subtitles inspection; do not infer a final empty track list from the flag alone. The other two need their Published / Draft languages checked, particularly English and Japanese. No caption action was performed. Request Studio Subtitles track-list screenshots or SRT/VTT downloads for all three; do not overwrite existing human-authored / creator-translated tracks.

The previously approved Teto cross-placement is complete, not pending: the video belongs to both Music / UTAU / Vocal Synth and Video Art / Experimental Film. See [playlist execution log](2026-12-18-n17-teto-video-art-playlist-add-execution.md). No other YouTube changes are recommended now.
