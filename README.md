# AEP Classifier — Stimulus Optimisation for Cochlear Damage Prediction

Code accompanying the MSc thesis *"Optimisation of auditory evoked potential stimulus sets for
decoding cochlear damage profiles"* (Joakim Edsen Pihl, DTU Health Technology, 2026).

This repository contains the full development history of the project (676 commits, February–July
2026) and is **not curated as a clean, minimal reproduction package**. It is uploaded as-is for
transparency and traceability. The sections below point to the parts of the repository that are
actually relevant to the results reported in the thesis; everything else (in particular the bulk
of `configs/experiments/` and `jobscripts/`) reflects the iterative experimentation process
described in the thesis's Methods chapter, not a curated final pipeline.

## Where the actual code lives

- **`src/`** — the pipeline as it was run on the DTU HPC cluster. This is the code that produced
  every reported result. `data.py`, `utils.py`, `train.py`, `eval.py`, and `models/cnn1d.py` are
  built on top of the original modelling framework by Miguel Temboury Gutierrez (postdoc
  supervisor); multi-split training and PFI-related functionality were added on top of this base.
- **`src/old_scripts/`** — superseded versions, kept for history, not used for reported results.
- **`local_scripts/`** — exploratory and scratch code, plotting utilities, and analysis notebooks
  used to inspect data and generate thesis figures. Not part of the cluster pipeline.
- **`configs/experiments/`** — configuration files for individual experiments. Files dated after
  January 2026 correspond to the work described in the thesis; earlier configuration is inherited
  project setup. This directory is large because each experimental iteration (see thesis Section
  5.4 for why the project went through several rounds of method development) was checked in as it
  was run.
- **`jobscripts/`** — HPC submission scripts paired with the configs above.

## Mapping thesis results to code

| Thesis result | Script | Notes |
|---|---|---|
| CNN architecture (Fig. 5.2) | `src/models/cnn1d.py` | |
| Grouped PFI implementation (Sec. 5.2) | `src/runPFI_multiple_models_v2.py` | Version used for the final reported PFI-based stimulus reduction (14-stimulus subset, Table 8) |
| Heuristic stimulus ablation (Sec. 5.4.2) | `src/runPFI_multiple_models_v2.py` + associated configs in `configs/experiments/` | |
| Beam search (Sec. 5.4.3) | `src/BeamSearch_v2.py` | Version used for the reported ascending/descending/random trials (Table 10) |
| Automated multi-split training | `src/runAutomatedTraining.py` | |
| Figures and result tables in the thesis | `local_scripts/` (notebooks and plotting scripts) | Not all plotting code used for the final thesis figures is included verbatim; some figures were produced in ad hoc notebooks during analysis |

If a specific figure or table's provenance isn't clear from the above, the corresponding
experiment can most reliably be found by searching commit messages and `configs/experiments/`
for the relevant date, referenced in the thesis text where the result is discussed.

## Environment

See `requirements.txt`. Code was run on the DTU HPC cluster (see `jobscripts/`) using
`gpuv100`/`gpua100`/`gpul40s` queues.

## Acknowledgements

This project builds on modelling code and the AEP simulation dataset originally developed by
Miguel Temboury Gutierrez and the DTU Health Technology Computational Auditory Modeling group.