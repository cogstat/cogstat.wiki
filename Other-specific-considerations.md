### Names of the measurement levels

Usually **nominal** and **ordinal** terms are used for these two measurement levels.

However, for a third level _interval_, _scale_ (e.g., in SPSS) or _continuous_ (e.g. in jamovi) terms are also used. CogStat uses the **interval** term.
* Scale is not recommended, because it might be ambiguous, also noting the meaning of [measurement tools](https://en.wikipedia.org/wiki/Scale_(social_sciences)).
* Continuous is imprecise, because there could be interval scales that are discrete. In fact, the term is orthogonal to the measurement level, even if the two dimensions correlate.
* There are _ratio_ level variables, but in practice they are usually handled as interval variables, and CogStat (similar to other statistical software packages) does not offer ratio-specific statistical calculations.

### Using "ordinal" information for interval variables

CogStat calculates some statistics for interval variables that are seemingly ordinal statistics, e.g., median or Spearman correlation coefficient. This is appropriate, because first, a variable can be handled as a lower measurement level variable, e.g., an interval variable can be handled as an ordinal or nominal variable, although in those cases we drop some part of the information the data include. Second, ordinal statistics have some attractive features, such as not sensitive to outliers, not sensitive to violation of normality, etc.
