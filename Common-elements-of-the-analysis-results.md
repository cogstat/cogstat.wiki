# Raw data, sample properties and population properties

In most analyses the results are divided into three sections:

* **Raw data.** This part displays the individual values without any further information. This is useful to get an impression of your data without any statistical aid, and check if the data have some [unexpected properties](Displaying-individual-data) (e.g., unexpected distribution, outliers, etc.). Also, you'll find the number of valid cases here.

* **Sample properties.** Some summary statistics of your data both in numerical and in graphical forms. Occasionally you'll find effect sizes here, too (expect more to come in the next releases).
    * Strictly speaking, these are [descriptive statistics](https://en.wikipedia.org/wiki/Descriptive_statistics), and in very rare cases, when you measure the whole population, these results show the population properties as well.

* **Population properties.** Be aware that these results are always speculations, because no one really knows what population your sample comes from. These are just some reasonable guesses. You'll find the population parameters here both numerically and graphically, and the hypothesis tests.
    * Strictly speaking, these are [inferential statistics](https://en.wikipedia.org/wiki/Statistical_inference), and in very rare cases, when you measure the whole population, these results could be just ignored.
    * In some cases before a hypothesis test is run, **sensitivity power analysis** is given. In a sensitivity power analysis the question is what is the minimal effect size that would provide appropriate power with the given alpha level and sample size. In other words, in the current analysis what is the minimal effect size that can be shown with appropriate power? Yet in other words, what is the minimal effect size where the null hypothesis probably can be rejected (i.e., the test will be significant) if the effect is really present. The list of hypothesis tests for which sensitivity power analysis is available can be found [here](https://github.com/cogstat/cogstat/issues/120#issuecomment-602016775).

Find some more (technical) information about these parts in the [development documentation](https://github.com/cogstat/cogstat/wiki/How-to-compile-the-results%3F#results-to-compile).

# Axes of the charts

In CogStat in most cases the [axes style](Displaying-ordinal-and-nominal-data) reflects the measurement level of that variable:

* For interval variables the axes are solid.
* For ordinal variables the axes are dashed.
* For nominal variables the axes are dotted.