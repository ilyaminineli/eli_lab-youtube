# N14 — external destination verification — 19 December 2026

**Branch:** `main`  
**Source record:** `ZT5Ay9JY_gA` — private channel upload  
**Destination:** `https://www.youtube.com/watch?v=fvtQYsckLxk`  
**Status:** external destination identified and validated in YouTube's indexed result; not an ELI LAB catalogue upload.

## Evidence

The connected Windsor.ai account `220317` returns `ZT5Ay9JY_gA` as:

- Title: `ПЕРЕКРИЧАЛ АМЕРИКАНСКОГО ПАРНЯ! (MY LONGEST YEAH BOY CHALLENGE!)`
- Privacy: `private`
- Description contains the original-source line:
  `Original - https://www.youtube.com/watch?v=fvtQYsckLxk&t=12s`
- The target ID `fvtQYsckLxk` is not present in the channel's indexed catalogue. That absence alone did not establish that the destination was broken.

A current YouTube indexed result for the exact ID resolves to **“My longest yeah boy ever”**, channel **llMegaxlxll videos**, published **15 October 2015**, with the result reporting 33,369,577 views and 1,000,000 likes when indexed. The title matches the source upload's explicit “MY LONGEST YEAH BOY” challenge reference. A separate Know Your Meme result also identifies that same ID as the original video. Sources:
- YouTube exact-ID result: https://www.youtube.com/watch?v=fvtQYsckLxk
- Know Your Meme reference: https://knowyourmeme.com/videos/155728-my-longest-yeah-boy-ever

## Finding

The URL is an external original-source reference, not an internal companion-video URL and not a missing ELI LAB upload. Preserve the existing URL and its `t=12s` start offset. Do not add the external video to ELI LAB playlists or describe it as an ELI LAB work.

The browser's direct watch-page open was inaccessible in this session; the conclusion is based on YouTube's indexed exact-ID result plus the source upload's own description. Do not claim that the watch page was manually played.

## N14 completion state

- [x] Identify the target referenced by `ZT5Ay9JY_gA`.
- [x] Match the exact ID to YouTube's indexed title / channel / publication result.
- [x] Distinguish external provenance from a missing ELI LAB catalogue item.
- [ ] Inspect Depeche Mode cover `wPzSisEuKkY` copyright / restrictions in YouTube Studio; the connector does not expose the full notice.

No public YouTube fields were changed.
