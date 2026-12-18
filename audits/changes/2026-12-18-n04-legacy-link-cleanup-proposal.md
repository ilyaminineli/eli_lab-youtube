# N04 — approved legacy-link cleanup (public descriptions)

**Milestone:** N04 — legacy destination cleanup  
**Prepared and executed:** 2026-12-18  
**Repository:** `ilyaminineli/eli_lab-youtube`, branch `main`  
**Source:** fresh Windsor.ai YouTube catalogue read, account 220317  
**Scope:** all 22 public records identified in the reconciled full-catalogue scan. The exact two-line edit remains limited to the 14 descriptions containing both targets.

## Proposed change — tightly scoped

Remove exactly these two legacy lines wherever they occur in the 14 affected descriptions:

- `Гугл - https://plus.google.com/1085510159276...`
- `Моя почта - https://passport.yandex.ru/profile`

No other line, paragraph, tag, title, category, playlist, visibility setting, or video asset is part of this proposal. In particular, do not alter the historical label / project URLs, collaborator links, or the remaining social links. Keep the old payment/support text untouched in this pass; it needs its own explicit review rather than being silently rewritten.

## Affected public videos

| Video ID | Current title | Proposed operation |
|---|---|---|
| `ZmDWPp12Pak` | ELIAS ADAMS - 1nsects (Single) | Remove the two exact legacy lines only |
| `kzXCImPNeTk` | АСМР НАГГЕТСЫ | Remove the two exact legacy lines only |
| `Vs-0XkFOY_c` | PTICESS — ELIAS ADAMS / Experimental Video Work | Remove the two exact legacy lines only |
| `qn902QYS6ik` | 35 — ELIAS ADAMS / Experimental Ambient Film (2018) | Remove the two exact legacy lines only |
| `GdSdsJz1VAc` | Micen - Завтрак | Remove the two exact legacy lines only |
| `_9U7qgEkcpA` | ELIAS ADAMS - Idiopathic (with age-dependent debut) | Remove the two exact legacy lines only |
| `3oamvbU_wmE` | EYES SEQUE HUFEURONEDHU EH VUHEJBRBVL 4234523534 | Remove the two exact legacy lines only |
| `25iX75ntROo` | ОБЗОР И РАСПАКОВКА СИНТЕЗАТОРА MUSCARINE 421N | Remove the two exact legacy lines only |
| `nWsUhtZun9g` | FRR — ELIAS ADAMS / Experimental Audiovisual Work | Remove the two exact legacy lines only |
| `RRhBiiKcAIE` | Jak przygotować grzyby | Remove the two exact legacy lines only |
| `lq6aIPjuTcw` | Magnetic Demon - cclhxn1 | Remove the two exact legacy lines only |
| `LKpVG9MCpA8` | DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН! | Remove the two exact legacy lines only |
| `OJjkh9s5bpw` | Творческий поиск для ELIAS ADAMS. | Remove the two exact legacy lines only |
| `155inL5YMjI` | HEHD (High End Hard Dead) | Remove the two exact legacy lines only |

## Public videos inspected but excluded from this patch

| Video ID | Current title | Reason to preserve |
|---|---|---|
| `zmMRJ03uvOI` | CAKELINK! | VK / email / support block has no Google+ or Yandex Passport line; review support details separately. |
| `HSd6hCtQogI` | Performative Agonal Machines at Lachesis, Moscow 05.02.2023 | VK destination is a project subscription link; preserve as historical project context. |
| `5YdNlRgHuuk` | W — Experimental Video Collage | Contains the creator's Instagram and Telegram routes; no Google+ or Yandex Passport targets. Preserve. |
| `m5F8hrWrmro` | elias adams -- m3adows (2018) | BAOS / ELIAS ADAMS release destination is distinct from generic boilerplate. |
| `QR332-HNIPU` | elias adams -- arctic (2019) | BAOS / artist destination is distinct from generic boilerplate. |
| `MK1-yavSP3k` | Triple Baka (LamazeP) | Contains the creator's Instagram and Telegram routes; no Google+ or Yandex Passport targets. Preserve. |
| `WZVXwfq9-GM` | elias adams -- balance 2020 | Personal VK and email references are unverified; no confirmed obsolete URL. |
| `vT8eT6heVfg` | БЄZTДLT — Ї₴HTAЯ | Project-specific VK / geztaltlab references; do not classify as generic boilerplate. |

## Links that remain untouched

- `vk.com/eliasadams`, `vk.com/idminish`, Facebook and Galactikka destinations remain pending direct verification. Browser access failures are not evidence that these destinations are dead.
- BAOS / label, project and collaborator URLs remain intact.
- **Muscarine 421N (`25iX75ntROo`) is included in the 14-video edit set, but only the two exact boilerplate lines are removed.** Preserve the TL Records Bandcamp track link, ELIAS ADAMS group link, Knob Tech collaborator/shop link, original thanks, and all other text. The generic QIWI support line is not modified.
- No automatic blanket insertion of a new artist link is included.

## Verified current artist destination (optional follow-on, not part of this patch)

The creator-supplied `https://eliasadams.bandcamp.com/` is a possible present-day artist destination for selected ELIAS ADAMS / music-release descriptions. Adding it to older videos should be a separate, selective decision; it is not added by this proposal.

## Preconditions / validation

- Fresh unfiltered catalogue read returned 202 rows; 22 matched records are public. All affected IDs and public visibility must be rechecked immediately before applying.
- Two Instagram-only public records were added to the inventory after the first pass: `5YdNlRgHuuk` and `MK1-yavSP3k`. Both are explicitly excluded from this two-line cleanup.
- Records not currently public: none.
- Affected records missing one or both exact removal targets: none.
- After approval, update only the 14 affected descriptions, then re-read each video and compare the full description to the expected result. Do not treat a successful write response as read-back verification.

## Full-catalogue reconciliation

The first N04 list contained 20 public records because its scan did not include Instagram-only links. The unfiltered catalogue contains 202 video rows; an expanded URL scan found 49 records: 22 public, 5 unlisted and 22 private. The two added public records (`5YdNlRgHuuk`, `MK1-yavSP3k`) use the creator's Instagram and Telegram routes and are excluded from this two-line patch.

The 10-year historical analytics request was blocked by the connector plan, but the unfiltered account catalogue read did return all 202 indexed video rows. No claim is made that external destinations were verified live solely from their appearance in descriptions.

## Execution result

The creator approved the exact two-line / 14-video patch. All 14 description writes were accepted. A subsequent filtered catalogue read confirmed all 14 videos remain public and neither target URL remains in any affected description. Muscarine's Bandcamp, artist and KNOB TECH links, thanks and support text were preserved.

**Status: complete — 14/14 applied and read-back verified.** See `audits/changes/2026-12-18-n04-legacy-link-cleanup-execution.md` for the execution record.
