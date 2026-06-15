# Design Spec: Thumbnail Face _Size_ vs. Views

> Written before the pre-registration and before any query relating face size to views. This is the
> locked design for how face _size_ enters the model and how the headline is read off a sealed
> holdout exactly once.

## The question

**Among videos that already have a face, does a _bigger_ face on the thumbnail relate to more
views, within a channel?** "Fill the frame with emotion" is common thumbnail advice; this is the
dose question inside the faced population. Face presence and face count are not this study's
question. The estimand is a within-channel dose-response among faced videos only.

**Prior exposure.** A prior within-channel study of ours found face _presence_ associated with a
small view decline, on the order of 6% fewer (Hitfactor 2026,
hitfactorapp.com/labs/2026-do-face-in-thumbnails-get-more-views). That is a different question.
We have not computed a within-faced size dose-response on the holdout; our loose prior is that size
will not help. The protection is the sealed holdout, locked before exploration and read once.

## 1. Observational, not experimental

Every finding is correlational. Face size is one creator choice among many and may travel with
others we do not observe. The within-channel design strengthens the association; it does not make it
causal.

## 2. Unit and clustering

The row is the video; the channel is the resampling unit. Videos in a channel are not independent,
so every interval resamples whole channels (10,000-resample bootstrap, fixed seed), never videos.
The headline is within-channel (channel fixed effects), so it cannot be dismissed as "big channels
shoot bigger faces."

A within-channel size slope only exists for channels whose faced videos vary in size. We require
`MIN_FACED_PER_CHANNEL = 5` faced videos per channel so two near-identical-size videos cannot inject
a high-leverage noise slope into the bootstrap. On the holdout, 2,193 of 2,955 faced channels (74.2%)
have ≥5 faced videos; the channels that drop have fewer than five, not constant face size. Of those
2,193, all but one vary their face size, so the within-channel-variation requirement removes only that
single channel (2,192 enter the slope). The estimand is therefore channels with at least five faced
videos, which skews away from low-faced-count channels. That is a generalization caveat, stated in the
headline, not a bias in the slope.

## 3. The selection caveat (conditioning on a creator choice)

The frame is restricted to videos a creator chose to put a face on. Face presence is itself
associated with the outcome (the prior presence study found a small decline), so restricting to
faced videos is conditioning on an endogenous choice: the within-faced size slope partly reflects
that selection, not purely the effect of size. The concern concentrates near the 2% floor (a quarter
of the faced set sits under 3% area), where the faced/non-faced boundary is blurriest and the
inclusion decision is most marginal. We do not claim to know what those videos are. We test the
floor's influence empirically rather than assert it: see the floor-sensitivity fork below.

Two consequences, fixed here: (a) the estimand is stated strictly conditionally ("among videos a
creator chose to put a face on..."), never as "enlarging a face helps"; (b) we re-run the headline
at T = 4% (the floor-sensitivity fork in §7). Stable slope across 2% and 4% defuses the
selection-at-floor worry; a moving slope means the result is mostly a floor artifact, and we say so.

## 4. Predictor: face size as a continuous dose

- **The dose is `log(largest_face_area_pct)`**: the natural log of the largest detected face's
  bounding-box area as a percent of the thumbnail, among videos clearing the `T = 2.0%` presence
  threshold.
- **Log, not raw, area**: area spans more than an order of magnitude (2% to ~53%), and 2%→4% should
  not be assumed equal to 40%→42%. A log dose makes the headline one coefficient: the % change in
  views per _doubling_ of face area.
- **Largest face only.** Multi-face thumbnails use the largest box. Face count is held out of the
  headline; a single-face fork (§7) reports the dose unentangled from count.
- **Validated detector.** The size measurement is the detector's bounding box, validated against a
  hand-labeled sample (presence/count plus a size-specific gate) before any outcome number (§6).

## 5. Outcome: views, age-controlled

The cohort sits on a single measurement clock (99.6% of view counts captured within one ~two-day
window), so a video's age is effectively _when we measured_, and raw views-per-day smuggles
measurement timing into the outcome. The headline outcome is therefore `log(views)` controlling for
`log(age)`, inside channel fixed effects. This is algebraically the same model as an age-controlled
`log(VPD)` regression (VPD→views shifts only the age coefficient by 1, leaving the size coefficient
identical), with the timing artifact moved out. We report raw-VPD and a tight-age-band version
alongside as cross-checks.

Limitations: views, not watch-time; a single capture; deleted/private videos unobservable
(survivorship). We work in medians and log space because views are outlier-dominated.

## 6. Confounders

| Variable                                    | Role                             | Control?                                                                                                                                                                              |
| ------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Channel size / niche / audience             | confounder                       | Absorbed by channel fixed effects.                                                                                                                                                  |
| Video age / measurement clock               | artifact                         | Removed by the explicit `log(age)` term (§5).                                                                                                                                       |
| Era / publish period                        | confounder                       | Publish-year sensitivity fork.                                                                                                                                                      |
| Video length / format                       | weak proxy only                  | Sensitivity covariate, with/without. Duration is near-orthogonal to face area within-channel (~−0.04), so it barely moves the slope and does not stand in for the unobserved choices above. A check, not a fix. |
| **Other packaging choices** (framing, topic, style) | **core residual confounder** | Face size may travel with other choices in the thumbnail and the video itself that we do not observe. We cannot separate them, so we cannot rule them out. Not removable by design; the headline's stated limitation. |
| Click-through rate                          | mediator                         | No (on the causal path).                                                                                                                                                            |
| Recommendation-shelf placement              | collider                         | Never (controlling it manufactures correlation).                                                                                                                                    |

**The residual-confounder limitation.** Face size is one of many choices a creator makes about a
thumbnail and a video, and those choices can move together. We do not measure framing, topic, or any
other packaging variable, so when face size rises and views move, we cannot say the size did it
rather than something that traveled with it. Channel fixed effects remove whatever is stable about a
channel, but not variation in these choices within a channel. We do not assert any particular
mapping (we have no data on what a given face size implies about a video); we state only that
unobserved choices may be bundled with size and that we cannot separate them. We therefore report the
slope with and without a length covariate and across the short/long split, run the single-face fork,
and claim only the within-channel association, never the causal effect of enlarging a fixed face.

## 7. Detector gate (before any outcome number)

The detector and cohort are shared with the prior presence study, whose presence/count gate already
passed on a 1,100-thumbnail hand-labeled sample (precision 0.968, recall 0.994, with no miss-rate
trend across the views range). That carries over here. What is new and not yet run is the
size-specific gate: because the predictor is box _area_, two further checks compare detector box area
to the human size mark on the same faces, on the hand-labeled sample:

- **(a) Scale-dependent box error (the dose-killer).** What bends a slope is whether box-area error
  correlates with true area itself: if boxes are loose on big faces and tight on small ones, the
  `log(area)` axis stretches and the slope distorts even with no views correlation. Test:
  `log(box_area) − log(human_area)` regressed on `log(human_area)`. A constant multiplicative bias
  is harmless (intercept only); a size-dependent one is not. Pass: the slope sits within a
  pre-committed bound. The bound is the gate, not significance (≈550 labeled faces can pass an
  underpowered test with a real bias present).
- **(b) Views-correlated box error.** No trend in box-area error across the views range, and no
  single style's error piling up at one end.
- **(c) Style scope.** The named worry is illustrated faces, whose box convention may differ from
  photographic faces. State the per-style cell sizes; if the cartoon cell is thin, fall back to
  photographic-only rather than lean on a low-power pass.

On any failure: narrow to where the area estimate is even (e.g. photographic only) or report
inconclusive. No size-vs-views headline is computed before (a), (b), (c) pass.

## 8. Thresholds and decision rules (fixed in advance)

At this scale everything is statistically significant, so the threshold is the study.

- **Headline = the within-channel, age-controlled slope of `log(views)` on `log(area%)`**, faced
  videos only, expressed as % change in views per doubling of face area (`100·(2^slope − 1)`), with
  a whole-channel bootstrap 95% interval.
- **Decision rule:** (a) the 95% interval excludes 0, AND (b) the point reaches ±10% per doubling to
  count as meaningful. At this N, (a) is near-automatic, so (b) is the operative bar.
  "Present but trivial" = real but under ±10% per doubling. "Inconclusive" = ±10% sits inside the
  interval.
- **±10% is per doubling, a rate.** A typical channel's faced videos span ~2 doublings of area, so
  ±10% per doubling implies a ~±20–25% swing across a channel's full size range. The report spells
  out the unit so the rate is not mistaken for a one-step contrast.
- **Monotonicity veto.** A single slope can read +10% while a quartile-bin curve hides an inverted-U
  (mediums win, both extremes lose), which can leave a net slope of either sign. The veto fires if
  EITHER the bin curve's direction contradicts the slope sign, OR the curve has an interior turning
  point (any interior bin above or below both neighbors by more than its channel-resampled interval).
  On either trigger the headline is reported as "shape, see the curve," not as the slope.

The analyses that can change or veto the headline, all computed on the holdout: the log-area slope;
the single-face slope, reported beside the all-faced slope as a co-primary pair (face area correlates
~−0.09 within-channel with count, so the all-faced slope is partly a count slope; if the two diverge,
the single-face number is cleaner and leads); the T = 4% floor-sensitivity fork (§3); and the
monotonicity veto. Everything else is descriptive, FDR-corrected at q = 0.10, logged in the run
registry, and cannot veto the headline: the length covariate on/off, short/long split, publish-year
sensitivity, per-niche and per-channel-size spread, winsorize/drop-top-1%.

## 9. Locked holdout

The headline is read off a fixed ~20% whole-channel holdout: a channel is held out iff the first
eight hex characters of its id's MD5 digest, read as an integer, are divisible by 5 (`% 5 == 0`),
AND it was not examined in any prior work (prior-seen channels forced to exploration). This
deterministic rule regenerates the split. It is whole-channel (a channel is entirely in or entirely
out), so
a within-channel slope on the holdout is never contaminated by exploration rows from the same
channel. All exploration, the detector gate, and threshold confirmation run on the 80%; the headline
slope is computed on the holdout once, with the analysis code fixed in advance.

## 10. Generalization

The frame is English-language business/creator-economy YouTube channels from our own funnel, skewed
mid-to-large: not a random sample of YouTube. The slope is reported as a spread across niches (median
+ range), not one blended number. The face-area distribution is reported for all faced videos and for
the within-channel-varying subset that drives the slope, so the disclosed representativeness matches
the estimand.

## 11. Data release (de-identified, ToS-compliant)

Per the lab protocol: a de-identified row dataset (one-way keyed hashes of channel/video id, secret
salt never published; no raw ids/titles/thumbnails), the binned aggregate tables, and a replication
notebook. The released rows carry `largest_face_area_pct` so the dose-response is replicable.
De-identification exists to satisfy the YouTube API terms (no republishing data keyed to real ids).

## Sign-off

- [x] Within-channel association; prior exposure stated once
- [x] Unit (video) + clustering (channel as resampling unit, whole-channel bootstrap)
- [x] Estimand = within-faced dose-response; "who it's about" = channels with ≥5 faced videos
- [x] Predictor = `log(largest_face_area_pct)`, largest face, T = 2.0% floor
- [x] Outcome = age-controlled `log(views)`, single-clock artifact removed
- [x] Confounders classified; unobserved packaging choices named as the unremovable residual
- [x] Size-specific detector gate locked before any outcome number
- [x] Threshold = % per doubling; real/trivial/inconclusive rule; analyses that can veto the headline named
- [x] Locked whole-channel holdout, read once; ToS-checked release
- [ ] → ready to write the pre-registration, tagged before touching size-vs-views
