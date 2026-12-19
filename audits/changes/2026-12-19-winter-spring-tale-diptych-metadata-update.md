# Winter / Spring Tale diptych metadata update — 19 December 2026

**Repository:** `ilyaminineli/eli_lab-youtube`  
**Branch:** `main`  
**YouTube account:** Windsor.ai `220317`  
**Approval:** creator explicitly approved changing both YouTube titles to their original names and replacing the descriptions.

## Source review

The creator supplied English and Russian editions of *Moving Image Works* (41 works / 8 groups). The entries in group 06 identify:
- **Spring Tale**, 2022, paired with Winter Tale.
- **Winter Tale**, 2021, paired with Spring Tale.

The creator clarified that these are video-art pieces forming a diptych built around a slow-motion study. Current YouTube tags for both works include slow-motion and reverse cues. The older `eli_lab_official/html/extra/videoart.html` labels (“Glitch Art Experiment” and “Abstract Shapes Animation”) are legacy interface descriptions, not the canonical work titles or the framing to use here.

## Exact changes submitted

### Winter Tale — `P-SJO5ZmFTo`

Previous title:
`A Winter Fairy Tale (Зимняя Сказка)`

New title:
`Winter Tale`

New description:
```text
An experimental video-art piece built around a slow-motion and reverse-motion study of winter.

Part of the Tale Diptych, paired with Spring Tale (2022):
https://www.youtube.com/watch?v=xTysVDBJwpE

Зимняя Сказка, 2021.
```

### Spring Tale — `xTysVDBJwpE`

Previous title:
`A Spring Fairy Tale (Весенняя Сказка)`

New title:
`Spring Tale`

New description:
```text
An experimental video-art piece built around a slow-motion and reverse-motion study of spring.

Part of the Tale Diptych, paired with Winter Tale (2021):
https://www.youtube.com/watch?v=P-SJO5ZmFTo

Весенняя Сказка, 2022.
```

## Scope preserved

Only the `title` and `description` fields were sent. Existing tags, category (`Film & Animation`), visibility (`Public`) and playlist state were not changed. No thumbnails, captions or artwork were touched.

## Execution and verification

The pre-write read at `2026-12-19T01:49:58` confirmed both exact previous title / description pairs and both videos Public.

Both `update_video_details` calls returned success:
- Updated title and description of `P-SJO5ZmFTo`.
- Updated title and description of `xTysVDBJwpE`.

The immediate post-write connector read still returned the same pre-write snapshot timestamp and values (`data_fetched_at=2026-12-19T01:49:58`). The connector plan does not allow a forced refresh. The YouTube watch URLs were also unavailable through the browser fetch in this session. Therefore the write actions were accepted, but independent fresh read-back remains pending cache refresh. No writes were replayed.

## Further catalogue use

The 41-work / 8-group catalogue provides canonical names, years, group relations and concise summaries for future work. Match each entry to its exact YouTube ID and preserve authorial language. Do not apply generic SEO copy or infer details when the catalogue is silent.
