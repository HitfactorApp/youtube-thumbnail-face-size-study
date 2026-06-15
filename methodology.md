# Methodology: Thumbnail Face Size vs. Views

> The full methods for the study. The plan was registered and publicly timestamped before any
> size-vs-views number was queried (see `preregistration.md`, tag `002-v0-preregistration`). This
> document describes what we did; the [design spec](./design-spec.md) explains why each choice was
> made.

## The question

Among videos that already have a face on the thumbnail, does a *bigger* face (a larger share of the
frame) relate to more views, within the same channel? "Fill the frame with a face" is common
thumbnail advice; this tests the size half of it. Whether a face is present at all, and how many
faces appear, are the prior study's questions, not this one.

## Dataset

The study reuses the frozen data store from the face-presence study (same channels, same single view
capture, same detector outputs), then restricts to the faced subset. The cohort is English-language
business and creator-economy YouTube channels drawn from our own funnel, each with at least 20
qualifying videos. They are **not a random sample of YouTube**: they skew English-speaking,
business/creator-economy, mid-to-large.

A video qualifies if it is a regular long-form upload (not a Short), public, organic, published
between 90 days and 5 years before measurement, with a thumbnail that loads. From that cohort the
study keeps videos with a detected face whose largest box is at least 2% of the frame, at least 10
views, and at least 90 days old.

The headline is read off a **held-out 20% of channels**, split whole-channel (a channel is entirely
in or entirely out) by a deterministic function of the channel id, with any channel examined in prior
work forced into the exploration side. On the holdout, 2,955 channels have a qualifying faced video;
**2,193 have at least five faced videos** (the rest have too few to estimate a within-channel size
slope), and all but one of those vary their face size, so **2,192 channels / 67,580 videos** enter
the slope.

## Predictor: face size as a continuous dose

The predictor is the largest detected face's bounding-box area as a percent of the thumbnail, on a
natural-log scale. Area spans more than an order of magnitude (about 2% to 53% of the frame), so a log
dose makes the headline one coefficient: the % change in views per *doubling* of face area, computed
as `100 × (2^slope − 1)`. Multi-face thumbnails use the largest face; a single-face restriction
(below) reports the dose with face count removed.

## Outcome: views, age-controlled

The cohort sits on a single measurement clock (almost the entire set captured in one two-day window),
so a video's age is effectively *when we measured it*, and raw views-per-day would bake that
measurement timing into the outcome. The outcome is therefore `log(views)` controlling for `log(age)`
inside channel fixed effects. This is algebraically the same model as an age-controlled `log(views per
day)` regression with the timing artifact moved out of the outcome (moving from views-per-day to views
shifts only the age coefficient by 1, leaving the size coefficient identical). Under the single clock,
`log(age)` also stands in for publish era, so it absorbs much of any era effect for free.

## The model

A within-channel fixed-effects regression of `log(views)` on `log(area%)` and `log(age)`, on faced
videos, restricted to channels with at least five faced videos that vary in size. "Within-channel"
means each variable is centered on its own channel's mean before the slope is fit, so the slope is
identified purely from how a channel's *own* views move as its *own* face size moves. The reported
coefficient is the partial slope of `log(views)` on `log(area%)` holding `log(age)` fixed.

## Unit, clustering, and the interval

The unit is the video, but videos in a channel are not independent, so every interval resamples whole
**channels**, never videos (10,000-resample bootstrap, fixed seed). Each resample draws channels with
replacement, gives each drawn channel a fresh synthetic id (so a channel drawn twice counts as two
separate clusters), and **re-centers within channel inside the draw** before refitting, so the
uncertainty in the within-channel centering is carried into the interval rather than treated as known.

## Decision rule (fixed in advance)

At this scale a confidence interval excluding zero is near-automatic for any real effect, so the
operative bar is practical, not statistical: an effect counts as meaningful only if the point reaches
**±10% per doubling** of face area. The three reported states are:

- **Present and meaningful:** interval excludes 0 and the point reaches ±10% per doubling.
- **Present but trivial:** interval excludes 0 but the point is under ±10%.
- **Precise null:** the interval includes 0 but lies entirely within ±10%, so the design has bounded
  any effect under the practical bar. This is distinct from **inconclusive**, which is reserved for a
  wide interval where ±10% itself falls inside the interval (a power failure). The headline here is a
  precise null, not inconclusive.

## Pre-registered checks

- **Single-face confirmatory:** the same model on single-face thumbnails, removing face count as a
  variable. Reported beside the headline; the headline is the all-faced slope unconditionally.
- **Floor-sensitivity fork:** the headline re-run at a 4% face-size floor, dropping the smallest faces,
  to confirm the result is not an artifact of the inclusion threshold.
- **Monotonicity veto:** the size-quartile curve. If it shows a real non-monotone shape, or its
  direction contradicts the slope sign, the result is reported as a shape (show the curve) rather than
  as the single slope. This veto fired on its direction clause; see the report and validation log for
  how a flat curve is reported honestly under a fired veto.
- **Power go/no-go:** before the holdout read, the exploration interval half-width was checked against
  the ±10% bar to confirm the design could separate trivial from inconclusive. It could (half-width
  ~1.4%).

## Detector size validation

Because the predictor is the detector's box area, a box error that grew with true face size would bend
the dose slope. The original plan was a numeric regression of box-area error against true size on
hand-drawn box areas; those labels were never collected, and the detector will not be rebuilt under
any outcome, so the gate was met instead by a stratified visual spot-check of 50 confirmed-real faces
(boxes tight and consistent across the size range, 50/50). This is narrower than the planned numeric
check and is the study's softest validation step; it is documented, with its limits, in
[validation-log.md](./validation-log.md). A positive result would have required the numeric bound before
publication; the result is a null.

## Deviations from the pre-registration

All logged in `preregistration.md` under Transparent Changes: a set of plan clarifications made before
the holdout read (collider framing, bootstrap re-centering spec, single-face demoted to a confirmatory
check, a precise-null verdict state, the size-gate substitution and its escalation rule). No outcome
data was touched before any of these were locked.

## Statistical stance

Every relationship is correlational; the data is observational and nothing was randomized. The
estimand is conditional on the faced subset and is interpreted only among face-using channels with
within-channel size variation, never as the causal effect of enlarging a fixed face.
