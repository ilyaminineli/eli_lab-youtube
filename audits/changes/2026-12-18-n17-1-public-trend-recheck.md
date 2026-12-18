# N17.1 — public trend recheck and first-party Studio gate

**Date:** 2026-12-18  
**Branch:** `main`  
**YouTube account:** Windsor.ai `220317`  
**Scope:** refreshed public corroboration and current analytics / metadata context for the three N17 Batch 01 uploads.  
**Status:** public evidence recheck recorded; exact Google Trends values and first-party YouTube Studio Trends cards remain unavailable. **No metadata changes made.**

## 1. Current channel records and 30-day analytics

A fresh per-video Windsor.ai read at `2026-12-18T18:44:21` returned the current records for all three N17.1 videos. The result had an empty cache-age object. All remain public; current tag counts remain 19 / 33 / 26, with titles, descriptions and categories unchanged.

| Work | Video ID | Lifetime views at fetch | Category | Current tags |
|---|---|---:|---|---:|
| Ain't No Sunshine / Kasane Teto | `LhG2-rGY2eY` | 326 | Music | 19 |
| The Mountain Remembers | `wpBQbRItMnc` | 183 | Music | 33 |
| ZABIVER CITY | `jAOHy_f2_mw` | 25 | Film & Animation | 26 |

A separate analytics pull for **2026-11-19 through 2026-12-18** returned per-video rows broken down by traffic source:

- **Ain't No Sunshine / Kasane Teto:** 1 Subscriber view, 1 YouTube channel view and **1 YouTube Search view** (3 views across returned rows).
- **The Mountain Remembers:** 4 YouTube channel views, 2 playlist views and 0 No-link / Other views. No YouTube Search row was returned (6 views across returned rows).
- **ZABIVER CITY:** one row with an empty traffic-source label and 0 views; no named search-source row was returned.

This is a very small 30-day sample, not a measure of total query demand. It is not tag attribution; YouTube Analytics does not identify which individual tag led to a view. Do not infer a causal effect or virality from these rows.

## 2. Kasane Teto / 重音テト and Ain't No Sunshine

### Current topical activity

- YouTube's video record for [Dream / Kasane Teto, Kasane Teto SV](https://www.youtube.com/watch?v=EFW8iydt31s) shows it was published **9 October 2026** and had **806,931 views** at the current crawl.
- A Noeko vocal-synth trend report, updated **17 December 2026 at 23:35 UTC**, lists Tokyo Manaka's Teto SV2 track / video **Poor Poor** at **3,579,088 total views**, with a reported peak of 596,162 views per day on **3 December**. The same report lists **Brain Rot** at 73,993,751 total views, with a daily peak of 289,028 on **12 December**. These demonstrate active Teto-adjacent music audiences, not search volume for this channel's exact cover.
- Japanese YouTube Vocaloid daily rankings on **18 December 2026** and **17 December 2026** still include Teto-related uploads, including mixed-voice and cover entries. The entries visible in the cited pages are not all high-ranking; their presence is not itself a demand-volume estimate.

Sources:
- YouTube: [Dream / Kasane Teto](https://www.youtube.com/watch?v=EFW8iydt31s)
- Noeko: [Tokyo Manaka / Kasane Teto SV2 — Poor Poor and Brain Rot trend data](https://noeko.media/news/poor-poor-tokyo-manaka-teto-brain-rot-prequel)
- Vocaloard: [YouTube Vocaloid daily ranking — 18 December 2026](https://vocaloard.injpok.tokyo/?d=2026-12-18&g=3), [17 December 2026](https://vocaloard.injpok.tokyo/?d=2026-12-17&g=3)

### Exact song competition

The exact original-song phrase is heavily competitive in long-established cover results:
- [Shawn James — Ain't No Sunshine (Bill Withers Cover)](https://www.youtube.com/watch?v=fIdnpjceg9A), published **21 May 2017**, recorded at **42,700,331 views** in the current YouTube result.
- [Elise LeGrow — Bill Withers "Ain't No Sunshine" cover](https://www.youtube.com/watch?v=PvMDwJkvZaw), published **29 July 2014**, recorded at **35,384,549 views** in the current YouTube result.

**Disposition:** keep the exact 19 tags. The current Teto audience activity supports preserving the artist / character terms, but it does not justify unrelated trending song terms. The large legacy covers show broad phrase competition, not the search demand for Teto covers specifically. Keep `psychological horror music video` only under the existing fit-check rule: the descriptor should be judged against the work itself, not trend popularity.

## 3. Mount Fuji / Aokigahara / Fuji Five Lakes

### Mount Fuji topic competition

Trend Report's page, updated **14 December 2026**, identifies **84 YouTube videos from 76 channels** in its Mount Fuji ranking set, with about **119,100 views per day** for the week of **13 December**, up 8% against 28 days earlier. Its leading results are largely travel guides, climbing videos and current-event coverage rather than experimental film or field-recording art.

A separate recent travel signal: Solo Solo Travel's **2 Day Snowiest -12°C Mount Fuji Train Trip** was published **12 December 2026** and the tracker showed **507,176 views** by 17 December. This reinforces that the generic Mount Fuji term is competitive and often travel-intent led.

Sources:
- [Trend Report — Mt Fuji YouTube topic, December 2026](https://trendreport.com/topic/mt-fuji/)
- [Solo Solo Travel — recent uploads](https://digitalcreators.jp/en/channel/en/UCtKSBH_lkYBMtTf4QS8YDAQ/videos/)

### Aokigahara intent distinction

Two recent videos show active horror / expedition framing:
- Jasko's **Camping in Japan's Most Haunted Forest | Aokigahara** was published **11 December 2026** and was listed at **122,330 views** in a 16 December snapshot.
- Exploring With Angelo's **Our Scariest Night Camping in the Haunted Japanese Forest | Aokigahara** was published **6 December 2026** and was listed at **37,482 views**.

This content targets haunted-forest / exploration intent. That is not the same as the user's experimental audiovisual transformation of a journey, field recordings, memory and folklore.

An older adjacent reference is [Flowers for Bodysnatchers — Aokigahara](https://www.youtube.com/watch?v=dEInBC-VMhg), published **10 November 2015**, a dark-ambient / field-recording work. It is a closer aesthetic neighbour than the current horror-expedition results, but its 18,940 recorded views do not establish present demand.

Sources:
- [Jasko latest uploads, 16 December snapshot](https://digitalcreators.jp/en/channel/en/UCQ7xxNQDS57PXlAmJR0OLrA/videos/)
- [Exploring With Angelo — Aokigahara, 6 December 2026](https://www.youtube.com/watch?v=FhNlQ5axRPE)
- [Flowers for Bodysnatchers — Aokigahara](https://www.youtube.com/watch?v=dEInBC-VMhg)

**Disposition:** preserve all 33 tags and the correct geographic terms. Do not add or borrow `haunted forest`, `suicide forest`, travel-vlog, climbing or adventure intent. Topic activity is real, but broad competition and search intent are mismatched to the artwork.

## 4. ZABIVER CITY — Russian football-fan vocabulary

The fresh search pass did not surface a dependable current YouTube-specific volume series or a robust recent set of indexed YouTube results for the exact terms `офник`, `забив`, `околофутбол` and `Russian football hooligan`. Some adjacent Russian-language material appears on other platforms, but cross-platform results must not be presented as YouTube demand.

The current 30-day Windsor.ai record still has no named source row for ZABIVER CITY, and only 25 lifetime views at the time of the 18:44:21 metadata read. That does not prove zero demand: the channel is small, the terms are niche, and low-volume queries may not appear in analytics.

**Disposition:** retain all 26 tags and the exact cultural vocabulary. Keep `околофутбол` as a Studio Trends test query only, not an approved tag addition. Do not label the query group viral or replace specific Russian terms with broad English SEO.

## 5. Google Trends and YouTube Studio — access boundary

Direct numerical Google Trends Explore pages for the exact term comparisons could not be retrieved through this session. Direct YouTube search-result and autocomplete endpoints were also inaccessible. Therefore **no Google Trends index, autocomplete result, absolute search volume or query-volume estimate is claimed**.

Google's current help documentation establishes:
- Google Trends compares normalized relative interest, not absolute search counts; low-volume terms can show 0 and small fluctuations on low-volume terms may be statistical noise.
- A search term measures the exact literal sequence of characters; a topic can group a broader concept. Cross-language comparisons must use like-for-like term/topic selections and the appropriate region.
- The YouTube Studio Trends tab's **Top searches** card is based on the channel's audience and saved searches over the last 28 days. **Audience interest** uses views of more than 1,000 per week over the last 28 days and is shown as a qualitative level. Some insights can be unavailable depending on country, language and device. YouTube notes that the Studio Trends interface is being updated gradually from July 2026.

Official sources:
- [YouTube Help — Explore trends on YouTube](https://support.google.com/youtube/answer/11962757)
- [Google Trends Help — FAQ about Trends data](https://support.google.com/trends/answer/4365533)
- [Google Trends Help — Compare search terms and topics](https://support.google.com/trends/answer/17309543)
- [Google Trends Help — Compare Trends search terms across languages](https://support.google.com/trends/answer/4359550)

Neither Windsor.ai's connected YouTube fields nor Metricool exposes the logged-in Studio Trends cards. Channel-wide `traffic_source_detail` remains a separate Analytics report and cannot replace those cards.

## 6. N17.1 decision and remaining evidence

**Current recommendation remains: no tag replacements.** Preserve the current 19 / 33 / 26 tag sets.

Public corroboration is refreshed, but N17.1 is **not complete**. The first-party, channel-audience check still requires creator-supplied screenshots or transcribed Studio cards for the exact query groups already listed in the main N17.1 audit:
1. `Kasane Teto`, `重音テト`, `Ain't No Sunshine`, `Bill Withers cover`.
2. `Mount Fuji`, `Aokigahara`, `Fuji Five Lakes`, `Japan field recordings`.
3. `офник`, `забив`, `околофутбол`, `Russian football hooligan`.

For each query, capture the country / language if the Studio interface displays it, the date window, the qualitative **Audience interest** level, **Top searches / Searched on YouTube**, and useful **Breakout videos / Recent videos** cards. If a card is absent, record “not shown” rather than inferring zero demand. Do not confuse a Content gap for Shorts with demand for the channel's long-form work.

No public metadata change is proposed or made by this recheck. Do not disturb the completed N18.2 replacements. Continue excluding vidIQ.
