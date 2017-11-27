## Results to compile
For most analysis preferably the following components should be compiled ([issue #27](https://github.com/cogstat/cogstat/issues/27)):

* Raw data (from version 1.5) ([issue #62](https://github.com/cogstat/cogstat/issues/62))
    * Number of valid and missing cases (from version 1.5 it is moved here from sample properties)
    * Display raw data without any additional information
* Sample properties
    * Descriptives numerically
        * Standardized effect size
    * Graph displaying the descriptives
        * Add raw data - Graph with individual data
* Population properties
    * Point and interval estimations (confidence interval or credible interval,  [issue #20]( https://github.com/cogstat/cogstat/issues/20), [issue #28]( https://github.com/cogstat/cogstat/issues/28))
        * Display them in a table: point and interval estimations are the columns, and parameters are the rows.
    * Graphs displaying the population estimations
    * Hypothesis test results with checking the appropriate assumptions
        * Hypothesis test should follow interval estimations, because most probably interval estimations can be interpreted more easily
        * Explicitly state what property/situation is tested, forming the null hypothesis possibly in everyday terms ([issue #74]( https://github.com/cogstat/cogstat/issues/74))
        * Print the main steps and reasons (variable type, assumptions, etc.) why the specific test was chosen
            * Be explicit about what belongs to the assumption check ([issue #75]( https://github.com/cogstat/cogstat/issues/75))

## Numerical results
* When relevant, results should be in APA format
* When possible, and when gives denser presentation, tables should be used

## Figures
For all ordinal data display the rank of the values, [issue #24](https://github.com/cogstat/cogstat/issues/24).

* Titles
    * All figures should have a title
    * All axes should have titles
    * For categorical/nominal axes preferably all values should be shown
* [Individual values](Displaying-individual-data)
    * When displaying individual cases, size of the signs should be proportional with the number of cases with that values
    * With repeated measure data the neighboring values should be connected