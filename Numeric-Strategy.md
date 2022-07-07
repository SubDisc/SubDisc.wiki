# Numeric Strategy

## Bins
Keyword: NUMERIC_BINS
This strategy is used together "the number of bins" variable (nbins). This strategy enumerates nbins splits for each subgroup candidate. 

The splitting points of the bins are determined by equal width. Between the min() and max() of the values of the numeric variable within the subgroup. Within a subgroup, nbins splitting points are created at equal width. If the cardinality of the numeric variable is less than nbins, all unique values of the numeric variable are used as splitting points. 

All possible splits are added to the result list, and to the candidate queue for the next depth. 

## Best-bins
Keyword: NUMERIC_BEST_BINS
This strategy is used together "the number of bins" variable (nbins). This strategy enumerates nbins splits for each subgroup candidate. 

The splitting points of the bins are determined by equal width. Between the min() and max() of the values of the numeric variable within the subgroup. Within a subgroup, nbins splitting points are created at equal width. If the cardinality of the numeric variable is less than nbins, all unique values of the numeric variable are used as splitting points. 

Only the best split for each subgroup is added to the result list and to the candidate queue for the next depth.


## Best
Keyword: NUMERIC_BEST
This strategy enumerates all possible split points for a numeric variable for each subgroup candidate. The best split is added to the subgroup. 

This subgroup is added to the result list and to the candidate queue for the next depth.


## All
Keyword: NUMERIC_ALL

Tries all possible splits. Not reccommended to use this setting.

## Intervals
Keyword: NUMERIC_INTERVALS

This strategy finds the optimal interval at depth 1. This interval is used at further depths.
only valid for SINGLE_NOMINAL and for some quality measures. 
