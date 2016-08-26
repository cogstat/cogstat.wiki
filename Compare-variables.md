Only cases where all variables are available are used.
Variables to be compared have to have the same measurement levels.

Result|Interval variables|Ordinal variables|Nominal variables
---|---|---|---|
Descriptive data|Means|Medians|Contingency table
Graphs of the data|[Box plot](https://en.wikipedia.org/wiki/Box_plot) with individual data|[Box plot](https://en.wikipedia.org/wiki/Box_plot) with individual data|[Mosaic plot](https://en.wikipedia.org/wiki/Mosaic_plot)
Hypothesis test for two variables|If the data are normal (measured with [Shapiro-Wilk test](https://en.wikipedia.org/wiki/Shapiro%E2%80%93Wilk_test)) paired t-test<br>Otherwise paired Wilcoxon test|Paired Wilcoxon test|If the variables are dichotomous, then McNemar test<br>Otherwise no test is provided by CogStat
Hypothesis test for more than two variables|If the data are normal (measured with [Shapiro-Wilk test](https://en.wikipedia.org/wiki/Shapiro%E2%80%93Wilk_test)) repeated measures ANOVA<br>For ANOVA, sphericity is checked with [Mauchly's sphericity test](https://en.wikipedia.org/wiki/Mauchly%27s_sphericity_test). If sphericity is violated, Greenhouse-Geisser correction is applied<br>If ANOVA is significant, Holm-Bonferroni corrected post-hoc tests are run<br>For non-normal variables [Friedman test](https://en.wikipedia.org/wiki/Friedman_test)|[Friedman test](https://en.wikipedia.org/wiki/Friedman_test)|If the variables are dichotomous, then [Cochran Q-test](https://en.wikipedia.org/wiki/Cochran%27s_Q_test)<br>Otherwise no test is provided by CogStat

In repeated measures graphs, related data between the neighboring variables are connected.