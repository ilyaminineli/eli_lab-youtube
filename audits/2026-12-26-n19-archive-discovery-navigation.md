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

**Exact proposed action — not executed:**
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

**Exact proposed action — not executed:**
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

**Exact proposed action — not executed:** add `iegoR8KeFcc` — `The Postman (Почтальон)` to `PLLDIWztQf_Co` — `Video Art / Experimental Film`. This is one additional playlist placement only; no title, description, tags, category, visibility, captions, thumbnail, or other membership changes.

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

**Approval status:** awaiting one creator approval for this complete five-action batch. The creator may approve the batch as written or name any item to exclude. No part of this batch is executed until approval is explicit.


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
