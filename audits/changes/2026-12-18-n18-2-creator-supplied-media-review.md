# N18.2 — creator-supplied media review and exact tag proposals

**Date:** 2026-12-18  
**Branch:** `main` only  
**Channel account:** Windsor.ai YouTube `220317`  
**Status:** visual review completed; creator approved all three exact tag proposals; all three tag-only writes succeeded and were independently verified. See [execution log](audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md).

## 1. Evidence reviewed

The creator supplied 12 stills in this conversation: 3 for W, 2 for Trurly Fierndship and 7 for Triple Baka, together with direct editorial clarification. These are still-frame observations, not a substitute for full-motion or audio review.

A fresh Windsor.ai per-video metadata read at `2026-12-18T18:35:00` confirmed the exact current tag sets, public visibility and categories for all three uploads. The result returned an empty cache-age object. The Telegram post links provided for Triple Baka (482, 503 and 485) could not be opened through the available web session; the artist's accompanying explanation in this conversation is therefore the basis for their additional context.

No thumbnail, cover, title, description, category, privacy state or playlist was changed.

## 2. Visual and source findings

### W — `5YdNlRgHuuk`

The three supplied frames show fragments of pre-existing source imagery, including a bowl / hands, a stylised white mark on blue and a door. The creator confirms that archival materials were assembled into an **associative montage**.

This resolves the previous uncertainty about whether the archive reference was merely contextual. The archive materials are used as source material in the montage. The current description already links `web.archive.org`.

**Metadata implication:** `Internet Archive` and `archival footage` are accurate, specific additions. The existing collage / experimental film vocabulary should be preserved. No broader generic tag pruning is justified by three stills.

### Trurly Fierndship — `B610CDVHkJY`

The two supplied frames show the 3D cat model, including a flying / full-body view and a close-up. The creator identifies the model as a **caracal** and clarifies that the other unexplained tag is misspelled. The proposal interprets that other tag as `mushorts` and removes it, while preserving `karacal` exactly as the creator's model identifier.

The uploaded stills do not suggest a reason to change the title spelling `Trurly Fierndship`, the other tags or the `Music` category.

The description also contains the misspelled hashtag `#frienship`. This is a separate description-level issue and is not part of the tags-only proposal.

### Triple Baka — `MK1-yavSP3k`

The seven supplied frames show:
- An image of the source-song trio (Teto, Miku and Neru) projected within the film.
- Separate 3D characters in the foggy outdoor sequence, interiors and closing credits.
- A collaborative / personal story frame rather than a literal re-creation of the original music video.

The creator clarifies that the music is an **ambient cover** of Lamaze-P's popular track, accompanied by the creator's own music video. The creator also explains that the blue-haired in-story figure is a different person in the work's personal context; it must not be mislabeled as Miku. That private contextual identity is not proposed as a public tag.

The current description already credits `Blender 4.4.3`, `eli_lab` pipeline extension, visuals, 3D animation and sound design. The existing description's wording that the work is “less about Teto, Miku, or Neru” is compatible with adding the trio's source-song / projected-visual discovery terms: the tags identify the source and visible references, not a claim that the 3D story characters are those three Vocal Synth characters.

Public source cross-checks independently identify the canonical source-song trio as Hatsune Miku, Kasane Teto and Akita Neru, with the source by Lamaze-P:
- [Know Your Meme — Triple Baka](https://knowyourmeme.com/memes/triple-baka)
- [MusicBrainz — Triple Baka / 驫麤～とりぷるばか～](https://musicbrainz.org/release/6f622ae8-ee51-4ede-acda-0d1db90a3bcc)

## 3. Exact complete replacement proposals

These were the complete replacement tag sets approved and applied after review. YouTube's update action replaced each entire previous list. See the [execution log](audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md) for exact per-video verification.

### A. W — 24 tags proposed

**Current:** 22 tags.  
**Proposal:** preserve all 22 and add only `archival footage` and `Internet Archive`.

```text
Ilya Minin
abstract video art
art film
artistic collaboration
artistic video expression
collage video art
contemporary artist
contemporary video art
creative video
digital decay
digital storytelling video
emotional narrative
emotive visuals
experimental filmmaking
experimental video
hauntology
multimedia art
narrative video art
surreal video art
video art community
visual art performance
visual poetry
archival footage
Internet Archive
```

### B. Trurly Fierndship — 8 tags proposed

**Current:** 9 tags.  
**Proposal:** remove `mushorts` as the misspelled / invalid term identified by the creator; preserve `karacal` as the model identifier.

```text
3D cat animation
CG videoclip
cgi
floppa
friendship
karacal
meme
wild cats
```

**Applied interpretation:** `mushorts` was removed as the misspelled term and `karacal` was retained verbatim as the creator-identified model identifier. It was not normalized to `caracal`. The separate `#frienship` description hashtag remains untouched.

### C. Triple Baka — 17 tags proposed

**Current:** 7 tags.  
**Proposal:** preserve the current seven; add exact source title, the three source-song / projected characters in Latin and Japanese, ambient-cover identity, ambient music and the explicitly credited Blender version.

```text
3D Art Film
Experimental Animation
LamazeP
Liminal Spaces
Surreal Storytelling
Triple Baka Cover
Vocaloid Visuals
Triple Baka
Kasane Teto
Hatsune Miku
Akita Neru
重音テト
初音ミク
亞北ネル
ambient cover
ambient music
Blender 4.4.3
```

This does **not** label the blue-haired story figure as Miku, does not add Eugene as a public tag, and does not transfer the trio's character terms to unrelated Teto-only uploads.

## 4. Approval and execution result

- The creator approved all three complete lists in this conversation.
- Each write was preceded by an immediate per-video read and submitted as a tags-only replacement.
- All three write actions returned success.
- Each video was read back independently using an alternate non-aggregated query; exact sets matched: W 24/24, Trurly Fierndship 8/8, Triple Baka 17/17.
- The first read-back for each video returned a stale cached copy of its pre-write list. No successful write was replayed.
- Titles, descriptions, categories, visibility, playlists and thumbnails were left unchanged.
- The description hashtag typo `#frienship` on Trurly Fierndship remains a separate, unmodified description issue.
- Continue to exclude vidIQ.

**N18.2 status:** these three media cases are **visual review complete / creator-approved tag replacements applied and verified**. N17.1's manual Studio Trends validation remains separately open. See the [execution log](audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md).


## 5. Execution result

The creator approved all three complete replacements. All three tags-only write actions returned success. Independent alternate per-video reads confirmed exact set equality: W 24/24, Trurly Fierndship 8/8, Triple Baka 17/17. Each first read-back returned the old cached list and was not replayed. See the [N18.2 media tag replacement execution log](audits/changes/2026-12-18-n18-2-media-tag-replacements-execution.md) for the immediate pre-write snapshots, action responses, exact tag lists, fetch timestamps and per-video verification. No other YouTube fields were changed.
