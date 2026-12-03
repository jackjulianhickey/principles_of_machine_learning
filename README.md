# Principles of Machine Learning (CT5170)

**MSc in Artificial Intelligence — University of Galway**  
**Module:** Principles of Machine Learning (CT5170), Semester 1

This repository contains the Jupyter notebooks, datasets, generated figures, and LaTeX technical reports for coursework completed as part of the *Principles of Machine Learning* module.

---

## Areas of Machine Learning Explored

- **Supervised Learning (Binary Classification):** Eager learning (Decision Trees with Gini Impurity and Shannon Entropy) vs. lazy instance-based learning (k-Nearest Neighbours across Minkowski distance metrics and weighting schemes).
- **Unsupervised Learning (Clustering):** Centroid-based partitioning (K-Means with `k-means++`) and bottom-up connectivity-based clustering (Agglomerative Hierarchical Clustering across Ward, complete, average, and single linkages and multiple distance metrics).
- **Data Pre-Processing & Experimental Rigour:** Subject-level (participant-grouped) train/test splitting to prevent time-series data leakage, missing-value handling (row deletion vs. median/mode imputation), feature scaling (Z-Normalisation vs. 0–1 Range Normalisation), and mixed continuous/binary feature ablation.
- **Dimensionality Reduction & Visualisation:** Principal Component Analysis (PCA) for 2D projection of high-dimensional clinical clusters and hierarchical dendrogram topology analysis.
- **Model Evaluation & Diagnostics:** Handling class imbalance and the *Accuracy Paradox* (Accuracy, Precision, Recall, F1-Score, class weighting), internal cluster validation (Inertia/WCSS, Silhouette Score, Davies-Bouldin Index), external cross-algorithm consensus (Adjusted Rand Index), and translating standardised model outputs back into domain-interpretable units.

---

## Assignments

### [Assignment 1 — Stress Prediction (Supervised Binary Classification)](assignment_01/)
- **Problem:** Inferring binary stress states (`0` = non-stressed, `1` = stressed) from 112,516 continuous physiological recordings (heart rate and respiration rate) collected from 34 participants via the Empatica E4 wearable sensor.
- **ML Concepts & Methods:** Subject-level 80/20 train/test splitting (leakage prevention), Z-Normalisation vs. Range Normalisation, k-Nearest Neighbours (varying $k$, Manhattan/Euclidean/Minkowski distance, uniform vs. distance weighting), Decision Trees (Gini vs. Entropy, depth/leaf pruning, `class_weight='balanced'`), and diagnosing the Accuracy Paradox under ~67/33 class imbalance.
- **Key Files:** [`assignment_01.ipynb`](assignment_01/assignment_01.ipynb) | [`assignment_01.pdf`](assignment_01/docs/assignment_01.pdf) | [`assignment_01.tex`](assignment_01/docs/assignment_01.tex)

### [Assignment 2 — Unsupervised Clustering for Cardiac Health Risk Assessment](assignment_02/)
- **Problem:** Discovering latent clinical patient phenotypes from 299 cardiac health records across 12 clinical features (7 continuous biomarkers and 5 binary comorbidities, with 9.7% missingness per column) without pre-labelled outcomes.
- **ML Concepts & Methods:** Median/mode imputation vs. listwise deletion, Z-Normalisation for multi-order-of-magnitude biomarker scales, continuous-only clustering with held-out binary validation, systematic hyperparameter grid search across K-Means and Agglomerative Hierarchical Clustering (Ward, complete, average, single; Euclidean, Manhattan, cosine) with clinical minimum cluster-size filtering, PCA cluster projection, and evaluation via WCSS, Silhouette Score, Davies-Bouldin Index, and Adjusted Rand Index (ARI).
- **Key Files:** [`assignment_02.ipynb`](assignment_02/assignment_02.ipynb) | [`assignment_02.pdf`](assignment_02/docs/assignment_02.pdf) | [`assignment_02.tex`](assignment_02/docs/assignment_02.tex)

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── assignment_01/
│   ├── README.md
│   ├── assignment_01.ipynb
│   ├── data/
│   │   └── Data.csv
│   ├── docs/
│   │   ├── assignment_01.tex
│   │   ├── assignment_01.pdf
│   │   └── references.bib
│   └── figures/
│       └── model_evaluation.png
└── assignment_02/
    ├── README.md
    ├── assignment_02.ipynb
    ├── data/
    │   └── Heart_failure_data.csv
    ├── docs/
    │   ├── assignment_02.tex
    │   ├── assignment_02.pdf
    │   ├── algorithm_comparison_table.tex
    │   └── references.bib
    └── figures/
        ├── fig_dendrogram.png
        ├── fig_evaluation_curves.png
        ├── fig_pca_clusters_k2.png
        ├── fig_pca_clusters_k3.png
        ├── fig_pca_clusters_k4.png
        └── fig_preprocessing.png
```

## Tech Stack

- **Python:** `scikit-learn`, `scipy`, `pandas`, `numpy`, `matplotlib`, Jupyter Notebook
- **Documentation:** LaTeX (`pdflatex` / `biblatex` / `bibtex`)
