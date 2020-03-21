Choose the `Analysis > Explore relation of variable pair` manu, and choose the variables you want to analyze, then hit OK.

* If you choose more than two variables, all possible pairs will be explored.
* If the two variables in a pair have different measurement level, then lower measurement level will be used for both variables. E.g., for an interval-ordinal pair, CogStat handles them if both variables were ordinal.

(New in version 2.0) In the `Options...` dialog the minimum and maximum of the x and y axes can be set. This is useful if the results of several analyses should be presented together, but the independent analyses would produce different axis ranges which would make the comparison of the charts more difficult.

The following values and graphs will be displayed (see also the [common elements of the results](Common-elements-of-the-analysis-results)):

## Raw data
For interval data|For ordinal data|For nominal data
-----|------|-----
Number of valid cases | Number of valid cases | Number of valid cases
[Scatter plot](https://en.wikipedia.org/wiki/Scatter_plot) of the raw data|[Scatter plot](https://en.wikipedia.org/wiki/Scatter_plot) of the raw [order](Displaying-ordinal-and-nominal-data) data|[Mosaic plot](https://en.wikipedia.org/wiki/Mosaic_plot)

On scatter plots the size of a dot is proportional with the number of cases with that value pair.

## Sample properties
For interval data|For ordinal data|For nominal data
-----|------|-----
Equation of the linear regression line|
Standardized effect sizes:<br>[Pearson](https://en.wikipedia.org/wiki/Pearson_product-moment_correlation_coefficient) and [Spearman](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient) correlation coefficient|Standardized effect size:<br>[Spearman correlation coefficient](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient)|
 | | |[Contingency table](https://en.wikipedia.org/wiki/Contingency_table)
[Scatter plot](https://en.wikipedia.org/wiki/Scatter_plot) with regression line| |

On scatter plots the size of a dot is proportional with the number of cases with that value pair.

## Population properties

For interval data|For ordinal data|For nominal data
-----|------|-----
Standardized effect sizes:<br>[Pearson](https://en.wikipedia.org/wiki/Pearson_product-moment_correlation_coefficient) and [Spearman](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient) correlation coefficient, and their confidence intervals|Standardized effect size:<br>[Spearman correlation coefficient](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient) and its confidence interval|[Cramér's V](https://en.wikipedia.org/wiki/Cram%C3%A9r%27s_V)
p values for correlation coefficients|p value for correlation coefficient|[Chi-squared test](https://en.wikipedia.org/wiki/Pearson%27s_chi-squared_test)


