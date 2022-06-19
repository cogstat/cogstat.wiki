### 1. Make sure it is a bug
Check the appropriate part(s) of the [user documentation](Documentation-for-users) whether the thing you consider to be a bug is actually the intended behavior.

### 2. Check if the bug was already reported
You can search some key terms to find whether your bug was already reported in the [Issues page](https://github.com/cogstat/cogstat/issues) or on the [Discussions forum](https://github.com/cogstat/cogstat/discussions).

If you found that your bug has been already reported, you can :+1: the first comment (you need a [free-to-register](https://github.com/join) github account to do this), denoting that the bug also affects you. More votes for the bug mean faster fix.

### 3. Report the bug
You need a [free-to-register](https://github.com/join) github account to report a bug.

If the bug was not reported yet, then, in the [Issues page](https://github.com/cogstat/cogstat/issues), click on the New issue button in the upper right corner, or, in the [Discussions forum](https://github.com/cogstat/cogstat/discussions) click on the New discussion button on the right.
Specify the following pieces of information:
1. What did you want to do?
2. What steps should be followed if someone would want to replicate the bug? This is essential: if we cannot replicate your bug, it is very hard to fix it.
    * If the bug happens only with a specific data file, attach the file to your bug report. **Ensure that the file does not contain any sensitive data (i.e., personal data of the participants)!**
3. What did happen? What did you expect to happen? If necessary, attach a screenshot.
4. Specify your system by going to the `CogStat > Diagnosis information` menu, and paste the output of the command to your bug report. Optionally delete any sensitive data from your diagnosis information (probably your path).

#### 3.1. Send optional technical details
**Optional.** Send the technical error message of the software. Here's how you can do this on Windows:

* Find CogStat in the Start menu, right click on it, More > Open file location.
* In the new CogStat folder, right click on CogStat x.x.x > Properties
* In the new CogStat properties window, choose Shortcut tab, find the Target field, and you'll find something like this: "C:\Program Files (x86)\CogStat\pythonw.exe" "C:\Program Files (x86)\CogStat\run_cogstat.py"
* Rewrite the word `pythonw.exe` to `python.exe` (i.e., remove the w at the end of the python), then click OK. Provide administrator permission by clicking on Continue in the warning window.
* (Re)start CogStat, and a black window will also appear. In CogStat, run the analysis that works incorrectly and, from the black window, copy the messages and include those messages in your report. Remember to remove any sensitive data from the copied text.
* After getting the error messages, with the same steps above rewrite `python.exe` to `pythonw.exe`, so that the black window will not be started every time you start CogStat.
