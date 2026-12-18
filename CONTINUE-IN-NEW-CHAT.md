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

### Current milestone: N10 — playlist coverage and archive navigation

N09 is complete at the metadata level: all 47 high-tag public candidates were individually reviewed and all 13 approved tag updates (2 in batch 01, 8 in batch 02, 3 in batch 03) were read-back verified as exact full-list matches. Remaining media-dependent questions are not defects; they are carried into N13 and the archived review notes.

N10 is active. The live inventory has 119 public videos, 55 without playlist membership and 13 established playlists. Review the 55 individually. Add only to an existing playlist that genuinely represents the work and provides a useful audience path. Do not create playlists simply to reduce the unplaced count or use Selected Works as a default catch-all. The first 11-video tranche was explicitly approved, all 21 add calls returned success, and a playlist-centric read confirmed all 21 exact memberships. The initial video-centric view was stale; no writes were replayed. See `audits/changes/2026-12-18-n10-playlist-coverage-review.md`. The full review and execution record are `audits/changes/2026-12-18-n10-playlist-coverage-review.md`. Batch 01 is applied and verified; the next task is to prepare a separate exact proposal for the remaining 28 plausible candidates, keeping the 16 held records out of scope until stronger context is available.

For each proposed tag change:
1. Read the latest live tags.
2. Show the entire proposed replacement list and explain removals.
3. Obtain approval for the exact change.
4. Apply only the approved update.
5. Read back and verify the full tag list.
6. Record the batch in `audits/changes/` and update the milestone register.



### N10 — current execution checkpoint

The creator approved the exact 21 additions in Batch 01. All 11 videos were validated as public and unplaced immediately before writing. All 21 playlist-add actions returned successful responses. The immediate catalogue read returned the old memberships for all 11 videos, so independent verification is still pending. Do not replay any successful add call merely because of the stale read. The full mapping and action log are in `audits/changes/2026-12-18-n10-playlist-coverage-review.md`.

After N10, continue with N11 native Shorts Related video checks in YouTube Studio; N12 caption-track / lyric QA; N13 sparse descriptions and uncertain companion relationships; N14 rights / URL checks; N15 channel homepage; N16 measurement. Full definitions and boundaries are in the milestone register.

Do not reapply N01–N09. Begin by inspecting current `main` state and continue N10. Preserve the project purpose above; do not ask the creator to repeat already documented context.
