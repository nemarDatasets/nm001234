# A multimodal biomechanical and eye-tracking dataset of suprapostural coordination in healthy young adults

Source repository: https://springernature.figshare.com/articles/dataset/A_multimodal_biomechanical_and_eye-tracking_dataset_of_suprapostural_coordination_in_healthy_young_adults/28166939 (DOI: 10.6084/m9.figshare.28166939.v1). Licence: CC-BY-4.0.
Associated publication: Mangalam et al. (2025), Scientific Data, DOI: 10.1038/s41597-025-05642-0 (PMC12307899).

This BIDS Motion dataset contains 100 Hz 3D retroreflective marker trajectory recordings (12-camera Motion Analysis Kestral 4200 system; 40 tracked markers/reference points) from 48 healthy young adults (384 trials, 31.9946 hours total) performing suprapostural standing and laser-pointer Trail Making Test Part A tasks on a solid surface or mediolateral wobble board.

## Scope
All 48 participants and all 384 task trials (8 trials per participant: 2 runs each of NBNT, NBWT, WBNT, WBWT) from `markerPosition.zip` are converted to BIDS Motion (`motion/*_motion.tsv`, `*_channels.tsv`, `*_motion.json`), alongside demographics and TMT scores in `participants.tsv`. Calibration-only `*_Static.txt` files (47 files), derived `jointAngle.zip`/`CoM.zip`/`CoP.zip`/`groundReactionForce.zip`/`eyeGaze.zip`/`pupil.zip`, and `TMT.zip` participant videos are omitted and remain available at the source Figshare repository.

## Label Key
- `task-nbnt`: No wobble board, no Trail Making Test.
- `task-nbwt`: No wobble board, with Trail Making Test Part A.
- `task-wbnt`: Mediolateral wobble board, no Trail Making Test.
- `task-wbwt`: Mediolateral wobble board, with Trail Making Test Part A.
- `tracksys-MotionAnalysis`: 12-camera Motion Analysis Kestral 4200 optical motion capture system (100 Hz).

## Ethics
Forty-eight healthy young adults aged 19 to 35 years participated after providing verbal and written consent approved by the Institutional Review Board (IRB) at the University of Nebraska Medical College, Omaha, NE (Study No. 0055-23-EP).

## Conversion Notes
- Converted `markerPosition/*.txt` comma-separated tables to headerless tab-separated BIDS `*_motion.tsv` (`LATENCY` in seconds, 3D `POS` channels in meters, and `MISC` marker-visibility indicator `*_e` channels) with companion `*_channels.tsv` and `*_motion.json` sidecars.

## Included Modalities

This BIDS conversion includes only the **BIDS motion recordings** (`*_motion.tsv`). Eye tracking, force measurements, and other non-motion modalities from the broader upstream release were omitted.
