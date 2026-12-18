# N17.1 — free tag demand, trend and competition audit

**Date:** 2026-12-18  
**Channel:** ELI LAB / @elilab  
**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**Scope:** the three N17 Batch 01 videos and their currently applied tag lists.  
**Status:** first-pass public evidence review complete; first-party Studio Trends and numerical Google Trends comparisons remain unverified. **No YouTube metadata changes were made.**

## Executive result

The three tag sets do not have one shared “viral” profile:

1. **Ain't No Sunshine / Kasane Teto:** strongest discoverability evidence. Kasane Teto is visibly active in current vocal-synth rankings. The canonical song / cover terms are evergreen but heavily competitive. Keep the exact artist, song and cover terms; do not add unrelated trending Vocaloid terms.
2. **The Mountain Remembers:** Mount Fuji has measurable current YouTube topic demand, but the ranking set is dominated by travel and climbing videos. Aokigahara is also receiving recent attention, chiefly through forest exploration / horror-style uploads. Keep the actual geographic terms, but do not borrow “haunted forest”, “suicide forest” or travel-vlog intent that does not describe this experimental audiovisual work.
3. **ZABIVER CITY:** the Russian football-fan / offnik vocabulary is culturally specific and relevant, but this review did not find a trustworthy public YouTube volume or trend series for those exact phrases. Preserve the title, slang and cultural identity terms; do not describe them as viral. A Russian-language term, `околофутбол`, is a possible query to test in Studio Trends, not an approved tag addition.

**Recommended immediate action: no tag replacements.** The evidence supports keeping the three applied lists intact. A low-volume proper noun, collaborator or archive term is not automatically a bad tag.

## Evidence and limitations

### Live metadata

The current connected YouTube record was re-read on 2026-12-18. The exact lists remain:
- `LhG2-rGY2eY` — 19 tags.
- `wpBQbRItMnc` — 33 tags.
- `jAOHy_f2_mw` — 26 tags.

All three remain public. Their titles and categories are unchanged. The approved ZABIVER opening sentence remains in place.

### YouTube Analytics

The connected Windsor.ai trial returned a recent window only. A 90-day request (2026-09-20 to 2026-12-18) was rejected because the connected trial exposes only the most recent 30 days. The available comparison is therefore **2026-11-18 through 2026-12-18**:

| Video | Returned recent traffic rows | YouTube Search |
|---|---|---:|
| The Mountain Remembers | 4 channel-page views, 2 playlist views, 0 other-link views | No row returned |
| Ain't No Sunshine / Kasane Teto | 1 subscriber, 1 channel-page, 1 YouTube Search view | 1 |
| ZABIVER CITY | No row returned in this window | No row returned |

A separate channel-wide Search Traffic Details query returned nine terms, led by `指切りげんまん` (12 views), `指切り` (10), `ゆびきりげんまん` (9), and `fukkireta karaoke` (4). None of the returned terms directly matches the tags on these three target videos.

**Important:** the search-term details are channel-wide, not per-video or per-tag. YouTube Analytics does not attribute a view to an individual tag. Missing rows do not prove zero lifetime search demand; they mean the connector returned no row for this period / threshold. The sample is too small to infer a causal effect from the tag edits.

### Public trend and competition evidence

- Current daily vocal-synth rankings show Kasane Teto tracks in prominent positions on 2026-12-18; a Korean YouTube keyword-ranking page also lists 51 videos matching “Kasane Teto”. This is evidence of an active topic cluster, not a measurement of the exact ELI LAB cover query.
- Large established “Ain't No Sunshine” covers show the song phrase is evergreen but competitive: Shawn James' 2017 cover is listed at about 42.7 million views; Elise LeGrow's 2014 cover at about 35.4 million.
- A third-party YouTube topic tracker reports 84 Mount Fuji videos from 76 channels, about 119,100 views per day for the week of 2026-12-13, up 8% against 28 days earlier. The leading results largely target climbing and travel.
- Recent Aokigahara uploads include a Jasko upload from 2026-12-11 at 122,330 views as of 2026-12-16 and a 2026-12-06 upload at 37,482 views. These examples target “haunted forest” / exploration intent, which is not equivalent to this work's experimental audiovisual intent.
- Russian-language coverage from 2026-07-06 still explains `офник` as a term related to the football-fan / `околофутбол` scene. This supports cultural relevance, not measured YouTube demand.

### Data not obtained

Direct numerical Google Trends charts for the term comparisons could not be retrieved in this environment. The logged-in YouTube Studio Trends tab is not exposed through the connected analytics API. No numeric Google Trends index, search-volume estimate or tag-level virality score is claimed.

Google Trends itself normalizes interest to a 0–100 scale for the chosen region and period; low-volume terms may show 0, and small spikes can be noise. YouTube Trends shows Top searches based on the channel audience and saved searches over the last 28 days, subject to country / language / device availability. Use these as relative indicators, not absolute volume counts.

## Tag assessment

### 1. Ain't No Sunshine / Kasane Teto — 19 live tags

| Decision | Current tags | Finding |
|---|---|---|
| Keep — strongest topic anchor | `Kasane Teto`, `重音テト`, `Kasane Teto cover` | Current vocal-synth ranking activity supports keeping both English and Japanese performer names. This is the strongest demand signal across the three videos. |
| Keep — evergreen exact intent | `Ain't No Sunshine cover`, `Aint No Sunshine`, `Bill Withers cover` | Strong song / performer identity; competition is high. Keep the apostrophe-free variant as a useful typing variant, not as a separate growth strategy. |
| Keep — creator identity | `Ilya Minin`, `Ilya Minin Eli`, `Eli Minin` | Search volume is not established, but these are legitimate identity routes. |
| Keep — relevant format / style descriptors | `Experimental MV`, `experimental arrangement`, `ambient soul cover`, `dark cover`, `video art`, `conceptual video art`, `surreal animation`, `found footage aesthetic`, `liminal space aesthetic` | These are descriptive niche terms, not demonstrated viral phrases. Retain when they accurately describe the audiovisual work. |
| Fit-check, not automatic removal | `psychological horror music video` | This phrase has a strong genre promise. Keep only if the video itself genuinely reads as psychological-horror video art; otherwise it risks attracting the wrong search intent. |

**Verdict:** preserve all 19 for now. Do not add `SynthV`, `Synthesizer V`, `UTAU` or unrelated trending Teto song names until the exact synthesis method and content fit are confirmed. Current Teto popularity is an audience entry point; it does not make every Teto trend relevant to this cover.

### 2. The Mountain Remembers — 33 live tags

| Decision | Current tags | Finding |
|---|---|---|
| Keep — work identity | `山は覚えている`, `The Mountain Remembers`, `山は覚えている MV` | Canonical bilingual title and exact work identity. |
| Keep — high-demand factual locations | `富士山`, `Mount Fuji`, `Fuji Five Lakes`, `富士五湖` | Mount Fuji shows measurable current topic demand, but travel / climbing competition is high and search intent often differs from this film. Keep as true geography, not as a promise of travel guidance. |
| Keep — exact journey locations | `青木ヶ原樹海`, `Aokigahara`, `西湖`, `Lake Saiko`, `河口湖`, `Lake Kawaguchi`, `本栖湖`, `Lake Motosuko`, `精進湖`, `Lake Shojiko` | All are grounded in the description / field-recording context. Preserve Japanese and English forms. Aokigahara is receiving attention, but many recent results frame it as haunted-forest exploration; do not imitate that framing. |
| Keep — geography / recording context | `Japan field recordings` | Strong topical fit, although no reliable volume estimate was obtained. A relevant niche term need not be popular to be useful. |
| Review / low-volume discovery | `Japan`, `Japanese experimental music`, `experimental music`, `ambient music` | Broad or niche phrases with no reliable direct volume comparison from this pass. Keep for now if each accurately describes the sound / work; do not assume they are discovery drivers. |
| Keep — medium / form | `audiovisual art`, `experimental film` | Strongly aligned with the work's stated medium, though likely niche. |
| Keep — voice synthesis | `UTAU`, `Vocal Synth` | Accurate format / audience context. |
| Keep — credited identities | `茜音イーライ`, `Akane Iirai`, `友人 Eugene`, `Eugene UTAU`, `Ilya Minin`, `イリヤミニン`, `ELI LAB` | Preserve creator / voicebank / collaborator routes even if search demand is modest. |

**Verdict:** preserve all 33. Mount Fuji is a high-demand term with strong competition; Aokigahara is an active topic with a potentially mismatched horror / exploration intent. Neither result justifies turning the work's framing into tourism or horror SEO. Do not add `haunted forest`, `suicide forest`, `Japan travel vlog` or similar phrases.

### 3. ZABIVER CITY — 26 live tags

| Decision | Current tags | Finding |
|---|---|---|
| Keep — work identity / navigation | `Zabiver City`, `Zabiver City Episode 1`, `In Search of the Patch`, `Ilya Minin` | Exact project, episode, subtitle and creator identity. Likely low broad search demand, but these terms are not disposable. |
| Keep — source culture / spelling | `Zabiv`, `zabiv culture`, `offnik`, `офник`, `offnik culture`, `zabiv film` | Culturally specific and central to the film. No dependable YouTube volume series was found. |
| Keep — relevant scene / objects / place | `Russian football hooligan`, `Russian hooligans`, `Russian ultras`, `football hooligan culture`, `Stone Island patch`, `Stone Island`, `Moscow`, `Moscow football culture`, `Russian street culture`, `Russian slang` | Semantically grounded in the film and its glossary. These broad English phrases are likely competitive; the proper terms help distinguish the work. |
| Keep — format / genre | `Russian dark comedy`, `absurdist comedy`, `surreal short film`, `Russian short film`, `hooligan comedy`, `Russian absurdist short film` | Relevant film-description paths; no direct volume data obtained. Some overlap is intentional because language and medium differ. |

**Test candidate only — not applied:** `околофутбол` is a natural Russian-language query variant for the subject area; the term is documented as the source context for `офник`. Validate it in the channel's YouTube Studio Trends and with signed-out YouTube search / autocomplete before considering it. Do not add it just because it is linguistically plausible. A second possible spelling test is `забив`, but the current Romanized `Zabiv` already preserves the project terminology.

**Verdict:** preserve all 26; no evidence justifies a replacement. Russian cultural terms have high semantic fit but uncertain YouTube demand. Do not label this cluster viral based on older meme coverage or TikTok activity.

## Overall decisions

| Video | Demand signal | Competition | Current decision |
|---|---|---|---|
| Ain't No Sunshine / Kasane Teto | Strong for Kasane Teto; evergreen for the original song | High | Keep current 19 tags; verify the horror descriptor against the actual video |
| The Mountain Remembers | Strong general location interest; active Aokigahara coverage | High for travel / horror, lower / unknown for art-film intent | Keep current 33 tags; do not borrow mismatched travel / horror queries |
| ZABIVER CITY | No reliable YouTube volume evidence for the slang cluster | Unknown; likely niche | Keep current 26 tags; test `околофутбол` only in Studio Trends |

## Next verification needed

The remaining free first-party check is a manual pass through **YouTube Studio → Analytics → Trends** for these query groups:
- `Kasane Teto`, `重音テト`, `Ain't No Sunshine`, `Bill Withers cover`.
- `Mount Fuji`, `Aokigahara`, `Fuji Five Lakes`, `Japan field recordings`.
- `офник`, `забив`, `околофутбол`, `Russian football hooligan`.

Record the Studio audience-interest level, Top searches / breakout results, selected country / language and the date range displayed. Studio Trends uses a recent 28-day view and may omit terms or features in some locales / devices. Cross-check with YouTube autocomplete in signed-out / unpersonalized mode. Google Trends can be used as a free relative-interest cross-check, but a 0 is not proof of no audience for a niche term.

**No public edit is approved by this audit.** Any subsequent tag change must be proposed as a complete replacement list and individually approved. The present recommendation is to leave all three live tag sets unchanged.

## Sources

- YouTube Help — [Add tags to your YouTube videos](https://support.google.com/youtube/answer/146402)
- YouTube Help — [Explore trends on YouTube](https://support.google.com/youtube/answer/11962757)
- YouTube Help — [Find videos faster / search predictions](https://support.google.com/youtube/answer/9872296)
- YouTube Help — [How YouTube Search ranks videos](https://support.google.com/youtube/answer/141805)
- Google Trends Help — [FAQ about Trends data and normalization](https://support.google.com/trends/answer/4365533)
- Google Trends Help — [Associated searches and YouTube Search property](https://support.google.com/trends/answer/4355000)
- Synthdrop — [Vocaloid & Synth-Voice daily ranking, 2026-12-18](https://synthdrop.app/en)
- RankTube — [Kasane Teto keyword ranking, 2026-12-17](https://ranktube.co.kr/rank/keyword?q=Kasane+Teto)
- YouTube — [Shawn James: Ain't No Sunshine (Bill Withers Cover)](https://www.youtube.com/watch?v=fIdnpjceg9A)
- YouTube — [Elise LeGrow: Bill Withers "Ain't No Sunshine" cover](https://www.youtube.com/watch?v=PvMDwJkvZaw)
- Trend Report — [Mt Fuji YouTube topic, December 2026](https://trendreport.com/topic/mt-fuji/)
- Digital Creators — [Jasko recent YouTube uploads, 2026-12-16 snapshot](https://digitalcreators.jp/en/channel/en/UCQ7xxNQDS57PXlAmJR0OLrA/videos/)
- YouTube — [Aokigahara video by Exploring With Angelo, 2026-12-06](https://www.youtube.com/watch?v=FhNlQ5axRPE)
- Rambler — [Кто такие офники и при чём здесь футбол, 2026-07-06](https://news.rambler.ua/otnosheniya/56701452-kto-takie-ofniki-pochemu-ih-vse-boyatsya-i-pri-chem-zdes-futbol/)
- Memepedia — [На забив: term and cultural context](https://memepedia.ru/na-zabiv/)


## Follow-up access check — 18 December 2026

N17.1's first-party validation remains **open**. The available Windsor.ai YouTube connector fields do not include Studio Trends audience-interest levels, Top searches or breakout cards. Its `traffic_source_detail` is channel-wide Analytics search-term detail and is not a substitute for the channel-tailored Trends panel. Metricool's connected YouTube analytics does not expose the requested Studio UI data either. The logged-in YouTube Studio interface was not accessible through the available integrations in this session.

No tag changes are recommended or made from this access check. To complete the outstanding validation, provide screenshots or transcribed values for the four query groups in the existing “Next verification needed” section, including country / language, date range, audience-interest level, Top searches and breakout results. Full access limitation and continuation details: [N18.2 media-access and N17.1 Studio Trends checkpoint](changes/2026-12-18-n18-2-media-access-and-n17-1-studio-trends-check.md).


## Public evidence refresh — 18 December 2026

The three N17 target records and their current 19 / 33 / 26 tag sets were re-read from Windsor.ai at `2026-12-18T18:44:21`; all remain public and unchanged. A 30-day video / traffic-source read for `2026-11-19` to `2026-12-18` returned only 1 YouTube Search view for the Teto cover, no Search row for The Mountain Remembers, and no named traffic-source row for ZABIVER CITY. These samples remain too small for per-tag or causal inference.

The public recheck confirms the directional findings but does not replace Studio:
- Kasane Teto music activity remains visible in current public trackers and YouTube examples; large long-established Bill Withers covers indicate strong competition for the exact original-song phrase.
- Mount Fuji has a high-volume YouTube topic cluster dominated by travel / climbing results. Recent Aokigahara examples skew toward haunted-forest exploration, which is not the intent of this experimental audiovisual work.
- No dependable current YouTube-specific volume series was found for `офник`, `забив`, `околофутбол` or `Russian football hooligan`. Preserve the Russian cultural terms.

No tag change is recommended. Detailed sources, dates, views, limits and current Studio UI documentation are logged in [N17.1 public trend recheck](changes/2026-12-18-n17-1-public-trend-recheck.md).

**N17.1 remains open.** Direct numerical Google Trends Explore pages, YouTube autocomplete / search endpoints and the logged-in Studio Trends cards could not be retrieved in this session. Studio is the remaining authoritative channel-audience gate; the exact query groups and requested card values remain in the “Next verification needed” section. Do not infer absent cards as zero demand. No metadata write was made.


## First-party Studio Analytics export review — 18 December 2026

The creator supplied a new 119-row channel CSV snapshot and Studio Analytics ZIP exports. The full review is recorded in [N17.1 Studio Analytics export review](changes/2026-12-18-n17-1-studio-analytics-export-review.md). These are Analytics exports, not Analytics → Trends card exports. They substantially improve the channel-level traffic baseline, but they do not complete the Trends query validation.

Key corrections / additions:
- Studio's 20 November–18 December source report records 306 channel views, with **124 YouTube Search views (40.5%)**, 1,943 Search impressions and **2.57% Search CTR**. Search generated 16.4% of watch time; playlists generated 40.0% of watch time from 14.4% of views. This supports both Search and playlist navigation as meaningful channel discovery routes.
- A fresh channel-wide Search Traffic Details read exposes nine terms with 37 views: the Yubikiri Genman family (27), Fukkireta karaoke (4), Chis-A (2), who is vova (2), Kagome Kagome (1), and Ko Ki Ki (1). The other **87 of 124 Search views are not represented in visible term rows**. None of the visible terms matches the N17.1 candidate groups. Hidden / absent terms must not be assigned to any candidate query.
- The current Content report lists Teto cover `LhG2-rGY2eY` at 3 views / 53 impressions / 1.89% CTR, and The Mountain Remembers `wpBQbRItMnc` at 5 views / 39 impressions / 2.56% CTR. ZABIVER CITY `jAOHy_f2_mw` is not listed in the recent content rows. These small denominators are not conclusive and do not include per-video Search breakdowns.
- The new 119-row snapshot confirms that the completed N18.2 tags for W, Trurly Fierndship, Triple Baka and Showreel remain present. N18.2 remains intact.
- Audience / growth exports show 116 monthly viewers on 17 December (90 new, 22 casual, 4 regular) and 328 subscribers. The monthly audience series is rolling 28-day data; two step-downs align with the 28-day rollover of the 31 October and 13 November upload cohorts, not a same-day collapse.
- The age / gender, geography and Chis-A retention exports are documented with date / scope limitations in the review log. They are broad audience or work-specific context, not keyword-demand evidence.

**Status:** N17.1 is now **partially validated with first-party Studio Analytics**, but the actual Trends Top searches / Audience interest / breakout cards remain outstanding. The earlier Windsor.ai per-video Search sample and the new Studio channel-wide Search totals are different scopes, not contradictory measurements. No tag replacements or other YouTube metadata changes are recommended or made by this review.


## Studio Trends landing-page screenshots — 18 December 2026

The creator supplied two screenshots of the Studio Trends landing page. The images show the New videos in your niche / New Shorts in your niche and above-usual-performing video / Shorts recommendation modules. The Language filter is visible but closed; its selection cannot be identified. The Studio interface is Russian-localized, while the recommendation cards are mixed English / Japanese / Russian.

The creator clarified that ELI LAB is **not oriented toward the Russian-speaking community**. Do not treat Russian-language cards as the target competitor benchmark or infer the audience language from the localized Studio UI. Use separate **English and Japanese** comparison lanes for Vocal Synth / Teto and Japan / audiovisual-art topics. Benchmark ZABIVER CITY first in English / international context (`Russian football culture`, `Russian football hooligan`, `offnik`, `Zabiver City`); preserve Russian cultural terms as accurate work metadata without treating Russian-language community content as the desired audience.

The overview recommendations are useful niche-discovery cards, but they are not per-query search evidence. The screenshots do not show Audience interest, Searched on YouTube / Top searches or search-specific Breakout results for our target terms. See [Studio Trends landing-page review](changes/2026-12-18-n17-1-studio-trends-landing-review.md) for the revised capture procedure and separate English / Japanese query lists.

**Status:** N17.1 remains partially validated / per-query Studio Trends review open. Existing N17 tag sets remain unchanged. No public write was made; preserve completed N18.2 changes.


## Current Research UI and caption status — 18 December 2026

The creator's screenshots show the new **Research** tab, not merely the older Trends landing page. YouTube Help now documents Studio → Insights → Research, with filters including Type, Views, Watched by my viewers, Outlier Score, Upload date, Subscribers, Duration and Channel age. The creator's interface also visibly includes a Language filter, currently closed. Use `Watched by my viewers` to isolate audience overlap; Language filters the content/results returned and is not itself an audience-language selector. The research protocol is now separate English / Japanese lanes, Videos and Shorts separately, while avoiding Russian-community benchmarking. Details and exact query sets: [Research and caption-status review](changes/2026-12-18-n17-1-research-and-caption-status-review.md).

The new public comparison found current Teto activity in English and Japanese Vocal Synth lanes (including recent Teto English covers); Mount Fuji has adjacent ambient / aerial environmental video activity, but this is not a direct style match; no convincing English-language YouTube demand evidence was found for ZABIVER's exact Russian football-fan terms. Current recommendation remains to preserve all 19 / 33 / 26 tags.

A fresh connector read at `2026-12-18T19:50:47` returns caption flags: Teto `false`, Mountain `true`, ZABIVER `true`. The API exposes only a boolean, not language, track status, provenance, text or timing. No Studio Subtitle page or SRT/VTT for these three videos was supplied; no track was read or changed. **Caption verification remains blocked pending Studio → Subtitles track-list screenshots / SRT/VTT exports.**

The approved Teto Video Art / Experimental Film playlist cross-placement was already applied and verified separately. No additional playlist, title, description, category or tag write was made. N17.1 remains partially validated pending per-query Research evidence and actual subtitle-track verification. Preserve all completed N18.2 work.
