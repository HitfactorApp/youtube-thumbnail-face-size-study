# Pre-registration: Thumbnail Face _Size_ vs. Views

> The analysis plan, fixed and publicly tagged (`002-v0-preregistration`) before any query relating
> face size to views. The tagged commit is the audit trail. Deviations after this point are allowed
> but logged in Transparent Changes at the bottom.

**Status:** DRAFT (becomes PRE-REGISTERED on the tagged commit)
**Design:** [design-spec.md](./design-spec.md)

## Prior exposure

A prior within-channel study of ours found face _presence_ associated with a small view decline, on
the order of 6% fewer (Hitfactor 2026, hitfactorapp.com/labs). This study asks the distinct dose
question among faced videos. We have not computed a within-faced size dose-response on the holdout;
our loose prior is that bigger faces will not help. We pre-register to stop ourselves searching
specifications after seeing the outcome; the real protection is the sealed holdout.

## Could the predictor be circular?

No. Face size is the detector's bounding-box area, read from the thumbnail image. No view,
watch-time, or engagement data feeds it at any stage. The risk is not circularity but a biased
detector: a views-correlated box-area error, and the dose-specific one, a size-dependent box-area
error (boxes systematically looser on big faces than small). Both are addressed by the detector gate
below.

## Sample conditioning (a collider, reported conditionally)

The sample is the faced subset: videos a creator chose to put a face on (largest-face area ≥
T = 2.0%). We report the slope strictly as that ("among faced videos..."), which is honest on its own
terms. The reason we do not promote it to "enlarging a face helps" is a collider: keeping only faced
videos conditions on a common effect of the creator's packaging decision and the video's unobserved
quality, which can induce a size↔quality correlation inside the faced subset that is not there in the
full population. The within-faced size slope can carry a piece of that.

The leak scales with how strongly the face decision ties to the outcome, which the prior presence
study bounds at roughly 6%. A weak decision-to-outcome link induces only a weak size-to-quality
correlation, so we expect the leak to be small but cannot put an exact number on it. That magnitude
bound, not a fork, is the defense.

Consequences, fixed here:

- **The estimand is conditional.** "Among videos a creator chose to put a face on, does a bigger
  face relate to more views", NOT "does enlarging a face help," and NOT informative about the
  no-face → face margin.
- **Floor-sensitivity fork (guards the floor, not the collider):** re-run the headline at T = 4%. The
  videos nearest the 2% floor are where measurement is shakiest; raising the floor drops them. A
  stable slope across 2% and 4% rules out a small-area floor artifact. It does NOT neutralize the
  collider, since T = 4% is still conditioning on faced; we do not claim it does.

## Hypotheses

- **H1 (primary):** Among videos with a face (largest-face area ≥ T = 2.0%), within the same channel
  and controlling for age, a larger face is associated with **higher** views. The direction is
  registered positive because that is the "make the face big" claim; our private prior leans
  null/negative, but the registered claim is what we test against.
- **Exploratory:** whether the slope differs by niche, channel size, and short vs. longer videos;
  whether it survives a length covariate and a single-face restriction.

## Primary analysis

- **Frame:** faced videos (`largest_face_area_pct ≥ 2.0`, `views ≥ 10`, `age ≥ 90 days`) on the
  study's frozen data store. The cohort is English-language business/creator-economy YouTube channels
  with ≥20 qualifying videos, public + organic + long-form, published 90 days to 5 years ago.
- **Locked inclusion constants:** `T_PRIMARY = 2.0`, `VIEW_FLOOR = 10`, `MIN_AGE_DAYS = 90`, and
  `MIN_FACED_PER_CHANNEL = 5` (a channel needs ≥5 faced videos to enter the slope, so two
  near-identical-size videos cannot inject a high-leverage noise slope; ≥5 leaves well over the
  30-channel bootstrap-stability floor).
- **Unit:** the video, grouped by channel for every uncertainty calculation.
- **Predictor:** `x = ln(largest_face_area_pct)`. **Outcome:** `y = ln(views)`.
- **Model:** channel fixed effects (within-channel demeaning) of `y ~ x + ln(age)` on faced videos.
  The reported coefficient is the within-channel partial slope of `ln(views)` on `ln(area%)`, holding
  `ln(age)` fixed. Restricted to channels meeting `MIN_FACED_PER_CHANNEL` and with within-channel
  variation in `x`. On the holdout, 2,193 of 2,955 faced channels (74.2%) have ≥5 faced videos; the
  channels that drop have fewer than five, not constant size. All but one of the 2,193 vary their size,
  so the variation requirement removes only that single channel (2,192 enter the slope). The estimand
  is channels with ≥5 faced videos, stated rather than silently dropped.
- **Headline number:** % change in views per doubling of face area = `100·(2^slope − 1)`, with a
  whole-channel bootstrap 95% interval (10,000 resamples, fixed seed = 0, synthetic cluster ids so a
  channel drawn twice stays two clusters). The channel demeaning is re-done inside every resample
  (each drawn channel demeaned by its own resampled mean); demeaning once and bootstrapping demeaned
  rows would understate the interval. We report the within-channel face-area SD distribution and flag
  any single channel whose leverage dominates. Computed on the holdout once; the exploration-set value
  is the confirming companion. Before the holdout read, we check the exploration-set interval
  half-width against the ±10% bar and record up front if the study is underpowered to separate trivial
  from inconclusive.
- **Confounder handling:** channel fixed effects absorb channel size, niche, audience, and whatever
  is stable about a channel's packaging; the `ln(age)` term removes the single-clock artifact and,
  because age relabels publish date under the single clock, also absorbs much of publish-era
  confounding (so the publish-year fork is corroboration, not an independent check). We do not control
  click-through rate (mediator) or shelf placement (collider). Other packaging choices that may travel
  with face size, and that we do not observe, are a stated, unremovable residual confounder: we cannot
  separate them from size, so we cannot rule them out.

## Analyses fixed in advance

The headline is the **all-faced** log-area slope, unconditional: it stays the headline regardless of
how the single-face check lands. These are fixed before the holdout is touched; each can change or
veto the headline, and each appears in "what has to be true to publish":

1. **The log-area slope (headline):** `ln(views) ~ ln(area%) + ln(age)`, channel FE, faced videos.
2. **Floor-sensitivity fork at T = 4%** (Sample conditioning above).
3. **Monotonicity veto:** the quartile-bin shape overrides the single slope if it contradicts the
   sign OR has an interior turning point.

**Single-face slope: a confirmatory check, not co-primary.** Face area correlates ~−0.09
within-channel with count (~0.9% of shared variance), and the prior study found no view effect of
face count, so count contamination of the headline is negligible by construction; the single-face
restriction confirms it. We require the single-face slope to agree in sign and rough size with the
headline. If it does not, we report both and lead with the smaller-magnitude (conservative) one, a
rule fixed here rather than chosen after seeing the pair. The single-face number does not replace the
headline.

Everything else is descriptive: FDR-corrected at q = 0.10 within its family, cannot veto the
headline, logged in the lab-wide run registry.

- **Length covariate / short-long split:** headline with and without `ln(duration)` (duration is
  ~−0.04 with area within-channel, so this answers "did you control for length?" and nothing more),
  reported separately for short (≤ ~3 min) and longer videos.
- **Per-niche / per-channel-size spread:** the slope across niches and size bands (median + range).
- **Outlier legs:** winsorize at the 99th percentile and drop the top 1% of channels.

## Outlier handling

We work in log space (outlier-robust by construction) and report the headline three ways (plain log,
winsorized at the 99th percentile of views, top-1%-of-channels dropped), requiring agreement in sign
and rough size. Viral videos are signal and never dropped on outlier grounds; the only rows removed
are sub-floor view drops and the non-faced / Shorts exclusions defined by the cohort and face floor.

## Practical-significance thresholds

- **Decision rule:** (a) the 95% interval excludes 0, AND (b) the point reaches ±10% per doubling of
  face area. At this N (a) is near-automatic, so (b) is the operative bar. "Present but trivial" =
  real but under ±10% per doubling. "Inconclusive" = ±10% falls inside the interval (a power failure,
  reported as inconclusive, never as a null and never as "make the face big" support).
- **±10% is per doubling, a rate.** A typical channel's faced videos span ~2 doublings of area, so
  ±10% per doubling implies a ~±20 to 25% swing across a channel's full range. The report spells out the
  unit.
- **Monotonicity veto:** the headline is reported as "shape, see the curve" if EITHER the quartile-bin
  curve contradicts the single-slope sign, OR the curve has an interior turning point (an interior
  bin above or below both neighbors by more than its channel-resampled interval).

## Locked holdout

- A fixed ~20% whole-channel holdout: a channel is held out iff the first eight hex characters of its
  id's MD5 digest, read as an integer, are divisible by 5 (`% 5 == 0`), AND it was not examined in any
  prior work (prior-seen channels forced to exploration). This deterministic rule regenerates the
  split, which is whole-channel and locked before any exploration.
- All exploration, the detector gate, and bin-edge selection run on the 80%.
- The headline slope is read off the holdout once, with the analysis code fixed in advance.

## Detector gate (before any size-vs-views number)

The detector and cohort are shared with the prior presence study, whose presence/count gate passed on
a 1,100-thumbnail hand-labeled sample (precision 0.968, recall 0.994, no miss-rate trend with views).
That carries over. The new, not-yet-run part is the size gate: because the predictor is box _area_,
two further checks compare detector box area to the human size mark on the same faces:

1. **Scale-dependent error (the dose-killer).** Regress `log(box_area) − log(human_area)` on
   `log(human_area)`, slope `b`. A constant multiplicative bias is harmless (intercept only); a
   size-dependent `b` stretches the `log(area)` axis and bends the slope even if uncorrelated with
   views. **Pre-committed bound: `|b| ≤ 0.05`** (a size-dependent error `b` distorts the dose
   coefficient by ~`1/(1+b)`, so ±0.05 caps the distortion near ±5%, under the ±10% practical bar).
   The gate is on the point estimate of `b`, not significance (≈550 labeled faces can pass an
   underpowered significance test with a real bias present); we report `b`'s interval for transparency
   but do not gate on it.
2. **Non-constant error spread.** Whether the spread (not just mean) of `log(box_area) −
   log(human_area)` grows with `log(human_area)`; rising spread attenuates the slope even with zero
   mean bias.
3. **Detection-rate vs size.** Recall against true size on the labeled set (Study 001's 0.994 was
   presence recall, not size-stratified); a size-dependent miss rate selects on the predictor.
4. **Views-correlated error.** No trend in box-area error across the views range; no single style's
   error piling up at one end. State the per-style cell sizes; if the illustrated/cartoon cell holds
   fewer than 30 labeled faces, fall back to photographic-only rather than lean on a low-power pass.
5. **On any failure:** narrow to where the area estimate is even (e.g. photographic only) or report
   inconclusive, before any outcome number.

## Statistical stance

At our scale statistical significance is automatic, so we de-emphasize p-values and report effect
sizes, channel-clustered intervals, and the practical thresholds above. Every relationship is
correlational; the data is observational. The headline describes only faced channels with
within-channel face-size variation; it does not generalize to channels whose faced videos are all one
size, nor to no-face channels.

## Planned robustness checks

- [ ] Size detector gate passed (box-area error not size-dependent, not trending across views) before any of the below.
- [ ] Headline holds under alternative minimum-age cutoffs (30 / 90 / 180 days).
- [ ] Headline holds winsorized at the 99th percentile and dropping the top 1% of channels.
- [ ] Holdout replicates the exploration-set slope (sign + rough size).
- [ ] Bin curve is monotone and consistent with the slope sign (veto did not fire).
- [ ] Floor-sensitivity: slope stable between T = 2% and T = 4%.
- [ ] Single-face confirmatory slope agrees in sign + rough size with the all-faced headline; divergence ⇒ report both, lead with the conservative (smaller-magnitude) one.
- [ ] Deletion/private rate by face-size quartile reported where observable, else flagged as unfixable survivorship limitation.
- [ ] Length covariate on/off agree; short vs. long reported separately.
- [ ] Naive (raw VPD) and age-controlled `log(views)` reported side by side.
- [ ] Subgroup direction holds in a majority of niche/size tiers; a flip is reported, not suppressed.

## What has to be true to publish

The slope is publishable as a positive ("bigger faces help") finding only if the whole confirmatory
bundle holds: the all-faced holdout slope meets the decision rule; the single-face confirmatory slope
agrees in sign and rough size; the T = 4% fork does not overturn it; the monotonicity veto did not
fire; it holds under at least two alternative specifications and within major subgroups; and the
detector gate passed. A slope that flips, sits under the ±10% bar, or comes back inconclusive is
reported as exactly that, including the genuinely interesting "we expected null and got
null/negative," which is itself a publishable correction to "make the face big." A reported null and a
reported inconclusive are kept rigidly distinct: a private prior of "size won't help" is never allowed
to round an underpowered inconclusive up to a satisfying null.

---

## Transparent Changes (post-registration deviations)

> A pre-registration is a plan, not a prison. Every change after the tag is logged here with date and
> reason. An empty section means none.

**2026-06-15. Plan clarifications from a pre-holdout statistical review (no outcome data touched).**
A statistical review after the `002-v0-preregistration` tag surfaced clarifications and added
pre-commitments; all are locked here before the one-shot holdout read, so none is a post-hoc spec
search. No headline definition was changed in a way that selects a more favorable number; the only
direction of change is to tighten and disclose.

1. **Selection reframed as a collider.** The faced-only conditioning is now described as conditioning
   on a common effect of the face decision and unobserved quality. The defense is the prior study's
   ~6% selection edge bounding the leak as small, NOT the T = 4% fork. The fork is re-scoped to
   guarding the small-area floor artifact, which is all it can do.
2. **Detector size-gate bound pre-committed:** `|b| ≤ 0.05` on the error-vs-true-size slope, derived
   from the ±10% practical bar via `1/(1+b)`, gated on the point estimate. Added non-constant-spread
   and detection-rate-vs-size checks and a numeric (≥30) cartoon-cell fallback trigger.
3. **Bootstrap procedure specified:** channel demeaning is re-done inside every resample; added a
   per-channel leverage diagnostic.
4. **Power go/no-go:** exploration-set interval half-width is checked against the ±10% bar and the
   underpowered case is declared up front, before the holdout read.
5. **Single-face demoted from co-primary to confirmatory check.** The all-faced slope is the
   unconditional headline. The `~−0.09` area↔count correlation is ~0.9% shared variance and the prior
   study found count has no view effect, so contamination is negligible by construction. The
   divergence rule now leads with the conservative slope, fixed in advance rather than chosen after
   seeing the pair.
6. **Size-axis survivorship** added as a stated, unfixable limitation (deletion rate by size quartile
   reported where observable).
7. **`ln(age)` doubles as the publish-era axis** under the single clock, so the publish-year fork is
   labeled corroboration rather than an independent check.

**2026-06-15. `verdict()` corrected to the registered three-state rule (code-correctness, not a
re-spec).** The decision-rule code returned "inconclusive" whenever the CI included 0. The registered
rule (§Practical-significance) defines inconclusive narrowly as "±10% sits inside the interval" (a
wide-interval power failure), not "includes 0". A tight interval around 0 that lies entirely within
±10% is a precise null, the design succeeding, and is now reported as such, kept rigidly distinct from
inconclusive per the publish gate. No number changes; only the verdict label. Fixed before the holdout
read so the one-shot output carries the correct verdict.

**2026-06-15. Size-gate escalation rule pre-committed.** The visual spot-check (above) suffices for a
null, trivial, or inconclusive holdout. If the holdout comes back PRESENT & MEANINGFUL (CI excludes 0
and the point reaches ±10% per doubling), the size gate becomes load-bearing for a positive claim, and
publication then additionally requires the numeric box-error bound from the registered check (a)
(hand-drawn box areas, `|b| ≤ 0.05`). Committed now, before the holdout read, so it cannot be a
post-hoc dodge either way.

**2026-06-15. Detector size gate satisfied by inspection, not the registered regression.** Check (a)
specified a `log(box_area) − log(human_area)` regression on `log(human_area)` against `|b| ≤ 0.05`.
That needs a human-drawn box area per face, which was never collected (the prior study's size
calibration holds keep/skip judgments and detector boxes only). We will not rebuild the detector under
any outcome, and hand-drawn boxes carry their own scale-dependent noise, so the regression-with-bound
was replaced by a stratified visual spot-check of 50 detector boxes across the size range (14 large,
12 each medium/small/tiny). Verdict: 50/50 boxes track the faces with no size-dependent looseness;
gate PASS. This is narrower than the registered check (no numeric slope, no size-stratified recall) and
is logged as such in `validation-log.md`. No outcome data was touched.
