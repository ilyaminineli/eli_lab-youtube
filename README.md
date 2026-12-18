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


**N18.1 — Channel Keywords & Vocal Synth tag architecture:** first-pass live catalogue review and creator-supplied Studio baseline capture are complete in [N18.1 audit](audits/2026-12-18-n18-channel-keywords-and-vocal-synth-tag-audit.md). The public catalogue contains 43 candidate Vocal Synth uploads spanning UTAU, Vocaloid / characters, Synthesizer V, VoiSona / Chis-A and Voice Changer; these are distinct and overlapping metadata families. Only 2 of 66 unique competitor terms already appear in current public tags (`Vocaloid` and `初音ミク`). The screenshots establish a 13-term channel Keywords baseline (254/500) and an 18-term Upload defaults tag baseline (353/500). The creator confirms the approved 454-character Channel Keywords set and four-tag identity-only Upload defaults set are saved in Studio. Six video-level corrections are applied and read-back verified: `2fLbsIePb-U` now credits Kagamine Rin; `DoYyGbaN1tE` no longer carries the inaccurate `Vocaloid` tag; `oEGjDnbaNYk`, `LqmzfxUYRPI`, `yrhaxUmj_3A` and `cK57_pyetCY` have had all Miku / Triple Baka references removed in accordance with the creator's confirmation that they feature Teto only. The Fukkireta pair now carries song / producer provenance for `おちゃめ機能` / Ochame Kinou by Gojimaji-P / LamazeP; the karaoke video remains linked to the main upload. Execution logs: [Kagamine / UTAU corrections](audits/changes/2026-12-18-n18-video-metadata-corrections.md) · [Teto-only corrections](audits/changes/2026-12-18-n18-teto-only-metadata-corrections.md) · [Fukkireta source / karaoke corrections](audits/changes/2026-12-18-n18-fukkireta-source-and-karaoke-metadata.md). N18.2 has started: removed erroneous `ELI LAB` / `Eli Lab` / `EliLab` tags from 32 public videos, preserving the valid `eli_lab` handle; all 32 were read-back verified. First-pass non-Vocal-Synth audit: [N18.2 catalogue family audit](audits/2026-12-18-n18-2-non-vocal-synth-catalogue-audit.md). The Showreel 2024 (`kUCLW8sF78U`) complete tag replacement is proposed but not applied pending exact approval; three other media/source cases remain held for content review. The next-chat prompt includes the connected Windsor.ai YouTube and Metricool integrations, excludes vidIQ, and notes Supermetrics is available but not installed: [N18.2 continuation prompt](prompts/2026-12-18-n18-2-youtube-continuation-no-vidiq.md).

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
