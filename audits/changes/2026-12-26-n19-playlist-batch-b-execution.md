# N19 — Playlist batch B execution

**Date:** 26 December 2026  
**Repository branch:** `main`  
**Creator approval:** explicit approval received for all five exact additions in this batch.

## Actions

1. **The Postman** — `iegoR8KeFcc` → **Video Art / Experimental Film** (`PLLDIWztQf_Co`)  
   - Pre-write read: public video; no existing playlist membership (`playlist_id=null`).  
   - Playlist-add action: returned success.  
   - Playlist-item ID: `UExMRElXenRRZl9Dby4zMUEyMkQwOTk0NTg4MDgw`  
   - Immediate post-write read: returned `playlist_id=null`; connector did not expose the new membership in its read-back.

2. **Afterparty** — `3VlOyJrGz9I` → **Video Art / Experimental Film** (`PLLDIWztQf_Co`)  
   - Pre-write read: public video; no existing playlist membership (`playlist_id=null`).  
   - Playlist-add action: returned success.  
   - Playlist-item ID: `UExMRElXenRRZl9Dby42QzdBMzlBQzQzRjQ0QkQy`  
   - Immediate post-write read: returned `playlist_id=null`; connector did not expose the new membership in its read-back.

3. **Found Tape** — `w5zqAkpGa_c` → **Video Art / Experimental Film** (`PLLDIWztQf_Co`)  
   - Pre-write read: public video; no existing playlist membership (`playlist_id=null`).  
   - Playlist-add action: returned success.  
   - Playlist-item ID: `UExMRElXenRRZl9Dby41OURENDc2NEM1MDI5Mjky`  
   - Immediate post-write read: returned `playlist_id=null`; connector did not expose the new membership in its read-back.

4. **1 — Experimental Video Study** — `4iDHaZ6RXg4` → **Video Art / Experimental Film** (`PLLDIWztQf_Co`)  
   - Pre-write read: public video; no existing playlist membership (`playlist_id=null`).  
   - Playlist-add action: returned success.  
   - Playlist-item ID: `UExMRElXenRRZl9Dby4wRjhFM0MxMTU1MEUzQ0VB`  
   - Immediate post-write read: returned `playlist_id=null`; connector did not expose the new membership in its read-back.

5. **Micen — Breakfast** — `GdSdsJz1VAc` → **Sound Art / Experimental Audio** (`PLTqyN8Eyoqjs`)  
   - Pre-write read: public video; no existing playlist membership (`playlist_id=null`).  
   - Playlist-add action: returned success.  
   - Playlist-item ID: `UExUcXlOOEV5b3Fqcy45NDk1REZENzhEMzU5MDQz`  
   - Immediate post-write read: returned `playlist_id=null`; connector did not expose the new membership in its read-back.

## Verification status

All five playlist-add action calls returned explicit success responses from the connected YouTube write endpoint. None failed, and all five were confirmed unassigned immediately before their respective writes.

The immediate read-backs did not show the new memberships. Four reads reported cache ages of 5–6 seconds; one returned no cache-age metadata. These results are not independent confirmation of persisted playlist state. Treat all five actions as **write accepted / read-back pending**. Do not repeat any of the additions. A later genuinely refreshed playlist or video read, or direct YouTube Studio inspection, is needed to establish persisted membership.

## Scope boundary

No video title, description, tags, category, visibility, captions, thumbnail, or unrelated playlist membership was changed. No playlists were created or removed. This batch does not authorize any additional YouTube writes.


## Later independent membership verification — 26 December 2026, 15:28:17 UTC

A fresh public-catalogue query returned one row for each of the five videos and showed each exact target playlist membership. The query returned no cache-age indicator. This supersedes the earlier cached post-write reads. Do not repeat any of the five writes.

| Video ID | Confirmed playlist | Read-back timestamp |
|---|---|---|
| `iegoR8KeFcc` | `PLLDIWztQf_Co` — Video Art / Experimental Film | `2026-12-26T15:28:17` |
| `3VlOyJrGz9I` | `PLLDIWztQf_Co` — Video Art / Experimental Film | `2026-12-26T15:28:17` |
| `w5zqAkpGa_c` | `PLLDIWztQf_Co` — Video Art / Experimental Film | `2026-12-26T15:28:17` |
| `4iDHaZ6RXg4` | `PLLDIWztQf_Co` — Video Art / Experimental Film | `2026-12-26T15:28:17` |
| `GdSdsJz1VAc` | `PLTqyN8Eyoqjs` — Sound Art / Experimental Audio | `2026-12-26T15:28:17` |
