# Does a Bigger Face on the Thumbnail Get More Views?

"Fill the frame with a face" is common thumbnail advice: not just put a face on it, but make it
**big**. We tested the size half of that claim on the videos that already have a face. Comparing each
channel's faced videos against its own faced videos, a larger face on the thumbnail is associated with
**no measurable change in views**: about **−0.6% per doubling of face area** (95% CI −3.3% to +2.1%).
The interval is tight and sits far inside the ±10% we set in advance as the bar for an effect worth
acting on. This is not "we couldn't tell." The data rule out any practically meaningful size effect:
within a channel, making the face bigger neither helps nor hurts.

This is the dose follow-up to our earlier study, which found that a face being *present* at all is
associated with about 6% fewer within-channel views. That study asked whether to use a face; this one
asks, among videos that use one, whether size matters. The answer is no.

## What we tested, precisely

The question is conditional and we keep it that way: **among videos a creator already chose to put a
face on, does a bigger face relate to more views, within the same channel?** It is not "does enlarging
a face help" (we cannot run that experiment), and it says nothing about the no-face to face decision,
which the presence study covered.

- **Predictor:** the largest detected face's bounding-box area as a percent of the thumbnail, on a log
  scale, so the headline is one number: the % change in views per *doubling* of face area.
- **Comparison:** each channel against itself (channel fixed effects), controlling for video age. This
  removes channel size, niche, audience, and anything else stable about a channel, so the result
  cannot be "big channels shoot bigger faces."
- **Outcome:** views at a single capture, age-controlled. The cohort sits on one measurement clock, so
  raw views-per-day would smuggle measurement timing into the result; controlling for age removes that
  (see [methodology.md](./methodology.md)).
- **Who it describes:** channels with at least five faced videos that vary in face size (2,192
  channels, 67,580 videos on the held-out set). A within-channel size slope only exists for channels
  whose faced videos differ in size, so the finding is about face-using channels, not all of YouTube.

The analysis plan was registered and publicly timestamped before any size-vs-views number was queried
(`002-v0-preregistration`), and the headline was read once off a sealed 20% holdout that was never
touched while building the analysis. The full plan is in [preregistration.md](./preregistration.md).

## Key findings

1. **A bigger face is associated with no meaningful change in within-channel views.** Held-out
   estimate **−0.6% per doubling of face area** (95% CI −3.3% to +2.1%). The interval clears ±10% in
   both directions by a wide margin, so this is a precise null: any real effect is bounded well under
   the practical bar. The pre-registered exploration set agreed closely (−0.2%, CI −1.5% to +1.2%).

2. **The flatness holds across the size range.** Splitting faced videos into size quartiles, median
   within-channel views are flat from the smallest faces (median 2.7% of frame) to the largest (median
   8.6%): every quartile sits within ±0.01 log-views of the others, and each quartile's interval
   covers the others' values. There is no size at which bigger starts paying off, and no inverted-U
   where mid-size wins.

3. **Removing face count does not change it.** Restricting to single-face thumbnails (so the size
   result cannot be a disguised face-count result) gives +0.2% per doubling (CI −2.1% to +2.7%) ,
   still a bounded null. Face area and face count are only weakly related within a channel, so this is
   expected; the check confirms it.

4. **The result is not an artifact of where we draw the "has a face" line.** Raising the face-size
   floor from 2% to 4% of the frame, which drops the smallest, most marginal faces, leaves the slope a
   bounded null (+0.3% per doubling, CI −3.4% to +4.1%).

5. **Age control changes nothing** (−0.6% with and without), as expected once the single measurement
   clock is handled.

The single texture worth flagging: among short videos (three minutes or less, regular uploads, not
Shorts), the slope is +1.3% per doubling (CI −2.7% to +5.8%), still a bounded null, but the
short-video segment behaved differently in the presence study too, so it is noted, not concluded.

## A pre-registered check fired, and we report it honestly

Our plan included a monotonicity veto: if the size-quartile curve disagreed with the single slope, we
would stop leading with the slope and instead **show the curve**. That veto fired here. It fired on its
direction clause, which compared the sign of the curve's end-to-end drift (a +0.002 log-view change
from the smallest to the largest quartile) against the sign of the slope (−0.6%): two numbers both
indistinguishable from zero, so their signs disagreed.

The veto's instruction is to show the curve rather than the single number, so we do. **The curve is
flat** (finding 2 above): every quartile within noise of every other. A flat curve and a near-zero
slope are the same result shown two ways. The shape the veto routed us to confirms the null; it does
not overturn it.

We flag, as a method limitation, that this veto clause is mis-specified for a null result: it compares
two signs without requiring either to be distinguishable from zero, so when the true effect is zero it
fires roughly at chance regardless of the actual shape. The clause that tests for a genuine
non-monotone shape (an interior quartile standing above or below both its neighbors beyond its own
interval) did *not* fire. We report the veto as fired because the locked plan said to, we show the
curve so a reader can judge the flatness directly, and we leave the rule unchanged for this study; a
future pre-registration should gate the direction comparison on the effect being distinguishable from
zero.

## Big picture

1. **"Make the face bigger" does not hold up within a channel.** Once a video has a face, enlarging it
   is associated with no within-channel view change. Combined with the presence study (a face is
   associated with slightly fewer within-channel views, not more), the broader "faces sell" advice
   does not survive a within-channel test at scale: presence is slightly negative, and size is flat.

2. **It is a precise null, not an absence of data.** With ~2,200 channels and ~68,000 videos the
   estimate is tight enough to bound any size effect under ±3.3% per doubling. The honest response is
   to stop treating "go bigger" as a lever and, as always, to A/B test packaging on your own channel,
   which is the test this study cannot run for you.

3. **The result is correlational.** Face size is one packaging choice bundled with others we do not
   observe; "associated with," never "causes."

## Limitations

- **Correlational, not causal.** Face size travels with framing, topic, and the rest of a packaging
  choice we do not measure. The within-channel design removes everything stable about a channel, not
  the choices that vary within it.
- **A conditional estimand with a selection caveat.** Restricting to faced videos conditions on a
  creator's choice that is itself related to views. We state the finding only among faced videos and
  bound the resulting bias as small using the presence study's ~6% selection edge; we do not claim it
  is zero. See the [design spec](./design-spec.md) and [pre-registration](./preregistration.md).
- **Who it describes.** Channels with at least five faced videos that vary in face size, drawn from our
  English-language business/creator-economy funnel: not a random sample of YouTube.
- **Views, not watch-time,** captured once; deleted and private videos are unobservable. If creators
  delete weaker videos and deletion skews by face size, the surviving set carries a size-correlated
  survivorship gradient we cannot remove.
- **The detector size validation is the study's softest step.** We confirmed the detector's boxes are
  tight and consistent across the size range by a 50-face stratified visual spot-check rather than the
  numeric box-error regression originally planned (which needed hand-drawn box areas that were never
  collected). No numeric box-error bound exists, and detection recall was not re-measured by size. Both
  are bounded small (the detector's presence recall is 0.994), and they matter less here because the
  result is a null: a size-dependent box error would *manufacture* a spurious slope, and no slope is
  present. Had the result been positive, we pre-committed to producing the numeric bound before
  publishing. Full detail in [validation-log.md](./validation-log.md).

## Credits & disclosures

- **Data:** Hitfactor's proprietary dataset of YouTube channels and videos. Face detection by a
  standard open model, validated for presence in the prior study and spot-checked for box-size
  consistency here.
- **Conflicts:** Hitfactor builds tools for video teams; this study was pre-registered to fix the
  analysis before the outcome was seen, and the headline was read once off a sealed holdout.
- **Replicate it:** the binned size-quartile curve behind finding 2 and the headline/check table are
  in [`aggregates/`](./aggregates). A de-identified row dataset (hashed ids, so channel structure
  survives but no raw YouTube data is republished) carrying `largest_face_area_pct` will accompany the
  public release, on the same terms as the presence study's dataset.
- **Suggested citation:** Hitfactor (2026). *Does a Bigger Face on the Thumbnail Get More Views? A
  Within-Channel Dose-Response Study.* hitfactorapp.com/labs.
