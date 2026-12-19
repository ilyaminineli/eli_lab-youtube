# Live public catalogue and playlist reconciliation — 19 December 2026

**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**Source:** Windsor.ai YouTube account `220317`  
**Fresh catalogue read:** `2026-12-19T00:04:34Z` (UTC; connector row timestamp)  
**Scope:** public video metadata and playlist memberships; read-only reconciliation.

## 1. Current public inventory

The fresh read returned 248 rows. Playlist memberships repeat a video once per playlist, so deduplication by video ID yields:

| Measure | Result |
| --- | ---: |
| Unique public videos | 119 |
| Public videos with at least one playlist | 75 |
| Public videos without a playlist | 44 |
| Playlist-membership rows | 248 |

The previous `2026-12-18-public-playlist-coverage-review.md` also listed 44 unplaced public videos. An exact ID-set comparison found **no additions and no removals**: all 44 entries remain unassigned. The older shortlist is still valid; do not rebuild it from its old counts alone, but use the new read as the current pre-write baseline.

The creator-supplied CSV at `data/snapshots/2026-12-18-eli-lab-channel-export.csv` remains a historical 119-row / 17-column snapshot, not a replacement for this connector read.

## 2. High-confidence playlist tranche — applied and verified

All nine videos below remain public and currently have no playlist memberships. The recommendations are unchanged from the 18 December semantic review. The creator approved and the platform applied this tranche: **11 additions across 9 videos**. All 11 were independently verified by a fresh playlist-centric read. Full details and playlist item IDs: [execution log](2026-12-19-playlist-coverage-tranche-execution.md).

| Video ID | Work | Proposed existing playlist(s) | Evidence / rationale |
| --- | --- | --- | --- |
| `zHZmUDA9Yao` | nature (2019) | Video Art / Experimental Film (`PLLDIWztQf_Co`) | The description identifies a video artwork structured around Japanese haiku. |
| `4Z-8Cek0qP4` | Evocation Turtur — The Great Turtle Summoning Ritual | Performance / Installation (`PLZz8HOB0uCSA`) | The description documents three performers and a multi-stage ritual combining music, dance, incantation and visual effects. |
| `MK1-yavSP3k` | Triple Baka (LamazeP) | Video Art / Experimental Film (`PLLDIWztQf_Co`); CGI / 3D / Computer Art (`PLOhCOszzwHGo`) | The title and description identify a conceptual 3D art film and Blender production. Preserve its distinct Teto / Miku / Neru source context. |
| `XKdVkUc8q80` | The Kuleshov Effect (Эффект Кулешовой) | Video Art / Experimental Film (`PLLDIWztQf_Co`) | The description identifies a video artwork / film and its editing language. |
| `6I0punPLvZE` | Kill Nozi (Убить Нози) | Video Art / Experimental Film (`PLLDIWztQf_Co`) | The title identifies experimental video art; its description locates the work in the Rodchenko Art School period. |
| `oNOWJwHAuuo` | ELIAS ADAMS — coryx tetraque | Sound Art / Experimental Audio (`PLTqyN8Eyoqjs`) | The description identifies a track visualization made with a custom Max/MSP oscilloscope. |
| `sFDSXxvOOHw` | REBIRTH — Experimental CGI Film | Video Art / Experimental Film (`PLLDIWztQf_Co`); CGI / 3D / Computer Art (`PLOhCOszzwHGo`) | Title identifies an experimental CGI film and the description credits art / motion. |
| `5YdNlRgHuuk` | W — Experimental Video Collage | Video Art / Experimental Film (`PLLDIWztQf_Co`) | Creator-supplied stills and the description support archival associative video collage. |
| `sVuzaGUlmkY` | Happy birthday, Hatsune Miku! — 初音ミク | Music / UTAU / Vocal Synth (`PLdqz7NYK4oF4`) | The bilingual description identifies a tribute featuring Hatsune Miku and Kasane Teto. |

**Execution:** all nine videos were re-read immediately before writing and all 11 target memberships were absent. Each add action succeeded. A stale video-filter read was not accepted as verification; a fresh playlist-centric read confirmed 11/11 memberships. Quota: 550 units. This separate tranche does not reactivate parked N10 Batch 02.

## 3. Category-only review

### High-confidence candidate — `xpfjvoySHk8`

Fresh read at `2026-12-19T00:05:01Z`:

- Title: `geztålt — Sergaj (Music Video)`
- Current category: Comedy
- Current memberships: Shorts / Micro Works; geztålt
- Description: `A music video for “Sergaj”, a track by geztålt.`
- Current lifetime views returned: 234

Its longer upload `c9MV8CoR-Ls` — `geztålt — Sergaj (Official Video)` — is currently categorized Music (399 lifetime views) and is placed in Sound Art / Experimental Audio, CGI / 3D / Computer Art, and Video Art / Experimental Film.

**Unchanged / approval still required:** category-only change for `xpfjvoySHk8`, Comedy → Music. The playlist approval did not authorize a category change; no category, title, description, tag, visibility or playlist field was changed in this review.

### Medium-confidence case — `997vBAqNjm0`

Fresh read at `2026-12-19T00:05:01Z` confirms Comedy category and existing memberships in Selected Works, CGI / 3D / Computer Art, and Video Art / Experimental Film (250 lifetime views). The description calls it a 15-minute experimental CG animated short, but its tone / intent remains a creator judgement. **No category change is recommended or prepared.**

## 4. Keep lower-confidence records on hold

Do not promote lower-confidence candidates to the high-confidence tranche by view count alone:

- `73vCFQFnsBs` — Kasane Teto Cooking Performance: format and taxonomy still deserve creator judgement.
- `B610CDVHkJY` — Trurly Fierndship: its 3D model is known, but playlist placement remains curatorial.
- `25iX75ntROo` — Muscarine 421N review / unboxing: an equipment review is not automatically an authored sound-art work.
- The ELIAS ADAMS / Micen legacy music releases remain a separate archival taxonomy question; do not force them into Sound Art / Experimental Audio.
- `LKpVG9MCpA8`, `zmMRJ03uvOI`, and `kzXCImPNeTk` retain their previously documented description holds. The separate `WZVXwfq9-GM` contact-footer case is not included in the completed 12-item cleanup.

## 5. Independent Metricool channel-level snapshot

Metricool brand `9017699` is connected to YouTube channel `UCHGQDGcefrKtPa1kgjX20xw`. An evolution read for `2026-11-19` through `2026-12-19` (Europe/Moscow) returned 31 daily rows:

- Sum of returned daily video views: 280.
- Subscribers gained / lost: 2 / 2.
- Subscriber snapshots: 328 on 17 and 18 December.
- No videos-published value was reported in the selected rows.

The 18 December checkpoint previously recorded 289 views and 2 gained / 1 lost. These returned aggregates differ; do not interpret the difference as a verified change in channel performance or merge the two snapshots. This is channel-level data only, not per-video, per-tag or playlist attribution. Metricool's video-level connector metrics were marked deprecated in its metric catalogue during this read.

## 6. Non-actions and continuation rules

- The 11 approved playlist additions are applied and verified: [execution log](2026-12-19-playlist-coverage-tranche-execution.md).

- No YouTube metadata, category, playlist, visibility, caption, thumbnail or channel-setting write was made in this reconciliation.
- Do not replay any successful N01–N18.2, N17 Shorts-link or 12-item legacy-footer writes.
- N10 Batch 02 remains parked.
- Creator-owned subtitle tracks and cover / thumbnail artwork remain creator-handled; do not request or attempt those tasks.
- Keep N17.1 Studio Research validation pending; channel-wide Metricool / Windsor analytics are not substitutes for the per-query Studio evidence.
- Continue to exclude vidIQ and paid SEO tools.
