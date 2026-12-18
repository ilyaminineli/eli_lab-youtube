# Continue ELI LAB YouTube metadata work — N18.2 onward

You are continuing an existing YouTube metadata and catalogue-quality project. Do not restart the audit or ask the creator to repeat decisions already recorded here.

## Project and repository

- Repository: https://github.com/ilyaminineli/eli_lab-youtube
- Work on **`main` only**. Do not create a branch.
- Read `README.md`, `CONTINUE-IN-NEW-CHAT.md`, `audits/2026-12-18-milestone-register-and-handoff.md`, the N18.1 / N18.2 audits and the recent execution logs before changing anything.
- YouTube connector account reference: `220317`.
- Metricool brand ID: `9017699`.
- Metricool YouTube channel ID: `UCHGQDGcefrKtPa1kgjX20xw`.
- Metricool timezone: `Europe/Moscow`.
- The creator has confirmed that Channel → Basic info → Keywords and Upload defaults → Basic info → Tags have been manually updated. The connected integrations cannot independently read those two settings.

## Mandatory YouTube plugin / integration stack — vidIQ excluded

**Never use vidIQ.** Do not call any `mcp__vidIQ__*` tool, use vidIQ scores, rely on vidIQ keyword estimates, or ask the creator to use vidIQ.

Use all currently installed and connected YouTube-capable integrations:

### 1. Windsor.ai — connected YouTube connector

The YouTube connector is available as `mcp__Windsor_ai_YT__*` and is connected under account `220317`.

Read / reporting tools include:
- `mcp__Windsor_ai_YT__get_connectors`
- `mcp__Windsor_ai_YT__get_fields`
- `mcp__Windsor_ai_YT__get_data`
- `mcp__Windsor_ai_YT__show_data_report`
- `mcp__Windsor_ai_YT__get_options`

Available YouTube write actions include:
- `mcp__Windsor_ai_YT__update_video_details` — video details such as title / description / tags / privacy where supported by the action schema.
- `mcp__Windsor_ai_YT__update_video_thumbnail`
- `mcp__Windsor_ai_YT__add_video_to_playlist`
- `mcp__Windsor_ai_YT__remove_video_from_playlist`
- `mcp__Windsor_ai_YT__upload_video`
- `mcp__Windsor_ai_YT__reply_to_comment`
- `mcp__Windsor_ai_YT__moderate_comment`
- `mcp__Windsor_ai_YT__delete_comment`

Always inspect the current tool schema before using a write. The connector does **not** expose channel Keywords or Upload defaults read/write. Do not claim to update those fields via Windsor.

### 2. Metricool — installed and connected to this YouTube channel

Metricool is installed. `getBrandSettings` confirmed brand `9017699` has a YouTube network connection to channel `UCHGQDGcefrKtPa1kgjX20xw`.

Use Metricool where it adds an independent view, especially YouTube analytics, publishing cadence and scheduled content:
- `mcp__Metricool__getBrandSettings`
- `mcp__Metricool__getAnalyticsAvailableMetrics` — call with `network: "youtube"` to discover current valid metric IDs.
- `mcp__Metricool__getAnalyticsDataByMetrics`
- `mcp__Metricool__getScheduledPosts`
- `mcp__Metricool__getBestTimeToPostByNetwork`
- `mcp__Metricool__createScheduledPost`
- `mcp__Metricool__createScheduledPostForReview`
- `mcp__Metricool__updateScheduledPost`
- `mcp__Metricool__sendScheduledPostForReview`
- `mcp__Metricool__getBrandTags`
- `mcp__Metricool__createBrandTags`
- `mcp__Metricool__getConnectionsUrl`

Metricool's YouTube metric catalog includes channel evolution (subscribers, video views, videos published, gains / losses), published-video and all-video reporting (views, watch minutes, average view duration, likes, comments, shares, revenue), traffic-source and audience breakdowns, and competitor / competitor-video connectors. Discover current IDs before a pull; do not guess or use fields marked deprecated. Use Metricool for analytics / scheduling only when it actually contributes to the task. Scheduling or publishing requires explicit user intent and all required post data.

### Other discovered plugins

- **Supermetrics Marketing Agent** appeared in plugin search and supports YouTube analytics, but it is **not installed**. Do not assume it is connected or call it. Use it only if the creator explicitly installs / connects it.
- TubeBuddy did not surface as a separate available YouTube plugin in the directory search. Do not invent a TubeBuddy integration.
- Ahrefs / OpenSEO are not part of the connected YouTube operations stack and are not installed. Preserve the creator's free-first preference; do not introduce paid SEO tools, extensions or services unless the creator explicitly changes that preference.
- Re-check plugin availability in a new chat if needed, but do not install or connect anything without the creator's action.

## Creator's identity and metadata constraints

- The channel is a multidisciplinary artist-led practice and living archive, not a single-genre SEO channel.
- **Never use the spaced / uppercase phrase `ELI LAB` or variants `Eli Lab`, `ELI LAB`, `EliLab` as a keyword/tag. The creator says this name is a mistake.**
- The underscore handle `eli_lab` is valid and must be preserved where relevant.
- Preserve creator aliases only when grounded in the existing record / project history, e.g. Ilya Minin, Ilya Minin Eli, Eli, ELIAS ADAMS.
- Preserve original-language titles, Japanese / Russian conventions, diacritics, artist and collaborator credits, dates, locations, source material and archival provenance.
- Do not flatten UTAU, Vocaloid, Synthesizer V, VoiSona / Chis-A and Voice Changer into one engine label. Distinguish the actual production method.
- YouTube tags play a limited discovery role. Do not promise ranking / virality or infer tag-attributed views. Prioritize metadata accuracy, source clarity, title / description relevance and the real creative context.
- Never replace human-authored subtitles or translations. Do not edit thumbnails: the creator owns cover art and thumbnails.
- No paid campaigns, advertising optimization, TubeBuddy or vidIQ.

## Approval and write discipline

- Read the exact live record immediately before every write.
- For a tag change, show / prepare the **complete replacement tag list**. YouTube replaces the whole list.
- Every public video change needs the creator's explicit approval of that specific video and exact proposed change. A milestone approval, generic “continue”, or approval of a different record is not blanket approval for unrelated writes.
- Never replay a successful write solely because a connector read is stale. Use a new non-aggregated / per-video read first.
- Verify every changed field by fresh read-back; record IDs, old/new values, action result and verification timestamp in `audits/changes/`.
- Do not silently correct spellings, credits, titles or historical names without evidence.
- Keep videos public unless the creator explicitly directs otherwise.
- Do not change title, description, privacy, thumbnail, playlist, caption or unrelated fields when the approved scope is tags only.

## Completed N18 work — do not repeat

### Channel settings

Creator confirms these were manually saved in Studio:
- Channel Keywords: approved 454-character set.
- Upload defaults: `Ilya Minin, Eli, eli_lab, Ilya Minin Eli`.

The exact strings and screenshot baselines are in `audits/2026-12-18-n18-channel-keywords-and-vocal-synth-tag-audit.md`. Do not rewrite these settings unless explicitly asked.

### Six video-level correction groups already applied and verified

1. `2fLbsIePb-U` — Dymohod: description and tag spelling corrected to **Kagamine Rin**.
2. `DoYyGbaN1tE` — 二十歳: removed the inaccurate `Vocaloid` tag from an original UTAU work; other 14 tags preserved.
3. `oEGjDnbaNYk` — Teto?: creator confirmed Teto only; removed Miku / Teto-and-Miku / Triple Baka references; final 27 tags.
4. `LqmzfxUYRPI` — Tetopocalypsis Gallery Version: creator confirmed Teto only; removed Miku / Teto-and-Miku / Triple Baka references; final 25 tags.
5. `yrhaxUmj_3A` — Fukkireta main video: Teto-only tags, source-song and producer provenance for `おちゃめ機能` / Ochame Kinou / Mischievous Function by `ゴジマジP` / Gojimaji-P (LamazeP alias), 36 tags; source credit added to description.
6. `cK57_pyetCY` — Fukkireta karaoke: same source / producer credit, Miku / Triple Baka tags removed, four karaoke-specific tags, link to main video preserved, 40 tags.

Execution logs:
- `audits/changes/2026-12-18-n18-video-metadata-corrections.md`
- `audits/changes/2026-12-18-n18-teto-only-metadata-corrections.md`
- `audits/changes/2026-12-18-n18-fukkireta-source-and-karaoke-metadata.md`

### Global identity-tag normalization

- Removed erroneous exact tag variants `ELI LAB`, `Eli Lab`, `Eli LAB`, `EliLab` from 32 public videos.
- Preserved `eli_lab`.
- Fresh read of all 32 IDs found zero remaining exact variants. A full 119-public-video read also confirmed zero remaining exact variants.
- Do not replay any of those writes.

Execution log: `audits/changes/2026-12-18-n18-channel-name-variant-cleanup.md`.

## Current milestone — N18.2 non-Vocal-Synth catalogue family audit

Read:
- `audits/2026-12-18-n18-2-non-vocal-synth-catalogue-audit.md`
- `audits/2026-12-18-milestone-register-and-handoff.md`

The fresh catalogue baseline is 119 unique public videos (202 connector rows before video-ID deduplication). Initial overlapping search-family counts:
- Experimental film: 22
- CGI / computer graphics: 19
- Sound art / sound design: 18
- Audiovisual performance: 11
- Animation / video art: 58
- Archive / historical: 48

### Completed Showreel 2024 tag update — APPROVED / APPLIED / VERIFIED

**Video:** `kUCLW8sF78U` — Showreel 2024 - Ilya Minin (Eli).

Current tags (8):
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

Exact proposed replacement (20) from the N18.2 audit:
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

This removes the unsupported `controversial content` tag and adds practice / portfolio terms supported by the description. **Creator approved this exact complete list.** It was applied as a tags-only update on 2026-12-18 and independently read back as 20 unique tags with exact set equality. See `audits/changes/2026-12-18-n18-2-showreel-2024-tags-execution.md`. The category remains `Music` and was not changed.

### Other candidate records — hold / research

- `5YdNlRgHuuk` — W, experimental video collage. Description says early study and that all archive material came from web.archive.org. Existing tags already cover collage, experimental filmmaking, hauntology and video art. Inspect actual media / archival context before recommending changes.
- `B610CDVHkJY` — Trurly Fierndship. Current 9 tags include `mushorts`. A web search found an unrelated tool named “Mushorts” for converting YouTube transcripts into Shorts; that is not evidence the tag is related to this video. Do not remove or replace it without creator / media context. Do not correct the intentional-looking title spelling without explicit evidence.
- `MK1-yavSP3k` — Triple Baka conceptual 3D art film. Description names the Triple Baka source track by LamazeP, mentions Teto, Miku and Neru, and credits Blender 4.4.3 plus the `eli_lab` pipeline extension. This is a separate Teto/Miku/Neru work; **do not apply the Teto-only Miku-removal decisions from other videos**. Current tag list has only 7 tags after global channel-name cleanup. Review source / character / medium specificity before proposing a full list.
- First-pass metadata examples already reviewed with no immediate edit recommended: Bogorodskoye, Vova Lilo mockumentary, Agonal Machines Afterparty, linearna zaležnosť, Taming the Serpent and Evocation Turtur. Preserve their detailed provenance / credits.

## Latest N18.2 follow-up — 2026-12-18

A read-only second pass across the public catalogue is complete and documented in `audits/changes/2026-12-18-n18-2-catalogue-family-follow-up-review.md`. The returned public inventory contained 119 rows / 119 unique video IDs. Its latest `data_fetched_at` was `2026-12-18T16:36:03Z`, but the result was cached: this Windsor.ai trial does not support on-demand refresh. Do not use it as an immediate pre-write baseline. Actual source-video / frame inspection could not be completed in that session.

The original first-pass family counts in the N18.2 audit remain authoritative. A narrower secondary text screen produced 19 experimental-film, 21 CGI, 17 sound-art, 3 audiovisual-performance, 60 animation / video-art and 24 archive / historical candidates; these are not directly comparable and must not replace the initial counts.

- **Showreel 2024 `kUCLW8sF78U`:** approved 20-tag list applied and read-back verified. Execution log: `audits/changes/2026-12-18-n18-2-showreel-2024-tags-execution.md`. Category `Music` remains unchanged and must be reviewed separately.
- **W `5YdNlRgHuuk`:** web.archive.org provenance in description; existing tags already cover collage / experimental filmmaking / hauntology. Hold for frame-level source-use review.
- **Trurly Fierndship `B610CDVHkJY`:** retain all 9 tags including unexplained `mushorts`; do not alter title spelling without evidence.
- **Triple Baka `MK1-yavSP3k`:** description identifies LamazeP source, Teto / Miku / Neru and Blender 4.4.3; current 7 tags. Source song's canonical trio does not prove depiction in the creator's video. Keep separate from Teto-only records; await visual verification before a replacement proposal.
- Additional holds: DVAR – Ko Ki Ki `N0LQomFjYAY` (dance / animation distinction); Fighting Postmodernism anniversary `pqX2p3AFLTM` (medium not established); REBIRTH and Minin-Serval software tags (verify production provenance).
- No change recommended from metadata alone for Industrial Sanitation, RAVD Tower, Bored of Contemporary Art, Baron, Bogorodskoye, Vova Lilo, linearna zaležnosť and Taming the Serpent.

Metricool remains connected. Its independent evolution query returned 30 rows / 289 summed video views, subscriber snapshot 328 on 2026-12-17, 2 gained / 1 lost; traffic-source query returned zero rows. These are channel-level figures, not per-video / per-tag attribution.

## Next actions

1. Obtain playable source videos or creator-provided stills / production notes for the held records before proposing character, archival, animation or software tag changes.
2. Showreel tags are complete. Consider the separate `Music` category only as an independent review requiring explicit approval.
3. Use Metricool and Windsor.ai only where their datasets add independent value; keep the datasets distinct. Never use vidIQ.
4. Keep N17.1's manual YouTube Studio Trends validation pending; N18.2 does not replace it.


## Previous continuation checkpoint — before still review

Read `audits/changes/2026-12-18-n18-2-media-access-and-n17-1-studio-trends-check.md` before acting. The fresh per-video read for W / Trurly Fierndship / Triple Baka returned at `2026-12-18T17:56:21`; all three remain public and report no captions. The direct watch pages were inaccessible in that session, so media verification is still blocked. Do not claim visual inspection or use thumbnails as a substitute. Obtain playable source media / short excerpts or creator-supplied timestamped stills plus production notes.

W's fresh tag count is 22 (not 23 in the older cached note) and its description explicitly cites `web.archive.org`; inspect how the source material is used before proposing tags. Trurly's `mushorts` and `karacal` remain unexplained; preserve title spelling. Triple Baka's description explicitly confirms Blender 4.4.3 and LamazeP source music, but whether Teto / Miku / Neru are visually depicted and whether the soundtrack merits the existing `Triple Baka Cover` term remain unverified. Keep separate from Teto-only uploads.

N17.1's Studio Trends validation remains open. Neither Windsor.ai's connected fields nor Metricool exposes the logged-in Studio Trends cards. Request screenshots / transcribed values for the query groups in the N17.1 audit, including country / language, date window, audience-interest level, Top searches and breakout terms. Do not substitute channel-wide Analytics search terms. No YouTube writes are authorized by this checkpoint. Continue to exclude vidIQ.


## Previous checkpoint — creator-supplied stills reviewed

Read `audits/changes/2026-12-18-n18-2-creator-supplied-media-review.md` first. The creator supplied 12 stills (3 W, 2 Trurly Fierndship and 7 Triple Baka) and direct editorial context. Fresh current tags / visibility / category were read at `2026-12-18T18:35:00`; cache age was empty. Visual review is now complete for these three records. Exact full replacement proposals are recorded in the review log, but none is approved or applied yet.

W: preserve current 22 tags, add `archival footage` and `Internet Archive` (24 total). Trurly: remove `mushorts`, retain `karacal` verbatim as the creator-identified model label, preserve title spelling (8 total); do not change the description's `#frienship` typo in this tags-only step. Triple Baka: preserve current 7, add `Triple Baka`, Kasane Teto / Hatsune Miku / Akita Neru in Latin and Japanese, `ambient cover`, `ambient music` and `Blender 4.4.3` (17 total). Do not conflate the blue-haired in-story character with Miku or publish private contextual identity as a tag.

The Telegram posts at 482 / 503 / 485 could not be opened by the available web session; use the creator's directly stated context in this conversation and do not fabricate content from those links. All public metadata writes remain approval-gated; N17.1 Studio Trends screenshots / transcribed cards remain outstanding. Continue to exclude vidIQ.


## Latest checkpoint — N18.2 media tag execution completed

All three complete replacements approved by the creator were applied as tags-only writes and independently verified by alternate per-video reads: W `5YdNlRgHuuk` 24/24, Trurly Fierndship `B610CDVHkJY` 8/8, Triple Baka `MK1-yavSP3k` 17/17. First post-write reads returned stale pre-write snapshots; no successful action was repeated. No other YouTube field was changed. Total quota cost: 150 units. See `audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md` for exact lists, pre-write and read-back timestamps, and quota details. N18.2's three held media cases are complete at the metadata level. N17.1 Studio Trends validation remains the open next milestone. Continue to exclude vidIQ.


## Latest N17.1 priority update — creator-supplied Studio Analytics exports reviewed

Read `audits/changes/2026-12-18-n17-1-studio-analytics-export-review.md` and the updated N17.1 audit. The creator provided a 119-row public-video CSV snapshot plus Studio Analytics ZIP exports. The recent channel report (2026-11-20 to 2026-12-18) reports 306 views; YouTube Search accounts for 124 / 40.5% with 1,943 impressions and 2.57% CTR; playlists account for 44 / 14.4% of views but 40% of watch time. A current channel-wide search-detail read exposes only 9 terms / 37 views, led by Yubikiri Genman variants; the 87 undisclosed search views must not be assigned to any query. None of the visible search terms matches the N17.1 Teto, Fuji / Aokigahara or Russian football-fan query groups.

The recent Content report returns 3 views / 53 impressions / 1.89% CTR for the Teto cover and 5 views / 39 impressions / 2.56% CTR for The Mountain Remembers; ZABIVER is not listed in that period's video table. The sample is small and has no per-video Search attribution. The latest 119-row snapshot confirms N18.2 changes remain present: W 24 tags, Trurly 8, Triple Baka 17 and Showreel 20. Keep those writes intact.

Studio Analytics exports are not the Studio Trends cards. **N17.1 is partially validated, but Trends remains the active gate**: obtain Audience interest, Top searches / Searched on YouTube and available Breakout / Recent videos cards for the query groups in the N17.1 audit, with displayed country / language and date range. Do not infer hidden queries or absent cards as zero. No N17 metadata changes have been approved or made. Continue excluding vidIQ.


## N17.1 latest Studio Trends landing-page screenshot checkpoint

Read `audits/changes/2026-12-18-n17-1-studio-trends-landing-review.md`. Creator supplied two Trends landing-page screenshots. They show mixed-language niche recommendations and above-usual-performing videos / Shorts; the Language filter is closed, so selected language is unknown. The creator explicitly clarified ELI LAB is not oriented toward the Russian-speaking community. Do not use Russian-language recommendations as the target benchmark, or infer audience language from the Russian-localized UI. Run separate English and Japanese topic comparisons. Benchmark ZABIVER City initially in English / international context while retaining accurate Russian cultural terms in the work metadata. The screenshots are not query-specific Top searches / Audience interest cards; N17.1 remains open until those individual query results are captured. N18.2 remains complete and untouched. Never use vidIQ.


## Latest N17.1 YouTube action summary

Read `audits/2026-12-18-n17-youtube-action-summary.md`. Current live metadata / playlist state was checked at 2026-12-18 19:23 UTC. No title, description, tag or category changes are recommended for the three N17.1 videos.

- Teto cover: 19 tags; Music category; only `Music / UTAU / Vocal Synth` playlist; caption flag false. A possible additional placement in `Video Art / Experimental Film` (`PLLDIWztQf_Co`) is proposed only; no write until creator approval. First check Studio → Subtitles.
- The Mountain Remembers: 33 tags; five relevant playlists; caption flag true. No tag or playlist change; inspect actual caption tracks and languages in Studio.
- ZABIVER CITY: 26 tags; Film & Animation; ELIAS ADAMS Archive only; caption flag true. Preserve English-facing metadata and accurate Russian source vocabulary; do not benchmark / optimize for the Russian-speaking Vocaloid community. Verify English / Japanese subtitle tracks.

Studio Analytics shows YouTube Search 40.5% of recent views and playlists 40% of watch time. This supports careful navigation but does not prove the value of a specific playlist addition. N10 Batch 02 remains parked. No YouTube write was made. N17.1 still needs per-query English / Japanese Trends cards. Preserve N18.2. Continue excluding vidIQ.


## Latest N17 playlist action — Teto Video Art placement verified

Creator approved adding `LhG2-rGY2eY` (Ain't No Sunshine / Kasane Teto) to `Video Art / Experimental Film`. The action succeeded and independent per-video read-back confirms the new membership alongside the original `Music / UTAU / Vocal Synth`. No other field / placement changed. Read `audits/changes/2026-12-18-n17-teto-video-art-playlist-add-execution.md`. Do not treat this as reactivation of N10 Batch 02. N17.1 remains open for Studio subtitle-track inspection and English / Japanese per-query Trends cards. Preserve N18.2. Continue excluding vidIQ.


## N17.1 latest — Research UI and subtitle-track gate

Read `audits/changes/2026-12-18-n17-1-research-and-caption-status-review.md`. YouTube's updated desktop destination is **Research** (Studio → Insights → Research), replacing the older Trends layout. Use separate English / Japanese query lanes and the `Watched by my viewers` filter (audience overlap), with Videos / Shorts and result-language views separate. The Language filter is not an audience-language selector. Public Teto / Japanese Vocaloid and Fuji environmental-video context was refreshed; no N17 tags changes are recommended.

Current connector caption flags: Teto false, Mountain true, ZABIVER true. The API only exposes a Boolean. No Studio track lists or SRT/VTT supplied, direct watch pages inaccessible. Obtain Studio → Subtitles screenshots or exported track files for all three, record language / status / provenance and review timing. Teto first. Do not modify existing human-authored / creator-translated subtitles without inspection and explicit approval. The approved Teto Video Art playlist addition is already complete and verified. N18.2 remains intact. N17.1 remains partially validated. Continue excluding vidIQ.


## No-screenshot continuation — playlist coverage refresh

Read `audits/changes/2026-12-18-public-playlist-coverage-review.md`. The current public membership read (2026-12-18T19:58:51) finds 44 of 119 public videos unplaylisted, down from the old 55; 11 previous candidates now have placements. Current full list and semantic shortlist are in the report. High-confidence placement candidates: nature (2019) → Video Art / Experimental Film; Evocation Turtur → Performance / Installation; Triple Baka → Video Art / Experimental Film + CGI / 3D / Computer Art; Kuleshov Effect and Kill Nozi → Video Art / Experimental Film; coryx tetraque → Sound Art / Experimental Audio; REBIRTH → Video Art + CGI; W → Video Art; Miku birthday tribute → Music / UTAU / Vocal Synth. None applied; exact playlist/video pairs require creator approval. No changes to titles/descriptions/tags/categories in this pass. Current channel About is coherent and should remain. Creator handles subtitles and covers personally; do not request/attempt captions or thumbnails. Preserve N18.2; N10 Batch 02 stays parked; exclude vidIQ.


## Latest continuation checkpoint — 19 December 2026

Read [Shorts companion-link execution](../audits/changes/2026-12-19-shorts-companion-links-execution.md) and [companion-link recheck](../audits/changes/2026-12-18-shorts-companion-link-recheck.md). The two approved description-only additions are complete and independently read-back verified:

- `_fpZ53gjZJ0` → `73vCFQFnsBs`: `Full performance: https://www.youtube.com/watch?v=73vCFQFnsBs`.
- `oEGjDnbaNYk` → `dMIQJYp796A`: `Full music video: https://www.youtube.com/watch?v=dMIQJYp796A`.

Both writes used immediate per-video pre-write reads and independent post-write reads. Only the description field changed; original text and credits are preserved. Total YouTube API quota: 100 units. Do not repeat the writes.

The playlist-placement shortlist remains separately approval-gated and untouched. Sergaj remains held for creator confirmation; Serval remains unlinked. The creator handles subtitle tracks and covers; do not request or attempt caption / thumbnail work. Preserve completed N18.2 and the verified Teto Video Art playlist cross-placement. N10 Batch 02 remains parked. Always use Windsor.ai / Metricool as appropriate; never use vidIQ. Stay on `main`.


## Latest continuation checkpoint — older public catalogue metadata screen (19 December 2026)

Read `audits/changes/2026-12-19-legacy-catalogue-metadata-screen.md`. The connector snapshot marker was `2026-12-18T23:40:42Z` and returned 202 records: 119 public, 44 unlisted, 39 private. Findings are restricted to public items. No screenshots or source media inspected; no YouTube writes.

- 15 public videos contain a legacy generic promotional / payment footer. Proposed cleanup removes only this generic footer and preserves work-specific description text, label and release metadata, historical label links, collaborator credits and provenance. This batch is NOT approved for public edits yet.
- `WZVXwfq9-GM` has a distinct smaller legacy contact / social footer without payment reference; handle separately.
- Explicit placeholder candidates: `LqmzfxUYRPI` and `4iDHaZ6RXg4`; author context needed, do not write invented descriptions.
- High-confidence category-only proposal: `xpfjvoySHk8` Comedy → Music (Sergaj music video; longer counterpart is Music). Not applied.
- Medium-confidence `997vBAqNjm0` Comedy vs Film & Animation; leave for creator editorial judgment.

Before any public edit, secure approval for the exact video / field / complete replacement set. Immediately reread each affected video's current full description or category before its write; edit one video at a time; independent read-back; never replay a successful write because a first read was stale. Do not modify historical ELIAS ADAMS identity, label-era metadata, collaborator/source links or deliberately poetic short descriptions by default.

The two approved Shorts description links are already applied and verified; do not repeat them. The playlist shortlist remains separately approval-gated. Keep all N18.2 and N17 completed work. Creator handles subtitles and covers; do not ask for or attempt screenshot / caption / thumbnail work. N10 Batch 02 remains parked. Use Windsor.ai / Metricool as appropriate; never use vidIQ. Stay on `main`.


### Exact legacy footer cleanup preview — 19 December 2026

Read `audits/changes/2026-12-19-legacy-footer-cleanup-preview.md`. The 15 public descriptions with old promotional / payment footers were checked individually. Exact replacements are prepared for 12 videos by deleting only the generic footer and preserving all pre-footer artist / label / release / collaborator / source details. Three would become empty and remain held: `zmMRJ03uvOI`, `kzXCImPNeTk`, `LKpVG9MCpA8`. `WZVXwfq9-GM` is a distinct social / contact footer and is outside the batch.

The preview also includes `xpfjvoySHk8` category Comedy → Music as a high-confidence candidate and `997vBAqNjm0` Comedy → Film & Animation as an editorial decision. All are approval-gated; no YouTube writes occurred. Do not treat "Continue" as approval for public changes. Request / rely on explicit approval of the exact set first, then use immediate pre-write reads and independent read-backs, one video at a time. Preserve all previous work and guardrails.


### Legacy description footer cleanup — applied / verified (19 December 2026)

The creator explicitly approved the 12 exact replacement descriptions from `audits/changes/2026-12-19-legacy-footer-cleanup-preview.md`. All 12 description-only writes succeeded and independent per-video read-backs matched exactly. Execution timestamps, IDs, preserved context and quota (600 units) are in `audits/changes/2026-12-19-legacy-footer-cleanup-execution.md`. Do not repeat these writes.

Three records remain held because removing the footer would leave no substantive description: `zmMRJ03uvOI`, `kzXCImPNeTk`, `LKpVG9MCpA8`. `WZVXwfq9-GM` is a separate social/contact-only case. Category proposals `xpfjvoySHk8` Comedy → Music and `997vBAqNjm0` Comedy → Film & Animation were not part of this approval and remain untouched. Playlist shortlist remains separately approval-gated. Preserve historical ELIAS ADAMS identities, label / release credits, source links and collaborator details. Creator handles subtitles and covers. N10 Batch 02 remains parked; continue excluding vidIQ; stay on `main`.
