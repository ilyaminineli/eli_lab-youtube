# N17 — approved Teto cover playlist cross-placement: execution log

**Date:** 2026-12-18  
**Branch:** `main`  
**Account:** Windsor.ai YouTube `220317`  
**Creator approval:** explicit approval in this conversation for one exact placement.  
**Status:** write succeeded; independent per-video read-back verified the new membership. No other playlist or metadata change was made.

## Target and destination

- **Video:** `LhG2-rGY2eY` — `Ain't No Sunshine (Bill Withers Cover) — Kasane Teto / Experimental MV | Ilya Minin (Eli)`
- **Existing membership:** `PLdqz7NYK4oF4` — `Music / UTAU / Vocal Synth`
- **Approved destination:** `PLLDIWztQf_Co` — `Video Art / Experimental Film`

## Pre-write reads

An immediate per-video membership query returned the target video in its existing `Music / UTAU / Vocal Synth` playlist at `data_fetched_at = 2026-12-18T19:40:27`; the destination playlist was separately resolved by exact ID and title at `19:40:31`. The target was not already a member of the destination.

## Write response

The single `add_video_to_playlist` action returned:

`Added video LhG2-rGY2eY to YouTube playlist PLLDIWztQf_Co of account 220317.`

Playlist item ID: `UExMRElXenRRZl9Dby5ENjI1QUI0MDI5NEQzODFE`.

## Independent read-back

A new per-video query using an alternate date-window / view-count shape returned two memberships at `data_fetched_at = 2026-12-18T19:40:46`, with an empty cache-age object:

1. `PLLDIWztQf_Co` — `Video Art / Experimental Film` (**new, confirmed**).
2. `PLdqz7NYK4oF4` — `Music / UTAU / Vocal Synth` (**preserved**).

**Verification:** destination exact ID and title present; original placement still present; total memberships for this video in the returned query = 2.

## Scope / guardrails

- One video added to one existing playlist only.
- No playlist was created, reordered or renamed.
- No title, description, tags, category, privacy state, schedule, caption track or thumbnail was changed.
- This is one individually approved N17 editorial cross-placement. It does **not** reactivate N10 Batch 02 or authorize other playlist additions.
- Quota cost: 50 YouTube API units.
