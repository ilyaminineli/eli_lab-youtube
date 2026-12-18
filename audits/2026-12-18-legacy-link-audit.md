# Legacy destination link audit — 2026-12-18

**Milestone:** N04 — legacy destination references  
**Status:** public descriptions re-read; narrow cleanup proposal prepared; no URL changes made  
**Source:** connected Windsor.ai YouTube connector, account 220317  
**Snapshot:** 2026-12-18  
**Scope:** 202 unique video records returned by the live catalogue read.

## Inventory result

A current catalogue read returned 202 unique video IDs. A conservative URL / service-pattern scan matched 46 records containing legacy social or service references:

| Visibility | Matching videos |
| --- | ---: |
| Public | 20 |
| Unlisted | 4 |
| Private | 22 |
| **Total** | **46** |

The earlier audit recorded 19 public videos under a narrower scan of 91 public uploads published before 2026. This newer 20-record count comes from a broader current catalogue snapshot and a broader matching pattern. The counts are not directly comparable; this difference is documented rather than silently replacing the earlier figure.

The four unlisted and 22 private records are retained as archive history and are not part of this public cleanup queue.

## Public records with legacy destination references

| Video | Published (UTC) | Detected destination pattern |
| --- | --- | --- |
| [CAKELINK!](https://www.youtube.com/watch?v=zmMRJ03uvOI) — zmMRJ03uvOI | 2023-03-02 | vk.com/idminish |
| [ELIAS ADAMS — 1nsects](https://www.youtube.com/watch?v=ZmDWPp12Pak) — ZmDWPp12Pak | 2018-06-29 | BAOS / artist VK; old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [Performative Agonal Machines](https://www.youtube.com/watch?v=HSd6hCtQogI) — HSd6hCtQogI | 2023-02-15 | vk.com/eliasadams |
| [АСМР НАГГЕТСЫ](https://www.youtube.com/watch?v=kzXCImPNeTk) — kzXCImPNeTk | 2018-11-13 | Old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [elias adams — m3adows](https://www.youtube.com/watch?v=m5F8hrWrmro) — m5F8hrWrmro | 2018-07-02 | vk.com/eliasadams |
| [PTICESS](https://www.youtube.com/watch?v=Vs-0XkFOY_c) — Vs-0XkFOY_c | 2019-03-12 | Old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [35 — ELIAS ADAMS](https://www.youtube.com/watch?v=qn902QYS6ik) — qn902QYS6ik | 2018-07-02 | BAOS / artist VK; old boilerplate |
| [Micen — Завтрак](https://www.youtube.com/watch?v=GdSdsJz1VAc) — GdSdsJz1VAc | 2018-07-05 | BAOS / artist VK; old boilerplate |
| [Idiopathic (with age-dependent debut)](https://www.youtube.com/watch?v=_9U7qgEkcpA) — _9U7qgEkcpA | 2018-04-21 | Old boilerplate: Google+, personal VK, Facebook, Yandex Passport, Galactikka |
| [EYES SEQUE HUFEURONEDHU](https://www.youtube.com/watch?v=3oamvbU_wmE) — 3oamvbU_wmE | 2018-09-29 | Old boilerplate |
| [arctic (2019)](https://www.youtube.com/watch?v=QR332-HNIPU) — QR332-HNIPU | 2019-03-12 | vk.com/eliasadams |
| [Muscarine 421N unboxing](https://www.youtube.com/watch?v=25iX75ntROo) — 25iX75ntROo | 2018-04-21 | Artist VK, collaborator / shop VK (knobtech), old boilerplate |
| [FRR](https://www.youtube.com/watch?v=nWsUhtZun9g) — nWsUhtZun9g | 2019-03-12 | Old boilerplate |
| [Jak przygotować grzyby](https://www.youtube.com/watch?v=RRhBiiKcAIE) — RRhBiiKcAIE | 2019-03-12 | Old boilerplate |
| [balance 2020](https://www.youtube.com/watch?v=WZVXwfq9-GM) — WZVXwfq9-GM | 2020-03-21 | vk.com/idminish |
| [Magnetic Demon — cclhxn1](https://www.youtube.com/watch?v=lq6aIPjuTcw) — lq6aIPjuTcw | 2018-09-29 | Old boilerplate |
| [БЄZTДLT — Ї₴HTAЯ](https://www.youtube.com/watch?v=vT8eT6heVfg) — vT8eT6heVfg | 2023-01-16 | vk.com/eliasadams |
| [DVAR БЫЛ ВПЕРВЫЕ НАРИСОВАН!](https://www.youtube.com/watch?v=LKpVG9MCpA8) — LKpVG9MCpA8 | 2019-01-27 | Old boilerplate |
| [Творческий поиск для ELIAS ADAMS](https://www.youtube.com/watch?v=OJjkh9s5bpw) — OJjkh9s5bpw | 2017-07-24 | Old boilerplate |
| [HEHD (High End Hard Dead)](https://www.youtube.com/watch?v=155inL5YMjI) — 155inL5YMjI | 2018-07-02 | BAOS / artist VK; old boilerplate |

“Old boilerplate” denotes the repeated legacy link block, not an assertion that every destination is dead. Some records also contain historical label or collaborator links, which should not be removed merely because they use VK.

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

## Execution gate

- [x] Current public candidate inventory captured.
- [x] Private and unlisted records separated from public cleanup.
- [x] Google+ shutdown confirmed from official Google sources.
- [x] Yandex account destination distinguished from Yandex's separate public-profile feature.
- [ ] Creator confirms preferred current replacement for personal / artist social destinations.
- [ ] Remaining VK / Facebook / Galactikka destinations checked in a browser with access.
- [x] Exact two-line / 14-video cleanup proposal prepared: `audits/changes/2026-12-18-n04-legacy-link-cleanup-proposal.md`.
- [ ] Creator approval for the exact proposed patch.
- [ ] Public updates applied and read back.

## Follow-up review — 2026-12-18

A fresh read of the 20 public candidates was completed. Fourteen descriptions contain both the deprecated Google+ URL and the Yandex Passport `/profile` account-management URL inside the repeated legacy boilerplate. A narrowly scoped proposal removes only those two exact lines from those 14 descriptions. The remaining description content is preserved, including unverified VK / Facebook / Galactikka links, BAOS / project context and collaborator URLs.

The six other public records do not contain both target lines and are excluded from the first patch. The Muscarine 421N collaborator and track links remain protected. The supplied Bandcamp artist page was checked live and is a possible selective follow-on destination, but no blanket insertion is proposed.

**Proposal:** `audits/changes/2026-12-18-n04-legacy-link-cleanup-proposal.md`.

**No YouTube descriptions, links, titles, tags, privacy settings, playlists, captions or thumbnails have been changed during N04 review.**
