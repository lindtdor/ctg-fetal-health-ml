# CTG fetal health classification

ML project - ESILV A4 MedTech & Santé

Linda ING, Lutèce HECKEL, Laureline JOUSSET

## Project
We want to predict the fetal state (normal, suspect or pathological) from cardiotocography (CTG) exams. It's a supervised classification problem with 3 classes.

## Dataset
Cardiotocography dataset from UCI (id 193): https://archive.ics.uci.edu/dataset/193/cardiotocography

2,126 exams, 21 features, no missing values. Target = NSP (1 normal, 2 suspect, 3 pathological).
We don't use the CLASS column because it gives the answer (leakage).

## Project structure

    ctg-fetal-health-ml/
    ├── README.md
    ├── requirements.txt
    ├── data/
    │   ├── README.md
    │   └── ctg_clean.csv
    ├── notebooks/
    │   ├── CTG_week2_data_analysis_baseline.ipynb
    │   ├── CTG_week2+3_Model_development_experiments.ipynb
    │   └── CTG_week2-4_final.ipynb   (final notebook, weeks 2 to 4)
    ├── report/
    │   ├── Report_Group_ING_HECKEL_JOUSSET.pdf
    │   ├── main.tex   (LaTeX source)
    │   └── figures/
    └── ai-governance/
        ├── CONTRIBUTIONS.md
        ├── PROMPT_LOG.md
        └── AI_AUDIT.md

To run: open CTG_week2-4_final.ipynb in Colab and run all cells (about 10 minutes, packages in requirements.txt).

## Progress
- Week 1: topic and specification (done)
- Week 2: cleaning, data analysis, baseline (done)
- Week 3: tuned models, ensembles, feature selection (done)
- Week 4: neural network (outside the course) and final evaluation on the test set (done)

## Week 2: data and baseline
Cleaning: we removed CLASS and 13 duplicated rows, so we have 2,113 exams. Classes are imbalanced: 77.9% normal, 13.8% suspect, 8.3% pathological.

Features: we keep 18 features. We removed Mean and Mode (same info as Median) and DS (non zero for only 7 exams). The clean data is in data/ctg_clean.csv.

Evaluation: stratified split 80/20 (the test set is only used at the end) and 5-fold cross validation on the train set. Because of the imbalance we look at macro-F1 and recall of the pathological class, not only accuracy.

The dummy model has 0.78 accuracy but finds 0 pathological cases. The logistic regression gets 0.79 macro-F1 and 0.75 pathological recall (cross validation).

## Week 3: models and ensembles
We tuned logistic regression, kNN, SVM, decision tree and random forest with GridSearchCV (same 5 folds), and tried ensembles (bagging SVM, bagging tree, soft voting) and feature selection (SelectKBest, RFE, L1).

Rule: best macro-F1 among the models with pathological recall of at least 85%. Selected model: random forest (CV macro-F1 0.889, pathological recall 0.914).

## Week 4: neural network and final results
Algorithm outside the course: a neural network (MLP), tuned with GridSearchCV. Best: 1 hidden layer of 100 neurons, alpha 0.01. CV macro-F1 0.866, so it does not beat the random forest.

Final results on the test set (used only once):

| Model | Accuracy | Macro-F1 | Balanced acc. | Pathological recall |
|---|---|---|---|---|
| Dummy | 0.780 | 0.292 | 0.333 | 0.000 |
| Logistic regression (baseline) | 0.887 | 0.784 | 0.756 | 0.771 |
| MLP neural network | 0.927 | 0.864 | 0.836 | 0.857 |
| Random forest (selected) | 0.931 | 0.881 | 0.869 | 0.914 |

The random forest finds 32 of the 35 pathological exams. 2 are predicted normal, this is the most serious error. Suspect is the hardest class (15 of 58 predicted normal).

## Limits
- small test set (only 35 pathological exams)
- the same folds were used to tune and to compare the models, so the CV scores are a bit optimistic (random forest: 0.889 in CV, 0.881 on the test set)
- all the data comes from one source (University of Porto)

## Report
The final report is in report/ (written in LaTeX): report/Report_Group_ING_HECKEL_JOUSSET.pdf

## Team
Week 1: all together. Week 2: Linda (data and baseline). Week 3: Laureline (models and ensembles). Week 4: Lutèce (neural network and final evaluation). We all reviewed each other's work. Details in ai-governance/CONTRIBUTIONS.md.

Our AI use is described in the ai-governance folder.

## References
- Campos, D. & Bernardes, J. (2000). Cardiotocography. UCI Machine Learning Repository. https://doi.org/10.24432/C51S4N
- Ayres-de Campos et al. (2000). SisPorto 2.0: a program for automated analysis of cardiotocograms. J Matern Fetal Med, 9(5), 311-318.
- Rumelhart, D. E., Hinton, G. E. & Williams, R. J. (1986). Learning representations by back-propagating errors. Nature, 323, 533-536.
- Grinsztajn, L., Oyallon, E. & Varoquaux, G. (2022). Why do tree-based models still outperform deep learning on typical tabular data? NeurIPS 2022.
