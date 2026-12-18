# N17.1 — YouTube Studio Analytics export review

**Received:** 2026-12-18  
**Channel:** ELI LAB / @elilab  
**Branch:** `main`  
**Scope:** creator-supplied YouTube Studio CSV / ZIP exports plus the current 119-video channel snapshot.  
**Status:** first-party Studio Analytics evidence reviewed and reconciled; **YouTube Studio Trends cards remain outstanding**. No metadata changes made.

## 1. Source files and scope

The creator supplied these exports:

- `エリさん (1).csv` — 119-row channel snapshot (public-video catalogue).
- `Контент 2026-11-20_2026-12-18 エリさん.zip` — content performance, daily chart and totals for the recent period.
- `Контент 2016-12-08_2026-12-18 エリさん.zip` — longer-period content report (199 video rows plus aggregate).
- `Источник трафика 2026-11-20_2026-12-18 エリさん.zip` — source-level views, watch time, impressions and CTR.
- `География 2026-11-20_2026-12-18 エリさん.zip` — geography report.
- `Размер и рост аудитории 2026-11-20_2026-12-18.zip` — monthly audience, new / casual / regular viewers and subscriber count.
- `Возраст зрителя_Пол зрителя 2016-12-08_2026-12-18 エリさん.zip` — audience age / gender distribution over the export's long date range.
- `Удержание аудитории 2026-11-12_2026-12-18 知声 (Chis-A) — さよならもなく (Official Music Video).zip` — retention curve and cohorts for one specific video.

These are Analytics exports, not exports or screenshots of the **Analytics → Trends** cards. Their first-party value is real, but they do not directly report audience-specific Top searches, Audience interest or breakout queries from the Studio Trends panel.

## 2. Channel-wide source of traffic — 20 November to 18 December 2026

The Studio export reports **306 views**, **4.127 watch hours**, **3,810 thumbnail impressions**, and a blended **2.28% CTR**.

| Traffic source | Views | Share of all views | Watch hours | Share of watch time | Impressions | CTR |
|---|---:|---:|---:|---:|---:|---:|
| YouTube Search | 124 | 40.5% | 0.6778 | 16.4% | 1,943 | 2.57% |
| Channel pages | 67 | 21.9% | 0.6499 | 15.7% | 1,207 | 1.66% |
| Playlists | 44 | 14.4% | 1.6497 | 40.0% | 339 | 2.95% |
| External sources | 26 | 8.5% | 0.1112 | 2.7% | — | — |
| Browse features | 20 | 6.5% | 0.3807 | 9.2% | 125 | 2.40% |
| Direct / unknown | 18 | 5.9% | 0.3152 | 7.6% | — | — |
| Suggested videos | 5 | 1.6% | 0.3381 | 8.2% | 196 | 2.04% |
| Other YouTube pages | 2 | 0.7% | 0.0044 | 0.1% | — | — |

**Interpretation:**

- YouTube Search is currently the largest disclosed source by view count: 124 / 306 (40.5%). This corrects the incomplete impression left by the earlier tiny per-video traffic sample, which showed only one Search view for the Teto cover.
- Search contributes 16.4% of watch time despite 40.5% of views. Its aggregate average watch time is about 19.7 seconds per view. Treat this as a source-level aggregate, not as an individual query or video quality score.
- Playlists account for 14.4% of views but 40.0% of watch time (about 135 seconds per view). This is a particularly strong signal that archive navigation / playlist pathways are valuable for deeper viewing.
- Search CTR (2.57%) is modestly above the blended 2.28%, while playlist CTR is 2.95%. These are aggregate source CTRs; they should not be interpreted as a tag score.

## 3. Search-term detail — disclosed terms only

A fresh channel-wide Windsor.ai Search Traffic Details read for 20 November–18 December 2026 returned the following nine terms:

| Search term | Views |
|---|---:|
| `指切りげんまん` | 12 |
| `ゆびきりげんまん` | 8 |
| `指切り` | 6 |
| `fukkireta karaoke` | 4 |
| `chis-a` | 2 |
| `who is vova` | 2 |
| `kagome kagome` | 1 |
| `ko ki ki` | 1 |
| `yubikiri genman` | 1 |
| **Visible total** | **37** |

YouTube's detail report hides queries with low view counts. The 9 disclosed phrases total 37 views, leaving **87 of the 124 Search views not represented in the visible term rows**. Do not allocate those undisclosed views to a candidate phrase or treat their absence as proof of zero demand.

The disclosed search traffic is led by the `指切りげんまん` / `ゆびきりげんまん` / `指切り` cluster (26 views, or 27 when the 1 `yubikiri genman` view is included). `fukkireta karaoke` accounts for 4 views. The other named terms are isolated at 1–2 views.

**N17.1 candidate-group result:** none of the nine disclosed terms matches the tested Teto / Bill Withers, Mount Fuji / Aokigahara / Fuji Five Lakes or Russian football-fan query groups. `chis-a` is a different artist / work cluster, and `who is vova` refers to a different archive subject. This is a partial, privacy-threshold-limited channel-wide Search report, not a Studio Trends result and not per-video attribution.

## 4. Per-video recent content records

The Studio Content report for 20 November–18 December returns 306 views across the reported content rows. The three N17.1 targets appear as follows:

| Target | Video ID | Views | Watch hours | Thumbnail impressions | CTR |
|---|---|---:|---:|---:|---:|
| Ain't No Sunshine / Kasane Teto | `LhG2-rGY2eY` | 3 | 0.0436 | 53 | 1.89% |
| The Mountain Remembers | `wpBQbRItMnc` | 5 | 0.1692 | 39 | 2.56% |
| ZABIVER CITY | `jAOHy_f2_mw` | Not listed in the 30-day content rows | — | — | — |

The Teto and Mountain impression denominators are very small (53 and 39), so their CTRs are unstable. The report does not give these video rows a breakdown of Search views. ZABIVER is present in the 119-video catalogue snapshot with 25 lifetime views, but it does not appear in this recent content table; record that as “not listed in the period report,” not an inferred lifetime-zero result.

The same 30-day report identifies these other active works:
- Chis-A — `さよならもなく` official MV: 54 views, 1.5141 watch hours, 271 impressions, 2.58% CTR, 2 subscribers attributed.
- `指切りげんまん` Pinky Promise Short: 43 views, 672 impressions, 2.38% CTR.
- `しあわせがこわい`: 34 views, 0.37 watch hours, 44 impressions, 6.82% CTR.
- `かごめかごめ`: 20 views, 0.731 watch hours, 252 impressions, 2.38% CTR.

These figures provide context for channel-level Search and audience composition; they do not prove that a specific tag or keyword caused an individual video's performance.

## 5. Audience size and growth — rolling 28-day values

The monthly audience export ends on **17 December 2026** with:
- **116 monthly viewers**.
- **90 new viewers**, **22 casual viewers**, **4 regular viewers** (these sum to 116 in the export).
- **328 subscribers**.

The series has large step-downs at 28 November (1,573 to 525) and 11 December (408 to 201). These dates are 28 days after the 31 October and 13 November upload cohorts respectively. Since the graph is a rolling 28-day unique-audience measure, those cohort spikes age out of the window; these are not evidence that 1,000+ people disappeared on a single day. As of 17 December, the rolling audience is mostly new viewers (90 / 116); returning casual and regular viewers are smaller groups. Preserve the distinction between rolling audience, lifetime subscribers and daily views.

Subscriber count was 328 on 20 November, briefly reached 330 on 8–9 December, and returned to 328 by 16–17 December. Do not describe this small fluctuation as a sustained subscriber-growth trend.

## 6. Audience demographic context

The age / gender export is labelled for 8 December 2016–18 December 2026 and reports percentage shares, not counts:

- Ages 18–44 account for **83.08% of views** and **84.31% of watch time**.
- Ages 25–34 are the largest age band: **38.64% of views**, **37.04% of watch time**.
- Ages 35–44: 22.83% views / 19.18% watch time.
- Ages 18–24: 21.61% views / 28.09% watch time.
- The report's displayed gender categories sum to 63.90% male and 36.11% female views (61.66% / 38.33% of watch time). Do not infer identities beyond the categories YouTube exposes.

This is broad historic audience context. It cannot establish keyword demand, and it should not be used to narrow the artistic identity or potential audience of any single work.

## 7. Geography and individual-video retention files

- The Geography export has only an aggregate total (306 views, 4.127 watch hours, 0 subscribers) and no country / region rows. There is no usable geographic breakdown in this upload.
- The retention export belongs specifically to **知声 (Chis-A) — さよならもなく (Official Music Video)**, not to any N17.1 target. For the export window 12 November–18 December, overall retention is 59.81% at 5% of video, 52.80% at 10%, 34.58% at 25%, 28.50% at 50%, 20.09% at 75%, and 17.29% at 99%. New / casual / regular cohort lines differ; the returning cohorts are small and the view window differs from the 30-day Content export. Keep this as a separate content-performance note, not search-demand evidence.

The long-range Content export (8 December 2016–18 December 2026) reports 69,803 views, 725.9252 watch hours, 490,458 impressions and 3.55% blended CTR. Do not combine those lifetime-range figures with the recent 28-day totals.

## 8. Snapshot integrity / N18.2 preservation

The refreshed channel snapshot contains 119 public video rows. It confirms that the three completed N18.2 replacements are still present:
- W `5YdNlRgHuuk`: 24 tags, including `archival footage` and `Internet Archive` (83 views in the snapshot).
- Trurly Fierndship `B610CDVHkJY`: 8 tags; `mushorts` absent, `karacal` retained (58 views).
- Triple Baka `MK1-yavSP3k`: 17 tags, including the trio's English / Japanese names, `ambient cover`, `ambient music` and `Blender 4.4.3` (544 views).
- Showreel 2024 `kUCLW8sF78U`: approved 20-tag set remains present (683 views).

This is a useful second source confirmation that the approved N18.2 tag sets survived into the newest 119-row export. The snapshot reports 325 lifetime views for the Teto cover, 183 for The Mountain Remembers and 25 for ZABIVER CITY. A separate connector pull reported 326 for the Teto cover shortly before; treat these as distinct capture moments, not a metadata issue.

## 9. N17.1 status and decision

**No tag changes are recommended or made from these exports.** Keep the current 19 / 33 / 26 tag sets.

What is now validated:
- First-party Studio Analytics confirms that YouTube Search is a major channel-wide discovery source (124 / 306 recent views; 40.5%).
- Playlists are an important deep-viewing route (40.0% of watch time from 14.4% of views), supporting the existing archive-navigation strategy.
- The N17.1 candidate videos themselves have small recent view and impression samples; Studio's export does not attribute Search views to their tags.
- The visible channel-wide Search terms currently favour Yubikiri Genman, Fukkireta karaoke and other existing archive works, not the three N17.1 candidate groups. Eighty-seven Search views are not represented in the visible term details.

What remains unvalidated:
- The actual channel-audience **Trends → Top searches / Searched on YouTube** cards and their recent 28-day candidate-query comparisons.
- **Audience interest** and any available Breakout videos / Recent videos cards for each N17.1 query.
- Numerical Google Trends comparisons for the exact terms.

The Studio Analytics ZIPs are not Studio Trends exports. N17.1 remains **partially validated / first-party Trends gate open**. To close it, creator-supplied Studio Trends screenshots or transcribed cards are still required for the query groups in the main N17.1 audit. If Studio shows no card, record “not shown”; do not infer zero demand. No public metadata edits were made.
