# eli_lab — YouTube Content Lab

A versioned research and optimization workspace for the eli_lab YouTube channel.

This repository tracks video content, metadata, discoverability, channel navigation, analytics, audience behavior and controlled publishing experiments. **All cover artwork and thumbnail design are owned by the channel creator.** This workspace does not generate, edit or replace thumbnails.

## Project purpose — why this work exists

ELI LAB is an artist-led, multidisciplinary practice and a living archive, not a single-genre SEO channel. The purpose of this work is to make each piece easier to find, understand and enter, then create honest routes between related works, versions, projects, collaborators, places, techniques and periods of the practice.

Discoverability is useful when it helps the right audience encounter the actual work. It must not turn the work into generic keyword bait, flatten distinct media into one genre, rewrite the artist's voice, or erase historical context. Metadata, playlists and channel navigation are an index into the practice—not a substitute for the work itself.

Protect the things that make the archive meaningful: canonical titles and aliases; Japanese, Russian and other source-language forms; collaborators and credits; dates, provenance and archive identifiers; genuine influences and cultural references; deliberate poetic language and fictional worlds; experimental methods and unfinished states. Where context is not known, leave it unresolved instead of inventing an answer.

The creator owns artistic judgement, visual identity and every cover / thumbnail. This workspace supports the research, metadata, structure, navigation and measurement around the work. Growth is a useful outcome, but not the governing purpose: optimize for accurate discovery, meaningful audience pathways and a coherent record of the practice.

## Working split

### Channel creator owns

- All thumbnail / cover artwork and visual design decisions.
- Final artistic judgement over how each work is presented visually.
- Approval of public changes.

### Assistant supports

- Video and channel content audits.
- Japanese / English title strategy and localization.
- Descriptions, credits, links, hashtags and tags.
- Video language, translated metadata and caption / subtitle review where supported.
- Category, playlists, cards, end screens and channel homepage structure.
- Content organization, series naming, archive structure and cross-linking.
- Analytics, search terms, traffic sources, retention and subscriber conversion.
- Experiment design, read-only measurement and documenting conclusions.
- Applying explicitly approved public metadata / settings through connected integrations when the relevant write operation is available.

## Operating principles

- Preserve each work's identity; optimize without flattening a multidisciplinary channel into one genre.
- Keep Japanese titles and terminology accurate. Use English localization where it helps international discovery.
- Prefer precise metadata over tag stuffing. Tags are supporting context, not the primary discovery lever.
- Make content changes in controlled batches and record exact before / after values.
- Separate observational reports from randomized tests.
- Record reporting dates, traffic sources, sample sizes and data caveats.
- Never publish, alter metadata, playlist membership or other public settings without explicit approval for the specific change.
- Do not generate, modify, upload or replace thumbnails; the creator supplies and manages all covers.
- Never store credentials, API tokens, private viewer data or personally identifying audience data.

## Repository structure

```
experiments/
  2026/
    EXP-001-sayonara-mo-naku/
      README.md
      metadata-proposal.md
      metrics-baseline.md
      reviews/
      changes/
    EXP-002-minimal-cover/
      README.md
visual-systems/
  minimal-cover-exploration.md
workflows/
  experiment-lifecycle.md
  metadata-review-checklist.md
  channel-content-audit.md
data/
  README.md
```

## Current work

### EXP-001 — さよならもなく / Without Farewell

- Video: https://www.youtube.com/watch?v=rVqvWdMbQkU
- Title, description and 22 tags were updated and verified on 2026-12-18.
- Current category, public status, captions availability and existing playlist memberships were preserved.
- Thumbnail artwork is creator-owned and outside assistant scope.
- Next work: observe metadata performance, verify caption language / localization and review video navigation elements where tools allow.

Approved metadata and playlist work is documented across N01–N10 and the earlier Shorts / localization batches. N09 is metadata-level complete (13/13 approved tag updates verified); N10 Batch 01's 21 playlist additions are applied and verified by an independent playlist-centric read. N10 Batch 02's 40-add proposal is parked at creator direction and has not changed YouTube. N17 Batch 01's approved recent-upload metadata updates are complete and read-back verified: 19 tags for the Teto cover, 33 tags for The Mountain Remembers, 26 tags for ZABIVER CITY, plus the approved ZABIVER opening-description edit. The first-pass N17.1 research-only tag audit is complete. It found current topic momentum for Kasane Teto, broad but crowded Mount Fuji demand, Aokigahara interest with mostly mismatched horror / exploration intent, and insufficient YouTube demand evidence for ZABIVER's slang tags. All live tag sets remain unchanged. First-party Studio Trends validation is pending. See the [N17.1 free tag-demand audit](audits/2026-12-18-n17-1-free-tag-demand-audit.md), [N17 review](audits/2026-12-18-new-upload-seo-review.md), [execution record](audits/changes/2026-12-18-n17-recent-upload-seo-batch-01-execution.md), and [milestone register](audits/2026-12-18-milestone-register-and-handoff.md). The creator's 119-row export snapshot is preserved at [data/snapshots/2026-12-18-eli-lab-channel-export.csv](data/snapshots/2026-12-18-eli-lab-channel-export.csv). Use [CONTINUE-IN-NEW-CHAT.md](CONTINUE-IN-NEW-CHAT.md) to resume in another chat.


**N18.1 — Channel Keywords & Vocal Synth tag architecture:** first-pass live catalogue review and creator-supplied Studio baseline capture are complete in [N18.1 audit](audits/2026-12-18-n18-channel-keywords-and-vocal-synth-tag-audit.md). The creator confirms the approved 454-character Channel Keywords set and four-tag identity-only Upload defaults set are saved in Studio; the integrations cannot independently read those settings. Six video-level correction groups are applied and read-back verified: Kagamine Rin spelling; removal of an inaccurate Vocaloid tag from an original UTAU work; Teto-only corrections on two Teto videos; and source / producer credit plus Teto-only metadata for the Fukkireta main / karaoke pair. Their execution logs remain linked in the N18.1 audit. **N18.2** removed erroneous spaced / concatenated channel-name tag variants from 32 public videos while preserving `eli_lab`; all 32 were read-back verified. The Showreel 2024 (`kUCLW8sF78U`) 20-tag replacement has now been explicitly approved, applied and independently read-back verified; the unsupported `controversial content` tag was removed. Only tags changed; category `Music` remains untouched for separate review. Follow-up review of the 119-public-video catalogue covered experimental film, CGI, sound art, performance, animation / video art and archive / historical families. W, Trurly Fierndship and Triple Baka received creator-supplied stills and direct context; all three approved tag replacements have been applied and exact-set verified. DVAR – Ko Ki Ki and Fighting Postmodernism (Official Basil Anniversary Video) remain held where further media review is needed. The follow-up inventory was cached at 2026-12-18 16:36 UTC; the connector trial does not support on-demand refresh, so a fresh immediate pre-write read remains mandatory for future changes. See the [N18.2 catalogue-family audit](audits/2026-12-18-n18-2-non-vocal-synth-catalogue-audit.md), [follow-up review log](audits/changes/2026-12-18-n18-2-catalogue-family-follow-up-review.md), [Showreel execution log](audits/changes/2026-12-18-n18-2-showreel-2024-tags-execution.md), [global cleanup log](audits/changes/2026-12-18-n18-channel-name-variant-cleanup.md), and [N18.2 continuation prompt](prompts/2026-12-18-n18-2-youtube-continuation-no-vidiq.md). vidIQ remains excluded; Windsor.ai and Metricool are the connected YouTube integrations. N17.1's manual YouTube Studio Trends validation remains pending.


**Latest checkpoint — 18 December 2026:** W, Trurly Fierndship and Triple Baka have completed visual review and all three creator-approved tag replacements have been applied and independently verified with exact set equality (24 / 24, 8 / 8 and 17 / 17). Only tags changed; all other public metadata remains untouched. See the [media review log](audits/changes/2026-12-18-n18-2-creator-supplied-media-review.md) and [execution log](audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md). N17.1 remains open pending creator-supplied YouTube Studio → Analytics → Trends cards.

See [EXP-001](experiments/2026/EXP-001-sayonara-mo-naku/README.md).

## Status vocabulary

| Status    | Meaning                                     |
| --------- | ------------------------------------------- |
| proposed  | Prepared for review; no public changes      |
| approved  | Explicitly approved by the channel owner    |
| applied   | Confirmed successful platform write         |
| measuring | Change is live; data collection in progress |
| concluded | Results reviewed and decision recorded      |
| archived  | Experiment closed; retained for reference   |


**Current priority — N17.1 Studio Trends validation:** public evidence was refreshed on 18 December 2026; the existing N17 tag sets (19 / 33 / 26) remain unchanged. The 30-day video-level Analytics sample is too small to infer tag performance. Teto topic activity remains visible, Mount Fuji / Aokigahara search results skew toward travel / horror intent, and no reliable current YouTube volume evidence was found for ZABIVER's Russian slang group. The remaining gate is first-party Studio → Analytics → Trends cards for the three query groups. See [N17.1 audit](audits/2026-12-18-n17-1-free-tag-demand-audit.md) and [public recheck](audits/changes/2026-12-18-n17-1-public-trend-recheck.md). N18.2 remains complete and must be preserved.


**N17.1 Studio Analytics evidence received (18 December 2026):** Studio reports 124 YouTube Search views out of 306 channel views in the recent period (40.5%), while playlists generate 40% of watch time from 14.4% of views. Visible channel-wide search terms are led by the Yubikiri Genman family; none of the disclosed phrases matches the three N17.1 candidate groups. The latest 119-row snapshot also confirms all completed N18.2 tags remain present. This is first-party Analytics evidence, not the Studio Trends cards; N17.1 remains partially validated with the Trends gate open. See [Studio export review](audits/changes/2026-12-18-n17-1-studio-analytics-export-review.md).


**N17.1 Trends scope correction:** creator supplied two Studio Trends landing-page screenshots. The overview shows mixed-language niche recommendations; the visible Language filter is closed, so no current selection can be inferred. ELI LAB is not oriented toward the Russian-speaking community. Continue N17.1 in separate English and Japanese lanes; use English / international context for ZABIVER CITY rather than Russian-language community recommendations. The landing page is not itself a per-query search validation. See [Studio Trends landing review](audits/changes/2026-12-18-n17-1-studio-trends-landing-review.md). N17.1 remains open; all N18.2 tag changes remain preserved.


**N17 YouTube action summary:** no title, description, tag or category changes are recommended for the three N17.1 videos. The Teto cover is a candidate for one additional `Video Art / Experimental Film` playlist placement and requires a Studio Subtitles check (connector reports no captions); The Mountain Remembers already has five relevant playlists; ZABIVER remains correctly indexed in ELIAS ADAMS Archive and should not be shifted toward a Russian-language target audience. No YouTube writes were made. See [N17 YouTube action summary](audits/changes/2026-12-18-n17-youtube-action-summary.md). N17.1's English / Japanese Studio Trends validation remains open.


**N17 approved playlist action:** Ain't No Sunshine / Kasane Teto (`LhG2-rGY2eY`) was added to `Video Art / Experimental Film` after explicit approval. Independent read-back confirms it remains in `Music / UTAU / Vocal Synth` as well. No other field or playlist changed. See [execution log](audits/changes/2026-12-18-n17-teto-video-art-playlist-add-execution.md). N10 Batch 02 remains parked; N17.1 Studio Trends / subtitles validation remains open.


**N17.1 current Research / subtitle gate:** YouTube's updated desktop experience now calls the old Trends destination **Research**. Continue with separate English / Japanese query lanes and the `Watched by my viewers` filter; the visible Language filter constrains result language, not the audience. The current connector reports caption flags Teto=false, The Mountain Remembers=true, ZABIVER=true, but cannot identify track languages / status. Studio Subtitles screenshots or SRT/VTT downloads are still needed. See [Research and caption-status review](audits/changes/2026-12-18-n17-1-research-and-caption-status-review.md). No metadata change recommended; preserve completed N18.2.


**Playlist coverage refresh (18 Dec 2026):** latest live membership read finds 44 / 119 public videos without playlist membership, down from the earlier audit's 55; 11 prior queue items now have memberships. See [current playlist coverage review](audits/changes/2026-12-18-public-playlist-coverage-review.md) for all current IDs and an approval-gated semantic shortlist. The strongest fits are nature (2019), Evocation Turtur, Triple Baka, Kuleshov Effect, Kill Nozi, coryx tetraque, REBIRTH, W and the Miku birthday tribute. No playlist changes were made. Subtitle tracks and covers are owner-handled; N10 Batch 02 remains parked.


**No-screenshot catalogue work:** current public playlist inventory is 44 / 119 unassigned (11 items from the older 55-video queue now have placements). The two approved Shorts-to-full-work description links are published and independently read-back verified: `_fpZ53gjZJ0` → `73vCFQFnsBs` and `oEGjDnbaNYk` → `dMIQJYp796A`. See [playlist coverage review](audits/changes/2026-12-18-public-playlist-coverage-review.md), [Shorts companion-link recheck](audits/changes/2026-12-18-shorts-companion-link-recheck.md) and [execution log](audits/changes/2026-12-19-shorts-companion-links-execution.md). A metadata-only screen of the 119 public videos identified 15 old promotional / payment footers, two explicit description placeholders and category review candidates. The creator approved and the assistant applied 12 exact description-only footer removals; all 12 were independently read-back verified. Three boilerplate-only records remain held. See [older catalogue metadata screen](audits/changes/2026-12-19-legacy-catalogue-metadata-screen.md), [applied description values](audits/changes/2026-12-19-legacy-footer-cleanup-preview.md) and [execution log](audits/changes/2026-12-19-legacy-footer-cleanup-execution.md). Playlist suggestions remain separately approval-gated; no new playlist additions were made. The creator handles subtitle tracks and covers personally; caption and thumbnail tasks are excluded.


**Latest continuation — 19 December 2026:** REBIRTH's creator-approved metadata update was accepted by YouTube, but independent read-back remains pending because Windsor.ai returns the cached pre-write snapshot. Japanese localisation is creator-managed through language-specific YouTube metadata; keep the default description English-only and do not touch the manually prepared Japanese localisation. The current public catalogue has 118 public videos, 95 with playlist membership and 23 unassigned. Four source-grounded Video Art / Experimental Film placements and three category-only corrections are prepared for approval; no new playlist or category changes have been made. See [current public catalogue coverage and category review](audits/changes/2026-12-19-public-catalogue-coverage-and-category-review.md) and the [current milestone handoff](audits/2026-12-18-milestone-register-and-handoff.md). DVAR media review and Minin-Serval production-tool confirmation remain open; vidIQ stays excluded.

**REBIRTH verification update (19 December 2026):** the connector cache refreshed at 02:41:44Z. The approved new title and exact 22-tag set are independently read-back verified; the primary description remains the original English-only text with chapter markers and credits intact. No Japanese text was appended to the primary description, and the manually managed YouTube Japanese localisation was not touched. This supersedes the earlier pending-verification caveat. See [N18.2 execution review](audits/changes/2026-12-18-n18-2-catalogue-family-follow-up-review.md).

**Approved catalogue batch completed (19 December 2026):** Winter Tale, Spring Tale, Baron and Insomnia were added to `Video Art / Experimental Film`; independent playlist-centric read-back verifies all four. geztålt — Sergaj and Micen — Breakfast categories changed to Music; EWP Project changed to Film & Animation; independent video-filtered read-back verifies all three. The unfiltered catalogue recount remains cached at its pre-write 95 assigned / 23 unassigned snapshot, so 99 / 19 is a derived working total, not a refreshed aggregate. See [execution audit](audits/changes/2026-12-19-public-catalogue-coverage-and-category-review.md) and [handoff](audits/2026-12-18-milestone-register-and-handoff.md).

**N19 — Archive Discovery & Audience Navigation (26 December 2026):** latest public inventory: 249 playlist rows / 118 unique public video IDs / 12 previously unassigned IDs; the separate channel aggregate remains 116, so the two-record discrepancy is still open. Seven prior playlist additions and the Trurly Fierndship CGI / 3D playlist placement have independent fresh membership verification. The two Batch C tag writes returned success but remain unverified in fresh read-back; do not repeat them. Ten remaining held videos have received a metadata/provenance and SEO fit review, but all remain held pending actual source-media inspection. Catalogue-wide scan: no blank descriptions or tag lists, four legacy boilerplate descriptions, two zero-duration records, 87 videos without caption tracks, 13 titles over 70 characters and 14 descriptions under 80 characters. Exact-case `Cakelink` is preserved. The creator has since clarified the held-video context; Khlopko's historical description is intentional humorous misdirection, not a factual correction target. See the [creator-confirmed provenance update](audits/changes/2026-12-26-n19-held-video-provenance-and-mass-seo-review.md). See [N19 audit](audits/2026-12-26-n19-archive-discovery-navigation.md), [remaining catalogue and keyword review](audits/changes/2026-12-26-n19-remaining-unassigned-keyword-review.md), [held-video provenance and mass SEO review](audits/changes/2026-12-26-n19-held-video-provenance-and-mass-seo-review.md), and [milestone register](audits/2026-12-18-milestone-register-and-handoff.md).



### N19 creator-confirmed provenance correction — 26 December 2026

The creator clarified the actual content and intent of the held videos. This supersedes earlier speculation in the first provenance pass. In particular, **Khlopko's Uprising is humorous physical comedy and intentional wordplay around хлопок (a clap); its historical description is comic misdirection. The earlier historical-correction proposal is withdrawn.** Other confirmed identities: When Fulfilled Wishes Disappoint Us is an abstract CGI meme with the phrase spoken in-video; Doshirak Thief 2 is a remake/iteration of Part 1 (`WAwkahwQRYg`, currently unlisted); Magnetic Demon is an MV for the creator's discontinued side project; tensh1 is an ELI track demo featuring Muscarin; EYES SEQUE is filtered recorded-eye imagery with strange sound; Mushrooms is an homage to Kraina Grzybów / `Niesamowita Szkoła Pana Magnesa`. ASMR Nuggets is unpublished and no longer wanted in the public collection; no privacy/deletion action was taken. The meaning of the creator's note that CAKELINK! “doesn't even appear in videos” remains unclear.

The archive source data now records creator-confirmed context and the Doshirak Part 2 → Part 1 relation in `eli_lab-archive/data/video_context.json`, `data/video_relations.json` and `data/video_candidates.json`. No canonical work dossier was invented. Detailed correction and proposed metadata copy are in `audits/changes/2026-12-26-n19-held-video-provenance-and-mass-seo-review.md`.

**Pending decision:** whether ASMR Nuggets should become private or unlisted. Do not delete it or change visibility until the creator confirms. No YouTube metadata or privacy writes have been made.
