# Shorts-to-full-video navigation review — 2026-12-18

**Status:** description links verified; native Related video assignments not exposed to connected integrations  
**Read source:** Windsor.ai YouTube connector, account 220317  
**Write scope:** no native Related video settings changed

## Important distinction

A URL in a Short's description is not the same as YouTube's native **Related video** setting. The native setting displays a clickable video link below the channel handle in the Shorts player. YouTube requires advanced feature access and the destination must be a public or unlisted channel video that complies with Community Guidelines.

Official instructions: https://support.google.com/youtube/answer/14075157

## Connector capability check

- Read schema contains video title, description, tags, category, visibility, captions availability, playlist membership, analytics traffic source and other ordinary video fields.
- The schema does not contain a native `related_video_id`, `related_video` or equivalent field.
- Connected YouTube write actions include metadata updates, thumbnail changes, playlist operations and upload / moderation actions.
- No action exists to read or write the native Shorts Related video selection.

Therefore the native assignment cannot be independently verified or changed through the connected integration. Do not infer it from a direct URL in the description.

## Exact recommended assignments

| Short                                | Native Related video destination                   |
| ------------------------------------ | -------------------------------------------------- |
| `J6QFkuIf070` — さよならもなく       | `rVqvWdMbQkU` — さよならもなく full video          |
| `5KgM4310Gp8` — Without Farewell     | `rVqvWdMbQkU` — さよならもなく full video          |
| `CLRwBV_G_l8` — 指切りげんまん       | `8JsnPTdw2Gk` — Yubikiri Genman full video         |
| `035UFa0JQvI` — Yubikiri Genman      | `8JsnPTdw2Gk` — Yubikiri Genman full video         |
| `RsLUl5OTRu8` — くらやみのまちかどで | `yKywhBjlUKI` — SPIDER full video                  |
| `4VDlmj1DYJo` — しあわせがこわい     | `K9z59T5WcG0` — I'm Afraid of Happiness full video |

The native assignments above are recommended values, not claims that the setting is already configured.

## Studio verification procedure

For each Short:

1. Open YouTube Studio.
2. Select **Content → Shorts**.
3. Open the Short's details.
4. Find **Related video**.
5. Verify the selected destination matches the table above.
6. If it shows None or a different video, select the recommended public full version and Save.

YouTube says the feature requires Advanced feature access. The destination must be public or unlisted. If the Related video control is absent, verify feature eligibility in Studio before proceeding.

## 30-day traffic baseline (2026-11-18 through 2026-12-17)

Read from YouTube Analytics through Windsor.ai. These rows describe traffic to full videos; they do not reveal the native Related video selection.

### Yubikiri full video — 8JsnPTdw2Gk

- Search: 9 views, 1 minute watched, 12 seconds average view duration.
- Subscriber: 2 views.
- External: 2 views.
- Channel: 1 view.
- No `SHORTS` traffic-source row was returned.

### SPIDER full video — yKywhBjlUKI

- No traffic-source rows returned in the requested window.

### I'm Afraid of Happiness full video — K9z59T5WcG0

- Channel: 21 views, 6 minutes watched.
- Search: 3 views, 1 minute watched.
- Related videos: 1 view, 4 minutes watched.
- Subscriber: 1 view.
- No `SHORTS` traffic-source row was returned.

**Interpretation:** no Shorts-originating traffic row was visible in these reports during the 30-day window. This is not proof that no Related video setting exists: there may have been no clicks, or the traffic-source reporting may be too sparse. Keep the distinction explicit.

## Other content changes in the same review cycle

- Both Yubikiri Shorts now link to the full video in their descriptions and have distinct Japanese-first / English-first titles.
- The SPIDER Short links to its full MV in its description.
- The しあわせがこわい Short now links to its full version.
- Exact metadata updates are recorded in:
  - `audits/changes/2026-12-18-shorts-metadata-batch.md`
  - `audits/changes/2026-12-18-next-shorts-metadata-batch.md`
  - `audits/changes/2026-12-18-content-upgrade-batch-03.md`

## Next upgrades

1. Confirm the six native Related video assignments in Studio.
2. Review the playlist membership of Shorts currently in no playlists; only add to playlists that provide a real audience pathway, and verify current IDs before writes.
3. Review caption tracks for Yubikiri, SPIDER and しあわせがこわい; connector boolean only confirms availability, not language or lyric accuracy.
4. Continue the 2026 catalogue content audit with older public videos that have placeholder links, inaccurate legacy terms or missing credits.


## Latest companion-link recheck — 18 December 2026

A fresh per-video read at `2026-12-18T20:00:45` reconfirmed no YouTube watch URLs in the descriptions of the 11 historic queue items. Catalogue-wide comparison identified two high-confidence companion pairs with proposed one-line links:

- `_fpZ53gjZJ0` `ｒｅａｌ　ＴＥＴＳＴＥＲ` → `73vCFQFnsBs` Teto Cooking Performance (same camera and music credits; same performer).
- `oEGjDnbaNYk` `Kasane Teto – Teto?` Short → `dMIQJYp796A` `Kasane Teto – Teto?` 1:48 MV (matching title / project, same-day release).

A possible Sergaj pairing `xpfjvoySHk8` → `c9MV8CoR-Ls` remains held pending creator confirmation / media review. The Serval Reel and Minin-Serval MV are thematically related but not confirmed as the same work. No link was inserted. Exact proposed strings and the remaining queue are in [Shorts companion-link recheck](audits/changes/2026-12-18-shorts-companion-link-recheck.md).

The creator has stated they will handle subtitle tracks and covers personally. Remove subtitle / thumbnail work from the assistant task queue; no caption or artwork changes were made.
