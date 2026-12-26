# N19 — Archive discovery and navigation refresh — 26 December 2026

**Branch:** `main`  
**Scope:** YouTube catalogue review, approval-gated playlist navigation, and repository roadmap update.  
**YouTube writes:** one approved playlist addition executed; connector read-back remains cache-limited.  
**Thumbnail / caption / localisation scope:** excluded.

## 1. Current connected snapshot

Windsor.ai YouTube account `220317`; channel `UCHGQDGcefrKtPa1kgjX20xw`.

- Channel title: `eli_lab`
- Channel-level snapshot: 330 subscribers, 44,761 views, 116 public videos.
- Video-level query: 249 playlist rows representing 118 unique public video IDs.
- Playlistless set: 19 unique public videos.
- Retrieval timestamp: `2026-12-26T14:36:54` UTC.

**Data integrity caveat:** channel-level `video_count=116` and the deduplicated video-level result of 118 unique Public IDs disagree by two. Do not silently normalize either figure or use 118 as the authoritative published-video count. Reconcile with a separate video-only query / Studio count before any aggregate coverage percentage or bulk action. Playlist rows must be deduplicated by video ID.

The existing channel description is coherent and archive-led. No rewrite is proposed. Its vocabulary already covers experimental film, CGI, sound art, synthetic voices, UTAU, performance, folklore, digital mythology, memory, transformation, obsolete media and historical works.

## 2. Playlistless queue — live read

The following 19 IDs were returned with no playlist membership in the refreshed per-video data. View counts are lifetime counts from the same snapshot and are prioritization signals only.

| Video ID | Current title | Views | Initial disposition |
|---|---|---:|---|
| `73vCFQFnsBs` | 銀河に紡ぐラブレター～ — Kasane Teto Cooking Performance | 1,068 | Strong candidate for a relevant Vocal Synth / Music placement; inspect exact current playlist fit. |
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! | 685 | Held: legacy footer remains and meaningful description would be lost by simple cleanup. |
| `yb2z2YfJYy8` | Khlopko's Uprising | 388 | Held: historical subject is clear, but category is Comedy and audiovisual form / editorial intent need review. |
| `25iX75ntROo` | Muscarine 421N Synthesizer Review & Unboxing | 287 | Candidate for sound-hardware / instrument context; inspect whether an existing playlist accurately fits. |
| `OJjkh9s5bpw` | Creative Search for ELIAS ADAMS | 149 | Preserve historical artist identity; inspect whether this is an archive / process record and whether an existing archive playlist fits. |
| `iegoR8KeFcc` | The Postman (Почтальон) | 129 | Description update now independently read-back verified; playlist fit is separate. |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | 99 | Held pending direct content / series context. |
| `4iDHaZ6RXg4` | 1 — Experimental Video Study | 88 | Preserve `1_01` identifier until creator confirms whether intentional. |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 | 87 | Held: existing description is brand/history context, not a verified work synopsis. |
| `lq6aIPjuTcw` | Magnetic Demon - cclhxn1 | 77 | Preserve minimal title-only description pending source context. |
| `GdSdsJz1VAc` | Micen — Breakfast (Завтрак) | 72 | Metadata identifies a single ambient / vocal / experimental / analog release; recheck category and playlist state. |
| `-0PSfYzfCto` | tensh1 | 71 | Preserve the `Countdown 9` text pending direct media review. |
| `3VlOyJrGz9I` | Afterparty | 63 | Existing source description identifies a Chaplin re-edit; verify archive relationship before placement. |
| `B610CDVHkJY` | Trurly Fierndship | 58 | Held: the `mushorts` / CG taxonomy question remains unresolved. |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | 55 | Preserve encoded-looking title / description; no speculative rewrite or placement. |
| `RRhBiiKcAIE` | How to Prepare Mushrooms | 46 | Held pending media / series context. |
| `w5zqAkpGa_c` | Found Tape | 30 | Existing description is source-grounded; playlist fit may be reviewed separately. |
| `zmMRJ03uvOI` | CAKELINK! | 0 | Held: boilerplate cleanup would leave an empty description. |
| `kzXCImPNeTk` | ASMR Nuggets | 0 | Held: boilerplate cleanup would leave an empty description. |

This queue is not an instruction to place all 19 uploads. No new playlists, playlist additions, removals, title, description, tag or category changes were made.

## 3. Highest-value follow-up

1. **73vCFQFnsBs — Kasane Teto cooking performance:** strongest navigation candidate by current lifetime views. Review exact current playlists and decide whether Music / UTAU / Vocal Synth is the correct route. A description link is not equivalent to playlist membership or the native Shorts Related video property.
2. **25iX75ntROo — Muscarine 421N:** inspect the review / unboxing itself and existing playlist taxonomy before deciding between sound art, experimental audio, or no placement.
3. **OJjkh9s5bpw — Creative Search for ELIAS ADAMS:** preserve period-specific identity; decide only after checking historical grouping.
4. **iegoR8KeFcc — The Postman:** description is now verified; consider playlist placement only as a separate, approval-gated decision.
5. **yb2z2YfJYy8 — Khlopko's Uprising:** do not auto-correct Comedy category or assign an experimental-film playlist solely from the historical description.

The remaining items stay held unless a clear content / provenance match appears.

## 4. Previously blocked work — status retained

- **N11:** six native Shorts Related video assignments still require manual YouTube Studio verification; the connector cannot inspect or set them.
- **N12:** caption-track language / provenance / lyric QA remains Studio- or source-file-dependent. Do not replace creator-managed tracks.
- **N14:** external destination `fvtQYsckLxk` and Depeche Mode cover restriction status still require direct checks.
- **N15:** homepage section order remains proposed and must be applied / verified in YouTube Studio.
- **N17.1:** Studio Research query-card evidence remains a creator-side gate. Do not revive vidIQ.
- **DVAR:** original MP4 or playable excerpts still required for media review.
- **Minin-Serval:** exact Gen-2 / Luma production history still requires creator confirmation; existing tags are not evidence by themselves.

## 5. Constraints

- Keep repository work on `main`; do not create branches.
- No YouTube public write without an exact field proposal and explicit creator approval.
- Re-read each target immediately before an approved write; independently verify afterward.
- Do not use vidIQ, TubeBuddy, paid SEO tools or generic tag stuffing.
- Do not change creator-managed Japanese localisations, captions, subtitles, covers or thumbnails.
- Keep N10 Batch 02 parked.
- Preserve Japanese titles, source-language forms, collaborators, historical aliases, archive provenance and intentional poetic / identifier text.


## 6. Follow-up reconciliation and first candidate — 26 December 2026, 15:08 UTC

A fresh ungrouped public-video query selected only `video`, `video_title`, `privacy_status`, `published_at`, `video_view_count` and `data_fetched_at`, deliberately excluding playlist dimensions. It returned **118 rows / 118 unique IDs / zero duplicate rows**, fetched at `2026-12-26T15:08:32` UTC. A separate fresh channel-only query returned `video_count=116` at `2026-12-26T15:08:39` UTC. Therefore the discrepancy is confirmed as a connector source-level disagreement, not playlist-row duplication or stale-cache reuse. The available connector does not expose a second independent authoritative channel inventory endpoint in this workflow; do not call the 116 / 118 conflict resolved. Use the 118-ID ungrouped inventory for item-level review, and keep the channel aggregate explicitly unreconciled until direct YouTube Studio / Data API verification is available.

### Candidate 1 — `73vCFQFnsBs`

Fresh per-video read at `2026-12-26T15:08:52` UTC confirms:

- Title: `銀河に紡ぐラブレター～ — Kasane Teto Cooking Performance | ELI LAB`
- Public; published 21 February 2026.
- Duration: 2:47.
- Category: Music.
- Views: 1,068.
- Existing playlist membership: none.
- Description explicitly frames this as a Kasane Teto character performance combining cooking, dancing and music. Credits identify Ilya Minin performing as Kasane Teto, camera by artbasil, and music by えぬぃ.

The existing `Music / UTAU / Vocal Synth` playlist (`PLdqz7NYK4oF4`) contains 28 videos including Kasane Teto performances/covers, UTAU works and vocal-synth Shorts. Its taxonomy is therefore a defensible cross-index for this character performance, even though this upload is not an original UTAU song.

**Action status:** approved and submitted successfully; persisted-state read-back pending (see Section 7).
- Operation: add one video to one existing playlist.
- Video: `73vCFQFnsBs`
- Playlist: `PLdqz7NYK4oF4` — `Music / UTAU / Vocal Synth`
- Expected effect: one additional playlist placement; video metadata, title, description, tags, category, visibility, captions and thumbnail remain untouched.
- No new playlist and no removals.

This is an approval-gated proposal. Do not invoke the playlist-add action until the creator explicitly approves this exact video-to-playlist assignment.


## 7. Candidate 1 execution — 26 December 2026

The creator explicitly approved the exact proposal above. Immediately before the write, a fresh per-video read returned `playlist_id=null` and `playlist_title=null` for public video `73vCFQFnsBs`.

The playlist-add action returned success and supplied playlist-item ID `UExkcXo3TllLNG9GNC45RjNFMDhGQ0Q2RkFCQTc1`:

- Video: `73vCFQFnsBs` — `銀河に紡ぐラブレター～ — Kasane Teto Cooking Performance | ELI LAB`
- Playlist: `PLdqz7NYK4oF4` — Music / UTAU / Vocal Synth
- Operation: add one item; no other metadata or playlist memberships intentionally changed.

**Verification limitation:** the subsequent membership read returned the cached pre-write `playlist_id=null` row. A forced refresh was also refused by the connected plan and explicitly reported cached data (`youtube` cache age 12 seconds). Therefore the write action is confirmed accepted, but independent persisted-state read-back is **pending**. Do not replay the add action. Verify later through a genuinely refreshed connector result or YouTube Studio.

The count discrepancy (116 channel aggregate vs 118 unique public IDs) remains open and is unrelated to this one playlist action.

**Next candidate:** review `25iX75ntROo` — Muscarine 421N Synthesizer Review & Unboxing — as a separate decision. No second playlist action is authorized by this approval.


## 8. Candidate 2 review — Muscarine 421N — 26 December 2026

Fresh per-video read identifies `25iX75ntROo` as a public Music-category upload published 21 April 2018, duration 11:40, 287 views. Its description thanks Danya Chronic / KNOB TECH for the instrument, links to the track made on the Muscarine 421N (`Idiopathic with Age-Dependent Debut`), and preserves the artist/group references. It is a synthesizer review / unboxing with a concrete sound-work connection.

The video is currently unassigned. Existing playlist comparisons:

- `Sound Art / Experimental Audio` (`PLTqyN8Eyoqjs`): 8 items, chiefly finished sound / music works and one live performance. The synthesizer connection is relevant, but the playlist does not currently establish a gear-review or instrument-demo lane.
- `Sketches / Experiments` (`PLbbmYzBQYasE`): 15 items, mostly experimental works, UTAU pieces and short-form experiments; no clear hardware-review precedent.
- `Music / UTAU / Vocal Synth` (`PLdqz7NYK4oF4`): the contents are primarily vocal-synth and UTAU releases / performances, so it is not a fit for this instrumental hardware review.
- `Video Art / Experimental Film` (`PLLDIWztQf_Co`): a broad audiovisual works index, but this upload's primary value is the instrument review and the linked track, not an experimental film.

**Exact recommendation:** make no playlist change to `25iX75ntROo` at this time. Keep it unassigned rather than stretching an existing playlist's meaning or creating a new gear-review playlist for a single upload. Do not alter its description or add a playlist link without a separate proposal. Candidate 2 review is complete; no YouTube write was made.

Candidate 3 remains `OJjkh9s5bpw` — Creative Search for ELIAS ADAMS — for the next separate review.


## 9. Candidate 3 review and exact proposal — 26 December 2026

Fresh per-video read identifies `OJjkh9s5bpw` as a public Music-category upload published 24 July 2017, duration 4:16, 149 views. Its title is `Creative Search for ELIAS ADAMS`. The description is a period-specific first-person channel update explaining the creator's absence while preparing another album for the solo project ELIAS ADAMS, and promising future behind-the-scenes videos about ELIAS ADAMS and OSM. Preserve this wording as historical context; it should not be rewritten as a current announcement.

The video is currently unassigned. The existing `ELIAS ADAMS Archive` playlist (`PLaxbt4XxsbdY`) contains 21 records, including ELIAS ADAMS releases, audiovisual works and other historical project materials from the same broad period. This is a direct identity / provenance match. `Selected Works` is a curated cross-project collection and is a weaker fit for a process-oriented announcement; `geztålt` is a distinct project and should not be used.

**Action status:** approved and submitted successfully; persisted-state read-back pending (see Section 10).
- Operation: add one video to one existing playlist.
- Video: `OJjkh9s5bpw` — `Creative Search for ELIAS ADAMS`
- Playlist: `PLaxbt4XxsbdY` — `ELIAS ADAMS Archive`
- Expected effect: one additional archival playlist placement; title, description, tags, category, visibility, captions and thumbnail remain untouched.
- No new playlist and no removals.

This is a separate approval-gated proposal. Do not invoke the playlist-add action until the creator explicitly approves this exact assignment.


## 10. Candidate 3 execution — 26 December 2026

The creator explicitly approved the exact proposal in Section 9. Immediately before the write, a per-video read confirmed `OJjkh9s5bpw` was public and had no playlist membership (`playlist_id=null`, `playlist_title=null`).

The playlist-add action returned success:

- Video: `OJjkh9s5bpw` — `Creative Search for ELIAS ADAMS`
- Playlist: `PLaxbt4XxsbdY` — `ELIAS ADAMS Archive`
- Returned playlist-item ID: `UExheGJ0NFh4c2JkWS5GM0Q3M0MzMzY5NTJFNTdE`

The immediate post-write membership read still returned the cached null-membership row. As with Candidate 1, the action is confirmed accepted by the YouTube write endpoint, but independent persisted-state read-back remains pending. Do not repeat the add action. Recheck through a genuinely refreshed connector read or YouTube Studio.

No title, description, tags, category, visibility, captions, thumbnail or other playlist membership was changed. This approval applies only to this one placement.


## 11. Candidate 4 review — The Postman — 26 December 2026

Fresh per-video read confirms `iegoR8KeFcc` is public, published 15 February 2022, 1:24 long, in Film & Animation, with 129 lifetime views. Current description is the independently verified factual line: `A short fashion study made at art school in 2022.` Tags include `videoart`, `costume`, `fashion`, `postman`, `почтальон`, and the historical `elias adams` term. Current playlist membership is empty.

Playlist fit review:

- `Video Art / Experimental Film` (`PLLDIWztQf_Co`) is the best fit: its scope already includes experimental shorts, fashion-adjacent / conceptual audiovisual works, collage, video art and short films. The Postman's short fashion-study framing and Film & Animation category align with this index.
- `Performance / Installation` (`PLZz8HOB0uCSA`) is not a fit based on available evidence: its current items document live performances, installations and performed rituals, while this upload is described as a fashion study.
- `Selected Works` (`PLf3gFiyCMHeA`) is curated and narrower; no evidence supports elevating this particular study into that collection.
- `ELIAS ADAMS Archive` (`PLaxbt4XxsbdY`) is not proposed: the `elias adams` tag alone does not establish the work's project / alias provenance strongly enough for an archive placement.

**Action status:** approved and submitted successfully as part of playlist batch B; persisted-state read-back pending (see Section 11). The exact action was to add `iegoR8KeFcc` — `The Postman (Почтальон)` to `PLLDIWztQf_Co` — `Video Art / Experimental Film`, with no other field or membership changes.

## 12. Approval batching protocol

For the remaining N19 review queue, consolidate ready decisions into small, clearly itemised approval batches rather than asking for approval after every individual review. Each item must state exact video ID, exact playlist ID/name or exact metadata field and full replacement value, scope of side effects, and confidence / unresolved dependencies. Execute only explicitly approved items, re-read each target immediately before its own write, then verify each independently. Held / low-confidence items remain outside the batch. A batch approval never authorizes unlisted changes.


## 13. N19 grouped playlist proposal batch — awaiting approval

These proposals are derived from the fresh per-video reads in this review. All five targets currently have no playlist membership. No write has been made for this batch.

| # | Video ID | Video | Proposed playlist | Playlist ID | Rationale |
|---|---|---|---|---|---|
| 1 | `iegoR8KeFcc` | The Postman (Почтальон) | Video Art / Experimental Film | `PLLDIWztQf_Co` | 2022 fashion study; Film & Animation; tags include videoart, costume and fashion. |
| 2 | `3VlOyJrGz9I` | Afterparty | Video Art / Experimental Film | `PLLDIWztQf_Co` | Creator-described radical re-edit of Chaplin's *The Cure*, changing its narrative and subtext; experimental montage / film re-edit. |
| 3 | `w5zqAkpGa_c` | Found Tape | Video Art / Experimental Film | `PLLDIWztQf_Co` | Short found-footage / cursed-tape fiction; Film & Animation; related tags include Dogma 95, glitch and experimental cinema. |
| 4 | `4iDHaZ6RXg4` | 1 — Experimental Video Study | Ilya Minin (Eli) | Video Art / Experimental Film | `PLLDIWztQf_Co` | Explicitly presented as an experimental video study and categorized Film & Animation. Preserve title and `1_01` description exactly. |
| 5 | `GdSdsJz1VAc` | Micen — Breakfast (Завтрак) | Sound Art / Experimental Audio | `PLTqyN8Eyoqjs` | Single release by Micen; source metadata specifies ambient, vocal, experimental and analog; Music category and 7:17 track. |

### Exact batch scope

If approved, execute exactly five playlist additions:
1. `iegoR8KeFcc` → `PLLDIWztQf_Co`
2. `3VlOyJrGz9I` → `PLLDIWztQf_Co`
3. `w5zqAkpGa_c` → `PLLDIWztQf_Co`
4. `4iDHaZ6RXg4` → `PLLDIWztQf_Co`
5. `GdSdsJz1VAc` → `PLTqyN8Eyoqjs`

For all five: add one membership only; no title, description, tags, category, visibility, caption, thumbnail, ordering or other playlist membership edits are included. No new playlist will be created and no existing membership removed. Before each individual write, re-read the target's current membership and skip it if already present; after each write, perform an independent read-back. Where the connector returns cached pre-write data, mark verification pending and never replay the successful add action.

### Deliberately held — no proposal in this batch

- `yb2z2YfJYy8` — Khlopko's Uprising: the historical description is detailed but does not establish the video's actual audiovisual form; its Comedy category may be intentional. Wait for media review before playlist classification.
- `NpxvC5esJHI` — When Fulfilled Wishes Disappoint Us: the single-sentence description and broad tags are insufficient to confidently place it.

**Approval status:** approved and executed as playlist batch B (see Section 11 and the batch execution log). All five action calls returned success; persisted-state read-back is pending. Do not repeat any of the writes.


## 11. Playlist batch B execution — 26 December 2026

The creator approved all five exact additions in one batch. Each video was re-read immediately before its write; all five were public and unassigned. All five playlist-add actions returned explicit success responses. The immediate connector read-backs did not show the new memberships (four reported cache ages of 5–6 seconds; one returned no cache-age metadata), so persisted-state verification remains pending for all five. Do not replay any of these writes.

| Video | Destination playlist | Playlist-item ID | Action result |
|---|---|---|---|
| `iegoR8KeFcc` — The Postman | Video Art / Experimental Film (`PLLDIWztQf_Co`) | `UExMRElXenRRZl9Dby4zMUEyMkQwOTk0NTg4MDgw` | Accepted; read-back pending |
| `3VlOyJrGz9I` — Afterparty | Video Art / Experimental Film (`PLLDIWztQf_Co`) | `UExMRElXenRRZl9Dby42QzdBMzlBQzQzRjQ0QkQy` | Accepted; read-back pending |
| `w5zqAkpGa_c` — Found Tape | Video Art / Experimental Film (`PLLDIWztQf_Co`) | `UExMRElXenRRZl9Dby41OURENDc2NEM1MDI5Mjky` | Accepted; read-back pending |
| `4iDHaZ6RXg4` — 1 — Experimental Video Study | Video Art / Experimental Film (`PLLDIWztQf_Co`) | `UExMRElXenRRZl9Dby4wRjhFM0MxMTU1MEUzQ0VB` | Accepted; read-back pending |
| `GdSdsJz1VAc` — Micen — Breakfast | Sound Art / Experimental Audio (`PLTqyN8Eyoqjs`) | `UExUcXlOOEV5b3Fqcy45NDk1REZENzhEMzU5MDQz` | Accepted; read-back pending |

No metadata, visibility, caption, thumbnail or unrelated playlist changes were made. Full per-item pre-write and read-back notes are in [batch B execution log](changes/2026-12-26-n19-playlist-batch-b-execution.md).



## 14. Remaining unassigned catalogue — keyword and placement review — 26 December 2026

A fresh public catalogue pull returned 249 playlist-dimension rows representing 118 unique public video IDs. Deduplicating by video ID leaves **12 records with no playlist membership**. The connector's separate channel-level aggregate still reports 116 public videos; this two-record disagreement remains unresolved and must not be silently normalized. The 12-item queue below is item-level triage, not a claim about the authoritative channel total.

### Ready for one grouped approval batch

**A. Playlist placement + focused keyword additions — `B610CDVHkJY`**

- Video: `Trurly Fierndship (Official Video)`; public, Music category, 2:54, 58 views.
- Current tags: `3D cat animation, CG videoclip, cgi, floppa, friendship, karacal, meme, wild cats`.
- Evidence in current metadata directly identifies a 3D / CGI cat music video. The existing `CGI / 3D / Computer Art` playlist (`PLOhCOszzwHGo`) already indexes computer-generated music videos as well as animation and CGI works.
- **Playlist proposal:** add `B610CDVHkJY` to `PLOhCOszzwHGo` — `CGI / 3D / Computer Art`.
- **Tag proposal:** append only `caracal` (standard English spelling variant for existing `karacal`) and `CGI music video`. Preserve every existing tag, including `karacal`. Do not correct the title's `Trurly Fierndship` spelling without creator confirmation.
- No title, description, category, visibility, caption or thumbnail edits.

**B. Focused keyword additions — `25iX75ntROo`**

- Video: `Muscarine 421N Synthesizer Review & Unboxing`; public, Music category, 11:40, 287 views. Prior review concluded no existing playlist is a sufficiently clear fit; leave unassigned.
- Current description thanks Danya Chronic / KNOB TECH, identifies the linked track as made on the Muscarine 421N, and preserves both group references.
- External instrument sources consistently spell the manufacturer / instrument family **Muscarin** and describe it as a semi-modular analogue synthesizer for drone / noise sound generation. The sources do not establish that the exact unit is a distinct `421N` model variant, so do not alter the title or invent that model string.
- **Tag proposal:** append only `Muscarin`, `Muscarin synthesizer`, `kNoB Technology`, `drone synthesizer`, and `noise synthesizer`. Preserve the existing FM, additive / subtractive, analog, modular and VCA-related tags; no removals.
- No playlist, title, description, category, visibility, caption or thumbnail edits.

### Held — no automatic playlist or keyword edits

| Video ID | Video | Current reason to hold |
|---|---|---|
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! | Legacy promotional footer; removing it would leave no meaningful description. Existing DVAR / drawing / illustration / video-art terms are already coherent. Category and exact visual form need source-media review. |
| `yb2z2YfJYy8` | Khlopko's Uprising | The bilingual historical keyword set is already specific and coherent. The 22-second upload's actual audiovisual form is not established by metadata; do not infer an experimental-film placement or change Comedy category from description alone. |
| `NpxvC5esJHI` | When Fulfilled Wishes Disappoint Us | One-line description and mixed Dogma 95 / new-wave / humour tags do not establish the actual form or series relationship. |
| `zLqJ2I8nlPg` | The Doshirak Thief 2 | Description is product-history context rather than a synopsis. Tags contain a broad mixture of instant-noodle terms, horror, unrelated names and other topics; inspect the video before pruning or rebuilding. |
| `lq6aIPjuTcw` | Magnetic Demon — cclhxn1 | Description repeats the title and only the historical `Cakelink` tag is present. Do not guess genre, artist or instrumentation without listening / source context. |
| `-0PSfYzfCto` | tensh1 | Preserve symbol-rich title and `Countdown 9` description. Existing Prophet-5 / ambient / performance tags need media verification before additions or cleanup. |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | Preserve encoded-looking title and description. Current creepypasta and synthesizer / workstation terms point in different directions; source media is needed. |
| `RRhBiiKcAIE` | How to Prepare Mushrooms | Preserve the Polish-language and Kraina Grzybow / Amazing School of Mr. Magnet references. Do not normalize the title, language or tags without series context. |
| `zmMRJ03uvOI` | CAKELINK! | Zero reported duration and views; current description is boilerplate and would become empty if stripped. Hold for source-media / availability check. |
| `kzXCImPNeTk` | ASMR Nuggets | Zero reported duration and views; current description is boilerplate and the only tag is `Cakelink`. Hold for source-media / availability check. |

### Keyword policy applied to this batch

YouTube's own guidance says tags have a minimal discovery role except for common spelling variants; title, thumbnail and description carry greater weight, and Search relevance also considers the video content. Therefore this batch proposes only well-supported spelling / entity variants and precise topic phrases, not generic tag inflation. See [YouTube's tag guidance](https://support.google.com/youtube/answer/146402) and [YouTube Search & Discovery guidance](https://support.google.com/youtube/answer/141805).

Muscarin spelling and instrument classification were cross-checked against [MusicRadar's 22 October 2018 overview](https://www.musicradar.com/news/its-time-to-get-experimental-with-the-knob-technology-muscarin-semi-modular-analogue-synth), [ModularGrid's kNoB technology Muscarin listing](https://modulargrid.net/e/knob-technology-muscarin), and [MATRIXSYNTH's Muscarin 421 black reference](https://www.matrixsynth.com/2017/02/). These references support `Muscarin` and the general instrument descriptors, but do not establish the precise `421N` variant; that title is deliberately left unchanged.

### Exact grouped approval scope — Batch C, not yet executed

1. Add `B610CDVHkJY` to `PLOhCOszzwHGo` — `CGI / 3D / Computer Art`.
2. Append tags `caracal` and `CGI music video` to `B610CDVHkJY`, preserving all existing tags.
3. Append tags `Muscarin`, `Muscarin synthesizer`, `kNoB Technology`, `drone synthesizer`, and `noise synthesizer` to `25iX75ntROo`, preserving all existing tags.

No other playlist or metadata changes are included. Before each approved write, re-read the target field and merge the proposed append against the actual current tag set (no duplicates); read back after writing. If a current value has changed, stop and report the difference rather than overwriting it. The ten held records above are explicitly excluded.

**Approval status:** creator approved all three actions; they were submitted on 26 December 2026. Trurly Fierndship playlist membership is independently verified. Both tag-update calls returned success, but fresh read-back still shows the prior lists; persisted tag changes remain unverified. See Batch C execution log. Do not repeat either tag write.


## 15. Consolidated verification of prior playlist additions — 26 December 2026, 15:28 UTC

A fresh public-video catalogue query returned 249 playlist-dimension rows representing 118 unique IDs and 12 unassigned IDs. The query was fetched at `2026-12-26T15:28:00` UTC with no cache-age indicator. A targeted query for the seven videos previously submitted returned exactly seven rows, each showing the expected target `playlist_id` and `playlist_title`, with `data_fetched_at=2026-12-26T15:28:17` UTC and no cache-age indicator.

| Video ID | Verified playlist ID | Playlist |
|---|---|---|
| `73vCFQFnsBs` | `PLdqz7NYK4oF4` | Music / UTAU / Vocal Synth |
| `OJjkh9s5bpw` | `PLaxbt4XxsbdY` | ELIAS ADAMS Archive |
| `iegoR8KeFcc` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `3VlOyJrGz9I` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `w5zqAkpGa_c` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `4iDHaZ6RXg4` | `PLLDIWztQf_Co` | Video Art / Experimental Film |
| `GdSdsJz1VAc` | `PLTqyN8Eyoqjs` | Sound Art / Experimental Audio |

**Status:** all seven earlier accepted playlist additions now have independent fresh connector read-back confirmation. This supersedes the prior “read-back pending” notes in their individual execution logs. No repeated writes were issued.


## 16. Batch C execution — 26 December 2026

The creator approved all three actions in one batch. The Trurly Fierndship playlist addition returned success and was subsequently confirmed in a no-cache-age read at `2026-12-26T15:35:19` (`B610CDVHkJY` → `PLOhCOszzwHGo`). Both tag updates also returned success, but a subsequent no-cache-age query at the same timestamp still returned the pre-update tag lists for both `B610CDVHkJY` and `25iX75ntROo`. Record these tag writes as accepted by the write endpoint but persisted-state verification pending. Do not replay either update. Muscarine 421N remains unassigned as approved. No other fields were changed. Full submitted payloads and read-back results: [Batch C execution log](changes/2026-12-26-n19-batch-c-execution.md).


## 17. Held-video provenance and catalogue-wide SEO fit review — 26 December 2026

Completed a metadata/provenance pass over the ten held records and a catalogue-wide public metadata scan. The detailed record is [Held-video provenance and mass SEO fit review](changes/2026-12-26-n19-held-video-provenance-and-mass-seo-review.md).

### Source / provenance result

All ten held videos remain unassigned and have `canonicalWorkId: null` in the archive's source-level relations. Six have provisional candidate slugs only; none is a canonical join. Archive sources inspected: `research/audit/video-unclassified.md`, `data/video_context.json`, `data/video_candidates.json`, `data/video_relations.json`, and `VIDEO_CATALOG_MAP.md`.

Actual visual/audio inspection is still blocked: YouTube watch and embed pages were inaccessible to the web reader, and all ten current connector records report no caption track. This was not represented as a completed media review. No YouTube writes were made.

### Material findings

- **Khlopko's Uprising:** source research found a factual issue in the live historical description. I. I. Smirnov (1951) says the leader's identity is unknown and that identifying him as “Khlopko Kosolap” is an unsupported Karamzin hypothesis. R. G. Skrynnikov (1985) documents competing interpretations of the movement's character and scale. Review the wording before any SEO rewrite. Sources: https://djvu.online/file/d0UFCBycTMwRm and https://djvu.online/file/kVRGylYr8Q5uO.
- **How to Prepare Mushrooms:** archive context identifies `Niesamowita Szkoła Pana Magnesa`, Polish language, `Kraina Grzybów`, parody and psychedelic terms. Avoid optimizing it as an ordinary cooking tutorial.
- **Doshirak Thief 2:** live description is product-history copy rather than a synopsis; tags mix food, horror, DVAR and unrelated terms. Inspect before replacing or pruning.
- **Magnetic Demon — cclhxn1:** no source currently establishes the track's genre, artist identity or what `cclhxn1` denotes.
- **DVAR Was Drawn for the First Time:** strongest held-video view count (685); existing drawing/DVAR tags are coherent, but the description is legacy boilerplate and the footage must be checked before writing a synopsis.
- **CAKELINK!** and **ASMR Nuggets** report public status but zero duration and zero views. Treat as availability/media-integrity checks, not SEO edits.

### Catalogue-wide SEO snapshot

Fresh public metadata query: 249 playlist-dimension rows / 118 unique public IDs. Blank descriptions: 0; blank tag lists: 0; four descriptions contain legacy contact/support boilerplate; two records report zero duration; 87 have no caption track; 13 titles exceed 70 characters; 14 descriptions are shorter than 80 characters. The exact-case `Cakelink` tag occurs on 23 videos and is preserved as historical metadata; no global tag pruning is proposed.

Last-30-day channel Search terms returned: `指切りげんまん` (10), `fukkireta karaoke` (4), `ゆびきりげんまん` (4), `chis-a` (2), `who is vova` (2), `yubikiri genman` (2), `kagome kagome` (1), `ko ki ki` (1). In the held set, only DVAR returned a per-video Search row (5 views); missing rows for the other nine are not treated as zero. The connected analytics trial refused requests older than 30 days, and the connector exposes no thumbnail impressions / CTR fields.

**Next gate:** actual source-media inspection. Keep all ten held until image/audio evidence supports content descriptions, category decisions, playlist placement or canonical work joins. No public metadata or playlist changes were made.


Archive media-manifest check: `eli_lab-archive/data/media.json` contains no staged-media entries for these ten source-only records; none has a canonical media folder in that manifest. This confirms the current source-media inspection blocker is not merely a missing web preview; the archive manifest itself does not register local media for these records.



### N19 creator-confirmed provenance correction — 26 December 2026

The creator clarified the actual content and intent of the held videos. This supersedes earlier speculation in the first provenance pass. In particular, **Khlopko's Uprising is humorous physical comedy and intentional wordplay around хлопок (a clap); its historical description is comic misdirection. The earlier historical-correction proposal is withdrawn.** Other confirmed identities: When Fulfilled Wishes Disappoint Us is an abstract CGI meme with the phrase spoken in-video; Doshirak Thief 2 is a remake/iteration of Part 1 (`WAwkahwQRYg`, currently unlisted); Magnetic Demon is an MV for the creator's discontinued side project; tensh1 is an ELI track demo featuring Muscarin; EYES SEQUE is filtered recorded-eye imagery with strange sound; Mushrooms is an homage to Kraina Grzybów / `Niesamowita Szkoła Pana Magnesa`. ASMR Nuggets is unpublished and no longer wanted in the public collection; no privacy/deletion action was taken. The meaning of the creator's note that CAKELINK! “doesn't even appear in videos” remains unclear.

The archive source data now records creator-confirmed context and the Doshirak Part 2 → Part 1 relation in `eli_lab-archive/data/video_context.json`, `data/video_relations.json` and `data/video_candidates.json`. No canonical work dossier was invented. Detailed correction and proposed metadata copy are in `audits/changes/2026-12-26-n19-held-video-provenance-and-mass-seo-review.md`.

**Pending decision:** whether ASMR Nuggets should become private or unlisted. Do not delete it or change visibility until the creator confirms. No YouTube metadata or privacy writes have been made.


## 18. Held-video execution addendum — 26 December 2026

The creator approved six prepared descriptions and requested ASMR Nuggets be unlisted. All seven YouTube writes succeeded and were independently read-back verified. ASMR Nuggets (`kzXCImPNeTk`) is now unlisted; descriptions were updated for `NpxvC5esJHI`, `zLqJ2I8nlPg`, `lq6aIPjuTcw`, `-0PSfYzfCto`, `3oamvbU_wmE` and `RRhBiiKcAIE`. Exact copy and verification are recorded in [the execution log](changes/2026-12-26-n19-held-video-approved-metadata-execution.md). This supersedes earlier statements in Sections 1, 2 and 17 that those six descriptions were still held or ASMR privacy was pending. Khlopko's description remains untouched; CAKELINK! remains unresolved and unchanged. Do not replay these writes.
