# N04 — proposed legacy-link cleanup (public descriptions)

**Milestone:** N04 — legacy destination cleanup  
**Prepared:** 2026-12-18  
**Repository:** `ilyaminineli/eli_lab-youtube`, branch `main`  
**Source:** fresh Windsor.ai YouTube catalogue read, account 220317  
**Scope:** the 20 public records identified in `audits/2026-12-18-legacy-link-audit.md`.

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
| `m5F8hrWrmro` | elias adams -- m3adows (2018) | BAOS / ELIAS ADAMS release destination is distinct from generic boilerplate. |
| `QR332-HNIPU` | elias adams -- arctic (2019) | BAOS / artist destination is distinct from generic boilerplate. |
| `WZVXwfq9-GM` | elias adams -- balance 2020 | Personal VK and email references are unverified; no confirmed obsolete URL. |
| `vT8eT6heVfg` | БЄZTДLT — Ї₴HTAЯ | Project-specific VK / geztaltlab references; do not classify as generic boilerplate. |

## Links that remain untouched

- `vk.com/eliasadams`, `vk.com/idminish`, Facebook and Galactikka destinations remain pending direct verification. Browser access failures are not evidence that these destinations are dead.
- BAOS / label, project and collaborator URLs remain intact.
- The Muscarine 421N description keeps both the hardware collaborator / shop reference and its related track link.
- No automatic blanket insertion of a new artist link is included.

## Verified current artist destination (optional follow-on, not part of this patch)

The creator-supplied `https://eliasadams.bandcamp.com/` is currently reachable and identifies the artist page as **Ilya Minin (Eli)**, with the user's music catalog visible. It is a viable present-day artist destination for selected ELIAS ADAMS / music-release descriptions, but adding it to older videos should be a separate, selective decision. It is not added by this proposal.

## Preconditions / validation

- Fresh read returned 20 rows; all candidates must still be public before applying.
- IDs missing from the fresh read: none.
- Records not currently public: none.
- Affected records missing one or both exact removal targets: none.
- After approval, update only the 14 affected descriptions, then re-read each video and compare the full description to the expected result. Do not treat a successful write response as read-back verification.

## Approval boundary

This is a proposal only. **No YouTube descriptions were changed.** Apply only after the creator approves this exact two-line / 14-video patch.
