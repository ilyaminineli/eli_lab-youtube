# Older public catalogue — metadata-only risk screen

**Date:** 2026-12-19  
**Branch:** `main`  
**Source:** Windsor.ai YouTube connector, account `220317`; catalogue fields `video`, `video_title`, `video_description`, `video_tags`, `video_category`, `published_at`, `privacy_status`, `data_fetched_at`.  
**Snapshot marker:** `2026-12-18T23:40:42Z` (connector `data_fetched_at`; this is a snapshot timestamp, not a claim of an on-demand refresh).  
**Scope:** metadata-only scan. No thumbnails, source video frames, captions or Studio-only controls were inspected.  
**Public writes:** none.

## 1. Catalogue sample and limits

The connector returned 202 video records: 119 public, 44 unlisted and 39 private. Findings below are restricted to the 119 public videos. The 83 non-public records were not included in the public cleanup queue.

This pass screens metadata for clearly stale generic footer text, explicit placeholder language, unusually sparse descriptions and category/title contradictions. A short or unusual description is not automatically an error: deliberately poetic wording, archive-era metadata and fictional terminology must remain intact unless the creator decides otherwise.

## 2. Priority A — legacy public contact / payment footer

**15 public videos** still contain the old generic promotional / payment footer. All 15 contain a legacy payment reference and VK profile reference; 14 also include old Facebook and Galactikka profile references. This is the clearest maintenance cluster and may expose contact / payment information the creator no longer intends to publish.

| Video ID | Title | Published |
|---|---|---|
| `zmMRJ03uvOI` | CAKELINK! | 2023-03-02 |
| `ZmDWPp12Pak` | ELIAS ADAMS - 1nsects (Single) | 2018-06-29 |
| `kzXCImPNeTk` | ASMR Nuggets (АСМР НАГГЕТСЫ) | 2018-11-13 |
| `Vs-0XkFOY_c` | PTICESS — ELIAS ADAMS / Experimental Video Work | 2019-03-12 |
| `qn902QYS6ik` | 35 — ELIAS ADAMS / Experimental Ambient Film (2018) | 2018-07-02 |
| `GdSdsJz1VAc` | Micen — Breakfast (Завтрак) | 2018-07-05 |
| `_9U7qgEkcpA` | ELIAS ADAMS - Idiopathic (with age-dependent debut) | 2018-04-21 |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | 2018-09-29 |
| `25iX75ntROo` | Muscarine 421N Synthesizer Review & Unboxing | 2018-04-21 |
| `nWsUhtZun9g` | FRR — ELIAS ADAMS / Experimental Audiovisual Work | 2019-03-12 |
| `RRhBiiKcAIE` | How to Prepare Mushrooms (Jak przygotować grzyby) | 2019-03-12 |
| `lq6aIPjuTcw` | Magnetic Demon - cclhxn1 | 2018-09-29 |
| `LKpVG9MCpA8` | DVAR Was Drawn for the First Time! (DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!) | 2019-01-27 |
| `OJjkh9s5bpw` | Creative Search for ELIAS ADAMS | 2017-07-24 |
| `155inL5YMjI` | HEHD (High End Hard Dead) | 2018-07-02 |

### Safe cleanup boundary

The likely cleanup target is the repeated generic footer: the old welcome / follow / social-profile / donation wording and its legacy payment reference. Do **not** remove the content-specific material that precedes it:

- Artist, album, label, release date, tracklisting and label-credit URLs.
- Collaborator / instrument / equipment links, such as the Muscarine / KNOB TECH references.
- Any work-specific text, lyric, story, provenance or archive source.

In particular, a VK URL appearing as a label credit (for example, an imprint reference in the release metadata) is distinct from the old generic social footer and should not be removed automatically.

One additional public record, `WZVXwfq9-GM` — `elias adams -- balance 2020`, has a smaller old profile / email footer but no payment reference. Review it separately; preserve the BEZDNA release credit and the explicit photo / music attribution.

**Execution update (19 December 2026):** the creator approved the exact replacement descriptions for 12 of these records. All 12 description-only edits are now applied and independently read-back verified. The 3 records whose descriptions would become empty remain held; `WZVXwfq9-GM` remains separate. See [exact preview / applied values](2026-12-19-legacy-footer-cleanup-preview.md) and [execution log](2026-12-19-legacy-footer-cleanup-execution.md).

## 3. Priority B — explicit placeholder descriptions

Two public descriptions contain explicit placeholders:

| Video ID | Title | Current description signal | Recommendation |
|---|---|---|---|
| `LqmzfxUYRPI` | Kasane Teto - Tetopocalypsis (Gallery Version) | Says “I will provide more information soon”; includes time markers and current social handles. | Replace the placeholder only after checking the actual gallery-version context / credits. The existing timestamps should be preserved unless shown to be wrong. |
| `4iDHaZ6RXg4` | 1 — Experimental Video Study | Description is only `1_01`. | Creator review needed: determine whether `1_01` is an intentional plate / study identifier or a working placeholder. Do not invent a synopsis or date. |

Other short descriptions were screened and are **not** marked as errors based on length alone. Examples to preserve absent contrary creator context:

- `NpxvC5esJHI` — a concise aphoristic sentence.
- `c9MV8CoR-Ls` — “Serval? Margaj? Sergaj!”; the line may be intentionally part of the work's identity.
- `55Hi5qjUAto` — “I'm scared”; potentially an intentional fragment.
- `5Zc2ybLKIzE` — a compact description of an ironic Short.
- `a-ml9PY4dRg` — explicitly marked as an unreleased music-video work.
- `wPzSisEuKkY` — concise but complete cover identification.
- `Found Tape` — a complete narrative logline.
- `P-SJO5ZmFTo` and `xTysVDBJwpE` — minimal year / author labels; leave unresolved until the creator says more is needed.

## 4. Priority C — category / work-type discrepancy

### High confidence: `xpfjvoySHk8`

- **Title:** `geztålt — Sergaj (Music Video)`
- **Current category:** Comedy
- **Description:** “A music video for ‘Sergaj’, a track by geztålt.”
- **Related longer upload:** `c9MV8CoR-Ls`, `geztålt — Sergaj (Official Video)`, is categorized as Music.

**Recommendation:** consider a category-only change from Comedy to Music. This is a metadata consistency correction, not a reason to add a companion link: whether the two uploads are the same edit remains unresolved and held in the Shorts companion review. No category change was made.

### Medium confidence: `997vBAqNjm0`

- **Title:** `EWP Project — Experimental CG Animated Short | Original Cut | 2023`
- **Current category:** Comedy
- **Description:** explicitly identifies a 15-minute experimental CG animated short / experimental film and includes full production credits.

**Recommendation:** review whether Film & Animation is more representative than Comedy. The full description is already detailed and credit-complete; do not rewrite it. The work's tone / genre has not been independently viewed in this metadata-only pass, so this remains a question rather than a firm correction.

No other category changes are proposed from this screen. A mixed-media work, music-driven film or fictional documentary should not be reclassified on a title string alone.

## 5. Credit and provenance handling

This screen did not establish a missing-credit defect that can safely be repaired from metadata alone. Many older catalogue descriptions use the ELIAS ADAMS name, label-era language, BAOS / Lab.ADAMS MACHINE / BEZDNA credits, historical release dates and artist-specific terms. These are part of the archive record and should not be normalized into the current eli_lab identity.

Preserve:
- ELIAS ADAMS as the historical artist name where it is the release credit.
- Label names, catalogue-era release details, release dates and historical links.
- Credits to collaborators, performers, studios, labels and source material.
- Deliberately cryptic / poetic text and fictional documentation.
- Current approved N17 / N18.2 metadata and the two Shorts description links applied on 19 December.

## 6. Recommended execution sequence

1. **Completed:** the creator approved and the assistant applied exact description-only footer cleanup to 12 of the 15 records. The other 3 would be left empty and remain held. See [execution log](2026-12-19-legacy-footer-cleanup-execution.md).
2. Review `WZVXwfq9-GM` separately; do not bundle it into the 15-video payment-footer batch.
3. Decide whether to expand `LqmzfxUYRPI` and `4iDHaZ6RXg4`; author context is needed.
4. Decide whether to change `xpfjvoySHk8` category only from Comedy to Music.
5. Review `997vBAqNjm0` category separately if the original work's genre intention is important to the classification.

All public changes remain approval-gated. For every approved write, reread the full current description / category immediately before the individual edit, change only the approved field, then independently read it back. Do not repeat a successful write when a read-back is stale; reconcile first.

## 7. Explicit non-actions

- No description, title, tag, category, playlist, privacy, thumbnail or caption write was made in this screen.
- No screenshots or source media were requested or inspected.
- No attempt was made to fix or rewrite legacy ELIAS ADAMS titles / identities.
- No unlisted / private item was placed in the public cleanup list.
- N10 Batch 02 remains parked. Preserve completed N17 / N18.2 work. The creator handles subtitle tracks and covers personally. Continue excluding vidIQ.


## 8. Exact footer-cleanup preview — 19 December 2026

A per-video preview pass reread all 15 records at `2026-12-18T23:43:15Z` and tested removal beginning at the exact `Make yourself at home!` marker. Twelve descriptions retained meaningful content / release metadata after trimming. The creator approved the exact full replacement set, and all 12 description-only writes are now applied and independently read-back verified. Their final exact values remain listed in [legacy footer cleanup preview](2026-12-19-legacy-footer-cleanup-preview.md); timestamps / quota are in [execution log](2026-12-19-legacy-footer-cleanup-execution.md). Three records would become empty and remain held for creator-authored copy or a deliberate delete decision: `zmMRJ03uvOI`, `kzXCImPNeTk`, `LKpVG9MCpA8`. The separate `WZVXwfq9-GM` contact footer is not included.

Historical BAOS release data, label URLs, collaborator links and Muscarine instrument / source links were preserved. No category write was made. `xpfjvoySHk8` Comedy → Music remains a separate candidate; `997vBAqNjm0` remains editorially held.
