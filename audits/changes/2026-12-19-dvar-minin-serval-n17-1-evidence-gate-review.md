# DVAR / Minin-Serval / N17.1 — evidence-gate review

**Date:** 19 December 2026  
**Branch:** `main` only  
**Windsor.ai YouTube account:** `220317`  
**Metricool brand:** `9017699`  
**Status:** continuity and metadata recheck recorded; all three creator-evidence gates remain open. No YouTube writes and no archive-dossier changes made.

## 1. Sources checked

Read the current `main` versions of:

- `audits/2026-12-18-milestone-register-and-handoff.md`, including its 19 December checkpoint.
- `audits/changes/2026-12-18-n18-2-catalogue-family-follow-up-review.md`.
- `audits/changes/2026-12-19-public-catalogue-coverage-and-category-review.md`.
- `audits/changes/2026-12-18-n17-1-research-and-caption-status-review.md`.
- `audits/2026-12-18-n17-1-free-tag-demand-audit.md` (this file is in `audits/`, not `audits/changes/`).
- `prompts/2026-12-19-dvar-minin-serval-n17-1-continuation.md`.
- The related N17.1 Studio Analytics / Research landing-page and N18.2 media-access logs.

The only new-chat attachment supplied for this continuation was the text prompt itself. It did not include a DVAR MP4 or excerpt, Minin-Serval production notes, or query-level Studio Research cards / transcriptions.

## 2. Windsor.ai metadata recheck

A `youtube` connector read was attempted for both videos with `force_refresh=true`. The connector returned rows with `data_fetched_at=2026-12-19T10:06:08Z`, but its response note explicitly states that the result came from cache and that this account plan does not include refresh-on-request. The empty `cache_age` object is therefore not treated as proof of an independent fresh read. The rows match the earlier 09:53:34Z checkpoint; no discrepancy requiring action was found.

### DVAR — Ko Ki Ki (`N0LQomFjYAY`)

- Title: `DVAR – Ko Ki Ki (Dancing Video)`; privacy: Public; category: Music; duration: 1:41.
- Description frames the work as an original dance video and credits Ilya Minin (Eli) for visuals and concept. Existing chapter markers: 0:00 Introduction / Movement; 0:28 Dance / Rhythm; 1:00 Ritual Climax; 1:25 Outro.
- Current complete tags: `DVAR`, `DVAR Ko Ki Ki`, `Ko Ki Ki`, `DVAR music video`, `DVAR animation`, `Ilya Minin`, `dark ambient music`, `darkwave`, `experimental audiovisual`, `weirdcore visuals`.
- Description hashtags include `#SurrealAnimation` and `#VideoArt`.
- Playlist memberships: `Shorts / Micro Works` and `ELIAS ADAMS Archive`.

**Decision:** metadata confirms dance-video framing, but cannot distinguish filmed dance, animation, compositing, or a hybrid. No conclusion about `DVAR animation`, `#SurrealAnimation`, or the current title is made from text or cached metadata. The media gate remains open until the original MP4 or representative playable excerpts are supplied. Sample around the existing chapter points (0:00, 0:28, 1:00 and 1:25). If only stills are supplied, limit findings to visible subjects / frames and do not claim motion-technique verification. No edit proposal or YouTube write prepared.

### Minin-Serval (`ivePQpesR0w`)

- Title: `Geztålt — Minin-Serval | Experimental Music Video`; privacy: Public; category: Music; duration: 1:32.
- Description: “An early audiovisual experiment with video synthesizers and generative moving images.” Music, visuals and sound design are credited to Ilya Minin (Eli).
- Current complete tags: `Eli Minin`, `Gen-2`, `Geztålt`, `Geztålt Minin-Serval`, `Ilya Minin`, `Luma Labs`, `Minin-Serval`, `avant garde music`, `conceptual music video`, `experimental electronic music`, `experimental music video`, `experimental video art`, `generative animation`, `generative video`, `surreal animation`, `video synthesis`, `video synthesizer`.
- Playlist memberships: `geztålt`, `ELIAS ADAMS Archive`, and `Video Art / Experimental Film`.
- The canonical Geztålt archive relationship is confirmed. Its dossier still has empty `process`, `materials`, and `technical_notes` arrays.

**Decision:** preserve the supported project relationship and video-synthesis / generative-video wording. `Gen-2` and `Luma Labs` remain unverified. No production workflow is inferred from the existing tags or description. The creator-side confirmation still needs to identify the exact Gen-2 product/version (if Runway Gen-2, say so) and exact Luma product; for each, state whether it generated video, animated stills, transformed source footage, or supported another step, and identify the segments/assets involved. Also clarify whether each existing tag is accurate, inaccurate, or incomplete. No replacement list prepared; no YouTube write and no archive dossier update.

## 3. N17.1 — YouTube Studio Research

N17.1 remains partially validated. First-party Studio Analytics exports, channel-wide search terms, public trend comparisons, and the Research landing-page screenshots remain useful context, but none substitutes for per-query Research cards.

The Studio Research cards are not exposed through the connected Windsor.ai or Metricool integrations. The connector can provide channel analytics / public video metadata, not the logged-in `Insights → Research` card state. No new query-level screenshots or transcriptions were attached in this continuation.

Keep the existing tag sets unchanged:

- Ain't No Sunshine / Kasane Teto — 19 tags.
- The Mountain Remembers — 33 tags.
- ZABIVER CITY — 26 tags.

Use the exact query families and capture method in `audits/changes/2026-12-18-n17-1-research-and-caption-status-review.md` and the continuation prompt. Keep English / international and Japanese lanes separate; distinguish Videos from Shorts; record the language filter, publish window and other visible filters; record whether `Watched by my viewers` is enabled; capture card title, channel, views, upload date and Outlier Score where shown; distinguish audience-overlap results from broader niche suggestions. Record “not shown” where Studio provides no card. Absence is not zero demand and these cards are not keyword-volume or per-tag attribution data.

No replacement tag proposal is justified by the current evidence.

## 4. Scope and next evidence

- **DVAR:** original MP4 or representative playable excerpts, ideally covering the chapter points listed above.
- **Minin-Serval:** creator-confirmed production history for Gen-2 and Luma Labs, with exact products, roles, assets / segments, and tag accuracy.
- **N17.1:** creator-supplied per-query Studio Research screenshots or transcriptions for the documented English and Japanese query families, with all visible filter states and card details.

The creator continues to own cover / thumbnail artwork, caption / subtitle tracks and Japanese language-specific localisations. None was inspected or changed. N10 Batch 02 remains parked. Completed N18.2 work is not repeated. Never use vidIQ.

**Final disposition:** DVAR media review — blocked on source media; Minin-Serval production verification — blocked on creator production history; N17.1 Research — blocked on logged-in Studio cards. No public YouTube metadata proposal or write is authorized by this checkpoint.
