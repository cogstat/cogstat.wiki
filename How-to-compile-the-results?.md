## Results to compile
For most analysis preferably the following components should be compiled ([issue #27](https://github.com/cogstat/cogstat/issues/27)):

* Name of the analysis
    * The variables involved in the analysis
* Raw data ([issue #62](https://github.com/cogstat/cogstat/issues/62))
    * Number of valid and missing cases
    * Display raw data without any additional information
* Sample properties
    * Descriptives numerically
        * Add standardized effect sizes here
    * Graph displaying the descriptives
        * Add raw data - Graph with individual data
* Population properties
    * Point and interval estimations (confidence interval or credible interval,  [issue #20]( https://github.com/cogstat/cogstat/issues/20), [issue #28]( https://github.com/cogstat/cogstat/issues/28))
        * Display them in a table: point and interval estimations are the columns, and parameters are the rows.
        * Add standardized effect sizes here
    * Graphs displaying the population estimations
    * Hypothesis test results with checking the appropriate assumptions
        * Hypothesis test should follow interval estimations, because most probably interval estimations can be interpreted more easily
        * Use the following steps:
            * First, explicitly state what property/situation is tested, forming the null hypothesis possibly in everyday terms ([issue #74]( https://github.com/cogstat/cogstat/issues/74))
            * Second, specify what test will be used, or what tests could be used, depending on the assumptions. Print the main steps and reasons (variable type, assumptions, etc.) why the specific test was chosen
            * Third, if needed, run the assumption check(s). Be explicit about what belongs to the assumption check ([issue #75]( https://github.com/cogstat/cogstat/issues/75)).
            * Fourth, if assumption check was applied, summarize the assumptions and print the test name.
            * Fifth, print the test result.
            * Sixth, if post-hoc test is needed/available, print the post-hoc test name and the results.

## Numerical results
* When relevant, results should be in APA format
* When possible, and when it gives denser presentation, tables should be used

## Figures

* Titles
    * All figures should have a title
    * All axes should have titles/labels
    * For categorical/nominal axes preferably all values should be shown
* [Individual values](Displaying-individual-data)
    * Raw data and sample properties charts should include the individual values. Population properties shouldn't include the individual values.
    * When displaying individual cases, size of the signs should be proportional with the number of cases with that values
        * The value the largest sign represent should be displayed (unless it is 1)
    * With repeated measure data [the neighboring condition values should be connected](Displaying-individual-data-in-repeated-measures-variables)
* Axes
    * The axis [styles should reflect the measurement level](Displaying-ordinal-and-nominal-data) of the variable.
    * Left and bottom axis are displayed, right and top axes are not displayed
* Ordinal variables
    * For all ordinal data [display the rank of the values](Displaying-ordinal-scales), [see issue #24](https://github.com/cogstat/cogstat/issues/24)
    * See also the measurement level dependent axes
* [Styles](https://github.com/cogstat/cogstat/wiki/CogStat-settings#chart-theme)
    * All charts should follow the appropriate matplotlib style
    * A few exceptions and their justifications:
        * Dashed and dotted line styles are overwritten, because in some styles they are hard to recognize
        * Axes colors to make sure that they are visible
        * Font size to avoid too large fonts

See also the [chart related issues](https://github.com/cogstat/cogstat/labels/chart).