# Thumbnail Face *Size* vs. Views

**Question:** Among videos that already have a face, does a *bigger* face (as % of the thumbnail
frame) relate to more views, within a channel?

This study takes the faced population as given and asks whether face *size* moves within-channel
views. Whether a face is present at all, and how many faces appear, are not its question.

## Cohort and measurement

The cohort is English-language business/creator-economy YouTube channels with ≥20 qualifying videos
(public + organic + long-form, published 90 days to 5 years ago, ≥10 views), held in the study's
frozen data store. A face-detection model runs over the thumbnails; the predictor is the largest
detected face's bounding-box area as a percent of the frame, restricted to videos clearing the
`T = 2.0%` face floor. The detector is validated against a hand-labeled sample (presence/count recall
plus a size-specific box-area gate) before any size-vs-views number is computed.

## Headline spec (locked in the pre-reg)

Within-channel (channel fixed effects), age-controlled slope of `log(views)` on
`log(largest_face_area_pct)`, faced videos only, reported as **% change in views per doubling of face
area**, with a whole-channel bootstrap interval, computed on the holdout once.

See [`design-spec.md`](./design-spec.md) and [`preregistration.md`](./preregistration.md). The
pre-reg is tagged (`002-v0-preregistration`) before any size-vs-views query runs.

## Status

Pre-registration drafted. Analysis code and outcome runs are not written yet; they come after the
pre-reg tag, per the labs protocol.
