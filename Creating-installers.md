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

### Prerequisites

0. Open **Terminal** on Mac.

1. Install **Xcode command line tools**

`xcode-select --install`

OR Install full **Xcode**.

2. Install **Homebrew** as package manager for Mac (necessary for create-dmg):

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

3. Install **Python 3.8** with Homebrew

`brew install python@3.8`

4. Create a new folder (e.g. _cogstatroot_) in your root folder.

5. Create a virtual environment (e.g. called _'venv'_) with either **virtualenv**, **conda** or python’s own **venv** tool in the _cogstatroot_ folder.

6. Download the cogstat source code zip file from Github and extract its contents into the _cogstatroot_ folder.

7. Activate the virtual environment.
    * If you used venv or virtualenv: `source cogstatroot/venv/bin/activate`
    * If you used conda: `conda activate ~/cogstatroot/venv`

8. Install dependencies within the virtual environment as described in the requirements.txt file either with pip3 or conda.

9. Also install py2app.

### Create a Mac app bundle with py2app

0. Edit setup-mac.py with a text editor and change CFBundleVersion and CFBundleShortVersionString to the version you’re preparing (e.g. 2.1.1RC).

1. Still within your virtual environment while in your cogstatroot folder, run the following command:

`python3 setup-mac.py py2app -C`

Two new folders are created: build and dist. Dist will contain the compiled app: CogStat.app

Unfortunately, py2app doesn’t package all dependencies even if properly set up in the setup.py, you will need to explore the CogStat.app bundle with right click and selecting „Show Package Contents” and correct missing dependencies. 

1. Change python executable path
Open Cogstat.app/Contents Info.plist in a text editor and find PythonExecutable. Make sure to change the string of PythonExecutable to “@executable_path/../Resources/lib”

`    <dict>`

`        <key>PythonExecutable</key>`

`        <string>@executable_path/../Resources/lib</string>`

2. Move some dependent packages around
From within CogStat.app/Contents/Resources/lib/python3.8/ move the following folders to CogStat.app/Contents/Resources folder:
- matplotlib
- mpl-data
- PyQt5
- scipy

3. Copy from cogstat/venv/lib/site-packages to CogStat.app/Contents/Resources the following:
* _version.py
* certifi
* chardet
* configobj.py
* cycler.py
* dateutil
* idna
* kiwisolver.cpython-38-darwin.so
* littleutils
* mpl_toolkits
* outdated
* pandas
* pandas_flavor
* patsy
* PIL
* pingouin
* pyparsing.py
* pytz
* requests
* scikit_posthocs
* seaborn
* six.py
* statsmodels
* tabulate.py
* urllib3
* xarray
* zmq

4. If you run Cogstat.app now, it should start without an error.

5. Exit the virtual environment
    * venv or virtualenv: `source deactivate`
    * conda: `conda deactivate`

### Sign the app (if you have an Apple Developer paid account)

1. Create an Apple Development certificate with the organisation “com.cogstat.org.cogstat” in Xcode (if you opted for full Xcode install)
OR create the certificate in the browser (developer.apple.com) and download and add to Keychain, and edit trust settings (if you opted for Xcode command line tools only).

2. Create a copy of the Cogstat.app in a new folder within cogstatroot (e.g. cogstatroot/signedapp/), then navigate to that within the Terminal.

3. Run the following command in the new folder with the Cogstat.app copy:

`codesign --force --deep --sign "Apple Development: John Doe (SXXXXXXXXB)" CogStat.app`

4. Validate whether the signing of the app was successful:

`codesign -v --verbose=4 CogStat.app`

Expected results:

`CogStat.app: valid on disk`
`CogStat.app: satisfies its Designated Requirement`

### Package the signed app for distribution (DMG file)

1. Install create-dmg with Homebrew:

`brew install create-dmg`

2. Create a dmg file with a certain fixed window size and a dmg background image (cogstat_dmg.png) with a link to the Applications folder.

`create-dmg --background "~/cogstatroot/cogstat_dmg.png" --volname "CogStat 2.1.1RC" --volicon "~/cogstatroot/cogstat/resources/cogstat.icns" --window-pos 200 120 --window-size 600 400 --icon "CogStat.app" 200 250 --app-drop-link 400 250 "CogStat-2_1_1RC.dmg" "~/cogstatroot/signedapp/Cogstat.app"`

The resulting DMG file is a virtual disk file ready for distribution.
