---
license: cc-by-nc-sa-4.0
pipeline_tag: audio-classification
tags:
  - audio-classification
  - bioacoustics
  - perch
  - pigs
  - livestock
  - edge-ai
  - research
  - non-commercial
---

# PigNet V3 Research (0.3.0) — Perch 2

A provenance-locked binary `pig_vocalization_present` specialist head over frozen 1,536-dimensional Google Perch 2 embeddings. This is the public research release of the model internally designated **PigNet V3**.

> **Status: public noncommercial research candidate; not deployed, not field-validated, and not a calibrated probability model.** A threshold crossing selects audio for human review. It is not an occurrence, abundance, welfare, health, emotion, behavior, or identity claim.

This repository publishes a safe JSON/NPZ research bundle, sanitized training and challenge summaries, and a dataset-level citation ledger. It contains no source audio, exact private training manifest, coordinates, private observation locations, uploader identities, credentials, private paths, or arbitrary Python serialization. The exact training manifest and source joblib remain in private scientific custody.

## Release identity

```text
Public release:          pignet-research-0.3.0-perch2
Internal model name:     PigNet V3
Runtime slug:            pignet-v3-research-candidate
Bundle ID:               91321ea5533456443d180296506ad0428f07a36958deaa442d1299a88288fdcf
Source artifact SHA-256: b3a146dfac2b96ee3fc50e3986f9b0de11bfb347ee1a8442877507a3028910ea
Logical dataset hash:    f9c33da58900ca42be53e03ec4c4becfda2bf75848485a688bd1abd5786bd2b5
Manifest JSONL SHA-256:  afa8a478a816f778715623e63e971fcb3b8a94ad21d27b84f0334312e8d2f8a2
```

The logical dataset hash covers exact training-window IDs, source families, provenance groups, labels, partitions, and sample weights. The separate JSONL byte hash is published in `release/training-summary.json`. The source joblib is not public.

## Inference contract

| Field | Value |
|---|---|
| Input audio to Perch | 5 seconds, 32 kHz, mono |
| Input to PigNet | one 1,536-dimensional Perch 2 embedding |
| Output | uncalibrated ranking score for `pig_vocalization_present` |
| Research threshold | `0.37692097058561097` |
| Deployed field threshold | **none — research candidate only** |
| Serialization | checked JSON metadata plus NPZ numeric arrays (`allow_pickle=False`) |
| Perch model-tree SHA-256 | `3fb2d54b3e34534f1130052b25737e54bbb5ebfd340ec040d4510772b64c81ff` |

The Perch weights are not included. This head cannot score raw waveforms by itself. The research threshold was selected by maximum binary F1 on the public validation partition; it is not a calibrated probability or a field operating point. No threshold was selected on the local locked test.

## Training sources

Ross-308 source attribution: Aleix Ibars Minguella and Enric Bonay Giner, as listed in the CORA record; DOI `10.34810/DATA3437`.

This release fits **13,362 training windows**: 5,169 positive and 8,193 negative. Source-family and provenance-group balancing keeps any one public family from dominating. Local data are retained in a separate private provenance lane.

| Source lane | Rows fitted | Positive | Negative | Groups | Rights lane | Citation |
|---|---:|---:|---:|---:|---|---|
| SoundWel | 4,375 | 4,375 | 0 | 3 | `external_bootstrap_only` | [1] |
| ESC-50 (official train partition; 25 pig, 1,409 non-pig) | 1,434 | 25 | 1,409 | 1,092 | `research_noncommercial` | [2] |
| FSD50K pig clips | 19 | 19 | 0 | 2 | `core_releasable` | [3] |
| Zenodo 14636641 (pig/wild-boar positives + other-ungulate negatives) | 874 | 675 | 199 | 161 | `public_cc_by_auxiliary` | [4] |
| SmartEars poultry audio | 2,028 | 0 | 2,028 | 52 | `core_releasable` | [5] |
| Ross-308 broiler audio | 150 | 0 | 150 | 8 | `core_releasable` | [6] |
| Poultry Vocalization Signal Dataset (including 25 unreviewed Noise candidates) | 79 | 0 | 79 | 30 | `core_releasable` | [7] |
| Laying-hen control audio | 96 | 0 | 96 | 4 | `core_releasable` | [8] |
| InsectSet459 | 1,441 | 0 | 1,441 | 235 | `core_releasable` | [9] |
| Oxfordshire PAM | 1,656 | 0 | 1,656 | 76 | `core_releasable` | [10] |
| iNaturalist domestic chicken | 29 | 0 | 29 | 20 | `core_releasable` | [11] |
| iNaturalist domestic cat | 18 | 0 | 18 | 18 | `core_releasable` | [11] |
| Private local development windows | 163 | 75 | 88 | 108 | `private_local_training` | [12] |
| Private local reviewed negatives | 1,000 | 0 | 1,000 | 1,000 | `private_local_diagnostic` | [12] |

The public source datasets have larger validation/test partitions that were held out from fitting and used for evaluation. SoundWel uses recording-team-disjoint partitions; ESC-50 uses its official folds and source-file groups; Zenodo uses animal-group separation. The 1,000 reviewed local negatives were selected from 2,770 human-confirmed pig-absent archive clips (one window per source media, stratified across 76 dates; no local development or locked-test overlap). The remaining reviewed absences were not used in this release.

Public negative labels are source-declared controls (dataset categories, source taxa, or explicit no-target statements), not local field pig-absence reviews. In particular, the poultry-health source contains 25 `Noise` windows recorded as candidate negatives without PigNet-specific absence review; they are 0.19% of the training rows and should not be described as reviewed pig absences.

## Research evidence

### Public held-out partitions

| Partition | Windows | Pos / Neg | AP | ROC-AUC | P / R / specificity at 0.3769 |
|---|---:|---:|---:|---:|---|
| Public validation | 2,436 | 1,170 / 1,266 | 0.8981 | 0.9284 | 0.8017 / 0.9538 / 0.7820 |
| Public test | 2,457 | 1,357 / 1,100 | 0.9391 | 0.9351 | 0.7972 / 0.9617 / 0.6982 |

The public test figures include held-out recording teams and official folds from the source datasets. They are **not** independent field estimates; for example, SoundWel test is a held-out recording team from the same call corpus, and several negative sets are source-composition controls.

### Local leave-one-date-out

The local development set is 163 human-reviewed windows: 75 positive and 88 negative across 20 dates. For every held-out date, that date’s local windows — including any reviewed local negatives from the same date — were removed from fitting. The old v3 local locked test was not used in this release or in threshold selection.

| Metric | Result |
|---|---:|
| Local windows / dates | 163 / 20 |
| Average precision | 0.8768 |
| ROC-AUC | 0.8630 |
| Precision at 0.3769 | 0.6813 |
| Recall at 0.3769 | 0.8267 |
| Specificity at 0.3769 | 0.6705 |
| Confusion (TP / FN / FP / TN) | 62 / 13 / 29 / 59 |

A date-clustered bootstrap of the local AP gain from adding reviewed local negatives (0 → 1,000 additions) was positive in 99.7% of 2,000 resamples; the 95% interval was approximately +0.003 to +0.032. This is a small, single-site development set and not a field accuracy estimate.

### External challenge lanes

| Lane | Samples | Result at 0.3769 | Interpretation |
|---|---:|---|---|
| Zenodo held-out animal groups | 140 | positive recall 0.9786 | positive-only block; cannot estimate specificity |
| iNaturalist domestic dog negatives | 26 | false-positive rate 0.1923 | small external negative challenge |
| Oxfordshire locked-test sites | 591 | false-positive rate 0.0034 | strong field-negative result in this lane; not a general field rate |
| iNaturalist *Sus scrofa* weak probe | 56 | 0.7321 above threshold | taxon observations, not audited vocalization truth; not recall |

No deployed field threshold is claimed. A research score selected on one validation distribution is not interchangeable with the much stricter field thresholds of the deployed InsectNet, ChickenNet, or FrogNet heads.

## What this model is

- A binary research head for whether an exact five-second window contains an audible pig vocalization.
- A candidate-ranking tool for human review, using the same frozen Perch 2 embedding contract as the other specialist heads.
- A broad public-plus-local research base trained with explicit source families, provenance groups, and per-source negative controls.

## What it is not

- Not a calibrated probability or a prevalence-adjusted detector.
- Not evidence of pig presence, absence, abundance, welfare, health, emotion, valence, behavior, identity, age, sex, or breed.
- Not a species classifier and not an industrial/factory-farm classifier.
- Not deployed in the field listener, and not validated across seasons, recorders, or sites.
- Not trained to predict the source studies’ context, valence, or welfare labels; those fields are provenance only.

## Known limits

- The local evidence is one site, one stationary microphone, 20 development dates, and only 75 positive local windows. Local generalization is measured with leave-one-date-out, not external sites.
- The research threshold produces moderate local specificity (0.6705) and public-negative false positives at the balanced operating point. A precision-first review threshold remains to be predeclared and validated on a fresh local date block.
- Public test metrics are partly same-corpus held-outs; they do not establish new-site performance.
- Other ungulates, dogs, chickens, insects, and farm backgrounds remain the principal confound families.
- Public negative labels are not all human-reviewed for pig absence. The model card does not promote source labels to ecological truth.
- The trainer used a dirty working tree; exact model bytes, arrays, data membership, and manifests survive, but the named commit alone does not reconstruct the historical trainer source state.
- Perch 2 weights are an external dependency and are not redistributed.

## Load the checked bundle

```python
import numpy as np

w = np.load("bundle/weights.npz", allow_pickle=False)
z = (embedding.astype(np.float64) - w["scaler_mean"]) / w["scaler_scale"]
logit = float(w["coef"][0] @ z + w["intercept"][0])
score = 1.0 / (1.0 + np.exp(-logit))
```

The input must be one finite 1,536-dimensional Perch 2 embedding. Do not feed BirdNET logits or raw audio directly into this head.

## Verify the package

```bash
sha256sum --check SHA256SUMS
cd bundle && sha256sum --check SHA256SUMS
```

Load `bundle/weights.npz` only with `allow_pickle=False`.

## Rights and provenance

This release is distributed under **CC BY-NC-SA 4.0** for noncommercial research, because ESC-50-derived material contributed to fitting. It is subject to all upstream terms.

| Component | License / boundary |
|---|---|
| This model release | CC BY-NC-SA 4.0 |
| ESC-50-derived material | CC BY-NC 3.0; research/noncommercial lane |
| SoundWel | CC BY 4.0 |
| FSD50K | dataset curation CC BY 4.0; item-level Freesound licenses vary; only CC0/CC BY items used |
| Zenodo 14636641 | CC BY 4.0 |
| SmartEars | CC BY 4.0 |
| Ross-308 | CC BY 4.0; attribution to Aleix Ibars Minguella and Enric Bonay Giner |
| Poultry Vocalization Signal Dataset | CC BY 4.0 |
| Laying-hen dataset | CC BY 4.0 |
| InsectSet459 | CC BY 4.0; source items CC0–CC BY |
| Oxfordshire PAM | CC BY 4.0 |
| iNaturalist media | per-observation CC0 or CC BY only |
| Private local archive | private local research material; no audio or exact manifests redistributed |
| Perch 2 weights | not included; see upstream terms |

No source audio is redistributed. No coordinates, private paths, uploader identities, or private observation locations are included. This release grants no rights to upstream recordings or Perch weights.

## Dataset citations

1. Briefer, E. F., Sypherd, C. C. R., Leliveld, L. M. C., Padilla de la Torre, M., Read, E. R., Guérin, C., Deiss, V., Monestier, C., Rasmussen, J. H., Špinka, M., Düpjan, S., Boissy, A., Janczak, A. M., Hillmann, E., & Tallet, C. (2022). *The Soundwel Database: a labeled pig vocalization repository* (Version 1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.8252482. Associated article: Briefer et al. (2022), *Scientific Reports*. https://doi.org/10.1038/s41598-022-07174-8
2. Piczak, K. J. (2015). *ESC: Dataset for Environmental Sound Classification*. In Proceedings of the 23rd ACM International Conference on Multimedia (pp. 1015–1018). ACM. https://doi.org/10.1145/2733373.2806390. CC BY-NC 3.0.
3. Fonseca, E., Favory, X., Pons, J., Font, F., & Serra, X. (2022). FSD50K: An Open Dataset of Human-Labeled Sound Events. *IEEE/ACM Transactions on Audio, Speech, and Language Processing, 30*, 829–852. https://doi.org/10.1109/TASLP.2021.3133208. Dataset: https://doi.org/10.5281/zenodo.4060432.
4. Lefèvre, R. A., Sypherd, C. C.-R., & Mandel-Briefer, É. F. (2025). *Machine Learning Algorithms Can Predict Emotional Valence Across Ungulate Vocalizations* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.14636641. CC BY 4.0.
5. Huang, J. (2025). *SmartEars: A Practical Framework for Poultry Respiratory Monitoring via Spectrogram-Based Audio Classification and AI-Assisted Labeling* (Version 2) [Data set]. Mendeley Data. https://doi.org/10.17632/dy6gtvt4mk.2. CC BY 4.0.
6. Ibars Minguella, A., & Bonay Giner, E. (2026). *Vocalization Audio Dataset of Ross-308 Broiler Chickens* [Data set]. CORA. https://doi.org/10.34810/DATA3437. CC BY 4.0. Source attribution: Aleix Ibars Minguella and Enric Bonay Giner, as listed in the CORA record.
7. Aworinde, H., Adebayo, S., Akinwunmi, A., Alabi, O., Ayandiji, A., Oke, O., Oyebamiji, A., Adeyemo, A., Sakpere, A., & Echetama, K. (2023). *Poultry Vocalization Signal Dataset for Early Disease Detection* (Version 1) [Data set]. Mendeley Data. https://doi.org/10.17632/zp4nf2dxbh.1. CC BY 4.0.
8. Neethirajan, S. (2023). *Vocalization Patterns in Laying Hens - An Analysis of Stress-Induced Audio Responses* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.10433023. CC BY 4.0.
9. Faiß, M., & Stowell, D. (2026). *InsectSet459: A large dataset for automatic acoustic identification of insects (Orthoptera and Cicadidae)* (Version 1.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18554693. CC BY 4.0; source items CC0–CC BY.
10. Isupova, O., Browning, E., Kuzin, D., Mills, T., & Reece, S. (2026). *Orthoptera Passive Acoustic Monitoring Dataset: Unlabelled and Active-Learning-Labelled UK Field Recordings* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.20625750. CC BY 4.0.
11. iNaturalist contributors (2026). Observation sound media accessed through the iNaturalist API, snapshots 2026-07-15 (domestic chicken, domestic cat, domestic dog) and 2026-08-03 (*Sus scrofa*). Per-observation licenses CC0 or CC BY only. https://www.inaturalist.org.
12. The Vortex Project (2026). Private local acoustic research collection; location withheld. Human-reviewed curation decisions; audio and exact local manifests not redistributed.
13. van Merriënboer, B., Dumoulin, V., Hamer, J., Harrell, L., Burns, A., & Denton, T. (2025). *Perch 2.0: The Bittern Lesson for Bioacoustics*. arXiv:2508.04665. https://arxiv.org/abs/2508.04665.

Machine-readable roles, rights lanes, DOIs, and row counts are in `release/dataset-citations.json`.

## Suggested citation

The Vortex Project (2026). *PigNet V3 Research (0.3.0) — Perch 2: a broad-domain pig-vocalization research head* [Model]. Hugging Face. https://huggingface.co/TheVortexProject/pignet-research-0.3.0-perch2

## Source

- Model release, bundle, and citation registry: https://github.com/vortexpjeff/pignet
- Training scripts and private research notes: https://github.com/vortexpjeff/insectnet
- Public model mirror: https://huggingface.co/TheVortexProject/pignet-research-0.3.0-perch2

The raw field archive, review ledger, sensor configuration, and exact local manifests are intentionally not published.

## Continuous field activation telemetry (aggregate)

Snapshot generated `2026-12-16T04:48:44.870214+00:00`; machine-readable excerpt: `release/continuous-activation-report.json`; cross-model report: https://huggingface.co/datasets/TheVortexProject/bioacoustics-public-benchmark
- **private_field_probe_0_3_1_perch2** — field ledger: 8.45 h observed, 8.047 threshold-crossing windows/h (threshold 0.6), 5.207 merged events/h; 1-in-240 random controls: 6 controls/0.025 h, 0 crossing windows (0.0 /h); decision-form absent candidates: 0.0 h, None crossing items/h (archive decision-form items with this head marked absent (certainty confirmed) and this head's evidence attached; non-target/pre-filled absences may not be independently adjudicated; reviewed-candidate convenience sample, NOT random continuous FPR).
- **published_research_bundle** — field ledger: 0.108 h observed, 46.154 threshold-crossing windows/h (threshold 0.37692097058561097), 46.154 merged events/h; 1-in-240 random controls: 1 controls/0.0042 h, 0 crossing windows (0.0 /h); decision-form absent candidates: 0.0014 h, 720.0 crossing items/h (archive decision-form items with this head marked absent (certainty confirmed) and this head's evidence attached; non-target/pre-filled absences may not be independently adjudicated; reviewed-candidate convenience sample, NOT random continuous FPR).

Field-ledger activation load is unlabelled operational workload, not a false-positive rate. Random controls are an unbiased 1-in-240 activation sample, not confirmed false positives. Decision-form absent candidates are a candidate-enriched convenience sample; non-target/pre-filled absences may not be independently adjudicated, and this is not continuous-soundscape FPR. Scores are uncalibrated ranking evidence, not probabilities or occurrence claims.
