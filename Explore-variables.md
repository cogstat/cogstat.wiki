From the `Analysis` menu choose `Explore variable`, and choose the variable(s) you want to analyze, then hit OK.

* Optionally, uncheck the Frequencies, if you want to skip that analysis.
* Optionally, change the central tendency value, if your hypothesis is a different value.

The following values and graphs will be displayed:

## Raw data
* Number of valid and missing cases
* Raw data on a [dot plot](https://en.wikipedia.org/wiki/Dot_plot_(statistics))

### Frequencies

Table of all values in the variable with the following details:
* Value
* Frequency
* Relative frequency (percentage of that value of all cases)
* Cumulative frequency
* Cumulative relative frequency

## Sample properties
### Distribution
For interval data |For ordinal data |For nominal data
-----|------|------
Combined graph of histogram, individual data on x axes and [box plot](https://en.wikipedia.org/wiki/Box_plot)|Combined graph of histogram, individual data on x axes and [box plot](https://en.wikipedia.org/wiki/Box_plot) of [the order of the values](Displaying-ordinal-and-nominal-data)|[Histogram](https://en.wikipedia.org/wiki/Histogram)

In current box plots whiskers show the whole range. If whiskers are larger than 1.5 times the [interquartile range](https://en.wikipedia.org/wiki/Interquartile_range), then outliers will be displayed, and whiskers will be shortened.

### Descriptives

For interval data|For ordinal data|For nominal data
-----|------|-----
Mean|
[Standard deviation](Differences-in-calculations-between-CogStat-and-other-programs#standard-deviation-of-the-sample)|
[Skewness](https://en.wikipedia.org/wiki/Skewness)|
[Kurtosis](https://en.wikipedia.org/wiki/Kurtosis)|
[Median](https://en.wikipedia.org/wiki/Median)|Median|
[Range](https://en.wikipedia.org/wiki/Range_(statistics))|[Minimum and maximum](Differences-in-calculations-between-CogStat-and-other-programs#range-for-ordinal-variables)|

## Population properties
### Normality
Only for interval variables.
* [Shapiro-Wilk test](https://en.wikipedia.org/wiki/Shapiro%E2%80%93Wilk_test)
* Histogram with normal distribution (normal distribution has the same average and standard deviation as the data)
* [Q-Q plot](https://en.wikipedia.org/wiki/Q%E2%80%93Q_plot)

### Testing [central tendency](https://en.wikipedia.org/wiki/Central_tendency)
Only for interval and ordinal variables.

(Normality check is available from version 1.5)

For normal interval data|For ordinal data and for non-normal interval data
-----|------
[One-sample t-test](https://en.wikipedia.org/wiki/Student%27s_t-test#One-sample_t-test)|[Wilcoxon signed-rank test](https://en.wikipedia.org/wiki/Wilcoxon_signed-rank_test) (see [CogStat specific](Differences-in-calculations-between-CogStat-and-other-programs#wilcoxon-signed-rank-test) details)
Mean and confidence interval|Median
Graph with mean and confidence interval|Graph with median
