# Continue ELI LAB YouTube work in a new chat

Use this repository as the source of project continuity:

- Repository: https://github.com/ilyaminineli/eli_lab-youtube
- Branch: `main` only. Do not create or switch branches.
- Start with: [Milestone register and handoff](audits/2026-12-18-milestone-register-and-handoff.md)
- Full audit: [Full-catalogue editorial audit](audits/2026-12-18-full-catalogue-editorial-audit.md)
- Creator export: [2026-12-18 CSV snapshot](data/snapshots/2026-12-18-eli-lab-channel-export.csv)
- Existing roadmap history: [Next upgrades review](audits/2026-12-18-next-upgrades-review.md)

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

### Immediate next task: N09 — contextual tag relevance audit

Review the 47 public videos with 25+ tags individually. Start with the clear review candidates in the milestone register. Inspect descriptions, title, existing credits, playlist context, actual content / available archive context and the creator's terminology before proposing any replacement. Do not assume high tag count equals irrelevant. Preserve historical ELIAS ADAMS credits, collaborators, influence references and archive identifiers unless their irrelevance is proven.

For each proposed tag change:
1. Read the latest live tags.
2. Show the entire proposed replacement list and explain removals.
3. Obtain approval for the exact change.
4. Apply only the approved update.
5. Read back and verify the full tag list.
6. Record the batch in `audits/changes/` and update the milestone register.

After N09, continue with N10 playlist coverage; N11 native Shorts Related video checks in YouTube Studio; N12 caption-track / lyric QA; N13 sparse descriptions and uncertain companion relationships; N14 rights / URL checks; N15 channel homepage; N16 measurement. Full definitions and boundaries are in the milestone register.

Do not reapply N01–N08. Begin by inspecting current repository state and then continue N09 without asking the creator to repeat known context.
