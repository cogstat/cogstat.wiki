Sometimes different programs use different solutions (e.g., different hypothesis tests) for the same question, or sometimes they use a different version of the same solution.

Here we enlist some of the differences in the calculations between CogStat and other statistical programs.

## Wilcoxon signed-rank test
Many times statistical programs report W or Z as the test statistic. On the other hand, CogStat reports T (because the supporting function from [scipy calculates T](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.wilcoxon.html)).

See for example, the Wikipedia about the differences between [W or Z](https://en.wikipedia.org/wiki/Wilcoxon_signed-rank_test#Test_procedure) and [T](https://en.wikipedia.org/wiki/Wilcoxon_signed-rank_test#Original_test).
