# eli_lab — YouTube Content Lab

A versioned research and optimization workspace for the eli_lab YouTube channel.

This repository tracks video content, metadata, discoverability, channel navigation, analytics, audience behavior and controlled publishing experiments. **All cover artwork and thumbnail design are owned by the channel creator.** This workspace does not generate, edit or replace thumbnails.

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

Eleven video metadata / content updates have now been applied and verified across Shorts and long-form uploads; see [batch 01](audits/changes/2026-12-18-shorts-metadata-batch.md), [batch 02](audits/changes/2026-12-18-next-shorts-metadata-batch.md), [batch 03](audits/changes/2026-12-18-content-upgrade-batch-03.md), and [batch 04 — October vocal-synth Shorts](audits/changes/2026-12-18-october-vocal-synth-shorts-batch.md). Native Shorts Related video assignments are documented separately in the [Shorts navigation review](audits/2026-12-18-shorts-navigation-review.md); connected YouTube tools cannot read or write that Studio-only property. Remaining catalogue issues are prioritized in the [2026 public catalogue content audit](audits/2026-12-18-public-catalogue-content-audit.md). The next upgrades—Shorts playlist alignment, caption access limits, legacy repairs and proposed homepage navigation—are recorded in the [next upgrades review](audits/2026-12-18-next-upgrades-review.md).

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
