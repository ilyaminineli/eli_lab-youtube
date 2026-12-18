# eli_lab YouTube — Access and Operation Model

**Recorded:** 2026-12-18

## Connected access verified

The connected Windsor.ai YouTube account exposes these write actions:

- update video title, description, tags and supported video settings;
- replace a video's custom thumbnail from a public HTTPS image URL;
- add / remove a video from a playlist;
- reply to or moderate comments;
- upload a video from a public URL.

The connected vidIQ extension exposes read-only Studio / analytics reports, including thumbnail impressions and CTR, traffic-source breakdowns, Test & Compare status, video metrics and channel audits.

## Limits

- Metadata writes replace the entire tag list if `tags` is supplied. Always read current details first and preserve any useful tags unless the approved proposal intentionally removes them.
- Thumbnail replacement requires a public image URL and the previous thumbnail is not automatically retained by that action. Save the original asset before replacing it.
- The connected read integrations do not establish that every Studio-only control is available through API (e.g. all localization, subtitles, cards, end screens or experiment UI controls).
- No OAuth tokens, API credentials or personal viewer data are stored in this repository.

## Approval model

General permission to inspect channel uploads does not mean that any public edit has been approved. Before each public write, obtain approval of the exact video ID and exact field values / asset. After the call, verify via a fresh read and record the returned result and timestamp.

## Automation

A weekly EXP-001 metrics review was scheduled in ChatGPT for four Fridays, beginning 2026-12-25 09:00 Europe/Zurich. It is read-only: no public YouTube edits. The automation can only write its findings to this repository when the GitHub connector is available during the run.
