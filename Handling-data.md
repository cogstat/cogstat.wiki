## Storing and manipulating your data.

CogStat is designed not to edit data, but only to run the statistical analysis. You must store and edit your data in other software package, and import your data to CogStat.

* One option to to store and edit data is to use a **spreadsheet program** (e.g., [LibreOffice Calc](http://www.libreoffice.org/) or Microsoft Excel), where basic analyses and data manipulations can also be performed. Spreadsheet packages are very powerful for data manipulation and they are also surprisingly appropriate for simple (and sometimes for more complex) statistical analysis.
* Also, you can use various **statistical packages** to manipulate your data and store it in various file formats. This can be ideal if you mainly use other statistical software, but want to use the analyses available in CogStat to make your work more efficient and precise.

## Key features of the imported data

In CogStat variables have two key properties that have to be set: **their names** and **their measurement levels**. Obviously, your data file should also include the data themselves.

**Technical constraints of variable names and data values**

Only English letters, numbers and underscore characters are supported at the moment in variable names and in values. Other characters may work in some cases, but it is better to avoid those other characters in your data, because in some cases CogStat may not be able to run the analysis.

**Measurement levels**

Like in any other statistical software, variables can be nominal, ordinal and interval. (If you have ratio data, then handle it as an interval variable.)

In CogStat, it is essential to set the measurement levels because automatic data processing heavily relies on that information to decide what analyses to run.

In some software packages, you cannot set the measurement levels, and this information will not be available when you import your data. See below how CogStat will handle your data when measurement level is not available. If this causes an issue, use any other software that can handle measurement level to store with your data.

CogStat handles string variables as nominal, even if other measurement level was set in your data source. So string variables will be set to nominal, no matter what measurement level was given formerly.

If measurement level is not available, it will be set as `unk` (unkown), and for convenience reasons, in most analyses, it will be handled as interval variable. If this is not your intention, then the measurement level should be set.

## Available file formats

CogStat can import data from several file formats.

- File formats where measurement level should be set in a separate second row:
    - Excel spreadsheet .xls and .xlsx files
    - OpenDocument Spreadsheet .ods files
    - Text .csv, .txt, tsv., .dat, .log files
    - (Note that unless you use a spreadsheet software, statistical software packages will not store the measurement level in these file formats.)
- File formats where the measurement level can be set in the software (since CogStat relies on the measurement level of the variables to decide which analyses to run, it is essential to set the measurement levels of the variables and save them before loading the data to CogStat):
    - SPSS .zsav and .por files
    - JASP .jasp files
    - jamovi .omv files
- File formats where the measurement level is not available:
    - R .rdata, .rds, and .rda files
    - SAS .sas7bdat and .xpt files
    - STATA .dta files

Note that data of any other software can be imported into CogStat, when the data are exported to any of these formats.

Note that various file formats have their limitations, such as how long the variable names can be, or whether measurement level is stored in the file.

## How should the data look like in your spreadsheet software?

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

### How to save spreadsheets as csv files?

It is recommended to use the native .xls, .xlsx, or .ods file formats. Still, if you prefer to use a csv file format, this is how you can save it.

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

## How to import your data?

There are two possibilities to import your data to CogStat:

* Open your file
    * by using the `Data > Open data file...` menu, 
    * or by dragging and dropping your file to the CogStat window.
* If you use a spreadsheet software, you can copy and paste your data.
    * Precision of the copied data depend on how the numbers were displayed in the spreadsheet, so change it according to your need. CogStat handles precision automatically after importing the data, e.g., means are displayed with the precision of the raw data.
    * The decimal separator should be dot (i.e., [not comma, or other signs](https://en.wikipedia.org/wiki/Decimal_separator#/media/File:DecimalSeparator.svg)). ([This might change in later releases](https://github.com/cogstat/cogstat/issues/98).) If your spreadsheet software uses other separator than dot, change your settings to modify the separator (see how to do it in [MicroSoft Office Excel](https://support.office.com/en-us/article/change-the-character-used-to-separate-thousands-or-decimals-c093b545-71cb-4903-b205-aebb9837bd1e) or in [LibreOffice Calc](https://help.libreoffice.org/Common/Languages)).
    * Note that other statistical software ill copy only the selected data, but not the variable names and measurement levels, so copy-and-paste method is usable only with spreadsheet software.

CogStat can store only a single datasheet: When you import a new data, the previous one will not be available anymore (until you import the previous one again).