# EXP-001 — Metadata update execution record

**Date:** 2026-12-18  
**Video:** https://www.youtube.com/watch?v=rVqvWdMbQkU  
**Status:** applied and read-back verified  
**Write path:** connected Windsor.ai YouTube connector  
**YouTube thumbnail:** unchanged  
**Privacy:** unchanged (public)

## Applied title

```
さよならもなく — Without Farewell | Chis-A (知声) Original Song
```

## Applied description

```
「さよならもなく」— 知声 (Chis-A) をボーカルに迎えた、日本語のオリジナル曲と実験的ミュージックビデオです。

最後のメッセージ、既読のまま。雨ににじむ言葉、終電の窓に残る面影、帰り道に続く沈黙。誰かがいなくなったあと、さよならさえ交わせない夜を描いています。

---

“Without Farewell” is an original Japanese song and experimental music video featuring 知声 (Chis-A), performed using VoiSona.

A final message, left on read. Words dissolve in the rain; reflections linger in the last train's windows. A song about the silence that remains when someone disappears without a proper goodbye.

---

Credits

Music / MV / Visual Art:
Ilya Minin (Eli) / イリヤ・ミニン

Vocal:
知声 (Chis-A) — VoiSona

Special Thanks:
Takismana
Dynakyris
Hermann GMDA
TB-303

eli_lab — 2026

SongAward feat. 知声 — Official announcement:
https://blog.nicovideo.jp/niconews/10438

#知声 #VoiSona #オリジナル曲 #JapaneseMusic
```

## Applied tags

```
さよならもなく
さよならもなく MV
さよならもなく オリジナル曲
Sayounara mo Naku
Without Farewell
知声
Chis-A
VoiSona
知声 オリジナル曲
VoiSona original song
Japanese original song
Japanese music video
Japanese indie music
Japanese experimental music
experimental music video
experimental pop
vocal synth
Japanese vocal synth
Ilya Minin
Eli Minin
イリヤ・ミニン
eli_lab
```

22 tags; serialized tag string length returned by the write request: 323 characters.

## Verification

A fresh YouTube connector read after the update returned the exact title, description and tag list above.

The read-back also confirmed:

- Category: Music (unchanged).
- Privacy: Public (unchanged).
- Captions available: true (unchanged).
- Existing playlist memberships retained:
  - CGI / 3D / Computer Art
  - Video Art / Experimental Film
  - Music / UTAU / Vocal Synth
- Thumbnail was not changed.
- No title/thumbnail Test & Compare test was started.

## Rationale

- Japanese title remains first and preserves the original work title.
- English translation remains in the title for cross-language recognition.
- Performer identification uses both Chis-A and 知声.
- Original Song is more precise than the former artist-feature string.
- Description is bilingual, concise, lyric/theme-specific, and keeps all credits and the official SongAward link.
- Tags are focused on exact work identity, voice, platform, language, format and creator. No unrelated voicebank platform labels were added.

## Remaining work

- Confirm video language / translated metadata in Studio; the current connector does not expose those write fields.
- Review whether the existing caption track is Japanese and whether an English translation track exists. Caption availability alone does not confirm language or accuracy.
- Thumbnail remains unchanged pending agreement on the monochrome minimal visual direction.
- Do not start Test & Compare until the final thumbnail asset is approved and eligibility is checked in Studio.
