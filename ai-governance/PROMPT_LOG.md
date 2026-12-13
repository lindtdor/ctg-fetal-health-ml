# Prompt log

We used AI assistants (Claude and ChatGPT) during the project. Below are the main prompts (translated or reformulated from French), who wrote them, and what we did with the answers.

## 1. Dataset and metric (week 1)
- **Prompt (Linda, Claude; translated):** "We need a supervised ML project linked to MedTech & Health. The data must be labelled with no missing values. Can you propose some datasets?" Then: "How do we know if the baby is fine with the CTG data? Is it a classification problem? Which metric should we use?"
- **What the AI suggested:** a few datasets, including Parkinson voice data and Cardiotocography (CTG). Then a 3-class classification on NSP, and not only accuracy because the classes are imbalanced.
- **What we checked:** we chose CTG and loaded it ourselves from UCI: 3 classes (NSP) and 0 missing values. 78% of the exams are normal, and the dummy model gets 0.78 accuracy but finds 0 pathological cases, so we also use macro-F1, balanced accuracy and the recall of the pathological class.

## 2. Notebook code and feature choice (week 2)
- **Prompt (Linda, Claude; translated):** "Help us write the code for the data analysis and the baseline, step by step, in a simple way." Then: "Why only 18 features? Do we need all 21?"
- **What the AI suggested:** code for the notebook cells (loading, cleaning, plots, split, baseline models), and to remove Mean and Mode (very correlated with Median) and DS (almost always 0).
- **What we checked:** we ran each cell in Colab, checked the outputs and fixed the mistakes we found (see AI_AUDIT.md, cases 1 to 3). For the features: correlations of 0.89 to 0.95 on the heatmap, DS is non-zero for only 7 exams, and the logistic regression gives almost the same results with 18 and 21 features (macro-F1 0.792 vs 0.779).

## 3. Model development and experiments (week 3)
- **Prompt (Laureline, ChatGPT; reformulated):** "Help me complete Week 3 using our Week 2 notebook, project specification and LAB 6. Use GridSearchCV and ensemble learning to improve the models. Keep the same stratified split, use 5-fold cross-validation and avoid data leakage by keeping preprocessing and feature selection inside the pipelines. Compare macro-F1 and pathological recall (target: 85%) without using the test set."
- **What the AI suggested:** optimize logistic regression, kNN, SVM, decision tree and random forest, then compare them with Bagging SVM, Bagging Decision Tree and a hybrid Soft VotingClassifier.
- **What we checked:** we ran the Week 3 notebook in Colab and checked the results. We also asked the AI whether the hybrid Soft VotingClassifier was part of LAB 6 and checked that it was included in Exercise 3, page 4. The earlier manual feature selection and the reuse of validation folds for tuning and comparison remain methodological points to audit (see AI_AUDIT.md).

## 4. Model comparison and selection (week 3)
- **Prompt (Laureline, ChatGPT; reformulated):** "Explain the difference between Train Macro-F1 and Macro-F1, and help me choose a model for Week 4 using the validation results and our 85% pathological recall target."
- **What the AI suggested:** compare training and validation macro-F1 to identify possible overfitting, and select the model with the highest validation macro-F1 among those meeting the recall target.
- **What we checked:** we ran the selection code and obtained Random Forest as the provisional candidate, with 93.49% accuracy, 0.889 macro-F1, 91.43% pathological recall and 91.05% pathological precision. The macro-F1 improvement over the reference baseline was 0.096. Both objectives were met in cross-validation, but the final performance still needs to be evaluated on the test set in Week 4.

## 5. Neural network, final evaluation and slides (week 4)
- **Prompt (Linda, Claude; translated):** "Laureline's week 3 is done. What is missing for the project? Help us add one algorithm outside the course with a scientific paper, evaluate the selected model on the test set, and make a first draft of the slides, in a simple way."
- **What the AI suggested:** a neural network (MLP) tuned with GridSearchCV on the same folds, with two references (Rumelhart et al., 1986; Grinsztajn et al., 2022), then one final evaluation of the random forest, the MLP and the baseline on the test set, and a check of the feature choice on the train set only. It also made a first draft of the slides.
- **What we checked:** we ran the whole notebook in Colab and compared every number in the slides with the notebook outputs (random forest on the test set: macro-F1 0.881, pathological recall 0.914). We checked that the two papers exist. The check on the train set gave the same correlations (0.90 to 0.95) and the same 7 non-zero DS values, so the feature choice is still valid (see AI_AUDIT.md, case 4).

## 6. Review of the week 4 code (after the oral)
- **Prompt (Lutèce, Claude; reformulated):** "Here is our repository. In my week 4 part (sections 14 to 16), is there an error or a data leakage?"
- **What the AI suggested:** no test exam has an identical copy in the train set. However, section 16 says the random forest beats the MLP on the test set, and the gap (0.881 vs 0.864) is too small to conclude that. It gave a cell to check both points.
- **What we checked:** Lutèce ran the cell in Colab: 0 test exams are also in the train set; with seeds 0 to 9 the MLP has a CV macro-F1 between 0.844 and 0.864, always below the random forest (0.889); the 95% bootstrap interval of the RF - MLP gap on the test set is about -0.03 to +0.07. We keep the random forest (see AI_AUDIT.md, case 7).
