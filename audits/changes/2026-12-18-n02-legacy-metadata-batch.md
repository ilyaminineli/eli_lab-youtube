# N02 — legacy video metadata batch — 2026-12-18

**Status:** all eight write actions returned success; live read-back still pending because the connector is serving a stale cached catalogue snapshot  
**Channel:** eli_lab / @elilab  
**Account:** connected YouTube account 220317  
**Scope:** title, description and tags for seven records; description and tags only for the date-labelled corridor record  
**Not changed:** privacy (except the separately approved earlier unlisting of the corridor), category, playlists, captions, thumbnails and other Studio settings

## Applied update requests

All eight `update_video_details` calls returned success. The values sent are recorded below. A follow-up catalogue read returned the pre-update values for all eight records, including the old titles, empty descriptions and prior tags. This matches the known Windsor.ai cache behavior on this account. On-demand refresh is not included in the current plan, so the stale read cannot verify whether YouTube has propagated the new values. Do not interpret that read as proof of write failure or as read-back verification.

### 1. Never — `a-ml9PY4dRg`

**Title**
```text
geztålt — Never (Unreleased Music Video)
```

**Description**
```text
An unreleased music-video work for “Never”, a track by geztålt.
```

**Tags**
```
Never; geztålt; geztålt Never; music video; unreleased music video; experimental video; eli_lab
```

### 2. 4 июля 2022 г. — `SzK9wA1_RqU`

**Title:** unchanged — `4 июля 2022 г.`

**Description**
```text
A brief liminal passage through a corridor.
```

**Tags**
```
4 July 2022; liminal; liminal space; corridor; corridor video; liminal video; experimental video
```

Visibility remained **unlisted**, as separately approved and subsequently read back. The title is retained as an archival date label.

### 3. sergaj — `xpfjvoySHk8`

**Title**
```text
geztålt — Sergaj (Music Video)
```

**Description**
```text
A music video for “Sergaj”, a track by geztålt.
```

**Tags**
```
Sergaj; geztålt; geztålt Sergaj; music video; experimental music video; eli_lab
```

No destination link was added because the relationship to the other `Sergaj` upload is not yet established.

### 4. Убить Нози — `6I0punPLvZE`

**Title**
```text
Убить Нози — Experimental Video Art
```

**Description**
```text
A video from my period at the Rodchenko Art School. In it, I fight with bees. The work carries DVAR-related connotations.
```

**Tags**
```
Убить Нози; Убить Нози видео; Rodchenko Art School; Rodchenko School; video art; experimental video art; bees; DVAR; ДВАР; Ilya Minin; Eli Minin; eli_lab
```

The noisy tags “Russian action film”, Dogme 95, 211 and Flight of the Bumblebee were not carried forward as factual labels.

### 5. coryx tetraque — `oNOWJwHAuuo`

**Title**
```text
ELIAS ADAMS — coryx tetraque (Max/MSP Oscilloscope Video)
```

**Description**
```text
An early music video for “coryx tetraque”, a track by ELIAS ADAMS.

The video visualizes the track through a custom oscilloscope programmed in Max/MSP.

ELIAS ADAMS / Eli:
https://eliasadams.bandcamp.com/
```

**Tags**
```
coryx tetraque; coryx; tetraque; ELIAS ADAMS; Eli; Ilya Minin; Max/MSP; Max MSP; oscilloscope; custom oscilloscope; oscilloscope visualization; music video; experimental video; audiovisual art; eli_lab
```

The historical ELIAS ADAMS release identity is retained.

### 6. Bored of Contemporary Art — `5Zc2ybLKIzE`

**Title**
```text
Bored of Contemporary Art
```

**Description**
```text
An old, ironic short about getting bored with contemporary art and deciding to try something else.
```

**Tags**
```
Bored of Contemporary Art; contemporary art; ironic short; short video; experimental video; video art; eli_lab
```

No specific spoken quote or manifesto claim was added.

### 7. Баронъ — `JchqmZXJ6vQ`

**Title**
```text
Баронъ — Unfinished Video Art / Digital Folklore | Ilya Minin (Eli)
```

**Description**
```text
An unfinished video-art work built around a deliberately surface-level, darkly absurdist script.

A Prussian baron terrorizes the burghers with levies, so they build a wall separating his lands from their fields. Enraged by the barrier and driven by hunger, he climbs over it and begins a revenge spree. He enters Heinrich’s plot — where Heinrich makes cider and grows zucchini — and eats him alive. He then devours an elderly count and a lumberjack, before burning down all the villages. Returning home that evening, he decides to make his lamp brighter. He climbs a ladder to turn it up, falls, and explodes.

The work remains unfinished.
```

**Tags**
```
Баронъ; Baron; video art; unfinished video art; experimental video art; Digital Folklore; absurdist video art; Prussian baron; dark absurdism; Ilya Minin; Eli Minin; eli_lab
```

The plot is presented as the creator’s script / scenario, not as historical folklore.

### 8. Depeche Mode cover — `wPzSisEuKkY`

**Title**
```text
Depeche Mode — A Pain That I'm Used To (Cover)
```

**Description**
```text
My cover of “A Pain That I'm Used To” by Depeche Mode, originally released on the album Playing The Angel (2005).
```

**Tags**
```
Depeche Mode; A Pain That I'm Used To; A Pain That I'm Used To cover; Depeche Mode cover; Playing The Angel; cover version; music cover; ELI LAB; Eli; Ilya Minin
```

No instrumentation, arrangement or copyright-status claims were added. The reported block / restriction still requires Studio inspection.

## Preservation

- Seven records remained public.
- `SzK9wA1_RqU` remained unlisted.
- Categories were not changed: Comedy for Never, corridor, sergaj, Bored; Film & Animation for Убить Нози; Music for coryx tetraque and Depeche Mode; Comedy for Баронъ.
- No playlists, captions, thumbnails or other video settings were changed.
- Existing descriptions were empty on all eight before the update request.
- Existing tags were empty for Never, corridor, sergaj and Bored; the other four had noisy / legacy tag sets, now targeted for replacement.

## Verification status and next action

The write API returned success for each record. A subsequent `get_data` read still returned cached old values on all eight records. The connected plan does not permit on-demand cache refresh; the `force_refresh` request returned a plan limitation. Consequently:

- [x] Eight update requests submitted successfully.
- [x] Exact submitted values recorded.
- [ ] Fresh YouTube read-back of title, description and tags.
- [ ] Confirm that the Depeche Mode upload's restriction state in Studio is unchanged.
- [ ] Creator review after live propagation, if any wording should be refined.

Do not describe this batch as read-back verified until a fresh, non-cached value is available.
