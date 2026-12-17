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
      reviews/
      changes/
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
- Status: title, description and 22 tags applied and verified; Archive Plate thumbnail prepared but not uploaded.
- Thumbnail direction: current collage remains live; Archive Plate is the prepared candidate.
- Native YouTube Test & Compare is not running.
- Scope: thumbnail, title/localizations, description, tags, language/captions, playlist placement, end screens, and measurement.

See [EXP-001](experiments/2026/EXP-001-sayonara-mo-naku/README.md).

### EXP-002 — Archive Plate Minimalism

- Status: selected visual direction; first 1280×720 cover created from a genuine video still.
- Design: monochrome archive / specimen plate, single figure, vertical Japanese lyric, strict focus geometry and negative space.
- The character is not AI-redrawn; Japanese lettering is typeset deterministically.
- Binary assets are supplied separately; the design specification is versioned here.

See [EXP-002](experiments/2026/EXP-002-minimal-cover/README.md) and [the visual-system specification](visual-systems/minimal-cover-exploration.md).

## Asset handoff

The GitHub integration used for this work writes text files and Git metadata. Binary PNG / SVG masters are delivered separately in the asset package. The repository does not claim that image binaries are committed when they are not.

## Status vocabulary

| Status | Meaning |
|---|---|
| proposed | Prepared for review; no public changes |
| approved | Explicitly approved by the channel owner |
| applied | Confirmed successful platform write |
| measuring | Change is live; data collection in progress |
| concluded | Results reviewed and decision recorded |
| archived | Experiment closed; retained for reference |
