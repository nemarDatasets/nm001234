[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001234-blue)](https://doi.org/10.82901/nemar.nm001234)

# A multimodal biomechanical and eye-tracking dataset of suprapostural coordination in healthy young adults

Source repository: https://springernature.figshare.com/articles/dataset/A_multimodal_biomechanical_and_eye-tracking_dataset_of_suprapostural_coordination_in_healthy_young_adults/28166939 (DOI: 10.6084/m9.figshare.28166939.v1, version 1). Licence: CC-BY-4.0 (official text in `LICENSE`).
Associated publication: Mangalam et al. (2025), Scientific Data, DOI: 10.1038/s41597-025-05642-0 (PMC12307899).

This BIDS Motion dataset contains 100 Hz 3D retroreflective marker trajectory recordings (12-camera Motion Analysis Kestral 4200 system; **161 channels per recording**: `1` `LATENCY` time channel, `120` 3D `POS` channels across 40 tracked markers/reference points, and `40` `MISC` marker-visibility indicator `*_e` channels) from **48 participants** (`0` session subdirectories, **384 continuous recordings**, **31.9946 hours** total) performing suprapostural standing and laser-pointer Trail Making Test Part A tasks on a solid surface or mediolateral wobble board.

## Scope
All 48 participants (`sub-p01` to `sub-p48`) and all 384 task trials (8 trials per participant: 2 runs each of NBNT, NBWT, WBNT, WBWT) from the upstream Figshare archive (`markerPosition.zip`, not included in this repository) are converted to BIDS Motion (`motion/*_motion.tsv`, `*_channels.tsv`, `*_motion.json`), alongside demographics and TMT scores in `participants.tsv`. Calibration-only `*_Static.txt` files (47 files), derived `jointAngle.zip`/`CoM.zip`/`CoP.zip`/`groundReactionForce.zip`/`eyeGaze.zip`/`pupil.zip`, and `TMT.zip` participant videos are omitted and remain available at the source Figshare repository.

## Label Key
- `task-nbnt`: No wobble board, no Trail Making Test.
- `task-nbwt`: No wobble board, with Trail Making Test Part A.
- `task-wbnt`: Mediolateral wobble board, no Trail Making Test.
- `task-wbwt`: Mediolateral wobble board, with Trail Making Test Part A.
- `tracksys-MotionAnalysis`: 12-camera Motion Analysis Kestral 4200 optical motion capture system (100 Hz, 161 channels per recording).

## Ethics
Forty-eight healthy young adults aged 19 to 35 years participated after providing verbal and written consent approved by the Institutional Review Board (IRB) at the University of Nebraska Medical College, Omaha, NE (Study No. 0055-23-EP).

## Conversion Notes
- Converted upstream Figshare `markerPosition/*.txt` comma-separated tables (upstream archive paths, not present in this deposit) to headerless tab-separated BIDS `*_motion.tsv` (`1` `LATENCY` channel in seconds, `120` 3D `POS` channels in meters across 40 markers, and `40` `MISC` marker-visibility indicator `*_e` channels; 161 channels total per recording) with companion `*_channels.tsv` and `*_motion.json` sidecars. No `*_events.tsv` files are included; task condition and run are encoded in the BIDS filenames (`task-*`, `run-*`).

## Included Modalities

This BIDS conversion includes only the **BIDS motion recordings** (`*_motion.tsv`). Eye tracking, force measurements, and other non-motion modalities from the broader upstream release were omitted.

## Directory layout

```
README.md
CHANGES
LICENSE
dataset_description.json
participants.tsv
participants.json
sub-p01/ ... sub-p48/
  sub-pXX_scans.tsv
  motion/
    sub-pXX_task-<nbnt|nbwt|wbnt|wbwt>_tracksys-MotionAnalysis_run-<01|02>_motion.tsv
    sub-pXX_task-<nbnt|nbwt|wbnt|wbwt>_tracksys-MotionAnalysis_run-<01|02>_motion.json
    sub-pXX_task-<nbnt|nbwt|wbnt|wbwt>_tracksys-MotionAnalysis_run-<01|02>_channels.tsv
```

Each of the 48 participant directories contains one `sub-pXX_scans.tsv` file at its root (`acq_time = n/a`) and 8 motion recordings (384 total) in `motion/`. No event tables (`*_events.tsv`), derivatives, sourcedata, or conversion code directories are included in this deposit.
