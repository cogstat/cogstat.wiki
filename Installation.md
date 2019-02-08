### Install CogStat on Windows

1. If you update from a previous version, uninstall the previous CogStat first (uninstall is available in the Start menu).
1. [Download the installer](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.exe file), and run it.
1. After the installation, CogStat is available from the Start menu.

Note that CogStat uses R for a few functions that are not available in this version. To have access to all functions, you can either try CogStat on Linux (see below) or you can use the Jupyter Notebook version and install your R, although the latter method requires more technical knowledge.

#### Install CogStat for Jupyter Notebook on Windows

If you don't know what the [Jupyter Notebook](Jupyter-Notebook) is, then install the version above. (Or learn the basics of [Python computer programming language](https://www.python.org/) and [Jupyter Notebook](https://jupyter.org/) and get back then.)

1. Download and install your Python distribution
    * See the required Python modules below in the Linux installation part.
2. [Download the CogStat Python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file), and install it: `pip install cogstat-version.tar.gz` (use the version number of your downloaded file).
3. Now you can use [CogStat in Jupyter Notebook](Jupyter-Notebook).

### Install and use CogStat on Linux

At the moment we don't have a simple installer for Linux.

Follow these steps to install CogStat on Linux:
1. Install the required packages
    * On a Debian or on an Ubuntu based distribution you can use the command line: `sudo apt-get install python2.7 python-numpy python-pandas python-scipy python-statsmodels python-matplotlib python-qt4 python-pyqt5 r-base python-rpy2 r-cran-car python-tk python-pip ipython-notebook python-setuptools`
        * You can also install the packages with any graphical package manager.
        * Some of these packages might be already on your system.
        * On other distributions the package names might differ.
    * If you use RTL language (e.g., Hebrew or Farsi), install python-bidi package: `pip install python-bidi`
2. [Download the CogStat python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file), and install it:
    * On a Debian or an Ubuntu based distribution use the command line: `sudo pip install cogstat-version.tar.gz` (use the version number of your downloaded file).
3. Run CogStat
    * If you want to run the GUI, run this line from the command line or from your application starter: `python -c 'from cogstat import cogstat_gui; cogstat_gui.main()'`. You can create a shortcut for it, too.
    * If you want to use [CogStat in Jupyter Notebook](Jupyter-Notebook), it is already available.
 
### Install and use CogStat on Mac

At the moment we don't have a simple installer for OS X.

From CogStat version 1.8 you might follow these steps:
1. Install the required packages
    * Open a terminal
        * Press Command+Space, type Terminal and press the enter key.
    * Install brew
        * Type `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` and hit enter.
    * Install a new Python 2 and the PyQt Python module
        * Type `brew install python2` and hit enter.
        * Type `brew install pyqt` and hit enter.
2. [Download the CogStat python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file) and install CogStat together with some additional modules.
    * Download the tar.gz cogstat file, and save it to the Downloads folder.
    * Type `pip install Downloads/cogstat-version.tar.gz` (use the version number of your downloaded file) and hit enter.
3. Run CogStat 
    * Type `python -c 'from cogstat import cogstat_gui; cogstat_gui.main()'` and hit enter.
    * If you want to use [CogStat in Jupyter Notebook](Jupyter-Notebook), it is already available.

(Contact us, if you see errors when following this instruction.)

