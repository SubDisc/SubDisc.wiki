## Single Nominal

### Cortana Quality

* keyword: CORTANA_QUALITY


### WRAcc

* keyword: WRACC

WRAcc stands for Weighted Relative Accuracy, and was [first introduced here](https://link.springer.com/chapter/10.1007/3-540-48751-4_17). It strikes a balance between two important criteria, an unusually high target share and a large subgroup. That is, the subgroup should be both unusual and be large. It is quite easy to find subgroups that are very unusual, but often they are small, and thus are less reliable as a pattern that generalises well. WRAcc accommodates for this by including a factor of size.
Another way of looking at WRAcc is as the difference between the probability of coming across a positive case within the subgroup (p(ST) with S being the subgroup and T the target) compared to the product of the two individuals (p(S) times P(T)). This product describes the probability of coming across a positive case with the subgroup, if the subgroup and target were independent (hence an uninteresting subgroup). The large this difference, the more the subgroup in question deviates from the hypothetical uninteresting subgroup. It can be proven that these two interpretations of WRAcc are equivalent.
WRAcc favours subgroups that are positioned in the top-left corner of ROC space, and hence the furthest away from the diagonal, where the uninteresting subgroups reside. The isometrics of WRAcc are straight, and ly parallel to the main diagonal in ROC space that runs from the bottom-left to the top-right. WRAcc is positive for interesting subgroups, 0 for uninteresting, and negative for subgroups that identify the inverse of the target.
For a dataset with prior distribution being 50%/50%, WRAcc will take on values between 0.25 and -0.25. For unbalanced targets, this range will be smaller. In the top-left and bottom-right corner of ROC space, the maximum of the range is obtained.

### Mutual Information

* keyword: MUTUAL_INFORMATION


### Abs WRAcc

* keyword: ABSWRACC


### Chi-squared

* keyword: CHI_SQUARED


### Information gain

* keyword: INFORMATION_GAIN


### Binomial test

* keyword: BINOMIAL


### Accuracy

* keyword: ACCURACY


### Purity

* keyword: PURITY


### Jaccard

* keyword: JACCARD


### Coverage

* keyword: COVERAGE


### Specificity

* keyword: SPECIFICITY


### Sensitivity

* keyword: SENSITIVITY


### Laplace

* keyword: LAPLACE


### F-measure

* keyword: F_MEASURE


### G-measure

* keyword: G_MEASURE


### Correlation

* keyword: CORRELATION


### Propensity score wracc

* keyword: PROP_SCORE_WRACC


### Propensity score ratio

* keyword: PROP_SCORE_RATIO


### Bayesian Score

* keyword: BAYESIAN_SCORE


### Lift

* keyword: LIFT


### Relative Lift

* keyword: RELATIVE_LIFT


## Single Numeric

### Z-Score

* keyword: Z_SCORE


### Inverse Z-Score

* keyword: INVERSE_Z_SCORE


### Abs Z-Score

* keyword: ABS_Z_SCORE


### Average

* keyword: AVERAGE


### Inverse Average

* keyword: INVERSE_AVERAGE


### Sum

* keyword: QM_SUM


### Inverse Sum

* keyword: INVERSE_SUM


### Abs Deviation

* keyword: ABS_DEVIATION


### Mean Test

* keyword: MEAN_TEST


### Inverse Mean Test

* keyword: INVERSE_MEAN_TEST


### Abs Mean Test

* keyword: ABS_MEAN_TEST


### t-Test

* keyword: T_TEST


### Inverse t-Test

* keyword: INVERSE_T_TEST


### Abs t-Test

* keyword: ABS_T_TEST


### Explained Variance

* keyword: EXPLAINED_VARIANCE


### Squared Hellinger distance

* keyword: SQUARED_HELLINGER


### Weighted Squared Hellinger distance

* keyword: SQUARED_HELLINGER_WEIGHTED


### Adjusted Squared Hellinger distance

* keyword: SQUARED_HELLINGER_WEIGHTED_ADJUSTED


### Kullback-Leibler divergence

* keyword: KULLBACK_LEIBLER


### Weighted Kullback-Leibler divergence

* keyword: KULLBACK_LEIBLER_WEIGHTED


### CWRAcc

* keyword: CWRACC


### CWRAcc Unweighted

* keyword: CWRACC_UNWEIGHTED


## Multi Numeric

### Squared Hellinger distance 2D

* keyword: SQUARED_HELLINGER_2D


### Weighted Squared Hellinger distance 2D

* keyword: SQUARED_HELLINGER_WEIGHTED_2D


### Adjusted Squared Hellinger distance 2D

* keyword: SQUARED_HELLINGER_WEIGHTED_ADJUSTED_2D


### Kullback-Leibler divergence 2D

* keyword: KULLBACK_LEIBLER_2D


### Weighted Kullback-Leibler divergence 2D

* keyword: KULLBACK_LEIBLER_WEIGHTED_2D


### CWRAcc_2D

* keyword: CWRACC_2D


### CWRAcc Unweighted_2D

* keyword: CWRACC_UNWEIGHTED_2D


### L2

* keyword: L2


## Single Ordinal

### AUC of ROC

* keyword: AUC


### WMW-Ranks test

* keyword: WMW_RANKS


### Inverse WMW-Ranks test

* keyword: INVERSE_WMW_RANKS


### Abs WMW-Ranks test

* keyword: ABS_WMW_RANKS


### Median MAD metric

* keyword: MMAD


## Multi-label

### Wtd Ent Edit Dist

* keyword: WEED


### Edit Distance

* keyword: EDIT_DISTANCE


## Label Ranking

### LRM Norm

* keyword: LR_NORM


### LRM Norm Mode

* keyword: LR_NORM_MODE


### LRM Norm & homog

* keyword: LR_WNORM


### Labelwise Minimum

* keyword: LR_LABELWISE_MIN


### Labelwise Maximization

* keyword: LR_LABELWISE_MAX


### Pairwise Maximization

* keyword: LR_PAIRWISE_MAX


### Covariance

* keyword: LR_COVARIANCE


## Double Correlation

### r

* keyword: CORRELATION_R


### Negative r

* keyword: CORRELATION_R_NEG


### Neg Sqr r

* keyword: CORRELATION_R_NEG_SQ


### Squared r

* keyword: CORRELATION_R_SQ


### Distance

* keyword: CORRELATION_DISTANCE


### p-Value Distance

* keyword: CORRELATION_P


### Wtd Ent Distance

* keyword: CORRELATION_ENTROPY


### Adapted WRAcc

* keyword: ADAPTED_WRACC


### Costs WRAcc

* keyword: COSTS_WRACC


### CWTPD

* keyword: CWTPD


### TMCC

* keyword: TMCC


### MCC

* keyword: MCC


### PDC

* keyword: PDC


### MVPDC

* keyword: MVPDC


## Double binary

### Relative WRAcc

* keyword: RELATIVE_WRACC


### Absolute WRAcc

* keyword: ABSOLUTE_WRACC


### Relative Risk

* keyword: RELATIVE_RISK


### Absolute Risk

* keyword: ABSOLUTE_RISK


## Double Regression

### Sign. of Slope Diff. complement

* keyword: REGRESSION_SSD_COMPLEMENT


### Sign. of Slope Diff. dataset

* keyword: REGRESSION_SSD_DATASET


### Flatness

* keyword: REGRESSION_FLATNESS


### Sign. of Slope Diff. 4

* keyword: REGRESSION_SSD_4


### Cook's Distance

* keyword: COOKS_DISTANCE


## Scape

### Subranking loss

* keyword: SUBRANKING_LOSS


### Negative subranking loss

* keyword: NEGATIVE_SUBRANKING_LOSS


### Relative subranking loss

* keyword: RELATIVE_SUBRANKING_LOSS


### Reverse relative subranking loss

* keyword: REVERSE_RELATIVE_SUBRANKING_LOSS

