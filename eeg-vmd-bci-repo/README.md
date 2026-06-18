# Cross-Subject EEG Classification Using VMD-Based Denoising and EEGNet

A comparative study of EEG preprocessing pipelines for motor imagery classification,
developed for the **Brainhack Projects in Practice** course.

This project investigates whether **Variational Mode Decomposition (VMD)**-based
preprocessing improves motor imagery classification compared with conventional
methods (raw EEG and bandpass + ICA), evaluated with both a classical machine
learning classifier (CSP + SVM) and a deep learning model (EEGNet).

---

## Research Question

> Can VMD-based EEG preprocessing improve classification performance compared with
> conventional preprocessing methods such as bandpass filtering and ICA alone?

---

## Key Findings

1. **VMD + ICA achieved the highest within-subject accuracy (79.9%)** for both classifiers.
2. **VMD + ICA significantly outperformed bandpass + ICA** (+2.07 pp, paired t-test p = 0.043, Cohen's d = 0.78).
3. **CSP + SVM outperformed EEGNet** across all pipelines, consistent with classical
   methods remaining competitive on small within-subject datasets.
4. **Cross-subject zero-calibration transfer remained near chance (~50%)** — a documented
   limitation and the central open challenge for practical BCI.

---

## Results Summary

### Within-subject accuracy (5-fold CV, 10 subjects)

| Pipeline        | CSP + SVM         | EEGNet            |
|-----------------|-------------------|-------------------|
| Raw EEG         | 0.766 ± 0.087     | 0.687 ± 0.055     |
| Bandpass + ICA  | 0.778 ± 0.073     | 0.703 ± 0.083     |
| **VMD + ICA**   | **0.799 ± 0.068** | **0.707 ± 0.062** |

### Cross-subject (LOSO, no calibration)

| Pipeline        | CSP + SVM |
|-----------------|-----------|
| Raw EEG         | 0.506     |
| Bandpass + ICA  | 0.507     |
| VMD + ICA       | 0.481     |

All pipelines remain near chance across subjects — see `figures/cross_subject_gap.png`.
## Figures

### Main comparison — VMD wins for both classifiers
![Main comparison](figures/main_comparison.png)

### Per-subject accuracy across all conditions
![Per-subject heatmap](figures/per_subject_heatmap.png)

### Cross-subject generalization gap
![Cross-subject gap](figures/cross_subject_gap.png)

### VMD denoising methodology
![VMD methodology](figures/vmd_methodology.png)
---

## Pipeline Overview

```
Raw EEG (10 subjects, 64 ch, 160 Hz)
        |
        v
  VMD denoising         Bandpass 1-30 Hz -> VMD (K=5) -> keep brain modes -> reconstruct
        |
        v
  ICA artifact removal  fitted per-subject; components scored by
        |               kurtosis + frontal ratio + high-frequency power
        v
  Sliding-window epochs 2 s windows, 50% overlap
        |
        v
  Classification        CSP + SVM  (mu/beta spatial features)
        |               EEGNet     (lightweight CNN, trained from scratch)
        v
  Evaluation            Within-subject (5-fold CV)  +  Cross-subject (LOSO)
```

---

## Dataset

**PhysioNet EEG Motor Movement/Imagery Dataset (EEGMMIDB)**

- Subjects 1–10 (of 109 available)
- Runs 4, 8, 12 (imagined left vs right fist)
- 64 channels, 160 Hz, EDF+ format
- Open access, downloaded automatically via MNE-Python

> The pipeline is fully subject-independent and scales to all 109 subjects without
> code changes — evaluated on 10 here for tractable iteration within the course timeline.

---

## Repository Structure

```
.
├── README.md                       # this file
├── requirements.txt                # Python dependencies
├── notebooks/
│   └── Brainhack_Final_Project.ipynb   # full analysis notebook
├── figures/
│   ├── main_comparison.png         # accuracy: pipelines x classifiers
│   ├── per_subject_heatmap.png     # per-subject accuracy across conditions
│   ├── cross_subject_gap.png       # within- vs cross-subject gap
│   └── vmd_methodology.png         # VMD denoising before/after
├── results/
│   ├── results_table.csv           # master results table
│   └── results_summary.json        # full numerical summary
└── report/
    └── report.md                   # written project report
```

---

## How to Run

The notebook is designed for **Google Colab** (GPU recommended for EEGNet).

1. Open `notebooks/Brainhack_Final_Project.ipynb` in Colab.
2. (Optional) Runtime → Change runtime type → T4 GPU.
3. Run all cells top to bottom. The dataset downloads automatically (~30 MB).

Or run locally:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Brainhack_Final_Project.ipynb
```

Total runtime is roughly 15–20 minutes (VMD preprocessing and EEGNet training
are the heaviest steps).

---

## Methods Notes

- **VMD** is restricted to 1–30 Hz before decomposition so all modes fall in the
  physiologically relevant range, preserving the mu (8–12 Hz) and beta (13–30 Hz)
  rhythms that carry motor imagery information.
- **No data leakage:** ICA is fitted independently per subject; CSP and feature
  scalers are fitted inside each cross-validation fold on training data only.
- **EEGNet** is trained from scratch in each fold (≈2,450 parameters); a Flatten +
  Dense(2) classification head maps features to the two output classes.
- **Sample size:** sliding-window epoching (2 s, 50% overlap) across three motor
  imagery runs expands the dataset to 135 epochs per subject.

---

## Limitations & Future Work

- Cross-subject zero-calibration transfer is near chance on this dataset, consistent
  with published results; subject-specific neural variability is the main barrier.
- Future directions: subject-adaptive transfer learning, calibration-based cross-subject
  evaluation, larger subject counts for greater statistical power, and online/real-time
  processing using sliding-window VMD.

---

## Acknowledgements

- Dataset: Schalk et al., PhysioNet EEG Motor Movement/Imagery Database.
- Built with [MNE-Python](https://mne.tools), [scikit-learn](https://scikit-learn.org),
  [vmdpy](https://github.com/vrcarva/vmdpy), and [PyTorch](https://pytorch.org).
- EEGNet architecture: Lawhern et al. (2018), *Journal of Neural Engineering*.

---

## License

Released under the MIT License — see `LICENSE`.
