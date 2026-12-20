# Tetopocalypsis description update — execution and independent verification — 21 December 2026

**Video:** [Kasane Teto - Tetopocalypsis (Gallery Version)](https://www.youtube.com/watch?v=LqmzfxUYRPI)  
**Video ID:** `LqmzfxUYRPI`  
**Windsor.ai YouTube account:** `220317`  
**Repository branch:** `main`  
**Approval:** creator explicitly approved the exact full replacement in chat on 21 December 2026.  
**Scope:** description field only.

## 1. Immediate pre-write read

Windsor.ai read immediately before the write returned one matching video row:

- Timestamp: `2026-12-20T22:44:29Z`
- Cache age: none reported.
- Title: `Kasane Teto - Tetopocalypsis (Gallery Version)`
- Privacy: `public`
- Description still contained the temporary sentence `I will provide more information soon`, all five marker lines and the existing hashtags / creator contact links.

The exact approved description was submitted as a description-only update. No title, tag, category, privacy or publish-at fields were included.

## 2. Exact submitted description

```text
Tetopocalypsis (Gallery Version)

A 2025 experimental video-art work featuring Kasane Teto.

#videoart #art #kasaneteto
00:00 - Start
00:52 - Marker 3
01:48 - Marker 4
03:05 - Marker 2
04:32 - Marker 1

Follow Eli:
Instagram: @magnetic_demon
Telegram: @ilyaminineli
```

## 3. Write result

The Windsor.ai action returned:

`Updated description of YouTube video LqmzfxUYRPI of account 220317.`

Quota cost: **50 YouTube API units**.

## 4. Independent read-back

A separate post-write `get_data` read returned one matching row:

- Timestamp: `2026-12-20T22:44:36Z`
- Cache age: none reported.
- Exact description equality with the approved submitted text: **PASS**.
- Title unchanged: **PASS**.
- Privacy remains Public: **PASS**.
- Tags remain the existing 25-tag set: **PASS**.
- Category remains Film & Animation: **PASS**.

No successful write was replayed.

## 5. Final disposition

**Applied and independently verified.** The temporary placeholder was removed. The year / medium / Kasane Teto wording is limited to creator-catalogue and canonical-archive evidence. All five timestamp markers, three hashtags and creator contact lines were preserved.

No thumbnail, captions, subtitle tracks, Japanese language-specific localisation, title, tags, category, playlist membership or privacy settings were changed.

The separate **The Postman** one-line proposal remains approval-gated and was not submitted.
