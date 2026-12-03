# Breast Cancer Classification with CNN (BreakHis)

Deep learning project classifying breast tumor histopathology images as **benign** or **malignant**, using the [BreakHis](https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/) dataset.

Built for the **Machine Learning & Data Mining** course (GLSI 3).

> **Status:** Phase 1 (data preparation) complete. Phase 2 (modeling) in progress.

---

## Project overview

- **Task:** binary classification — benign vs malignant breast tissue.
- **Dataset:** BreakHis — 7,909 histopathology images from 81 patients, at 4 magnifications (40×, 100×, 200×, 400×). Training uses 100×.
- **Architecture (assigned):** DenseNet121, feature extraction (frozen backbone).

---

## Phase 1 — Data preparation

The goal of Phase 1 is a **leakage-free** train/validation/test split.

### Key decisions
- **Split by patient, not by image.** Images from the same patient look very similar; if a patient appeared in two splits, the model would recognize the patient instead of learning the cancer features (data leakage), giving falsely high scores.
- **Stratified** on the benign/malignant label, so each split keeps the same class ratio.
- **Reproducible:** patients sorted, then split with `random_state=42`.
- **81 unique patients** (not 82): patient `14-13412` appears in two folders (ductal + lobular carcinoma). Splitting by patient ID keeps all their images in one split.

### Split result
| Split | Benign patients | Malignant patients | Total patients | % of images |
|-------|-----------------|--------------------|----------------|-------------|
| Train | 17 | 39 | 56 | ~69% |
| Validation | 3 | 9 | 12 | ~14% |
| Test | 4 | 9 | 13 | ~17% |

Image percentages aren't exactly 70/15/15 because patients have different image counts.

### Anti-leakage checks
The notebook asserts that:
- no patient appears in more than one split,
- every patient has a single label,
- every image is assigned to exactly one split.

### Limitation
The test set has only ~4 benign patients. Since one patient's images are similar, a single misclassified patient can shift benign recall by ~25%, so test metrics have high variance.

---

## Phase 2 — Modeling (coming soon)

Planned: DenseNet121 feature extraction, data augmentation, class weights, training callbacks, evaluation (balanced accuracy, precision/recall/F1, confusion matrix, ROC/AUC, patient-level accuracy, magnification robustness), Grad-CAM, and a Gradio demo.

---

## Repository structure

```
breast-cancer-cnn/
├── notebooks/
│   └── phase1_data_split.ipynb     # data prep + split notebook
├── data/
│   └── split.csv                   # one row per image: path, patient_id, label, split
├── README.md
├── requirements.txt
└── .gitignore
```

> The image dataset itself is **not** included (too large). Download it from Kaggle or the [official source](https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/).

---

## How to reproduce Phase 1

1. Get the BreakHis dataset (e.g. the `BreaKHis_v1` folder from Kaggle).
2. Open `notebooks/phase1_data_split.ipynb` (Kaggle or local Jupyter).
3. Run all cells — it builds the image table, splits by patient, runs the assertions, and writes `data/split.csv`.

---

## Author

**Ghassen Ben Abdallah** — GLSI 3, Polytech Tunis.
