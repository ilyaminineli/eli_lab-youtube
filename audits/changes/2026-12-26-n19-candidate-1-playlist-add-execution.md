# N19 — Candidate 1 playlist addition execution

**Date:** 26 December 2026  
**Repository branch:** `main`  
**Creator approval:** explicit approval received in chat for the exact proposal below.

## Exact action

- Video ID: `73vCFQFnsBs`
- Title: `銀河に紡ぐラブレター～ — Kasane Teto Cooking Performance | ELI LAB`
- Playlist ID: `PLdqz7NYK4oF4`
- Playlist: `Music / UTAU / Vocal Synth`
- Account: connected ELI LAB YouTube account `220317`

## Pre-write check

A per-video read immediately before the action returned the video as public and with `playlist_id=null`, `playlist_title=null`.

## Write result

The YouTube playlist-add action returned:

`Added video 73vCFQFnsBs to YouTube playlist PLdqz7NYK4oF4 of account 220317.`

Returned playlist-item ID: `UExkcXo3TllLNG9GNC45RjNFMDhGQ0Q2RkFCQTc1`.

## Read-back / verification

The immediate subsequent read returned the old null-membership row from cache (cache age 9 seconds). A forced refresh was attempted; the connector explicitly stated that the connected plan does not include data refresh on request and again returned cached data (cache age 12 seconds).

**Status:** write action accepted; persisted membership read-back not independently verified yet. Do not repeat the write. Verify later with a genuinely refreshed connector read or direct YouTube Studio inspection.

No title, description, tags, category, visibility, captions, thumbnail or other playlist membership was changed by this operation.

## Next step

Review `25iX75ntROo` (Muscarine 421N Synthesizer Review & Unboxing) as candidate 2. This execution does not authorize any further YouTube write.


## Later independent membership verification — 26 December 2026, 15:28:17 UTC

A fresh public-catalogue query with no cache-age indicator returned this exact video-to-playlist membership. The earlier cached null-membership read-back is superseded. Do not repeat the write.

- Read-back: playlist membership present.
- Video ID: `73vCFQFnsBs`
- Playlist ID: `PLdqz7NYK4oF4` — Music / UTAU / Vocal Synth
- `data_fetched_at`: `2026-12-26T15:28:17`
