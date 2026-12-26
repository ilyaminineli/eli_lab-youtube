> **Latest evidence checkpoint — 19 December 2026:** DVAR still needs the original MP4 / playable excerpts; Minin-Serval still needs exact creator-confirmed Gen-2 / Luma production history; N17.1 still needs per-query Studio Research cards. The continuation supplied in the current chat contained the prompt text only, not those source materials. No YouTube metadata or archive changes were made. See the [dated evidence-gate log](audits/changes/2026-12-19-dvar-minin-serval-n17-1-evidence-gate-review.md) and [latest milestone handoff](audits/2026-12-18-milestone-register-and-handoff.md). Do not inspect captions / subtitles, alter covers, or change Japanese localisations; these remain creator-managed. N10 Batch 02 remains parked; never use vidIQ.

> **Latest focused continuation:** [DVAR media review, Minin-Serval production-tool confirmation and N17.1 Studio Research validation](prompts/2026-12-19-dvar-minin-serval-n17-1-continuation.md). The latest checkpoint is also recorded in [the milestone handoff](audits/2026-12-18-milestone-register-and-handoff.md).

# Continue ELI LAB YouTube work in a new chat

Use this repository as the source of project continuity:

- Repository: https://github.com/ilyaminineli/eli_lab-youtube
- Branch: `main` only. Do not create or switch branches.
- Start with: [Milestone register and handoff](audits/2026-12-18-milestone-register-and-handoff.md)
- Full audit: [Full-catalogue editorial audit](audits/2026-12-18-full-catalogue-editorial-audit.md)
- Creator export: [2026-12-18 CSV snapshot](data/snapshots/2026-12-18-eli-lab-channel-export.csv)
- Existing roadmap history: [Next upgrades review](audits/2026-12-18-next-upgrades-review.md)

## Project purpose — preserve this in every continuation

ELI LAB is a multidisciplinary artist-led practice and living archive, not a single-genre SEO channel. We are making the work easier to find and giving people honest paths into related works, versions, collaborators, methods, locations, language and archive history. Search and growth matter when they bring the right audience to the actual work; they do not justify generic metadata, keyword padding or flattening the practice into one genre.

Preserve canonical work titles, aliases, source-language forms, collaborators, credits, dates, provenance, archive identifiers, real influences, deliberate poetic / abstract language, fictional lore and unfinished states. Never invent missing context. The creator owns artistic judgement, visual identity and all cover / thumbnail artwork. Assistant support is research, editorial review, metadata, playlists, navigation, measurement and implementation of explicitly approved changes.

## Prompt

Continue the ELI LAB / @elilab YouTube editorial and metadata project from the current repository state.

First fetch the latest `main` branch and read:
1. `audits/2026-12-18-milestone-register-and-handoff.md`
2. `audits/2026-12-18-full-catalogue-editorial-audit.md`
3. `audits/2026-12-18-next-upgrades-review.md`
4. `audits/2026-12-18-shorts-navigation-review.md`
5. `audits/2026-12-18-caption-availability-inventory.md`
6. `data/snapshots/2026-12-18-eli-lab-channel-export.csv`
7. The relevant execution logs in `audits/changes/`.

Work on branch `main` only. Do not create a branch, replace the repository structure, or start a disconnected alternative. Keep the existing YouTube account reference `220317` when using the connected Windsor.ai YouTube integration. Do not use vidIQ.

### Editorial constraints

Use the creator's supplied editorial rubric, stored as `remove_ai(20261218-022928).txt` in ChatGPT Library:
- Remove generic, inflated, repetitive or formulaic copy only when it is genuinely present.
- Read the surrounding context and preserve the artist's own voice, lyrics, poetic / abstract language, first-person text, fictional lore, canonical titles, collaborators, dates and historical aliases.
- Do not invent facts, credits, links, provenance, motivations or relationships between video versions.
- Translate Russian descriptive prose to English while preserving canonical Russian work names and proper nouns. Do not translate Japanese or other languages under this Russian-specific rule.
- Make the smallest effective edit; no blind global replacements.
- Verify every change and log the exact old and new values.
- Thumbnails and covers are creator-owned. Do not generate, edit, upload or replace any image artwork.

### Current state

The creator asked to push all approved edits. As of the 2026-12-18 reconciliation, the already-approved metadata and playlist changes were present on YouTube; 50 selected video IDs were returned by the filtered read-back, and all 14 N04 legacy-link targets had zero remaining matches for the two removed URLs. Do not replay successful writes just to test them: each metadata / playlist action costs YouTube API quota.

Current inventory: 202 classified videos (119 public, 44 unlisted, 39 private), 321 playlist rows, 12 public descriptions under 100 characters, 55 public videos without playlists, 47 public videos with 25+ tags, 11 short videos without an explicit watch URL in the description, 31 wording-pattern review candidates, and 17 public records retaining canonical Cyrillic. One incomplete connector record `t9g0gDa5-AE` has no usable metadata and is excluded. The creator CSV is a separate 119-row historical snapshot; it is not the full inventory.

### Current milestone: N17 — recent-upload SEO and metadata quality

N09 is complete at the metadata level: all 47 high-tag public candidates were individually reviewed and all 13 approved tag updates were read-back verified as exact full-list matches.

N10 Batch 01 is complete and independently verified: 21/21 playlist additions across 11 videos. N10 Batch 02 (40 proposed adds across 27 videos) is parked at the creator's direction; do not execute it or consume the potential 2,000 quota units while N17 is active.

N17 Batch 01 is complete and all approved metadata updates are applied and read-back verified:
- `LhG2-rGY2eY`: 19-tag replacement applied / verified.
- `wpBQbRItMnc`: revised 33-tag replacement applied / verified.
- `jAOHy_f2_mw`: approved opening-description sentence and revised 26-tag replacement applied / verified.

The two original longer tag writes were rejected; after the creator approved shorter replacement sets, each was applied once and verified. Do not replay successful writes. The exact execution log is `audits/changes/2026-12-18-n17-recent-upload-seo-batch-01-execution.md`.

**N17.1 first-pass audit is complete:** see `audits/2026-12-18-n17-1-free-tag-demand-audit.md`. The current 19 / 33 / 26 tag sets remain unchanged; no further public metadata changes are recommended from the public evidence gathered. Kasane Teto has the clearest current topic momentum; Mount Fuji is a crowded travel query; Aokigahara attention skews to haunted-forest / exploration content; ZABIVER's slang terms lack reliable public YouTube volume data in this pass.

**Next:** finish first-party validation in the creator's YouTube Studio → Analytics → Trends for the query groups in the audit. Windsor.ai's connected trial exposes only 30 days: the Teto cover returned 1 YouTube Search view in 2026-11-18–2026-12-18; Mountain and ZABIVER returned no Search rows. The 90-day analytics pull was blocked by the trial history limit. Do not infer per-tag attribution or call any tag viral from these small samples.

Use free tools only: YouTube Studio Trends, autocomplete, Google Trends and manual YouTube results. No TubeBuddy, vidIQ, Ahrefs, paid extension or paid SEO plugin. Any future title / description / tag change requires an exact proposal and individual creator approval. N10 Batch 02 remains parked. Preserve creator-authored subtitles / translations and creator-owned cover artwork.



### Current milestone: N18 — channel keywords and video-tag architecture

**N18.1 first-pass audit and screenshot baseline capture are complete:** read `audits/2026-12-18-n18-channel-keywords-and-vocal-synth-tag-audit.md`. The audit compares competitor vocabulary against the live 119-public-video catalogue and maps the 43-video Vocal Synth candidate cohort. UTAU, Vocaloid / character, Synthesizer V, VoiSona / Chis-A and Voice Changer are distinct taxonomy paths; do not treat them as interchangeable. Only `Vocaloid` and `初音ミク` from the supplied 66 unique competitor terms already appear in current public tags.

**Creator-supplied Studio baselines:**
- Channel → Basic info → Keywords: 13 terms, counter 254/500. Existing set: `Ilya Minin`, `eli_lab`, `digital art`, `experimental animation`, `sound design`, `multimedia art`, `avant-garde animation`, `contemporary digital artist`, `audiovisual art`, `computer graphics art`, `abstract video art`, `creative animation`, `experimental sound art`.
- Upload defaults → Basic info → Tags: 18 terms, counter 353/500. These are future browser-upload defaults, not channel keywords and not retroactive video edits.

**Approved Channel Keywords (454 characters):**
```text
"Ilya Minin" eli_lab "digital art" "experimental animation" "sound design" "multimedia art" "contemporary digital artist" "audiovisual art" "computer graphics art" "abstract video art" "experimental sound art" "Ilya Minin Eli" "Eli Minin" "ELIAS ADAMS" エリさん イリヤミニン "experimental film" "sound art" "experimental music" "electronic music" "vocal synth" UTAU Vocaloid "Synthesizer V" VoiSona "field recordings" "performance art" folklore "digital mythology"
```
This preserves 11 current terms, removes `creative animation` and `avant-garde animation`, and excludes the erroneous uppercase brand keyword. The creator confirms it is saved in Studio.

**Approved Upload defaults (four tags):**
```text
Ilya Minin, Eli, eli_lab, Ilya Minin Eli
```
This removes generic genre / medium tags from the default template. The creator confirms it is saved in Studio. Add descriptive tags selectively to each actual upload. YouTube says upload defaults affect web uploads through youtube.com/upload, not mobile or video-editor uploads.

**Application limitation:** the connected Windsor.ai YouTube integration has no Channel Keywords or Upload defaults write action. The creator now confirms both settings have been saved manually in Studio. The connector cannot independently read either setting.

**Kagamine Rin correction:** the creator confirmed that the correct spelling is `Kagamine Rin`. The description's two occurrences and full tag list have now been read back with `Kagamine Rin`; the correction is applied and verified.

`DoYyGbaN1tE` is corrected: its inaccurate `Vocaloid` tag was removed while the other 14 tags were preserved, and a non-aggregated read-back confirmed 14 tags. The creator clarified that `oEGjDnbaNYk` (Teto?) and `LqmzfxUYRPI` (Tetopocalypsis Gallery Version) each feature Kasane Teto only, with no Miku. Removed 12 Miku / Teto-and-Miku / Triple Baka references from each complete tag set; preserved the other 27 and 25 tags respectively. Fresh reads confirm both sets have no Miku or Triple Baka terms. Execution log: `audits/changes/2026-12-18-n18-teto-only-metadata-corrections.md`. The Fukkireta original / karaoke pair remains held for source / media review.

The six completed video corrections are documented in `audits/changes/2026-12-18-n18-video-metadata-corrections.md`, `audits/changes/2026-12-18-n18-teto-only-metadata-corrections.md`, and `audits/changes/2026-12-18-n18-fukkireta-source-and-karaoke-metadata.md`. Fukkireta main (`yrhaxUmj_3A`) and karaoke (`cK57_pyetCY`) both have Miku / Triple Baka tags removed and now have source-song / producer tags for おちゃめ機能 / Ochame Kinou, Gojimaji-P / LamazeP; main description includes source credit and karaoke description retains the link. Final tag counts are 36 / 40 and both fresh reads contain no Miku / Triple Baka terms. Do not repeat successful writes. Any new video tag replacement still requires a complete exact list and approval.

**N18.2 first pass:** removed erroneous space / concatenated channel-name tag variants (`ELI LAB`, `Eli Lab`, `Eli LAB`, `EliLab`) from 32 public videos, preserving `eli_lab`; all 32 were verified with a fresh non-aggregated read. See `audits/changes/2026-12-18-n18-channel-name-variant-cleanup.md`. Started the non-Vocal-Synth family audit: `audits/2026-12-18-n18-2-non-vocal-synth-catalogue-audit.md`.

**Completed — Showreel 2024:** `kUCLW8sF78U` received the creator-approved 20-tag replacement. The update returned success and an independent non-aggregated per-video read verified 20 unique tags with exact set equality. The stale first read-back was not retried. See `audits/changes/2026-12-18-n18-2-showreel-2024-tags-execution.md`. Category `Music` remains unchanged and is a separate possible review; do not change without separate approval.

**Media / source holds:** `W` collage (`5YdNlRgHuuk`) cites web.archive.org but its archival use needs frame-level inspection; `Trurly Fierndship` (`B610CDVHkJY`) has `mushorts` among 9 tags, which is still unexplained—do not remove it or change the title spelling; `Triple Baka` (`MK1-yavSP3k`) names Teto, Miku, Neru, LamazeP and Blender 4.4.3, but the source song's cast does not prove which characters are visibly depicted in the film. Keep it distinct from Teto-only uploads. Public source cross-check: Know Your Meme confirms the original Triple Baka song's Lamaze-P credit and canonical trio; see the follow-up log for the linked references.

**Additional holds surfaced by the second pass:** `N0LQomFjYAY` (DVAR – Ko Ki Ki; dance-video vs animation wording), `pqX2p3AFLTM` (Fighting Postmodernism anniversary; only a one-sentence description, medium unclear), and tool tags on REBIRTH `sFDSXxvOOHw` / Minin-Serval `ivePQpesR0w` (production software needs verification). The following records had no metadata-only change recommended because their current descriptions and tags are already specific: Industrial Sanitation, RAVD Tower, Bored of Contemporary Art, Baron, Vova Lilo, Bogorodskoye, linearna zaležnosť and Taming the Serpent.

**Follow-up inventory / cache caveat:** the 119-public-video result and candidate reads were cached (latest catalogue timestamp 2026-12-18 16:36:03 UTC); the Windsor.ai trial does not provide on-demand refresh. These results are not an immediate pre-write baseline. Source videos / thumbnails could not be accessed for actual frame-level review in that session. See `audits/changes/2026-12-18-n18-2-catalogue-family-follow-up-review.md`. No YouTube writes were made.

Metricool brand `9017699` is connected to the expected YouTube channel. Its evolution query returned 30 rows and 289 views summed across the returned rows; subscriber snapshot was 328 on 17 December, with 2 gained / 1 lost; the traffic-source connector returned no rows. Treat this as channel-level analytics only, not tag attribution.

Continue N18.2 by obtaining playable media or creator-supplied stills / production notes for the held records. Keep the original family-count baseline unchanged. Preserve provenance and project-specific language; each future public change still requires a fresh immediate pre-write record, a complete exact proposal and individual approval.

**Plugin rule for the next chat:** use both connected YouTube tools—Windsor.ai YouTube account `220317` and Metricool brand `9017699` / YouTube channel `UCHGQDGcefrKtPa1kgjX20xw`—but never use vidIQ. Metricool is connected and exposes YouTube analytics / scheduling; Windsor.ai is the primary video catalogue and direct metadata editor. Supermetrics appears in the plugin directory but is not installed; do not assume access. TubeBuddy did not surface as a separate plugin. Do not introduce paid SEO tools against the creator's free-first preference.

Copy / read the full prompt: `prompts/2026-12-18-n18-2-youtube-continuation-no-vidiq.md`.


### Previous checkpoint — 18 December 2026 (before still review)

The latest repository audit and access checkpoint is `audits/changes/2026-12-18-n18-2-media-access-and-n17-1-studio-trends-check.md`. A fresh Windsor.ai per-video read at `2026-12-18T17:56:21` returned current metadata for W `5YdNlRgHuuk`, Trurly Fierndship `B610CDVHkJY` and Triple Baka `MK1-yavSP3k`. All three remain public and report captions unavailable. The source watch pages could not be opened in this session, so no frame-level review was completed and no metadata was changed.

- W: current record has 22 tags; description explicitly says archive materials came from `web.archive.org`. Inspect the edit's use of archive material before preparing any exact replacement.
- Trurly Fierndship: preserve title spelling; `mushorts` and `karacal` remain unresolved. Do not remove or normalize them without media / source evidence.
- Triple Baka: description credits LamazeP's source song and Blender 4.4.3; current tags are 7. Visually depicted Teto / Miku / Neru and the exact audio treatment are still unverified. Keep it separate from Teto-only works.

The next media step is to use the creator's source video, short excerpts, or timestamped stills plus production notes. The fresh data and per-case questions are in the checkpoint above. N17.1 remains open: neither Windsor.ai nor Metricool exposes the logged-in YouTube Studio → Analytics → Trends cards. Obtain screenshots / transcribed card data for the query groups already listed in `audits/2026-12-18-n17-1-free-tag-demand-audit.md`; do not substitute channel-wide traffic-source terms. No public writes, thumbnails or category changes are approved by this checkpoint. Never use vidIQ.

### N10 — parked execution checkpoint

The creator approved the exact 21 additions in Batch 01. All 11 videos were validated as public and unplaced immediately before writing. All 21 playlist-add actions returned successful responses, and an independent playlist-centric read confirmed all 21 exact memberships. The earlier video-centric read remained stale; no successful add was replayed. The full mapping and execution record are in `audits/changes/2026-12-18-n10-playlist-coverage-review.md`.

Batch 02 proposal: 40 exact additions across 27 videos, one candidate intentionally deferred. The 28-candidate membership read returned no current memberships. The proposal is now parked; do not execute any Batch 02 write unless the creator later reactivates N10.

After the N17 review, resume other queued work only when reprioritized by the creator. N11–N16 remain documented in the milestone register.

Do not reapply N01–N10 or replay successful writes. Begin by inspecting current `main` state and continue N18. Keep N17.1's first-party Studio Trends validation pending; do not treat it as completed. Preserve the project purpose above; do not ask the creator to repeat already documented context.


### Previous checkpoint — supplied stills reviewed, before tag approval

Read `audits/changes/2026-12-18-n18-2-creator-supplied-media-review.md` for the full evidence and exact proposals. The creator supplied 12 stills (3 W, 2 Trurly Fierndship, 7 Triple Baka). A fresh per-video tag / visibility / category read was returned at `2026-12-18T18:35:00`, with no cache age. Visual review was complete and full proposals had been prepared at that checkpoint; creator approval and verified tag writes are documented in the later execution checkpoint below.

- W: archival source material is used as an associative montage. Proposal adds `archival footage` and `Internet Archive` to the existing 22 tags (24 total).
- Trurly Fierndship: cat model is identified by the creator as a caracal. Proposal removes `mushorts`, retains `karacal` verbatim, and keeps the title spelling (8 total). `#frienship` in the description is a separate possible typo, not included in the tag proposal.
- Triple Baka: source imagery includes the Teto / Miku / Neru trio; the creator describes the audio as an ambient cover of Lamaze-P's track. Proposal adds the three character names in English and Japanese, `ambient cover`, `ambient music`, `Blender 4.4.3` and `Triple Baka` (17 total). Do not misidentify the blue-haired story character as Miku or use private contextual identity as a public tag.

Do not write any tags until the creator approves each complete exact replacement list. After approval, make a fresh per-video read immediately before writing and verify each result independently. N17.1 remains open for screenshots / transcription of first-party Studio Trends cards. Never use vidIQ.


### Latest checkpoint — N18.2 media tag execution complete

All three creator-approved complete replacement sets were applied successfully as tags-only updates and independently verified by alternate non-aggregated per-video reads with exact set equality: W `5YdNlRgHuuk` **24/24**, Trurly Fierndship `B610CDVHkJY` **8/8**, Triple Baka `MK1-yavSP3k` **17/17**. Each first read-back returned the old cached list; no successful write was replayed. Only tags were changed; no titles, descriptions, categories, privacy, playlists or thumbnails were changed. Total quota cost was 150 units. Read the [execution log](audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md) for exact lists / timestamps and [media review](audits/changes/2026-12-18-n18-2-creator-supplied-media-review.md) for visual evidence.

**N18.2's three media-dependent cases are complete. N17.1 remains open** for first-party YouTube Studio → Analytics → Trends screenshots or transcribed cards for the query groups in its audit. Do not substitute channel-wide Analytics search terms. Keep N10 Batch 02 parked, do not replay any completed N01–N18 writes, and never use vidIQ.


### Latest priority — N17.1 Studio Trends validation

N18.2's approved W / Trurly Fierndship / Triple Baka tag replacements are complete; preserve them and do not replay writes. N17.1 is the current active priority. Read `audits/2026-12-18-n17-1-free-tag-demand-audit.md` and [public trend recheck](audits/changes/2026-12-18-n17-1-public-trend-recheck.md).

Current N17.1 records remain public and their tag counts remain 19 / 33 / 26. The 30-day per-video traffic read returned 1 YouTube Search view for the Teto cover; no Search row for The Mountain Remembers; no named source row for ZABIVER CITY. These tiny samples are not per-tag evidence. Public recheck: Teto topic activity remains visible; broad Ain't No Sunshine cover intent is competitive; Mount Fuji results are dominated by travel / climbing; Aokigahara examples lean toward horror / expedition; no reliable current YouTube-volume evidence for the Russian football-fan slang group. No tags changed.

**Next action:** obtain first-party YouTube Studio → Analytics → Trends screenshots or transcribed cards for these groups:
1. `Kasane Teto`, `重音テト`, `Ain't No Sunshine`, `Bill Withers cover`.
2. `Mount Fuji`, `Aokigahara`, `Fuji Five Lakes`, `Japan field recordings`.
3. `офник`, `забив`, `околофутбол`, `Russian football hooligan`.

For each search, capture any displayed country / language, date window, qualitative Audience interest, Top searches / Searched on YouTube, and useful Breakout videos / Recent videos. Record missing cards as “not shown”. YouTube Help states Trends' Top searches uses the channel audience and saved searches over 28 days; Audience interest is based on videos watched more than 1,000 times a week during the last 28 days and may be unavailable for some countries, languages or devices. Direct numerical Google Trends and signed-out autocomplete could not be independently retrieved in this session, and Studio cards are not available via Windsor.ai or Metricool. Do not call N17.1 complete without Studio evidence. Do not change any metadata without a separate exact proposal / approval. Never use vidIQ.


### Latest N17.1 checkpoint — Studio Analytics exports reviewed

Read [Studio Analytics export review](audits/changes/2026-12-18-n17-1-studio-analytics-export-review.md) and the updated [N17.1 audit](audits/2026-12-18-n17-1-free-tag-demand-audit.md). Creator supplied a 119-row current snapshot and several Analytics ZIP exports. Key recent channel-level figures (20 Nov–18 Dec): 306 views; YouTube Search 124 views / 40.5%, 1,943 impressions and 2.57% CTR; playlists 44 views / 14.4% but 40% of watch time. Search term detail shows 9 phrases / 37 views, dominated by Yubikiri Genman variants; remaining 87 Search views are not in visible term rows. None of the disclosed terms matches N17.1's three query groups.

Studio content records show Teto cover 3 views / 53 impressions / 1.89% CTR, The Mountain Remembers 5 views / 39 impressions / 2.56% CTR, and ZABIVER is not listed in the recent content rows. Those samples are too small and have no per-video traffic-source attribution. The latest 119-row CSV confirms completed N18.2 tags remain present: W 24, Trurly 8, Triple Baka 17, Showreel 20.

**N17.1 remains partially validated / Studio Trends gate open.** The supplied ZIPs are Analytics exports, not Trends cards. Obtain Studio → Analytics → Trends values or screenshots for the three query groups: Audience interest, Top searches / Searched on YouTube, and breakout / recent videos, with any visible country / language and date range. Do not infer hidden Search queries or re-open completed N18.2 changes. Never use vidIQ.


### N17.1 latest Studio Trends screenshot checkpoint — language scope

Read [Studio Trends landing review](`audits/changes/2026-12-18-n17-1-studio-trends-landing-review.md`). The creator supplied two Trends landing-page screenshots showing niche recommendations and above-usual-performing videos / Shorts. The Language filter is closed, so we cannot identify the selected language; the Russian UI locale does not mean the channel targets a Russian-speaking audience. The creator clarified that ELI LAB is **not oriented toward the Russian-speaking community**. Do not use Russian-language recommendations as the target benchmark. Continue with distinct **English and Japanese** query lanes. For ZABIVER, benchmark English / international terms (`Russian football culture`, `Russian football hooligan`, `offnik`, `Zabiver City`), while preserving Russian terms when they accurately describe the work.

These landing-page cards are useful niche discovery but do not show per-query Audience interest, Searched on YouTube / Top searches or Breakout results. Per-query Studio Trends validation remains open. The exact separate query lists and capture procedure are in the review log. No N17 metadata writes were made. Preserve the completed N18.2 changes. Never use vidIQ.


### Latest N17.1 platform action summary

Read [N17 YouTube action summary](`audits/changes/2026-12-18-n17-youtube-action-summary.md`). Current live metadata and playlist memberships were checked at 19:23 UTC. **No title / description / tag / category changes are recommended** for the three N17 videos.

- Ain't No Sunshine / Teto: 19 tags, Music category, one playlist (`Music / UTAU / Vocal Synth`), captions flag false. Candidate one additional placement: `Video Art / Experimental Film` (`PLLDIWztQf_Co`), not applied pending approval. Check Studio → Subtitles first.
- The Mountain Remembers: 33 tags, Music category, five relevant playlists, captions flag true. No tag or playlist change; verify actual track languages / provenance.
- ZABIVER CITY: 26 tags, Film & Animation, `ELIAS ADAMS Archive` only, captions flag true. Preserve English-facing metadata and original Russian cultural vocabulary; do not target the Russian-speaking Vocaloid community. Verify actual English / Japanese subtitle tracks.

Recent Studio source data: Search 40.5% of views, playlists 40.0% of watch time. This supports careful playlist navigation but does not prove a specific addition will increase views. N10 Batch 02 stays parked. No YouTube write was made. N17.1 still needs separate English / Japanese per-query Trends cards. N18.2 remains complete.


### Latest N17 playlist action — Teto cross-placement applied

Creator approved one additional playlist placement for `LhG2-rGY2eY` (Ain't No Sunshine / Kasane Teto). The write succeeded; independent per-video read-back confirms both `Video Art / Experimental Film` and the existing `Music / UTAU / Vocal Synth` memberships. No other fields or memberships changed. Exact pre-write / read-back times and playlist item ID: [execution log](audits/changes/2026-12-18-n17-teto-video-art-playlist-add-execution.md). This one-off action does not reactivate N10 Batch 02. Next: check Teto's captions in Studio (connector flag false), verify the published subtitle languages on The Mountain Remembers and ZABIVER, and continue separate English / Japanese Studio Trends cards. Preserve N18.2.


### N17.1 latest — new Research UI and subtitle evidence required

Read [Research and caption-status review](audits/changes/2026-12-18-n17-1-research-and-caption-status-review.md) before continuing. The Studio page shown by the creator is the new **Research** destination (Studio → Insights → Research), not the older Trends layout. Official filters include Videos / Shorts, `Watched by my viewers`, Outlier Score, Upload date, Views, Subscribers, Duration and Channel age. The screenshot's Language filter filters result language; it is not audience language. Use English / Japanese lanes and `Watched by my viewers` to isolate channel-audience overlap.

Latest connector caption flags at 19:50:47 UTC: Teto cover false, The Mountain Remembers true, ZABIVER true. The API exposes only a Boolean, no track languages/status/source/text/timing. Direct public video pages weren't accessible; no subtitle files/screenshots supplied. Obtain Studio → Subtitles track lists for the three videos, including languages and Published / Draft / In progress / automatic status; SRT/VTT downloads are preferred for content / timing review. Teto first; do not publish/replace anything without reviewing existing human-authored work and approval.

Public English / Japanese checks support retaining existing 19 / 33 / 26 tags. No N17 metadata changes recommended. Teto's previously approved Video Art playlist addition remains applied / verified. Preserve N18.2; N10 Batch 02 parked; never use vidIQ.


### Latest no-screenshot work — playlist coverage refresh

Read [public playlist coverage review](audits/changes/2026-12-18-public-playlist-coverage-review.md). Live Windsor.ai read at `2026-12-18T19:58:51`: 119 public videos; 75 have playlists, 44 do not. The older 55-item missing-playlist audit is stale: 11 prior candidates now have memberships, mainly through completed Shorts / thematic playlist work; no new unassigned item appeared. The current audit has been reconciled.

High-confidence proposed placements (all approval-gated, none applied): nature (2019) → Video Art / Experimental Film; Evocation Turtur → Performance / Installation; Triple Baka → Video Art / Experimental Film + CGI / 3D / Computer Art; Kuleshov Effect → Video Art / Experimental Film; Kill Nozi → Video Art / Experimental Film; coryx tetraque → Sound Art / Experimental Audio; REBIRTH → Video Art / Experimental Film + CGI / 3D / Computer Art; W → Video Art / Experimental Film; Miku birthday tribute → Music / UTAU / Vocal Synth. The report includes all 44 IDs and a lower-confidence tier. No playlist writes made.

Channel About currently reads well and no change is recommended. The three N17 title / description / tag / category sets remain unchanged. Creator will handle subtitles and covers personally; do not ask for or attempt subtitle / thumbnail tasks. N18.2 and the approved Teto playlist addition remain preserved. N10 Batch 02 remains parked. Never use vidIQ.


### Latest continuation checkpoint — 19 December 2026

Read [Shorts companion-link execution](audits/changes/2026-12-19-shorts-companion-links-execution.md) and the updated [companion-link recheck](audits/changes/2026-12-18-shorts-companion-link-recheck.md). Both creator-approved description additions have been applied and independently verified:

- `_fpZ53gjZJ0` `ｒｅａｌ　ＴＥＴＳＴＥＲ` → `73vCFQFnsBs` with the exact line `Full performance: https://www.youtube.com/watch?v=73vCFQFnsBs`.
- `oEGjDnbaNYk` `Kasane Teto – Teto? (Official Video)` → `dMIQJYp796A` with the exact line `Full music video: https://www.youtube.com/watch?v=dMIQJYp796A`.

Each original description was read immediately before its own write; only `description` was updated; independent read-backs confirmed the appended link and unchanged original text. Total quota: 100 units. Do not repeat either write.

The playlist shortlist is still approval-gated; no playlist additions were made in this action. Sergaj remains held pending creator confirmation; Serval remains unlinked. Subtitle tracks and covers are creator-handled; do not request screenshots or attempt caption / thumbnail changes. Preserve N18.2 and the already verified Teto Video Art cross-placement. N10 Batch 02 remains parked. Continue excluding vidIQ.


### Latest continuation checkpoint — 19 December 2026: older catalogue metadata screen

Read [older public catalogue metadata screen](audits/changes/2026-12-19-legacy-catalogue-metadata-screen.md). Metadata-only screening used the connector snapshot `2026-12-18T23:40:42Z`: 202 records total, 119 public, 44 unlisted and 39 private. Review findings are limited to the public 119. No screenshots / source media were inspected and no YouTube writes were made.

Main findings:
- 15 public videos contain old generic promotional / payment footers. Preserve all work-specific release metadata, artist / label / collaborator credits and historical source links; only the generic footer is proposed for removal. The exact batch remains approval-gated.
- `WZVXwfq9-GM` has a separate smaller legacy contact footer, without the payment reference; review separately.
- `LqmzfxUYRPI` has stale “I will provide more information soon” wording; `4iDHaZ6RXg4` has only `1_01`. Do not invent replacement descriptions; request creator context if these are to be expanded.
- `xpfjvoySHk8` is a high-confidence category-only candidate: music video currently categorized Comedy, with the longer companion categorized Music. No change applied. `997vBAqNjm0` remains a medium-confidence Film & Animation vs Comedy question and should not be changed without creator judgment.

Exact IDs, current fields, rationale and safe cleanup boundaries are in the report. Do not make any public edit until the creator approves the exact video / field / replacement set. Do not overwrite historical ELIAS ADAMS identity or release credits, or treat short / poetic descriptions as errors. The two approved Shorts description links remain applied / verified; the Teto Video Art playlist cross-placement and N18.2 remain intact. Playlist shortlist is still separately approval-gated. Subtitle tracks and covers are creator-handled; do not ask for screenshots. N10 Batch 02 remains parked. Continue excluding vidIQ. Stay on `main`.


### Exact legacy footer cleanup preview — 19 December 2026

Read [legacy footer cleanup preview](audits/changes/2026-12-19-legacy-footer-cleanup-preview.md). Of the 15 public videos with old promotional / payment footers, exact replacement descriptions are prepared for 12 whose existing work / release text can be preserved while trimming only the generic footer. Three would become empty and are held: `zmMRJ03uvOI`, `kzXCImPNeTk`, `LKpVG9MCpA8`. Separate social / contact case `WZVXwfq9-GM` is not included.

The preview also includes a category-only candidate for `xpfjvoySHk8` Comedy → Music; `997vBAqNjm0` is still a judgment call. **Nothing has been published.** Obtain approval for the exact 12 full description replacements and the category change separately before writing. If approved, immediately reread each affected video and update one item at a time, with independent read-back. Preserve all historical label / release / collaborator / source metadata. Do not repeat already completed Shorts links. Continue to keep the playlist shortlist approval-gated, captions and covers owner-handled, N10 Batch 02 parked, and vidIQ excluded.


### Latest continuation checkpoint — 19 December 2026: legacy footer cleanup completed

Read [legacy footer cleanup execution](audits/changes/2026-12-19-legacy-footer-cleanup-execution.md) and the updated [exact description values](audits/changes/2026-12-19-legacy-footer-cleanup-preview.md). The creator approved the complete 12-item batch; all 12 description-only replacements were applied and independently read-back verified. The standalone period separator immediately before the boilerplate was removed with the generic footer. Historical ELIAS ADAMS identity, label / release details, BAOS credits, track listings, collaborator references and source links were retained.

12 completed IDs: `ZmDWPp12Pak`, `Vs-0XkFOY_c`, `qn902QYS6ik`, `GdSdsJz1VAc`, `_9U7qgEkcpA`, `3oamvbU_wmE`, `25iX75ntROo`, `nWsUhtZun9g`, `RRhBiiKcAIE`, `lq6aIPjuTcw`, `OJjkh9s5bpw`, `155inL5YMjI`. Quota cost: 600 units. Do not repeat these writes.

Held unchanged: `zmMRJ03uvOI`, `kzXCImPNeTk`, `LKpVG9MCpA8` (would become empty descriptions); `WZVXwfq9-GM` separate social/contact case. Category suggestions remain separate and unapproved: `xpfjvoySHk8` Comedy → Music; `997vBAqNjm0` Comedy → Film & Animation. Playlist shortlist remains approval-gated and untouched. Creator handles subtitles and covers; do not request screenshots or attempt caption / thumbnail work. Preserve completed N17 / N18.2 and approved Shorts companion links. N10 Batch 02 remains parked. Continue excluding vidIQ; stay on `main`.


### Latest checkpoint — 20 December 2026: next milestone tranche

Read [the 20 December next-milestone tranche and evidence boundary](audits/changes/2026-12-20-next-milestone-tranche-and-evidence-boundary.md). Continue from the repository's `main` branch. The latest historical full-catalogue baseline remains 19 December; the Windsor.ai trial now explicitly refuses requests older than its 30-day history window, so do not claim a fresh full catalogue or treat cached aggregate counts as current.

Next assistant-executable work is source-grounded editorial review / draft preparation only: Tetopocalypsis Gallery Version placeholder-description proposal; the remaining sparse-description queue against the bilingual *Moving Image Works* catalogue; separate WZVXwfq9-GM footer review; and individually scoped category decisions. No public writes without exact individual approval and immediate pre-write reread.

DVAR still requires actual source media; Minin-Serval still requires creator-confirmed Gen-2 / Luma product and process history; N17.1 still requires per-query Studio Research cards. Do not re-open completed work, activate N10 Batch 02, use vidIQ, edit creator-managed captions / covers / Japanese localisations, or infer facts from metadata alone.


### Latest checkpoint — 20 December 2026: sparse-description review advanced

Read [the 20 December source-grounded sparse-description review](audits/changes/2026-12-20-sparse-description-review-tetopocalypsis-postman.md). It verifies Tetopocalypsis against the creator's English / Russian *Moving Image Works* catalogues and the canonical archive records. A narrow replacement for the temporary placeholder is ready but **not submitted**. The review also prepares a separate one-line factual cleanup for The Postman, whose catalogue entry gives only “2022 / Short video work / No comments” while its current description repeats the title. All other reviewed sparse cases remain unchanged where no supported synopsis exists or text may be intentional. No YouTube writes were made; the two draft decisions require separate approval.


### Execution checkpoint — 21 December 2026: Tetopocalypsis description applied

The creator approved and the assistant applied the exact Tetopocalypsis description for `LqmzfxUYRPI`. Immediate pre-write read: `2026-12-20T22:44:29Z`; write succeeded; independent post-write read: `2026-12-20T22:44:36Z`; exact description equality passed. Public state, title, 25 tags and Film & Animation category are unchanged. Read [the execution log](audits/changes/2026-12-21-tetopocalypsis-description-execution.md). Do not repeat this write.

The Postman (`iegoR8KeFcc`) revised replacement `A short fashion study made at art school in 2022.` was approved and submitted as a description-only update on 21 December. The action returned success, but the immediate connector read-back was the cached pre-write snapshot; independent persisted-state verification remains pending. See [the execution log](audits/changes/2026-12-21-postman-description-execution.md). Do not replay the write.


### The Postman proposal refined — 21 December 2026

Creator-provided context clarifies that `iegoR8KeFcc` (`The Postman / Почтальон`) was a fashion study made at art school. The revised proposal in [the sparse-description review](audits/changes/2026-12-20-sparse-description-review-tetopocalypsis-postman.md) is `A short fashion study made at art school in 2022.` This remains draft-only; do not write it to YouTube without explicit approval of the exact full text and a fresh immediate pre-write read.


### Execution checkpoint — 21 December 2026: The Postman description update accepted

The creator approved `A short fashion study made at art school in 2022.` The description-only update action returned success. Immediate post-write `get_data` returned the same pre-write `data_fetched_at=2026-12-21T00:49:42Z` and previous description, so independent verification remains pending cache refresh or direct Studio inspection. Read [the execution log](audits/changes/2026-12-21-postman-description-execution.md). Do not replay the successful write.


### Latest continuation — 26 December 2026: N19 Archive Discovery & Audience Navigation

Start with [N19 audit](audits/2026-12-26-n19-archive-discovery-navigation.md) and the [milestone register](audits/2026-12-18-milestone-register-and-handoff.md).

- The current connected snapshot reports 330 subscribers, 44,761 views and 116 public videos. The deduplicated video-level query returned 118 unique Public IDs across 249 playlist rows, so reconcile the two-count discrepancy before using aggregate coverage figures.
- Nineteen playlistless video IDs were identified. Begin with `73vCFQFnsBs` (Kasane Teto cooking performance), then inspect Muscarine 421N, Creative Search for ELIAS ADAMS, The Postman and Khlopko's Uprising. Do not make playlist or metadata changes without an exact proposal and explicit approval.
- The channel description remains unchanged. Preserve historical aliases, Japanese/source-language metadata and intentional sparse / poetic text.
- The Postman description update is now independently verified by a fresh 26 December read; do not repeat it.
- Keep N10 Batch 02 parked; do not use vidIQ; captions, covers and Japanese localisations remain creator-managed.


### N19 execution checkpoint — 26 December 2026, 15:08 UTC

- A fresh ungrouped public-video query returned 118 unique video IDs / zero duplicates; the channel aggregate still reports 116. The mismatch is confirmed as a source-level disagreement, not playlist duplication. It remains open pending direct YouTube Studio / Data API verification.
- First exact playlist proposal, not executed: add `73vCFQFnsBs` (Kasane Teto Cooking Performance) to `PLdqz7NYK4oF4` (Music / UTAU / Vocal Synth). Wait for explicit approval before write.
- See [N19 audit](audits/2026-12-26-n19-archive-discovery-navigation.md).


### N19 latest execution — 26 December 2026

The creator approved and the playlist-add action returned success for `73vCFQFnsBs` → `PLdqz7NYK4oF4` (Music / UTAU / Vocal Synth). Pre-write read confirmed no membership. The returned playlist-item ID is `UExkcXo3TllLNG9FNC5FMDhGQ0Q2RkFCQTc1`; use the full ID in the N19 audit. Immediate read-back remained cached at the pre-write state, and force-refresh is not available on the connected plan. Do not repeat the write; persisted membership verification remains pending. Continue with the next candidate, `25iX75ntROo`, as a review-only task and obtain separate approval before any write. Inventory discrepancy 116 vs 118 remains unresolved.


### N19 candidate 2 review — 26 December 2026

`25iX75ntROo` (Muscarine 421N Synthesizer Review & Unboxing) reviewed; exact recommendation is to leave it unassigned. Existing playlists do not have a clear gear-review / instrument-demo lane, and creating one for a single upload is not justified. No YouTube write made. Next candidate for separate review: `OJjkh9s5bpw` (Creative Search for ELIAS ADAMS). See N19 audit.


### N19 candidate 3 proposal — awaiting explicit approval

Exact proposal: add `OJjkh9s5bpw` (`Creative Search for ELIAS ADAMS`) to `PLaxbt4XxsbdY` (`ELIAS ADAMS Archive`). The video's 2017 first-person description is a historical project update about preparing an ELIAS ADAMS album and OSM material; the archive playlist is a direct identity / provenance fit. No write has been made. Do not execute until the creator approves this exact assignment. See N19 audit.


### N19 latest — Candidate 3 playlist action submitted

Approved exact placement `OJjkh9s5bpw` → `PLaxbt4XxsbdY` (Creative Search for ELIAS ADAMS → ELIAS ADAMS Archive) was executed successfully by the playlist-add action. Returned item ID: `UExheGJ0NFh4c2JkWS5GM0Q3M0MzMzY5NTJFNTdE`. Pre-write read confirmed no membership; immediate post-write read remained cached at null, so independent persisted-state verification is pending. Do not repeat the write. Full log: `audits/changes/2026-12-26-n19-candidate-3-playlist-add-execution.md`.


### N19 candidate 4 — The Postman playlist placement

Approved and executed as part of playlist batch B. A fresh no-cache-age membership read confirms `iegoR8KeFcc` is in `PLLDIWztQf_Co` (`Video Art / Experimental Film`). No other metadata or playlist changes were made. See `audits/changes/2026-12-26-n19-playlist-batch-b-execution.md` and the consolidated membership verification in the N19 audit.


### N19 next approval batch — five playlist additions

Awaiting approval for this exact set: `iegoR8KeFcc` → `PLLDIWztQf_Co` (The Postman → Video Art / Experimental Film); `3VlOyJrGz9I` → `PLLDIWztQf_Co` (Afterparty); `w5zqAkpGa_c` → `PLLDIWztQf_Co` (Found Tape); `4iDHaZ6RXg4` → `PLLDIWztQf_Co` (1 — Experimental Video Study); `GdSdsJz1VAc` → `PLTqyN8Eyoqjs` (Micen — Breakfast → Sound Art / Experimental Audio). No metadata changes or other side effects. Execute only after explicit batch approval; before/after read each item individually. User prefers grouped approvals rather than per-item asks. Khlopko's Uprising and When Fulfilled Wishes Disappoint Us remain held. Full proposal: N19 audit Section 13.


### N19 latest — playlist batch B action results

The creator approved all five additions as one batch. Each candidate was checked immediately before writing and was unassigned. All five playlist-add calls returned success; immediate connector read-backs did not show the memberships, so persisted-state verification is pending. Do not replay any of the five operations. Full record, including returned playlist-item IDs: `audits/changes/2026-12-26-n19-playlist-batch-b-execution.md`. No metadata or unrelated playlist changes were made.


### N19 historical checkpoint — seven prior playlist additions verified; Batch C proposal

Fresh no-cache-age connector read at `2026-12-26T15:28:17` confirmed all seven prior playlist additions. The Batch C proposal recorded here was subsequently approved and submitted; see the later execution checkpoint below. The current public inventory was 118 unique IDs / 12 unassigned, with the 116 channel aggregate discrepancy still unresolved at that time.


### N19 latest — Batch C submitted

Batch C was approved and executed. `B610CDVHkJY` → `PLOhCOszzwHGo` is independently verified. Tag-update action calls returned success for `B610CDVHkJY` and `25iX75ntROo`, but follow-up no-cache-age read still showed the old lists. Do not repeat the tag writes; persisted tag verification remains pending. Muscarine 421N remains unassigned. Full submitted payloads / returned results: `audits/changes/2026-12-26-n19-batch-c-execution.md`. No other fields were changed.


### N19 latest — held-video provenance and mass SEO fit review

Ten held videos were checked against the archive source records and current YouTube metadata. All ten remain source-only (`canonicalWorkId: null`); six have provisional candidate slugs. No public YouTube changes were made. Actual video playback review is still required: web access could not open YouTube watch/embed pages and all ten report no caption track.

Critical note: Khlopko's live historical description states “Khlopko Kosolap” as fact, but I. I. Smirnov (1951) argues this identification is unsupported and derived from Karamzin; R. G. Skrynnikov (1985) reviews the disputed historiography. The Mushrooms video is archive-linked to `Niesamowita Szkoła Pana Magnesa` / Kraina Grzybów parody context, not a cooking tutorial. Doshirak Thief 2 has product-history copy instead of a synopsis. CAKELINK! and ASMR Nuggets show public rows but zero duration / views and need availability checks.

Catalogue-wide SEO metadata scan: 118 unique public IDs, no blank descriptions or tag lists, four legacy boilerplate descriptions, two zero-duration records, 87 without caption tracks, 13 titles >70 chars, 14 descriptions <80 chars. Preserve exact-case `Cakelink` tag (23 occurrences); do not bulk prune. Last-30-day search terms and the limits of current analytics access are in the report.

Next step: actual source-media inspection, then one grouped approval batch for supported description/category/playlist/tag proposals. Detailed report: `audits/changes/2026-12-26-n19-held-video-provenance-and-mass-seo-review.md`.


Media-manifest follow-up: `eli_lab-archive/data/media.json` has no staged-media entries for the ten held source-only records; none has a canonical media folder in that manifest. Source-media inspection therefore needs creator-supplied video files or representative source stills / exports before content-level metadata changes can be proposed.



### N19 creator-confirmed provenance correction — 26 December 2026

The creator clarified the actual content and intent of the held videos. This supersedes earlier speculation in the first provenance pass. In particular, **Khlopko's Uprising is humorous physical comedy and intentional wordplay around хлопок (a clap); its historical description is comic misdirection. The earlier historical-correction proposal is withdrawn.** Other confirmed identities: When Fulfilled Wishes Disappoint Us is an abstract CGI meme with the phrase spoken in-video; Doshirak Thief 2 is a remake/iteration of Part 1 (`WAwkahwQRYg`, currently unlisted); Magnetic Demon is an MV for the creator's discontinued side project; tensh1 is an ELI track demo featuring Muscarin; EYES SEQUE is filtered recorded-eye imagery with strange sound; Mushrooms is an homage to Kraina Grzybów / `Niesamowita Szkoła Pana Magnesa`. ASMR Nuggets is unpublished and no longer wanted in the public collection; no privacy/deletion action was taken. The meaning of the creator's note that CAKELINK! “doesn't even appear in videos” remains unclear.

The archive source data now records creator-confirmed context and the Doshirak Part 2 → Part 1 relation in `eli_lab-archive/data/video_context.json`, `data/video_relations.json` and `data/video_candidates.json`. No canonical work dossier was invented. Detailed correction and proposed metadata copy are in `audits/changes/2026-12-26-n19-held-video-provenance-and-mass-seo-review.md`.

**Pending decision:** whether ASMR Nuggets should become private or unlisted. Do not delete it or change visibility until the creator confirms. No YouTube metadata or privacy writes have been made.


### N19 execution checkpoint — 26 December 2026: held-video descriptions and ASMR privacy

The creator approved the six held-video description drafts and requested ASMR Nuggets be unlisted. Seven YouTube write actions succeeded and were independently read-back verified: `kzXCImPNeTk` → unlisted; descriptions updated for `NpxvC5esJHI`, `zLqJ2I8nlPg`, `lq6aIPjuTcw`, `-0PSfYzfCto`, `3oamvbU_wmE` and `RRhBiiKcAIE`. No titles, tags, categories, thumbnails, captions, localisations or playlist memberships changed. Khlopko's intentional historical joke description remains untouched. ASMR Nuggets was not deleted. Do not repeat these writes. Full exact payloads and read-back results: `audits/changes/2026-12-26-n19-held-video-approved-metadata-execution.md`.

CAKELINK! (`zmMRJ03uvOI`) remains untouched; clarify whether the creator intended a privacy change as well as what “doesn't even appear in videos” means. DVAR (`LKpVG9MCpA8`) still requires actual source-media inspection. Do not claim the ten-video audiovisual review is complete.
