## Python language
* CogStat is written in Python 3
    * Because it is a free, high level general language, that is becoming more popular among scientist and also its statistical modules are improving
    * When appropriate function is not available in Python, R is used occasionally (at this point, all R parts have been removed, but in future versions we're ready to include them again if a required procedure is not available in Python, and if we don't want to implement it)

## Python packages used by CogStat
* pandas - handling the data
* statsmodels - for most of the statistical calculations
* numpy, scipy.stats - for some other statistical calculations
* rpy - for R-Python connection
* matplotlib - for most of the graphs
* PyQT (qt5) - for the GUI
* python-bidi - for RTL languages displaying matplotlib labels

## Main modules of CogStat

* cogstat.py - main module, handles the data and chooses the relevant results
* cogstat_stat.py - creates graphs and strings of the statistical analysis
* cogstat_stat_num.py - statistical functions that are not available in other Python modules
* cogstat_gui.py - well, the GUI, except the dialogs
* cogstat_dialogs.py - dialog handling for the GUI
* cogstat_util.py - various functions used in several modules

Some additional details are partly available in the code comments and docs.

Many part of the code needs refactoring, partly because in former phases of the development the technical solutions changed a lot.