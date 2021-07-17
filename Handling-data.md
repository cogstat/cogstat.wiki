In CogStat variables have two key properties that have to be set: their names and their measurement levels.

**Technical constraints of variable names and data values.** Only English letters, numbers and underscore characters are supported at the moment in variable names and in values. Other characters may work in some cases, but it is better to avoid those other characters in your data, because in some cases CogStat may not be able to run the analysis.

**Measurement levels** Like in any other statistical software, variables can be nominal, ordinal and interval. (If you have ratio data, then handle it as an interval variable.)

In CogStat, it is essential to set the measurement levels because automatic data processing heavily relies on that information to decide what analyses to run.

CogStat handles string variables as nominal, even if other measurement level was set in your data source. So string variables will be set to nominal, no matter what measurement level was given formerly.

**Storing and manipulating your data.** CogStat is designed not to edit data, but only to run the statistical analysis.

* We suggest to use a **spreadsheet program** (e.g., [LibreOffice Calc](http://www.libreoffice.org/) or Microsoft Excel) to store and edit data, and also to run basic analysis. Spreadsheet packages are very powerful for data manipulation and they are also surprisingly appropriate for simple (and sometimes for more complex) statistical analysis.
* Also, you can use a **statistical package** to manipulate your data and store it in **SPSS .sav** file format.

## Various file formats
(New in v2.1)
CogStat can import data from several file formats:
- Excel spreadsheet .xls and xlsx files
- OpenDocument Spreadsheet .ods files
- SPSS .zsav and .por files
- JASP .jasp files
- jamovi .omv files
- R .rdata, .rds, and .rda files
- SAS .sas7bdat and .xpt files
- STATA .dta files
- Text .csv, .txt, tsv., .dat, .log files

Note that data of any other software can be imported into CogStat, when the data are exported to any of these formats.

Note that various file formats have their limitations, such as how long the variable names can be, or whether measurement level is stored in the file. We recommend to use spreadsheet software to store data for CogStat analyses, and use other file formats only if the data are already available in those formats to have a quick analysis in CogStat without additional file conversion.

# Store your data in SPSS .sav file
Note that any statistical package can be used that can export the data (together with the measurement level information) to the SPSS .sav file format.

Simply open your SPSS .sav file in CogStat (e.g., drag and drop your file to the CogStat window) and start to analyze it.

Because CogStat relies on the measurement level of the variables to decide which analyses to run, it is essential to set the measurement levels of the variables and save them in SPSS before loading the data to CogStat.

This data format could be ideal if you mainly use SPSS, but want to use the analyses available in CogStat to make your work more efficient and precise.

# Store your data in a spreadsheet software

### How should the data look like in your spreadsheet software?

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
   * Variables with missing names will be named by CogStat as Unnamed: 0, Unnamed: 1, etc.
   * If you forget to include the whole variable names row, the entire first row (first case in your data) will be handled by CogStat (erroneously) as names.
   * Different variables cannot have the same names. If variables with the same names are found, then variables with a name already in use will be renamed by CogStat.
* Second row includes the [measurement level of the variables](https://en.wikipedia.org/wiki/Level_of_measurement#Stevens's_typology).
    * Use `nom`, `ord` and `int` for nominal, ordinal and interval variables. If any other word is in that row, then CogStat considers the row as values, and measurement levels will not be recognized.
    * Although technically this is optional, this information is essential in your data, as CogStat uses it for the automatic selection of calculations.
        * If measurement level row is not given, then CogStat sets the variables as unk (unknown). Mostly these variables will be handled as interval variables. Thus, if you have ordinal or nominal numerical variable, set the measurement levels, otherwise incorrect results will be calculated.
    * When you display your data in CogStat, a `Type` row (including num and str types) are shown, these types should *not* be added to the spreadsheet file. The type row will be detected automatically when you import your data.
* All other rows include values of the data.
    * For missing value leave the cell empty, or write `nan`.
    * The decimal separator should be dot (i.e., [not comma, or other signs](https://en.wikipedia.org/wiki/Decimal_separator#/media/File:DecimalSeparator.svg)). ([This might change in later releases](https://github.com/cogstat/cogstat/issues/98).) If your spreadsheet software uses other separator than dot, change your settings to modify the separator (see how to do it in [MicroSoft Office Excel](https://support.office.com/en-us/article/change-the-character-used-to-separate-thousands-or-decimals-c093b545-71cb-4903-b205-aebb9837bd1e) or in [LibreOffice Calc](https://help.libreoffice.org/Common/Languages)).

### How to import your data from a spreadsheet software?

There are two possibilities to import your data to CogStat:
* Data can be imported with clipboard: copy the data in the spreadsheet program and paste it in CogStat.
    * Precision of the copied data depend on how the numbers were displayed in the spreadsheet, so change it according to your need. CogStat handles precision automatically after importing the data, e.g., means are displayed with the precision of the raw data.
    * Make sure that in your spreadsheet software [the decimal separator](https://en.wikipedia.org/wiki/Decimal_separator#/media/File:DecimalSeparator.svg) is set to dot to be in line with the CogStat settings.
* Or you can save your spreadsheet data as .csv file, and open it in CogStat. (See below how to save your data as csv file.)
    * CogStat can open files with `.txt`, `.log`, `.csv` or `.tsv` extensions.
    * Note that this is not a usual csv file that other statistical software packages use for export. Usual csv files include the variable names and the data, while the CogStat csv file also includes the measurement levels. So although a statistical package can export the data to csv files, the software also can store the measurement level, but it cannot export the measurement level information to the csv file. So it is not recommended to use statistical software for this purpose (unless SPSS .sav format can be used).

### How to save spreadsheets as csv files?

In the csv file the cells should be separated by tabs, and the [decimal separator](https://en.wikipedia.org/wiki/Decimal_separator#/media/File:DecimalSeparator.svg) is dot.

* In [LibreOffice Calc](https://help.libreoffice.org/Calc/Importing_and_Exporting_CSV_Files)
    * File > Save as...
    * Choose Text CSV (.csv) format, turn Edit filter settings on
    * Field delimiter: {Tab}, String delimiter: "
* In Microsoft Excel
    * File > Save as > Text (Tab delimited)
* In Google Spreadsheet
    * File > Download as > Plain text
* In Gnumeric
    * File > Save as
    * File Type: Text (configurable)
    * Separator: Tab, Quote character: "
