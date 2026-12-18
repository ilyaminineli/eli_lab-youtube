# Experiment Data and Channel Snapshots

This directory stores versioned, non-sensitive channel / video metadata snapshots and aggregated experiment measurements.

## Creator-provided channel export — 2026-12-18

File: [`snapshots/2026-12-18-eli-lab-channel-export.csv`](snapshots/2026-12-18-eli-lab-channel-export.csv)

- 119 video rows and 17 columns.
- Includes channel / video identifiers, titles, URLs, publish dates, durations, views, descriptions, thumbnail URLs, availability, tags, likes, comment count and category.
- Two comment-count cells are blank.
- The export does not include privacy status and does not represent the complete 202-video connector inventory.
- Keep this file as an immutable historical snapshot; do not overwrite it with live data. Create a separately dated file for a later export.
- The same source snapshot is stored in ChatGPT Library at `/YouTube/ELI-LAB-channel-snapshot-2026-12-18.csv`.

## Experiment datasets

Recommended files:

- `<experiment-id>-baseline.csv`
- `<experiment-id>-daily.csv`
- `<experiment-id>-results.md`

Every experiment dataset should include:

- experiment ID;
- video ID;
- metric / unit;
- reporting start and exclusive end dates;
- traffic source where available;
- impressions / views / sample size;
- retrieval timestamp;
- data source and known caveats.

Do not store credentials, tokens, private viewer identities, email addresses, or other personal audience data. Avoid raw comment exports unless separately necessary and reviewed.
