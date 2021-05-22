## Building the Windows installer

### Ingredients
This is not a virtual environment-based solution yet. Python installation should be fresh and no other Python components should be available for that Python installation (e.g., Roaming folder).
- Python
  - Download Python
    - https://www.python.org/downloads/windows/
    - As of CogStat 2.1 use Python 3.8 (minimal version for CogStat 2.1 is Python 3.6)
    - Use the 64 bit version. As of CS 2.1, pyreader runs only on the 64 bit version. Otherwise the 32 bit version could have been fine.
  - Install Python
    - Check "Add Python to environment variables"
- CogStat
  - Copy CogStat source
- Install required Python modules
  - `pip install -r path_to_cogstat_source\requirements.txt`
  - Resolve Win 8.1 PyQt5 issue ([issue 160](https://github.com/cogstat/cogstat/issues/160))
- InnoSetup
  - https://jrsoftware.org/isinfo.php
  - If some CogStat languages are not included in the default language set of InnoSetup (C:\Program Files (x86)\Inno Setup 6\Languages\), you can download additional languages from here: https://www.jrsoftware.org/files/istrans/ and copy them to C:\Program Files (x86)\Inno Setup 6\Languages\ folder

### Tests
- Test if CogStat can be run from source:
  - `python path_to_cogStat_source\run_cogstat_gui.py`
- Run automatic tests:
  - `python path_to_cogStat_source\test_stat.py`

### Installer
- Make installer
  - Open .iss with InnoSetup
  - If needed, modify .iss, and add modifications to github
  - Build > Compile
- Test installer
  - Install CogStat and run it

## Building the Mac Installer

Coming soon...