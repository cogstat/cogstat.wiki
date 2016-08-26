CogStat is designed not to manipulate data, but only to run the statistical analysis. We suggest to use a spreadsheet software (e.g., [LibreOffice Calc](http://www.libreoffice.org/) or Microsoft Excel) to store and manipulate data, and also to run basic analysis. Spreadsheet software are very powerful for data manipulation and they are surprisingly appropriate for simple (and sometimes for more complex) statistical analysis.

* Data can be imported with clipboard: copy the data in the spreadsheet software and paste it in the CogStat.
    * Precision of the copied data depend on how the numbers were displayed in the spreadsheet, so change it according to your need. CogStat handles precision automatically after importing the data, e.g., means are displayed with the precision of the raw data.
* Or you can save your spreadsheet data as .csv file, and open it in CogStat. (See below how to export your data.)

Unicode characters are not supported at the moment (https://github.com/cogstat/cogstat/issues/10).

## How the data should look like in your spreadsheet software?

For example, 

id|	Gender|	IQ 
---|---|---
nom|	nom|	int
lcf|	1|	96 
gok|	1|	121 
tf|	2|	118
trs|	1|	128
rs|	2|	99 

* Like in any statistical software, rows should be the cases, and columns should be the variables.
* First row should include the names.
   * Variables with missing names will be named as Unnamed: 0, Unnamed: 1, etc.
   * If the entire name row is missing, the first row will be understood as names anyway.
   * Different variables cannot have the same names. If variables with the same names are found, then they will be renamed.
* Second row optionally includes the measurement level of the variables.
    * This is essential, as CogStat uses this information for the automatic selection of calculations.
    * Use `nom`, `ord` and `int` for nominal, ordinal and interval variables. If any other word is in that row, then CogStat considers the row as values.
    * If measurement level row is not given, then CogStat sets the variables as unk (unknown). Mostly these variables will be handled as interval variables. Thus, if you have ordinal or nominal numerical variable, set the measurement levels, otherwise incorrect results will be calculated.
    * String variables will be set to nominal, no matter what measurement level was given formerly.
* Values of the data.
    * For missing value leave the cell empty, or write `nan`.

## How to save spreadsheets as csv files?


* In [LibreOffice Calc](https://help.libreoffice.org/Calc/Importing_and_Exporting_CSV_Files)
    * File > Save as...
    * Format: Text CSV (.csv), Edit filter settings on
    * Field delimiter: {Tab}, Text delimiter: "
* In Microsoft Excel
    * File > Save as > Text (Tab delimited)
* In Google Spreadsheet
    * File > Download as > Plain text
* In Gnumeric
    * File > Save as
    * File Type: Text (configurable)
    * Separator: Tab, Quote character: "
