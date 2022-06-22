### Install and use CogStat on Windows

1. If you update from a previous version, uninstall the previous CogStat first (uninstall is available in the Start menu). Parallel installed versions may not work.
1. [Download the installer](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.exe file), and run it.
    - The installer is not signed at the moment. Your operating system or your anti-virus package may warn you about this.
1. After the installation, CogStat is available from the Start menu.

#### Install CogStat for Jupyter Notebook on Windows

If you don't know what the [Jupyter Notebook](Jupyter-Notebook) is, then install the regular version. Otherwise follow these steps:

1. Download and install your favorite Python distribution (e.g. [WinPython](https://winpython.github.io/) or [Anaconda](https://www.anaconda.com/))
2. [Download the CogStat Python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file), and install it: `pip install cogstat-version.tar.gz` (use the version number of your downloaded file).
    - Anaconda users should use the Anaconda prompt for the installation.
3. Now you can use [CogStat in Jupyter Notebook](Jupyter-Notebook).

***

### Install and use CogStat on Mac

**New! Installer for Mac (beta).**
1. [Download the installer](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.dmg file), and install the software.
    - The installer is not signed at the moment. Your operating system or your anti-virus package may warn you about this. Find more information about how to install such packages [here](https://support.apple.com/en-gb/guide/mac-help/mh40616/mac), if you have issues with those warnings.
1. After the installation, CogStat is available to run on your system.

[Contact us](Contact-us), if you experienced any issue during the installation.

#### Alternatively, run CogStat from source

If you want to run CogStat from source, follow these steps to install and run CogStat:

0. Note that these instructions may not work for older macOS versions. Most probably you need at least macOS 10.13.
1. Install some of the required packages (you may skip this part, if you update your CogStat, and have already run this before).
    * Open a terminal
        * Press Command+Space, type Terminal and press the enter key.
    * Install brew
        * Type `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` and hit enter.
    * Install a new Python 3 and the PyQt Python module
        * Type `brew install python3` and hit enter.
        * Type `brew install pyqt5` and hit enter.
2. [Download the CogStat python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file) and install CogStat together with some additional modules.
    * Download the tar.gz cogstat file, and save it to the Downloads folder.
        * If you downloaded the install file multiple times, the filename may include an extra number, like `-2`. Remove that extra number before installing the package, otherwise the pip may be confused and will not be able to install the package.
    * Type `pip3 install Downloads/cogstat-version.tar.gz --user` (use the version number of your downloaded file) and hit enter.
        * This may take some time depending on the speed of your internet connection.
3. Run CogStat 
    * Type `python3 -c 'from cogstat import cogstat_gui; cogstat_gui.main()'` and hit enter.
    * If you want to use [CogStat in Jupyter Notebook](Jupyter-Notebook), it is already available.

[Contact us](Contact-us), if you cannot complete the installation following this instruction.

***

### Install and use CogStat on Linux

At the moment we don't have a simple installer for Linux.

Follow these steps to install and run CogStat on Linux:
<!--
1. Install some required packages (you may skip this part, if you update your CogStat, and have already run this before)
    * On a Debian or on an Ubuntu based distribution you can use the command line:
        * `sudo apt-get install python3 python3-tk python3-pip python3-notebook python3-setuptools`
        * Alternatively, you can install these packages with any graphical package manager.
        * Some of these packages may be already on your system.
        * On other distributions the package names may differ.
-->
1. [Download the CogStat python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file), and install it:
    * On a Debian or an Ubuntu based distribution use the command line: `sudo pip3 install cogstat-version.tar.gz` (use the version number of your downloaded file).
2. Run CogStat
    * If you want to run the GUI, run this line from the command line or from your application starter: `python3 -c 'from cogstat import cogstat_gui; cogstat_gui.main()'`.
        * Alternatively, you can add the command above to your menu via the menu editor of your desktop environment, or you can create a shortcut for the command too. If you need an icon, you can download it from [here](https://github.com/cogstat/cogstat/tree/master/cogstat/resources).
    * If you want to use [CogStat in Jupyter Notebook](Jupyter-Notebook), it is already available.

***

### Install CogStat in your existing Python installation or use it in Jupyter Notebook

1. [Download the CogStat python package](https://docs.google.com/forms/d/1xZ3Ma-F1ScKjQYNTTBAljqQMOzSNVYaU19fvLQgdtaM/viewform?usp=send_form) (.tar.gz file)
2. Install it. The method may depend on your system, choose one of these:
    * Use pip: `pip3 install cogstat-version.tar.gz` (use the version number of your downloaded file)
    * Or Anaconda users should use the Anaconda prompt for the installation.
3. Run CogStat with the graphical user interface:
    * (New in v2.3) Type in your console: `python3 -m cogstat`
    * (New in v2.3) Or type in your console: `cogstat`
4. Or use [CogStat in Jupyter Notebook](Jupyter-Notebook).
    * After installation, CogStat is available to use in Jupyter Notebook
