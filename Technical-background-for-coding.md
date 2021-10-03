## Python language
* CogStat is written in Python 3 (and when needed, in R)
    * Python is used, because it is a free, high level, general language, that is becoming more popular among scientist and also its statistical modules are improving
    * When appropriate function is not available in Python, R is used occasionally (at this point, all R parts have been removed, but in future versions we're ready to include them again if a required procedure is not available in Python, and if we don't want to implement it)

## Main Python packages used by CogStat
* pandas - handling the data
* statsmodels - for most of the statistical calculations
* numpy, scipy.stats, pingouin - for some other statistical calculations
* matplotlib - for most of the graphs
* PyQT (qt5) - for the GUI

## Main modules of CogStat

* Core analysis functions
  * cogstat.py - main module, handles the data and compiles the relevant results; it calls cogstat_*.py core submodules to compile the results
  * cogstat_stat.py - creates result strings of the statistical analysis
  * cogstat_chart.py - creates graphs
  * cogstat_hyp_test.py - creates strings for the hypothesis tests and the power analyses
  * cogstat_stat_num.py - statistical calculations (as functions) that are not available in other Python modules
* GUI
  * cogstat_gui.py - the GUI, except the dialogs, it calls cogstat.py methods
  * cogstat_dialogs.py - dialog handling for the GUI
    * ui folder - specific dialogs in Qt5Designer .ui files and the corresponding .py files
* Other
  * cogstat_config.py - various settings
  * cogstat_util.py - various functions used in several modules
  * test/test_stat.py - tests for the statistical functions

See additional details in the code docstrings of the modules, functions, classes, and methods, and in the comments of the code.

Many part of the code needs refactoring, partly because in former phases of the development the technical and the conceptual/statistical solutions changed a lot.

## Adding new functions

When adding new functions it should include:
* Implementing the new function in the core analysis part - appropriate method in the cogstat.py file
* [GUI](Considerations-for-the-GUI) for the function if relevant
* Unit tests for the function
    * Validation of the results, see the test/test_stat.py docstring
* Documentation for the wiki and for the Jupyter notebook

## Docstrings

* We mostly (will) use [NumPy style](https://numpy.org/doc/stable/docs/howto_document.html) docstrings (see also the [pandas](https://pandas.pydata.org/pandas-docs/stable/development/contributing_docstring.html) guide)
* API documentation is built with [pdoc](https://pdoc3.github.io/pdoc/doc/pdoc/)
