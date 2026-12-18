# N18.2 — media-access continuation and N17.1 Studio Trends access check

**Date:** 2026-12-18  
**Branch:** `main` only  
**Windsor.ai YouTube account:** `220317`  
**Metricool brand:** `9017699`  
**Status:** fresh metadata re-read completed; source-media inspection and first-party Studio Trends validation remain open. **No YouTube writes were made.**

## 1. Repository and evidence boundary

The repository branch search returned `main` as the only branch. The current N18.2 gate is unchanged: W, Trurly Fierndship and Triple Baka require source-media review before any visual-content or source-treatment tags are proposed.

A fresh Windsor.ai `get_fields` discovery and per-video `get_data` pull were run for all three IDs. The returned rows have `data_fetched_at = 2026-12-18T17:56:21` and an empty `cache_age` object. This is a newer individual metadata snapshot than the cached 16:36 catalogue used in the prior follow-up.

The connector exposes title, description, tags, category, visibility, length, caption availability, thumbnail URL and video URL, but not playable video or frame data. All three records report `video_has_captions = false`. The direct YouTube watch pages could not be opened in this session. A thumbnail URL in a metadata row is not evidence that the actual source video has been inspected; no thumbnails or covers were edited or used as a substitute for the work. Therefore no claim of frame-level review is made.

## 2. Fresh per-video records

All three current records are public. Their current metadata follows.

### W — `5YdNlRgHuuk`

- **Title:** `W — Experimental Video Collage | Ilya Minin (Eli)`
- **Published:** 2022-07-06; **length:** 2:18; **category:** Film & Animation.
- **Description evidence:** identifies the work as a video-collage piece from early studies, states that all archive materials were taken from `web.archive.org`, and credits Ilya Minin (Eli) — Video art.
- **Current tags (22):** `Ilya Minin`, `abstract video art`, `art film`, `artistic collaboration`, `artistic video expression`, `collage video art`, `contemporary artist`, `contemporary video art`, `creative video`, `digital decay`, `digital storytelling video`, `emotional narrative`, `emotive visuals`, `experimental filmmaking`, `experimental video`, `hauntology`, `multimedia art`, `narrative video art`, `surreal video art`, `video art community`, `visual art performance`, `visual poetry`.
- **Disposition:** provenance is now explicit in the description, not merely inferred from the earlier short summary. A precise `Internet Archive` / archival-source tag may be worth considering, but the edit's actual use and prominence of those materials still cannot be judged without viewing the piece. No replacement list prepared; no write.

### Trurly Fierndship — `B610CDVHkJY`

- **Title:** `Trurly Fierndship (Official Video)` — preserve this spelling.
- **Published:** 2022-01-27; **length:** 2:54; **category:** Music.
- **Description evidence:** carries music-video / friendship / Geztalt Lab hashtags and a long friendship text; it does not explain the tags `mushorts` or `karacal`.
- **Current tags (9):** `3D cat animation`, `CG videoclip`, `cgi`, `floppa`, `friendship`, `karacal`, `meme`, `mushorts`, `wild cats`.
- **Disposition:** neither `mushorts` nor `karacal` has been explained by the retrieved description or available source results. The video title is not corrected. Do not delete, normalize or replace either term without source / visual evidence and an exact approved replacement list. No write.

### Triple Baka — `MK1-yavSP3k`

- **Title:** `Triple Baka (LamazeP) | Conceptual 3D Art Film by Ilya Minin`
- **Published:** 2025-07-30; **length:** 4:36; **category:** Film & Animation.
- **Description evidence:** says the source song is `Triple Baka` by LamazeP and that the rhythm is warped; frames the film as an ARG-like conceptual narrative with a fog-stranded stroll, three strangers and an abandoned barn. It explicitly states that the work is less about Teto, Miku or Neru than about the creator's translation of reality's cracks. It credits visuals, 3D animation and sound design to Ilya Minin, and says it was made in Blender 4.4.3 with the `eli_lab` pipeline extension.
- **Current tags (7):** `3D Art Film`, `Experimental Animation`, `LamazeP`, `Liminal Spaces`, `Surreal Storytelling`, `Triple Baka Cover`, `Vocaloid Visuals`.
- **Disposition:** Blender 4.4.3 is now directly supported as production provenance by the description and is a potential precise tag candidate. Whether the three Vocal Synth characters are visibly depicted, and whether `Triple Baka Cover` is the most accurate description of the altered source-track treatment, still require viewing. The source song's canonical cast is not proof of the film's visible cast. Keep this work separate from Teto-only uploads. No replacement list prepared; no write.

## 3. What would resolve the media gate

The remaining evidence can be supplied as the original video files, short playable excerpts, or creator-exported stills with timestamps and a short production note.

- **W:** representative frames showing where and how the `web.archive.org` materials enter the collage; clarify whether the archive is a source corpus, interface motif, or both.
- **Trurly Fierndship:** representative frames of the cat / character design, title cards and any on-screen text; clarify the intended meaning or provenance of `mushorts` and `karacal`.
- **Triple Baka:** representative frames showing whether Teto, Miku and/or Neru are actually depicted; clarify whether the soundtrack is a cover, remix / edit, or another treatment of LamazeP's source; Blender 4.4.3 is already stated in the description.

Stills can resolve subject / visual-fit questions but may not resolve motion, edit structure or audio treatment. For those, a source video or short excerpt is preferable.

## 4. N17.1 — first-party Studio Trends validation

The N17.1 audit still requires a manual YouTube Studio → Analytics → Trends review for these query groups:

- `Kasane Teto`, `重音テト`, `Ain't No Sunshine`, `Bill Withers cover`.
- `Mount Fuji`, `Aokigahara`, `Fuji Five Lakes`, `Japan field recordings`.
- `офник`, `забив`, `околофутбол`, `Russian football hooligan`.

A fresh Windsor.ai field discovery found no Studio Trends / audience-interest / Top-searches dataset. Its `traffic_source_detail` field is a channel-wide YouTube Analytics breakdown and is not the channel-tailored Trends panel. Metricool's connected analytics likewise does not supply the requested Studio Trends cards. The logged-in Studio UI is not accessible through the available integrations in this session.

**N17.1 is therefore still open, not failed and not completed.** To close it, provide Studio Trends screenshots or transcribe each query card with the displayed country / language, date window, audience-interest level, Top searches and breakout results. Keep the existing three N17 tag lists unchanged; this access check creates no new tag recommendation.

## 5. Actions and guardrails

- No title, description, tag, category, privacy, playlist or thumbnail write was made.
- No successful prior YouTube write was replayed.
- Do not use vidIQ. Keep Windsor.ai account `220317` and Metricool brand `9017699` as the connected integrations.
- Every future video tag change still requires a complete exact replacement list, explicit approval, an immediate per-video pre-write read and independent read-back.
- Preserve title spelling, source credits, archive provenance and the distinction between source-song cast and characters actually shown in the creator's film.
