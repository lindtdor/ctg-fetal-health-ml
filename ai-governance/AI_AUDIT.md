# AI audit

Cases where the AI gave us something wrong, who found it, how we saw it and what we changed.

## 1. Order of the cleaning steps
- **Found by:** Linda
- **What the AI did:** the first version of the code removed the duplicated rows before dropping the CLASS column. It found 11 duplicates.
- **How we saw it:** after dropping CLASS we checked again and there were still 2 duplicated rows. These rows had a different CLASS, so they were not seen as duplicates before.
- **What we changed:** we drop CLASS first, then remove duplicates. Now 13 rows are removed and we have 2,113 exams.

## 2. Comments that did not match the results
- **Found by:** Linda
- **What the AI did:** some text cells said that Mean, Mode and Median are strongly correlated with LB, and that DP is mostly non zero.
- **How we saw it:** we compared with the outputs. The strong correlations (above 0.8) are between Mean, Mode and Median (0.89 to 0.95), LB is not in this list. And most exams have DP = 0.
- **What we changed:** we rewrote the comments from what the plots and tables really show.

## 3. Code that crashed
- **Found by:** Linda
- **What the AI did:** the boxplots used ax.boxplot(..., labels=...).
- **How we saw it:** the cell gave a TypeError with the matplotlib version in Colab.
- **What we changed:** we used seaborn boxplots (sns.boxplot) instead.

## 4. Feature selection before the train/test split
- **Found by:** Laureline
- **What the AI did:** it reused the 18 features chosen in week 2 with statistics computed on the full dataset (correlations and number of non-zero DS values).
- **How we saw it:** these statistics were calculated before the split, so the test exams were used to choose the features.
- **What we changed:** in week 4 we computed the same statistics on the train set only (cell just before section 15). Mean, Mode and Median are still correlated at 0.90 to 0.95, and the 7 non-zero DS values are all in the train set. We would make the same choice, so this has no effect on our results.

## 5. Number of selected features
- **Found by:** Laureline
- **What the AI did:** the results table counts the input columns as the number of features, even when feature selection is used.
- **How we saw it:** the code uses X_data.shape[1], which does not count the features kept by SelectKBest, RFE or L1 selection.
- **What we changed:** we kept the table but the Features column means the number of input columns (18 or 21). The number of selected features is printed separately in section 11 (SelectKBest 16, RFE 16, L1 14).

## 6. Same folds to tune and to compare the models
- **Found by:** Laureline
- **What the AI did:** the same 5 folds were used to choose the hyperparameters (GridSearchCV) and to compare the models.
- **How we saw it:** GridSearchCV keeps the best setting on these folds, so this score is a bit too good.
- **What we changed:** we kept the test set untouched until the end and used it only once in week 4. The random forest has 0.889 macro-F1 in cross-validation and 0.881 on the test set, so the difference is small. A nested cross-validation would fix it completely, but it takes a lot more time.

## 7. Conclusion too strong about the neural network
- **Found by:** Lutèce (review of week 4 with Claude, checked in Colab)
- **What the AI did:** the week 4 work done with AI concluded that the MLP does not beat the random forest on the test set and that this agrees with Grinsztajn et al. (2022), from one test set and one random seed.
- **How we saw it:** the gap is only 0.017 in macro-F1 and 2 pathological exams (32 vs 30 out of 35). The 95% bootstrap interval of the gap (about -0.03 to +0.07) includes 0.
- **What we changed:** the results and the selected model stay the same, because the random forest was chosen with cross-validation before the test, and it stays above the MLP for all the seeds tried. The correct reading is that the test set alone cannot separate the two models.

## Things we checked and that were correct
- CLASS is removed: it contains patterns like FS and SUSP that directly give the NSP class, so keeping it would be leakage.
- The StandardScaler is inside the Pipeline, so it is fitted only on the training folds during cross-validation.
- The train/test split is stratified, so the 3 classes keep the same proportions.
- The test set was used only once, at the end (week 4). All the model choices were made with 5-fold cross-validation on the train set.
- We do not use accuracy alone because the classes are imbalanced.
