# De-identified dataset: Thumbnail Face Size vs. Views

This is a **methods-reproduction** dataset, not a measurement-verification one. It lets a
replicator re-run our statistics (the within-channel dose slope, the channel clustering, the
bootstrap) and catch a coding or specification error. It does **not** let anyone re-verify our
face measurements or view counts, because the real YouTube identifiers and thumbnails are not
in it. The dataset proves the *method*; the *measurement* is defended by the detector-validation
step described in the methodology, not by this file.

A self-contained reproduction of the published headline is in
[`replicate.qmd`](./replicate.qmd): it consumes only this CSV and three standard Python
libraries.

## File

`thumbnail_face_size_vpd_deidentified.csv`: one row per **faced** video (largest detected face
at least 2% of the thumbnail). Non-faced videos are not in this file; this study is about size
among videos that already have a face.

| Column | Meaning |
|---|---|
| `channel_hash` | One-way keyed hash of the channel id (see "De-identification"). Rows sharing a channel share this value, so the channel-clustering structure is preserved. The same value also appears in the face-presence study's dataset, so the two can be joined at the channel level. |
| `video_hash` | One-way keyed hash of the video id. |
| `largest_face_area_pct` | The largest detected face's bounding-box area, as a percent of the thumbnail. This is the study's predictor (the dose). |
| `n_faces` | Number of faces clearing the 2% size threshold (lets you reproduce the single-face restriction). |
| `views` | Total views at the single capture time. |
| `age_days` | Days between publish and the view capture. |
| `views_per_day` | `views / age_days` (provided for completeness; the headline uses age-controlled log(views), the same model, see methodology). |
| `duration_seconds` | Video duration (lets you reproduce the length covariate and the short/long split). |
| `publish_month` | Publish year-month (`YYYY-MM`). |
| `view_capture_date` | The date the view count was captured (almost the entire cohort falls in a single two-day window in June 2026). |
| `holdout` | 1 if the row is in the held-out 20% of channels (the headline is computed on these), 0 if exploration. |

## De-identification

`channel_hash` and `video_hash` are `HMAC-SHA256(secret_salt, id)`, truncated, with a secret
salt we generated and **do not publish**. (A plain hash of a YouTube id would be reversible,
since the ids are short and enumerable, so we key the hash with an unpublished salt: it is
stable, so which-rows-share-a-channel survives for replicators, but it is not reversible back to
a real id.) The salt is shared with the face-presence study, so a channel carries the same hash
in both datasets.

No raw YouTube data (real ids, titles, descriptions, thumbnails) is in this file. That is the
point of the de-identification: YouTube's API Developer Policies do not allow republishing API
data keyed to real resource ids. With the ids hashed and the raw fields gone, each row is a
point in a distribution rather than "the view count *for video X*": the same category as the
published aggregate tables.

## Suggested citation

> Hitfactor (2026). *Does a Bigger Face on the Thumbnail Get More Views? A Within-Channel
> Dose-Response Study.* hitfactorapp.com/labs.
