# N18.1 — channel keywords and Vocal Synth tag architecture audit

**Date:** 2026-12-18  
**Channel:** eli_lab / @elilab (channel title returned by connector: `エリさん`)  
**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**Status:** N18.1 audit complete. Creator confirms both approved Studio settings have been saved. Two video-level corrections are applied and read-back verified: Kagamine Rin spelling in Dymohod, and removal of the inaccurate Vocaloid tag from the original UTAU Short. Two Teto/Miku cases and the Fukkireta pair remain held for direct media review.

## Executive result

The channel needs two distinct layers:

1. **Channel keywords:** describe the channel as a whole—its creator identity, interdisciplinary media, and recurring practices. They should not be a dump of individual Vocaloid songs, characters, producers, or fandom terms.
2. **Video tags:** describe the specific upload: the actual synthesis engine, voicebank / singer, work title, source music / producer where relevant, language, medium, collaborators, and video format.

The supplied competitor list contains **66 distinct terms** after removing the duplicate `VOCALOID` entry. Only two are already present in the current public-video tag vocabulary: `Vocaloid` (case-insensitive; on 6 public videos) and `初音ミク` (on 5). The other 64 are not current public-video tags. This is not a reason to add them: most are song titles, producers, characters, memes, or community-specific terms that only fit individual works.

The live catalogue contains a substantial Vocal Synth body of work, but it is technically heterogeneous. Current tag-family coverage includes:
- `vocal synth` / `vocal synthesis` umbrella terms: 32 public videos;
- UTAU-specific terms: 23 public videos;
- Vocaloid / Teto / Miku-related tag families: 23 public videos;
- Synthesizer V variants: 6 public videos;
- VoiSona / Chis-A terms: 3 public videos;
- Voice Changer terms: 3 public videos.

These groups overlap and are not additive. They describe different metadata paths, not mutually exclusive channel sections.

**Recommendation:** do not add the competitor list wholesale and do not rename all voice-synthesis content “VOCALOID”. Keep the accurate engine / voicebank distinction. First settle the channel-keyword baseline in Studio; then make only individually reviewed video-level corrections.

## 1. Source and method

The connected YouTube integration was read for account reference `220317` on 2026-12-18. The current metadata inventory returned 202 classified video records, of which 119 are public. The read included current titles, descriptions, tags, publication dates and privacy states.

A Vocal Synth review cohort of **43 public videos** was selected by matching relevant terms in the title, description or current tags. This is a candidate cohort for the taxonomy review, not a claim that all 43 use the same voice technology.

Across the 119 public videos:
- 1,334 distinct current tag strings were present.
- Mean tag count was 22.3 per public video.
- `Kasane Teto` appears on 19 videos; `重音テト` on 14.
- `vocal synth` appears on 28; `Japanese vocal synth` on 11; `vocal synthesis` on 11.
- UTAU tag vocabulary includes `UTAU` (22), `UTAU original` (14), `UTAU original song` (12), `Japanese UTAU` (12), `UTAUloid` (8), `UTAU music` (8), and `UTAU voicebank` (5). Counts overlap because videos carry multiple terms.

These are counts of existing tags across videos, not search-volume, impressions, view attribution, or ranking metrics. YouTube Analytics does not attribute views to individual tags.

## 2. Channel keywords — screenshot baseline and proposal

### Verified current baseline

The creator supplied a screenshot of **Settings → Channel → Basic info → Keywords**. It shows these 13 current keywords and a Studio counter of **254/500**:

```text
Ilya Minin
eli_lab
digital art
experimental animation
sound design
multimedia art
avant-garde animation
contemporary digital artist
audiovisual art
computer graphics art
abstract video art
creative animation
experimental sound art
```

This closes the previous baseline gap. The channel-level settings are now directly observed rather than inferred from the connected integration.

### Proposed revised channel keywords — draft only

The revised proposal preserves the strongest current terms and adds stable identity aliases, media / discipline coverage, and the actual vocal-synthesis platforms represented in the archive. It removes two broad overlapping terms—`creative animation` and `avant-garde animation`—because `experimental animation` is already present and is a closer description of the practice.

**Serialized length: 454 / 500 characters** using YouTube's documented space-separated format with quotation marks around multi-word phrases.

```text
"Ilya Minin" eli_lab "digital art" "experimental animation" "sound design" "multimedia art" "contemporary digital artist" "audiovisual art" "computer graphics art" "abstract video art" "experimental sound art" "Ilya Minin Eli" "Eli Minin" "ELIAS ADAMS" エリさん イリヤミニン "experimental film" "sound art" "experimental music" "electronic music" "vocal synth" UTAU Vocaloid "Synthesizer V" VoiSona "field recordings" "performance art" folklore "digital mythology"
```

**Preserved current terms:** `Ilya Minin`, `eli_lab`, `digital art`, `experimental animation`, `sound design`, `multimedia art`, `contemporary digital artist`, `audiovisual art`, `computer graphics art`, `abstract video art`, `experimental sound art`.

**Removed from current set in this proposal:** `creative animation`, `avant-garde animation`. These are not inherently inaccurate, but add less distinct meaning beside `experimental animation`.

**New terms:** `Ilya Minin Eli`, `Eli Minin`, `ELIAS ADAMS`, `エリさん`, `イリヤミニン`, `experimental film`, `sound art`, `experimental music`, `electronic music`, `vocal synth`, `UTAU`, `Vocaloid`, `Synthesizer V`, `VoiSona`, `field recordings`, `performance art`, `folklore`, `digital mythology`.

The creator approved and reports saving this exact 454-character value in Studio. The connector cannot read the setting for independent verification. The additions reflect the channel description and actual catalogue, rather than copying the supplied competitor tag list. Individual voicebank and character names remain video-level terms.

**Not included:** `Cakelink` remains a possible archival alias, but should not be elevated to a channel keyword without confirming its role as a current, durable channel identity. Individual characters such as Kasane Teto, Akane Iirai, SPIDER, Eugene, Hatsune Miku or Kaai Yuki should remain video / series terms.

YouTube's Data API documents `brandingSettings.channel.keywords` as a space-separated list, with quotation marks around multi-word keywords and a 500-character maximum. The creator confirms the approved value has now been saved manually. The connector does not expose this field for independent read-back.

## 3. Upload defaults — separate baseline and proposal

### Verified current baseline

The second supplied screenshot is **Settings → Upload defaults → Basic info → Tags**, not the channel Keywords field. It shows 18 default tags and a Studio counter of **353/500**:

```text
Ilya Minin
Eli
eli_lab
digital art
computer graphics art
experimental animation
sound design art
multimedia art
contemporary digital artist
avant-garde animation
abstract video art
audiovisual performance
experimental visuals
CG animation art
digital soundscape
art and animation
creative animation
experimental sound art
```

These are defaults for future web uploads through YouTube's browser upload flow. They do not retroactively modify existing videos, and YouTube says defaults do not apply to uploads made through mobile apps or video editors.

### Proposed upload-default tag set — creator approved

Because the channel publishes music, UTAU, animation, experimental film, sound art, archive documents and other forms, default tags should avoid assigning a genre or medium to every new upload. The creator approved this identity-only baseline:

```text
Ilya Minin, Eli, eli_lab, Ilya Minin Eli
```

This keeps the creator / channel identity consistent while leaving all descriptive tags to the individual video. Remove `digital art`, `experimental animation`, `sound design art`, `multimedia art`, `avant-garde animation`, `abstract video art`, `audiovisual performance`, `experimental visuals`, `CG animation art`, `digital soundscape`, `art and animation` and `experimental sound art` from the default template—not from existing videos. Those terms can still be used on any upload where they fit.

The creator confirms this four-tag identity-only set has now been saved manually. The connector has no Upload defaults write action or read-back. The creator should still check the tags after each upload and add the specific engine, voicebank, language, collaborator, source / song and medium as appropriate.

## 4. Video-tag taxonomy

Use the following distinction when reviewing or proposing complete tag lists:

| Taxonomy | Accurate use |
|---|---|
| **UTAU** | UTAU engine / ecosystem, UTAU original songs, voicebanks, Japanese UTAU, CVVC and performer / voicebank aliases. |
| **Vocaloid** | The actual Vocaloid software / ecosystem and genuinely relevant works, characters or covers. Do not use it as a blanket substitute for every synthesized voice. |
| **Synthesizer V** | Use `Synthesizer V`, `SynthV` or `Synth V` only where that engine is actually used. Standardize variants only when the same underlying engine is confirmed. |
| **VoiSona / Chis-A** | Use `VoiSona`, `Chis-A` and `知声` on the corresponding work; retain Japanese and English forms where helpful. |
| **Voice Changer** | Preserve this as its own production method. Do not relabel a voice-changer performance as a native SynthV or Vocaloid performance unless that is also true. |
| **Vocal-synth umbrella** | `vocal synth`, `vocal synthesis` and `Japanese vocal synth` can help connect the wider body of work, but should describe the actual upload and not replace its specific engine. |
| **Character / voicebank / collaborator** | Use the exact performer, character and credited identity. Preserve voicebank aliases and collaborator spellings. |
| **Work / source / format** | Use the original song / cover / remix title, source composer or producer when genuinely credited, and the actual media format (music video, experimental animation, performance, visualizer, etc.). |

A single upload may legitimately combine several of these layers. For example, a Kasane Teto work can also be UTAU, Synthesizer V or Voice Changer depending on the actual production. The singer's character name does not by itself identify the synthesis engine.

## 5. Review findings from the supplied competitor vocabulary

### Terms already represented in the channel

- `VOCALOID` → current forms `Vocaloid` / `vocaloid`, on 6 public videos.
- `初音ミク` → exact Japanese form on 5 public videos. The English form `Hatsune Miku` occurs on 6.

These terms are not automatically appropriate for every UTAU or SynthV upload. Their presence should be tied to the actual work / character / engine.

### Terms not present in the current public tag vocabulary

The remaining 64 supplied terms did not appear as current public-video tags in the live inventory. They include:
- `ボカロ`, `プロセカ`, `プロセカNEXT`;
- song titles such as `メズマライザー`, `強風オールバック`, `未完成讃歌`, `ももいろの鍵`, `ロリ神レクイエム`, `CIRCUS PANIC` and others;
- creator / producer names such as `Adeliae`, `TAK`, `サツキ`, `じーざすP`, `WONDERFUL★OPPORTUNITY!`;
- character / performer and dance / meme vocabulary such as `雨衣`, `しぐれうい`, `踊っチャイナ`, `ブレインロット` and others;
- `eng sub` / `eng sub vocaloid`.

These are **candidate terms only when the specific upload has the relevant connection**:
- Do not add `プロセカ` or `プロセカNEXT` absent a genuine Project Sekai relationship.
- Do not add a song or producer tag merely because another uploader used it. For a cover / remix, identify the original source and credits first.
- Add subtitle-related wording only when the target video actually has the relevant published subtitle track. The integration's caption-availability boolean does not establish language, timing, or whether a track is human-authored.
- `ボカロ` may be worth testing for a genuinely relevant Japanese vocal-synth upload, but it should not be applied across all UTAU, SynthV and VoiSona work without evidence and a fit check.

## 6. Record-level fit-check queue

The initial N18 media-fit review led to four specific corrections: Kagamine Rin spelling, UTAU/Vocaloid terminology, and removal of Miku / Triple Baka references from two Teto-only videos after the creator clarified their visual contents. The Fukkireta original / karaoke pair remains held for source / media review.

| Video | Finding | Disposition |
|---|---|---|
| [二十歳 (In Her 20-s) — Akane Iirai (UTAU) `DoYyGbaN1tE`](https://www.youtube.com/watch?v=DoYyGbaN1tE) | The title and description identify an original UTAU excerpt, but the former tag list included `Vocaloid`. | **Applied and verified.** Removed only `Vocaloid`; preserved the other 14 tags. A non-aggregated read-back confirms the tag is absent and 14 remain. |
| [Dymohod `2fLbsIePb-U`](https://www.youtube.com/watch?v=2fLbsIePb-U) | The previous record had a spelling error in two description locations and one tag. The creator confirmed `Kagamine Rin`. | **Applied and verified.** Both description occurrences and the tag now use `Kagamine Rin`; all other credits remain unchanged. |
| [Kasane Teto — Teto? `oEGjDnbaNYk`](https://www.youtube.com/watch?v=oEGjDnbaNYk) | Creator confirms the video features Kasane Teto only. The former tags included 12 Miku / Teto-and-Miku / Triple Baka references. | **Applied and verified.** Removed those 12 references, preserved the other 27 tags (including `vocaloid`, whose engine / audience meaning was not evaluated here). Fresh read-back confirms 27 tags and no Miku / Triple Baka terms. |
| [Kasane Teto — Tetopocalypsis (Gallery Version) `LqmzfxUYRPI`](https://www.youtube.com/watch?v=LqmzfxUYRPI) | Creator confirms the video features Kasane Teto only. The former tags included 12 Miku / Teto-and-Miku / Triple Baka references. | **Applied and verified.** Removed those 12 references and preserved the other 25 tags, including Teto / Tetoris names and medium terms. Fresh read-back confirms 25 tags and no Miku / Triple Baka terms. |
| [Fukkireta / 吹っ切れた `yrhaxUmj_3A`](https://www.youtube.com/watch?v=yrhaxUmj_3A) and [karaoke version `cK57_pyetCY`](https://www.youtube.com/watch?v=cK57_pyetCY) | The karaoke description identified `Ochame Kinou` by Gojimaji P; public song references confirm `おちゃめ機能` / `Ochame Kinou` is the Teto song by ゴジマジP (Gojimaji-P, alias LamazeP), associated with the Fukkireta name / meme. Creator confirms these ELI LAB videos are Teto-only. | **Applied and verified.** Removed 12 Miku / Teto-and-Miku / Triple Baka tags from each. Added English / Japanese song and producer names; main-video description now includes source credit; karaoke description normalized and retains its link to the main upload. Final 36 tags on main, 40 on karaoke; fresh per-video reads confirm no Miku / Triple Baka terms. |

Execution details: [N18 Kagamine / UTAU corrections](changes/2026-12-18-n18-video-metadata-corrections.md) · [Teto-only tag corrections](changes/2026-12-18-n18-teto-only-metadata-corrections.md) · [Fukkireta source / karaoke corrections](changes/2026-12-18-n18-fukkireta-source-and-karaoke-metadata.md).

## 7. Research limitations and rules

- No per-tag views or tag-attributed discovery data is available. Tag frequency across uploads is not demand.
- The current connector exposes video tags and channel description but not channel Keywords. It also cannot update channel Keywords.
- YouTube's official guidance says tags are mainly useful for common spelling mistakes and otherwise play a minimal role in discovery. Its search guidance identifies title / description / video-content relevance and engagement as ranking factors.
- The competitor list is useful for vocabulary discovery, not evidence that those terms will bring viewers to the channel.
- N17.1's manual Studio Trends validation remains a separate pending task. No new numeric search-volume estimates were obtained in this pass.

### Sources

- YouTube Help — [Manage channel settings](https://support.google.com/youtube/answer/2976814?hl=en): Studio location of the channel Keywords field.
- YouTube Help — [Set default upload settings](https://support.google.com/youtube/answer/2660027?hl=en): upload defaults apply to web uploads through youtube.com/upload, not mobile or video-editor uploads.
- YouTube Data API — [Channels resource](https://developers.google.com/youtube/data/reference/rest/v3/channels): `brandingSettings.channel.keywords`, 500-character maximum, space-separated terms and quoted multi-word phrases.
- YouTube Help — [Add tags to your YouTube videos](https://support.google.com/youtube/answer/146402): tags are primarily useful for common misspellings and play a minimal role otherwise.
- YouTube Help — [YouTube performance FAQ & troubleshooting](https://support.google.com/youtube/answer/141805): search relevance and engagement signals.
- YouTube Culture & Trends Report — *Animation's New Wave*, pp. 5–7: animation memes, animatics, series and a Japanese Vocaloid dance-animation example. This supports separating formats and participatory communities, not copying unrelated tags.
- YouTube Culture & Trends Report — *In Search of Mainstream*, pp. 4–6: visibility, comprehension and participation are distinct cultural signals; niche communities can matter without becoming mainstream.
- YouTube Culture & Trends Report — *Top Lists of the Year 2026*, p. 14: the Japan Top Lists are a country-specific snapshot, not video-tag search-volume evidence.

## 8. Next actions

1. The creator confirms that the approved 454-character Channel Keywords and four-tag identity-only Upload defaults values are now saved in Studio. The connector cannot independently read those two settings.
2. The Kagamine Rin spelling correction and UTAU/Vocaloid terminology correction are applied and read-back verified. See [N18 video metadata corrections](changes/2026-12-18-n18-video-metadata-corrections.md).
3. Keep the Fukkireta original / karaoke pair unchanged until direct source / media review supports precise tag decisions. The two creator-confirmed Teto-only videos are corrected and verified.
4. Later, review the same architecture for experimental film, CGI, sound art, performance and archive / historical works—without forcing all of them into one taxonomy.

**N18.1 settings proposals are creator-confirmed saved. Four video-level corrections are applied and read-back verified; only the Fukkireta original / karaoke source review remains held in this batch.**
