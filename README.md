# Thumbnail Face *Size* vs. Views

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24758155.svg)](https://doi.org/10.5281/zenodo.24758155)

**Published study:** [https://hitfactorapp.com/labs/2026-thumbnails-with-larger-faces/](https://hitfactorapp.com/labs/2026-thumbnails-with-larger-faces/)

**Question:** Among videos that already have a face, does a *bigger* face (as % of the thumbnail
frame) relate to more views, within a channel?

This study takes the faced population as given and asks whether face *size* moves within-channel
views. Whether a face is present at all, and how many faces appear, are not its question.

## Cohort and measurement

The cohort is English-language business/creator-economy YouTube channels with ≥20 qualifying videos
(public + organic + long-form, published 90 days to 5 years ago, ≥10 views), held in the study's
frozen data store. A face-detection model runs over the thumbnails; the predictor is the largest
detected face's bounding-box area as a percent of the frame, restricted to videos clearing the
`T = 2.0%` face floor. Before any size-vs-views number, the detector's boxes were spot-checked for
size consistency across the size range (the detector itself was validated for presence in the
face-presence study).

## Headline spec (locked in the pre-reg)

Within-channel (channel fixed effects), age-controlled slope of `log(views)` on
`log(largest_face_area_pct)`, faced videos only, reported as **% change in views per doubling of face
area**, with a whole-channel bootstrap interval, computed on the holdout once.

See [`design-spec.md`](./design-spec.md) and [`preregistration.md`](./preregistration.md). The
pre-reg was tagged (`002-v0-preregistration`) before any size-vs-views query ran.

## Result

**A precise null: about -0.6% change in views per doubling of face area (95% CI -3.3% to +2.1%),
held-out.** Among videos that already have a face, within a channel and holding age constant, a
bigger face has no practically meaningful relationship to views. The interval sits entirely inside
the +-10% practical bar, so this is a precise null, not an absence of data.

Read the [`report.md`](./report.md), the [`methodology.md`](./methodology.md), and reproduce the
headline yourself from the public dataset with [`dataset/replicate.qmd`](./dataset/replicate.qmd).

## Status

Published. Pre-registration tagged `002-v0-preregistration`; the headline was read once off the
sealed holdout, per the labs protocol.
