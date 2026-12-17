# ELI LAB — YouTube Experiment Lab

A versioned research and experiment log for the ELI LAB YouTube channel.

This repository stores hypotheses, creative systems, metadata decisions, measurement snapshots, experiment outcomes, and reusable workflows. Every record distinguishes **proposed**, **approved**, **applied**, and **measured** states.

## Operating principles

- Preserve the artistic identity of each work; optimize packaging without flattening every upload into one genre.
- Keep Japanese titles and terminology accurate. Add English localization where it helps reach international viewers.
- Prefer precise metadata over tag stuffing. Tags are supporting context, not the primary discovery lever.
- Use controlled experiments. Change one group of variables at a time where possible.
- Record baseline, dates, traffic source, sample size, and results before drawing conclusions.
- Never publish, replace a thumbnail, or alter public metadata without explicit approval for the specific change.
- Never store credentials, API tokens, private viewer data, or personally identifying audience data.

## Repository structure

```
experiments/
  2026/
    EXP-001-sayonara-mo-naku/
      README.md
      metadata-proposal.md
      metrics-baseline.md
    EXP-002-minimal-cover/
      README.md
visual-systems/
  minimal-cover-exploration.md
workflows/
  experiment-lifecycle.md
  metadata-review-checklist.md
data/
  README.md
```

## Current experiments

### EXP-001 — さよならもなく / Without Farewell

- Video: https://www.youtube.com/watch?v=rVqvWdMbQkU
- Status: title, description and 22 tags applied and verified; thumbnail experiment pending.
- Primary direction under review: owner-supplied monochrome archive-plate minimalism (EXP-002).
- Secondary direction: richer character-led collage (A2).
- Scope: thumbnail, title/localizations, description, tags, language/captions, playlist placement, end screens, and measurement.
- Native YouTube Test & Compare evaluates thumbnail/title variants. Description, tags and settings require a separate before/after measurement window.

See [EXP-001](experiments/2026/EXP-001-sayonara-mo-naku/README.md) and [EXP-002](experiments/2026/EXP-002-minimal-cover/README.md).

### EXP-002 — Minimal Cover Language

- Status: research prototypes; not applied to any public upload.
- Two 1280×720 frame-based prototypes exist in the local experiment asset package.
- Direction: actual video stills, one focal point, precise typography, restrained color and generous negative space.
- Test separately from EXP-001 so the collage and minimal visual hypotheses remain distinguishable.

See [EXP-002](experiments/2026/EXP-002-minimal-cover/README.md) and [the minimal visual-system brief](visual-systems/minimal-cover-exploration.md).

## Asset handoff

The GitHub integration currently writes text files through the Contents API. The binary PNG masters are therefore delivered separately in the experiment asset ZIP until a repository binary upload path is configured. The repository does not claim that image binaries are committed when they are not.

## Status vocabulary

| Status | Meaning |
|---|---|
| proposed | Prepared for review; no public changes |
| approved | Explicitly approved by the channel owner |
| applied | Confirmed successful platform write |
| measuring | Change is live; data collection in progress |
| concluded | Results reviewed and decision recorded |
| archived | Experiment closed; retained for reference |
