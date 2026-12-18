# Legacy destination link audit — 2026-12-18

**Milestone:** N04 — legacy destination references  
**Status:** approved cleanup applied to 14 public descriptions; read-back confirms both obsolete URL patterns are absent  
**Source:** connected Windsor.ai YouTube connector, account 220317  
**Snapshot:** 2026-12-18  
**Scope:** 202 unique video records returned by the live catalogue read.

## Inventory result

A current catalogue read returned 202 unique video IDs. A full-catalogue URL scan matched 49 records containing legacy social, creator-profile or service references. The first pass missed two public videos because they used Instagram-only links, which were not in its initial pattern set:

| Visibility | Matching videos |
| --- | ---: |
| Public | 22 |
| Unlisted | 5 |
| Private | 22 |
| **Total** | **49** |

The earlier audit recorded 19 public videos under a narrower scan of 91 public uploads published before 2026. This newer 20-record count comes from a broader current catalogue snapshot and a broader matching pattern. The counts are not directly comparable; this difference is documented rather than silently replacing the earlier figure.

The five unlisted and 22 private records are retained as archive history and are not part of this public cleanup queue.

## Public records with legacy destination references

| Video | Published (UTC) | Detected destination pattern |
| --- | --- | --- |
| [CAKELINK!](https://www.youtube.com/watch?v=zmMRJ03uvOI) — zmMRJ03uvOI | 2023-03-02 | vk.com/idminish |
| [ELIAS ADAMS — 1nsects](https://www.youtube.com/watch?v=ZmDWPp12Pak) — ZmDWPp12Pak | 2018-06-29 | BAOS / artist VK; old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [Performative Agonal Machines](https://www.youtube.com/watch?v=HSd6hCtQogI) — HSd6hCtQogI | 2023-02-15 | vk.com/eliasadams |
| [W — Experimental Video Collage](https://www.youtube.com/watch?v=5YdNlRgHuuk) — 5YdNlRgHuuk | 2022-07-06 | Instagram: eli_lab_official; Telegram: t.me/ilyaminineli |
| [АСМР НАГГЕТСЫ](https://www.youtube.com/watch?v=kzXCImPNeTk) — kzXCImPNeTk | 2018-11-13 | Old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [elias adams — m3adows](https://www.youtube.com/watch?v=m5F8hrWrmro) — m5F8hrWrmro | 2018-07-02 | vk.com/eliasadams |
| [PTICESS](https://www.youtube.com/watch?v=Vs-0XkFOY_c) — Vs-0XkFOY_c | 2019-03-12 | Old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [35 — ELIAS ADAMS](https://www.youtube.com/watch?v=qn902QYS6ik) — qn902QYS6ik | 2018-07-02 | BAOS / artist VK; old boilerplate |
| [Micen — Завтрак](https://www.youtube.com/watch?v=GdSdsJz1VAc) — GdSdsJz1VAc | 2018-07-05 | BAOS / artist VK; old boilerplate |
| [Idiopathic (with age-dependent debut)](https://www.youtube.com/watch?v=_9U7qgEkcpA) — _9U7qgEkcpA | 2018-04-21 | Old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [EYES SEQUE HUFEURONEDHU](https://www.youtube.com/watch?v=3oamvbU_wmE) — 3oamvbU_wmE | 2018-09-29 | Old boilerplate |
| [arctic (2019)](https://www.youtube.com/watch?v=QR332-HNIPU) — QR332-HNIPU | 2019-03-12 | vk.com/eliasadams |
| [Triple Baka (LamazeP)](https://www.youtube.com/watch?v=MK1-yavSP3k) — MK1-yavSP3k | 2025-07-30 | Instagram: eli_lab_official; Telegram: t.me/ilyaminineli |
| [Muscarine 421N unboxing](https://www.youtube.com/watch?v=25iX75ntROo) — 25iX75ntROo | 2018-04-21 | Artist VK, collaborator / shop VK (knobtech), old boilerplate |
| [FRR](https://www.youtube.com/watch?v=nWsUhtZun9g) — nWsUhtZun9g | 2019-03-12 | Old boilerplate |
| [Jak przygotować grzyby](https://www.youtube.com/watch?v=RRhBiiKcAIE) — RRhBiiKcAIE | 2019-03-12 | Old boilerplate |
| [balance 2020](https://www.youtube.com/watch?v=WZVXwfq9-GM) — WZVXwfq9-GM | 2020-03-21 | vk.com/idminish |
| [Magnetic Demon — cclhxn1](https://www.youtube.com/watch?v=lq6aIPjuTcw) — lq6aIPjuTcw | 2018-09-29 | Old boilerplate |
| [БЄZTДLT — Ї₴HTAЯ](https://www.youtube.com/watch?v=vT8eT6heVfg) — vT8eT6heVfg | 2023-01-16 | vk.com/eliasadams |
| [DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!](https://www.youtube.com/watch?v=LKpVG9MCpA8) — LKpVG9MCpA8 | 2019-01-27 | Old boilerplate |
| [Творческий поиск для ELIAS ADAMS](https://www.youtube.com/watch?v=OJjkh9s5bpw) — OJjkh9s5bpw | 2017-07-24 | Old boilerplate |
| [HEHD (High End Hard Dead)](https://www.youtube.com/watch?v=155inL5YMjI) — 155inL5YMjI | 2018-07-02 | BAOS / artist VK; old boilerplate |

“Old boilerplate” denotes the repeated legacy link block, not an assertion that every destination is dead. Some records also contain historical label or collaborator links, which should not be removed merely because they use VK. The two Instagram-only entries are included for link inventory completeness; their `eli_lab_official` and Telegram routes are not cleanup targets in this pass.

## Destination status checks

### Confirmed obsolete

- **Google+ consumer URLs** are obsolete. Google shut down consumer Google+ on 2019-04-02 and deleted consumer account/page content. Official sources: [Google Workspace announcement](https://workspace.google.com/blog/product-announcements/what-you-need-to-know-about-the-sunset-of-consumer-google-plus-on-april-second) and [Google+ shutdown FAQ](https://support.google.com/chat/answer/14087009).

### Not a suitable generic creator landing page

- **Yandex Passport /profile** is an account-management destination, not automatically a public-facing creator profile. Yandex documents public profiles as a separate feature which must be created and verified; the presence of the account URL does not prove that a public profile exists. See [Yandex ID terms](https://yandex.com/legal/id_termsofuse/en/) and [Yandex account help](https://yandex.com/support/mainpage/en/troubleshooting/yandex-id).

### Not independently verified

- vk.com/eliasadams, vk.com/idminish, vk.com/knobtech, facebook.com/elias.consta and galactikka.com/106216 were not verified as live or dead by this scan. Lack of browser access is not proof that they are deleted.
- vk.com/eliasadams often appears in historically period-correct ELIAS ADAMS / BAOS release descriptions. Preserve its archival context until the creator confirms whether it should be replaced by a current artist landing page.
- The creator supplied https://eliasadams.bandcamp.com/ as the present-day ELIAS ADAMS / Eli artist link for the coryx tetraque description. It is a candidate for current artist-profile navigation, not automatic permission to replace every historical release or label link.
- The knobtech URL appears in a specific hardware / collaborator context. Preserve pending confirmation.

## Recommended treatment

1. Remove the confirmed dead Google+ URL where it appears in public descriptions.
2. Replace or remove the Yandex Passport account-settings URL from viewer-facing boilerplate; do not invent a public profile URL.
3. Keep period-correct ELIAS ADAMS / BAOS links where they function as historical release context; consider adding the supplied Bandcamp page as a current artist route only where appropriate.
4. Keep collaborator and label destinations (including knobtech) unless confirmed obsolete.
5. Verify the remaining VK, Facebook and Galactikka pages in a browser with access before replacing them.
6. Review legacy boilerplate blocks containing outdated contact / payment references separately. The audit intentionally does not reproduce those details.

## Full-catalogue reconciliation — 2026-12-18

A second scan across all 202 indexed video descriptions expanded the initial matching pattern to include Instagram URLs. It returned 49 records: 22 public, 5 unlisted and 22 private. The earlier 46-record / 20-public snapshot was incomplete because it missed the two public Instagram-only videos listed above. The 10-year historical re-query is unavailable under the current Windsor.ai plan, but the unfiltered account catalogue read returned all 202 indexed video rows. The two newly identified public descriptions already include the channel Instagram route and the creator's Telegram channel; neither is included in the Google+ / Yandex removal patch.

Muscarine 421N (`25iX75ntROo`) was re-read individually. The cleanup proposal removes only its Google+ and Yandex Passport boilerplate lines. It explicitly retains the TL Records Bandcamp track link, the ELIAS ADAMS group link, the Knob Tech collaborator/shop link, the introduction/thanks, and the rest of the video description. The generic QIWI support line is not part of this patch.

## Execution gate

- [x] Current public candidate inventory captured and reconciled against all 202 indexed video descriptions (22 public matches; two Instagram-only candidates added).
- [x] Private and unlisted records separated from public cleanup.
- [x] Google+ shutdown confirmed from official Google sources.
- [x] Yandex account destination distinguished from Yandex's separate public-profile feature.
- [ ] Creator confirms preferred current replacement for personal / artist social destinations.
- [ ] Remaining VK / Facebook / Galactikka destinations checked in a browser with access.
- [x] Exact two-line / 14-video cleanup proposal prepared: `audits/changes/2026-12-18-n04-legacy-link-cleanup-proposal.md`.
- [x] Creator approval for the exact two-line / 14-video patch received.
- [x] Public updates applied to all 14 descriptions.
- [x] Filtered read-back confirms all 14 remain public and neither Google+ nor Yandex Passport URL remains.

## Execution — 2026-12-18

The creator approved the exact two-line cleanup. All 14 public updates were accepted by YouTube and a subsequent filtered catalogue read returned the updated descriptions for all 14 IDs. Every record remained public; neither the Google+ URL nor the Yandex Passport `/profile` URL remained.

The operation did not replace or delete any other destination, paragraph, title, tag, category, playlist, privacy setting, caption or thumbnail. In particular, Muscarine 421N retains the TL Records Bandcamp track URL, the ELIAS ADAMS group URL, the KNOB TECH collaborator/shop URL, the original thank-you, and the QIWI support line. The remaining VK, Facebook and Galactikka links remain pending individual verification.

Exact before / after and verification details: `audits/changes/2026-12-18-n04-legacy-link-cleanup-execution.md`.

**N04 execution complete: 14/14 updated and read-back verified.**
