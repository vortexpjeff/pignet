---
license: cc-by-nc-sa-4.0
pipeline_tag: audio-classification
tags:
  - audio-classification
  - bioacoustics
  - perch
  - pigs
  - sanctuary
  - homestead
  - companion-animals
  - edge-ai
  - research
  - non-commercial
---

# PigNet V4 Research (0.4.0) — Perch 2

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25640307.svg)](https://doi.org/10.5281/zenodo.25640307)

The Vortex Project builds non-invasive, edge-first bioacoustic monitoring tools for animal sanctuaries, shelters, homesteads, and companion-pet environments — not industrial or factory-farm setups. All models run locally on Raspberry Pi 4 hardware as human-in-the-loop review aids over frozen Google Perch 2.0 embeddings.

A provenance-locked binary `pig_vocalization_present` specialist head over frozen 1,536-dimensional Google Perch 2 embeddings. This is the **active review-routing field probe** since 2026-12-25, replacing PigNet V3 at the listener. It is not a calibrated probability model.

> **Status: active noncommercial review-routing field probe; not calibrated, not field-accuracy validated, and not an ecological occurrence claim.** Threshold crossings select audio for human review only. They are not evidence of pig presence, absence, abundance, welfare, health, emotion, behavior, or identity. The prior `pignet-research-0.3.0-perch2` release remains an immutable historical artifact.

This repository publishes the exact active safe JSON/NPZ field bundle, sanitized training and evaluation summaries, a dataset-level citation ledger, and checksum inventories. It contains no source audio, exact private training manifest rows, coordinates, private observation locations, uploader identities, credentials, private paths, or pickled model objects. The exact local training manifest and source joblib remain in private custody.

## Release identity

```text
Public release:          pignet-research-0.4.0-perch2
Internal model name:     PigNet V4
Runtime slug:            pignet-v4-field-probe
Bundle ID:               4cd1baba7425354e5e65d43a9707fa556354aa93eaa5ac59b75b6b701c15d517
Source joblib SHA-256:   aad14b4751ad34d6955429b893c50ec09de05d1845e960f9c3bdce2ae269f63b
Logical dataset hash:    7e4f2ca316490c270357ba852e8fc8de293a530787089b4af0eec13543a556f1
Manifest JSONL SHA-256:  5ddbc4e5b761322711c67f030a4aca3033edeb26edb4ccbdd4beaf59fd9fb37b
Prior release:           pignet-research-0.3.0-perch2 (historical)
```

This is the exact bundle active in the private review-routing listener. No closed datasets were used.

## Inference contract

| Field | Value |
|---|---|
| Input audio to Perch | 5 seconds, 32 kHz, mono, float32 |
| Input to PigNet V4 | one 1,536-dimensional Perch 2 embedding |
| Output | uncalibrated ranking score for `pig_vocalization_present` |
| Active field review threshold | `0.80` |
| Serialization | checked JSON metadata plus NPZ numeric arrays (`allow_pickle=False`) |
| Perch model-tree SHA-256 | `3fb2d54b3e34534f1130052b25737e54bbb5ebfd340ec040d4510772b64c81ff` |

The Perch weights are not included. The threshold is provisional and not calibrated; it was selected from local and open held-out benchmark evidence, not a full prospective field block.

## Training sources

This release fits **16,570 training windows**: **5,943 positive** and **10,627 negative**. It adds **3,208 new reviewed local rows** (774 positive, 227 dog hard negative, 2,207 other local negative) to the V3 base, retaining all open-data positives and negatives.

| Source lane | Rows fitted | Positive | Negative | Rights lane |
|---|---:|---:|---:|---|
| SoundWel | 4,375 | 4,375 | 0 | `external_bootstrap_only` |
| ESC-50 | 1,434 | 25 | 1,409 | `research_noncommercial` |
| FSD50K pig clips (CC0/CC BY only) | 19 | 19 | 0 | `core_releasable` |
| Zenodo 14636641 pig/wild-boar and other-ungulate | 874 | 675 | 199 | `public_cc_by_auxiliary` |
| SmartEars poultry | 2,028 | 0 | 2,028 | `core_releasable` |
| Ross-308 broiler | 150 | 0 | 150 | `core_releasable` |
| Poultry Vocalization Signal Dataset | 79 | 0 | 79 | `core_releasable` |
| Laying-hen control | 96 | 0 | 96 | `core_releasable` |
| InsectSet459 | 1,441 | 0 | 1,441 | `core_releasable` |
| Oxfordshire PAM | 1,656 | 0 | 1,656 | `core_releasable` |
| iNaturalist domestic chicken | 29 | 0 | 29 | `core_releasable` |
| iNaturalist domestic cat | 18 | 0 | 18 | `core_releasable` |
| Private local V3 development rows | 163 | 75 | 88 | `private_local_training` |
| Private local new reviewed positives | 774 | 774 | 0 | `private_local_training` |
| Private local dog hard negatives | 227 | 0 | 227 | `private_local_training` |
| Private local new reviewed negatives | 2,207 | 0 | 2,207 | `private_local_training` |
| Private local reviewed-negative diagnostic pool | 1,000 | 0 | 1,000 | `private_local_diagnostic` |
| **Total** | **16,570** | **5,943** | **10,627** | |

Source-family and provenance-group balancing keeps any one source from dominating. Local data are retained in a private provenance lane and are not redistributed. Local new positives are tag-backfilled human review clips; old untagged decisions remain `not_assessed`.

## Research evidence

### Local date-grouped out-of-fold benchmark (3,208 unseen clips; 5 date folds)

Metrics below are out-of-fold predictions over unseen local clips (774 positive, 2,434 negative), including 1,301 clips with frog present, 969 with insect present, 596 with chicken present, 227 with dog present, 77 pig+chicken positives, and 28 pig+dog positives; categories overlap.

| Metric | V3 @0.60 | V4 @0.75 | V4 @0.80 |
|---|---:|---:|---:|
| Average precision / ROC-AUC | 0.912 / 0.974 | — | **0.980 / 0.993** |
| Precision | 0.785 | 0.954 | **0.961** |
| Recall | 0.952 | 0.935 | 0.915 |
| Frog-positive FPR | 0.1% | 0.0% | 0.0% |
| Insect-positive FPR | 0.0% | 0.1% | 0.0% |
| Chicken-positive FPR | 1.8% | 1.2% | 0.8% |
| Dog-positive FPR | 76.7% | 5.3% | 4.4% |
| Pig+chicken mixed recall | 0.727 | 0.766 | 0.727 |
| Pig+dog mixed recall | 1.000 | 0.571 | 0.464 |

### Open held-out test (2,457 rows)

| Metric | V3 @0.60 | V4 @0.80 |
|---|---:|---:|
| Open public AP / ROC-AUC | 0.939 / 0.935 | **0.974 / 0.956** |
| Open-pig precision / recall | 0.954 / 0.520 | **0.984 / 0.643** |
| Open chicken / insect / frog / dog positive FPR | 0.3% / 0% / 0% / 9.1% | 0.2% / 0% / 0% / 0% |
| Open other-negative FPR | 12.4% | 6.2% |

Open validation (2,436 rows) showed AP **0.954**, precision 0.967 / recall 0.521 at 0.80, and other-negative FPR 9.9%. Open test includes ESC-50, SmartEars, Ross-308, iNaturalist chicken/cat/dog, InsectSet459, SoundWel, Zenodo, Oxfordshire locked, and regional iNaturalist anura lanes.

## What this model is

- A binary review-routing head for whether an exact five-second window contains an audible pig vocalization.
- A frozen Perch 2 specialist trained with broad open data, new local positives, local dog hard negatives, and local/open negatives.
- The current active PigNet field probe (bundle `4cd1baba7425354e5e65d43a9707fa556354aa93eaa5ac59b75b6b701c15d517`).

## What it is not

- Not a calibrated probability or prevalence-adjusted detector.
- Not evidence of pig presence, absence, abundance, welfare, health, emotion, valence, behavior, identity, age, sex, or breed.
- Not validated across seasons, recorders, sites, or sanctuary deployments.
- Not trained to predict source-study context or welfare labels; those are provenance only.
- Not a public release of any local audio or local training manifest.

## Known limits and caveats

- **Local labels are candidate-enriched:** the new local rows were largely review-queue candidates; local OOF is date-grouped but not a random field sample. A random/sub-threshold audit remains needed.
- **No fresh prospective field block was completed before promotion:** the 0.80 threshold is provisional and must be monitored on fresh reviews and site data.
- **Mixed pig+dog recall is lower than V3:** 0.464 at 0.80 vs V3 1.00 at 0.60 on 28 spans; mixed pig+chicken improves to 0.727 at 0.80 and 0.818 at 0.65.
- **Open other-negative FPR** is 6.2% test / 9.9% validation at 0.80, higher than V3 at high thresholds; threshold/operating point must be site-calibrated.
- Local dog-positive FPR is 4.4% at 0.80 (from 76.7% for V3 at 0.60), but local dog negatives were also candidate-enriched; evaluate fresh dog encounters.
- **No new public continuous-activation telemetry is included for V4 yet.** Field activation load is not a false-positive rate.
- Perch 2 weights are an external dependency and are not redistributed.

## Load the checked bundle

```python
import numpy as np

w = np.load("bundle/weights.npz", allow_pickle=False)
z = (embedding.astype(np.float64) - w["scaler_mean"]) / w["scaler_scale"]
logit = float(w["coef"][0] @ z + w["intercept"][0])
score = 1.0 / (1.0 + np.exp(-np.clip(logit, -60, 60)))
```

The input must be one finite 1,536-dimensional Perch 2 embedding. Do not feed raw audio or BirdNET logits directly into this head.

## Verify the package

```bash
sha256sum --check SHA256SUMS
cd bundle && sha256sum --check SHA256SUMS
```

Load `bundle/weights.npz` only with `allow_pickle=False`.

## Rights and provenance

This release is distributed under **CC BY-NC-SA 4.0** for noncommercial research because ESC-50-derived material contributed to fitting. It is subject to all upstream terms.

| Component | License / boundary |
|---|---|
| This model release | CC BY-NC-SA 4.0 |
| ESC-50-derived material | CC BY-NC 3.0; research/noncommercial lane |
| FSD50K | dataset curation CC BY 4.0; item-level licenses vary; only CC0/CC BY items used |
| iNaturalist media | per-observation CC0 or CC BY only |
| Private local archive | private local research material; no audio or exact manifests redistributed |
| Perch 2 weights | not included; see upstream terms |

No source audio is redistributed. No coordinates, private paths, uploader identities, or private observation locations are included.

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

**Concept DOI:** [10.5281/zenodo.25640307](https://doi.org/10.5281/zenodo.25640307)  
**Version DOI:** [10.5281/zenodo.25640308](https://doi.org/10.5281/zenodo.25640308)  
**Zenodo record:** <https://zenodo.org/record/25640308>

The Vortex Project (2026). *PigNet V4 Research (0.4.0) — Perch 2: active pig-vocalization review field probe* [Model]. Hugging Face. https://huggingface.co/TheVortexProject/pignet-research-0.4.0-perch2

## Source

- Model release, bundle, and citation registry: https://github.com/vortexpjeff/pignet
- Public model mirror: https://huggingface.co/TheVortexProject/pignet-research-0.4.0-perch2
- Historical V3 release: https://huggingface.co/TheVortexProject/pignet-research-0.3.0-perch2
- Training code repository: https://github.com/vortexpjeff/insectnet

The raw field archive, review ledger, sensor configuration, and exact local manifests are intentionally not published.
