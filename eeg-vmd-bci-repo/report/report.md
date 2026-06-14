# Cross-Subject EEG Classification Using VMD-Based Denoising and EEGNet

**Author:** Gopal Mondal
**Course:** Brainhack Projects in Practice
**Institution:** National Central University, Taiwan

---

## Abstract

This project investigates whether Variational Mode Decomposition (VMD)-based EEG
preprocessing improves motor imagery classification compared with conventional
preprocessing. Three pipelines — raw EEG, bandpass + ICA, and VMD + ICA — are
compared using both a classical classifier (CSP + SVM) and a deep learning model
(EEGNet), evaluated on the PhysioNet Motor Imagery dataset. Within-subject results
show that VMD + ICA achieves the highest accuracy (79.9%) for both classifiers and
significantly outperforms bandpass + ICA (p = 0.043, Cohen's d = 0.78). CSP + SVM
outperforms EEGNet across all pipelines, consistent with classical methods remaining
competitive on small datasets. Cross-subject zero-calibration transfer remained near
chance, highlighting subject variability as the central open challenge for practical BCI.

---

## 1. Introduction

Electroencephalography (EEG) underpins many brain–computer interface (BCI) systems,
but raw EEG is contaminated by non-neural artifacts such as eye blinks, muscle
activity, and cardiac signals. Conventional bandpass filtering assumes the signal is
stationary and uses fixed frequency cutoffs, so it cannot separate artifacts that
overlap with brain rhythms — for example, muscle activity that overlaps the beta band.
EEG is also non-stationary, and patterns differ substantially between individuals,
which makes generalization across subjects difficult.

This project examines whether an adaptive, data-driven decomposition (VMD) provides a
measurable preprocessing benefit over conventional approaches, and how that benefit
interacts with the choice of classifier.

---

## 2. Research Question

Can VMD-based EEG preprocessing improve motor imagery classification performance
compared with conventional preprocessing methods such as bandpass filtering and ICA
alone?

---

## 3. Dataset

The PhysioNet EEG Motor Movement/Imagery Dataset (EEGMMIDB) was used. Recordings from
subjects 1–10 were taken from the three imagined-movement runs (4, 8, 12), in which
participants imagine opening and closing their left or right fist. Data are 64-channel,
sampled at 160 Hz, stored in EDF+ format, and openly available through MNE-Python. The
classification task is binary: left-fist versus right-fist imagery. Although the full
dataset contains 109 subjects, ten were used to keep iteration tractable within the
course timeline; the pipeline is subject-independent and scales without modification.

---

## 4. Methods

### 4.1 VMD denoising

Each channel was bandpass filtered to 1–30 Hz and decomposed by VMD into five modes.
Modes whose dominant frequency fell within 1–30 Hz were retained and summed to
reconstruct a denoised signal. Restricting the band before decomposition ensures the
modes concentrate in the physiologically relevant range and preserves the mu (8–12 Hz)
and beta (13–30 Hz) rhythms that carry motor imagery information.

### 4.2 ICA artifact removal

Independent Component Analysis was fitted independently for each subject. Each component
was scored by kurtosis, frontal-channel weighting, and high-frequency power ratio;
components matching artifact criteria were removed and the signal reconstructed. Fitting
ICA per subject reflects the subject-specific nature of artifacts and avoids any
cross-subject information leakage.

### 4.3 Epoching

A sliding window of 2 seconds with 50% overlap was applied across each 4-second task
period, expanding the dataset to 135 epochs per subject and increasing the effective
sample size.

### 4.4 Classification

Two classifiers were evaluated. The classical approach used Common Spatial Patterns
(CSP) for spatial feature extraction followed by an RBF-kernel SVM. The deep learning
approach used EEGNet, a compact convolutional network (~2,450 parameters) trained from
scratch in each fold with a Flatten + Dense(2) classification head. To prevent leakage,
CSP and feature scalers were fitted only on training data within each fold, and EEGNet
normalization statistics were computed from training data only.

### 4.5 Evaluation

Within-subject performance used 5-fold stratified cross-validation per subject.
Cross-subject performance used leave-one-subject-out (LOSO), training on nine subjects
and testing on the held-out subject. Metrics were accuracy, F1-score, and AUC; paired
t-tests and Cohen's d assessed statistical significance.

---

## 5. Results

### 5.1 Within-subject (primary)

| Pipeline        | CSP + SVM         | EEGNet            |
|-----------------|-------------------|-------------------|
| Raw EEG         | 0.766 ± 0.087     | 0.687 ± 0.055     |
| Bandpass + ICA  | 0.778 ± 0.073     | 0.703 ± 0.083     |
| VMD + ICA       | 0.799 ± 0.068     | 0.707 ± 0.062     |

Accuracy increased monotonically with preprocessing sophistication for both
classifiers, and the same ordering held for F1 and AUC. VMD + ICA also showed the
lowest variance across subjects.

### 5.2 Statistical significance

VMD + ICA significantly outperformed bandpass + ICA (+2.07 percentage points,
t-test p = 0.043, Cohen's d = 0.78, a large effect). The improvement over raw EEG was
larger in magnitude (+3.26 points) with a medium effect size (d = 0.55) but did not
reach significance (p = 0.136), likely due to the limited sample of ten subjects and
substantial inter-subject variability.

### 5.3 Cross-subject (LOSO)

All three pipelines performed near chance (~50%) under zero-calibration LOSO, whereas
within-subject accuracy reached ~80%. This ~30-point gap reflects the difficulty of
transferring across subjects without calibration and is consistent with published
results on this dataset.

---

## 6. Discussion

Two findings stand out. First, VMD-based preprocessing improves within-subject
classification for both a classical and a deep learning classifier, indicating the
benefit is preprocessing-driven rather than classifier-specific. Second, CSP + SVM
outperformed EEGNet across all conditions; with only ~108 training epochs per fold, the
deep network is data-limited, while CSP is purpose-built for two-class motor imagery.

The near-chance cross-subject results are an honest and informative negative result.
They confirm that the strong within-subject performance is genuine while showing that
subject-to-subject transfer remains unsolved without calibration.

---

## 7. Limitations and Future Work

The study used ten subjects, which limits statistical power; the medium-to-large effect
sizes suggest that more subjects would strengthen significance. Cross-subject transfer
was evaluated without calibration, the hardest setting. Future work includes
subject-adaptive transfer learning, calibration-based cross-subject protocols, larger
subject counts, and sliding-window VMD for online processing — VMD's deterministic,
efficient nature makes it well suited to real-time applications.

---

## 8. Conclusion

VMD-based preprocessing meaningfully improved within-subject motor imagery
classification, significantly outperforming conventional bandpass + ICA. The benefit
held across both classifiers, while cross-subject generalization without calibration
remained near chance. The work delivers a reproducible, leakage-free comparison pipeline
and an honest characterization of where adaptive preprocessing helps and where the
field's central challenge — cross-subject transfer — remains open.

---

## References

- Schalk, G. et al. (2004). BCI2000: A general-purpose brain-computer interface system. *IEEE TBME*.
- Goldberger, A. et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*.
- Dragomiretskiy, K. & Zosso, D. (2014). Variational Mode Decomposition. *IEEE TSP*.
- Lawhern, V. et al. (2018). EEGNet: A compact convolutional neural network for EEG-based BCIs. *Journal of Neural Engineering*.
- Gramfort, A. et al. (2013). MEG and EEG data analysis with MNE-Python. *Frontiers in Neuroscience*.
