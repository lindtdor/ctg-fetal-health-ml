# Prompt log

We used AI assistants (Claude and ChatGPT) during the project. Below are the main prompts (translated from French) and what we did with the answers.

## 1. Choice of the dataset (week 1)
- **Prompt:** "We need a supervised ML project linked to MedTech & Health. The data must be labelled with no missing values. Can you propose some datasets?"
- **What the AI suggested:** a few datasets, including Parkinson voice data and Cardiotocography (CTG).
- **What we checked:** we chose CTG and loaded it ourselves from UCI. In the notebook we checked the labels (NSP, 3 classes) and that there are 0 missing values.

## 2. Problem and metric
- **Prompt:** "How do we know if the baby is fine with the CTG data? Is it a classification problem? Which metric should we use?"
- **What the AI suggested:** a 3-class classification on NSP, and not only accuracy because the classes are imbalanced.
- **What we checked:** 78% of the exams are normal. The dummy model gets 0.78 accuracy but finds 0 pathological cases, so we also use macro-F1, balanced accuracy and the recall of the pathological class.

## 3. Notebook code (week 2)
- **Prompt:** "Help us write the code for the data analysis and the baseline, step by step, in a simple way."
- **What the AI suggested:** code for the notebook cells (loading, cleaning, plots, split, baseline models).
- **What we did:** we ran each cell in Colab, checked the outputs, asked questions when something was not clear and fixed the mistakes we found (see AI_AUDIT.md).

## 4. Features we keep
- **Prompt:** "Why only 18 features? Do we need all 21?"
- **What the AI suggested:** remove Mean and Mode (very correlated with Median) and DS (almost always 0).
- **What we checked:** correlations of 0.89 to 0.95 on the heatmap, DS is non-zero for only 7 exams, and the logistic regression gives almost the same results with 18 and 21 features (macro-F1 0.792 vs 0.779).

## 5. Model development and experiments (week 3)
- **Prompt (Laureline, ChatGPT; reformulated):** "Help me complete Week 3 using our Week 2 notebook, project specification and LAB 6. Use GridSearchCV and ensemble learning to improve the models. Keep the same stratified split, use 5-fold cross-validation and avoid data leakage by keeping preprocessing and feature selection inside the pipelines. Compare macro-F1 and pathological recall (target: 85%) without using the test set."
- **What the AI suggested:** optimize logistic regression, kNN, SVM, decision tree and random forest, then compare them with Bagging SVM, Bagging Decision Tree and a hybrid Soft VotingClassifier.
- **What we checked:** we ran the Week 3 notebook in Colab and checked the results. We also asked the AI whether the hybrid Soft VotingClassifier was part of LAB 6 and checked that it was included in Exercise 3, page 4. The earlier manual feature selection and the reuse of validation folds for tuning and comparison remain methodological points to audit (see AI_AUDIT.md).

## 6. Model comparison and selection (week 3)
- **Prompt (Laureline, ChatGPT; reformulated):** "Explain the difference between Train Macro-F1 and Macro-F1, and help me choose a model for Week 4 using the validation results and our 85% pathological recall target."
- **What the AI suggested:** compare training and validation macro-F1 to identify possible overfitting, and select the model with the highest validation macro-F1 among those meeting the recall target.
- **What we checked:** we ran the selection code and obtained Random Forest as the provisional candidate, with 93.49% accuracy, 0.889 macro-F1, 91.43% pathological recall and 91.05% pathological precision. The macro-F1 improvement over the reference baseline was 0.096. Both objectives were met in cross-validation, but the final performance still needs to be evaluated on the test set in Week 4.

## 7. Neural network, final evaluation and slides (week 4)
- **Prompt (Linda, Claude; translated):** "Laureline's week 3 is done. What is missing for the project? Help us add one algorithm outside the course with a scientific paper, evaluate the selected model on the test set, and make a first draft of the slides, in a simple way."
- **What the AI suggested:** a neural network (MLP) tuned with GridSearchCV on the same folds, with two references (Rumelhart et al., 1986; Grinsztajn et al., 2022), then one final evaluation of the random forest, the MLP and the baseline on the test set, and a check of the feature choice on the train set only. It also made a first draft of the slides.
- **What we checked:** we ran the whole notebook in Colab and compared every number in the slides with the notebook outputs (random forest on the test set: macro-F1 0.881, pathological recall 0.914). We checked that the two papers exist. The check on the train set gave the same correlations (0.90 to 0.95) and the same 7 non-zero DS values, so the feature choice is still valid (see AI_AUDIT.md, case 4).
