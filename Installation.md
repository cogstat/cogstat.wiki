### Install CogStat on Windows

1. If you update from a previous version, uninstall the previous CogStat first (uninstall is available in the Start menu).
1. [Download the installer](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.exe file), and run it.
1. After the installation, CogStat is available from the Start menu.

Note that CogStat uses R for a few functions that are not available in this version. To have access to all functions, you can either try CogStat on Linux (see below) or you can use the Jupyter Notebook version and install your R, although the latter method requires more technical knowledge.

#### Install CogStat for Jupyter Notebook on Windows

If you don't know what the [Jupyter Notebook](Jupyter-Notebook) is, then install the version above. (Or learn the basics of [Python computer programming language](https://www.python.org/) and [Jupyter Notebook](https://jupyter.org/) and get back then.)

1. Download and install your Python distribution
    * See the required Python modules below in the Linux installation part.
2. [Download the CogStat Python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file), and install it (you can use pip, for example).
3. Now you can use [CogStat in your Jupyter Notebook](Jupyter-Notebook).

### Install and use CogStat on Linux

At the moment we don't have a simple installer for Linux.

Follow these steps to install CogStat on Linux:
1. Install the required packages
    * On a Debian or on an Ubuntu based distribution you can use the command line: `sudo apt-get install python2.7 python-numpy python-pandas python-scipy python-statsmodels python-matplotlib python-qt4 r-base python-rpy2 r-cran-car python-tk ipython-notebook`
        * Or you can install the packages with any graphical package manager.
        * Some of these packages might be already on your system.
        * On other distributions the package names might differ.
    * For SPSS import, install savReaderWriter: `pip install savReaderWriter`.
        * You may need to install the `python-pip` package to use `pip`.
    * If you use RTL language (e.g., Hebrew or Farsi), install python-bidi package: `easy_install python-bidi`
        * You may need to install the `python-setuptools` package to use `easy_install`.
2. If you update CogStat, remove the previous version first.
    * On a Debian or an Ubuntu based distribution use the command line: `sudo pip uninstall cogstat`
    * You may need to install the `python-pip` package to use `pip`.
3. [Download the CogStat python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file), and install it:
    * On a Debian or an Ubuntu based distribution use the command line: `sudo pip install cogstat-version.tar.gz ` (use the version number of your downloaded file).
    * You may need to install the `python-pip` package to use `pip`.
4. Run CogStat
    * If you want to run the GUI, run this line from the command line or from your application starter: `python -c 'from cogstat import cogstat_gui; cogstat_gui.main()'`. You can create a shortcut for it, too.
    * If you want to use [CogStat in your Jupyter Notebook](Jupyter-Notebook), it is already available.
 
### Install CogStat on Mac

At the moment we don't have a simple installer for OS X.

Unfortunately, at the moment we don't even have a simple step-by-step instruction for installing CogStat for OS X. All we can say now is that you can install Python (or use the preinstalled version), then download the CogStat python package, and install it (e.g., with pip), install other packages that are reported to be missing (e.g., pyqt, which could be a bit complicated) and run CogStat from source (as seen in the Linux version). See the similar procedure in the Linux section. (Contact us, if you need a more detailed step-by-step working instruction.)

After installation, [Jupyter Notebook](Jupyter-Notebook) version of CogStat is already available on Mac.