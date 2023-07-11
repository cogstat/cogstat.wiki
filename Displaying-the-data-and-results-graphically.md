CogStat creates charts for various aspects of the data and results automatically. There are specific considerations on how these charts are created:

* [Individual data](Displaying-individual-data) are displayed in the raw data charts and the sample charts
* For [repeated measures data]()Displaying-individual-data-in-repeated-measures-variables, the connection between the same case's values are also displayed
* [Ordinal and nominal variables](Displaying-ordinal-and-nominal-data) are handled distinctively
* [Within-subject and between-subject information](Display-within-subject-and-between-subject-information-when-comparing-variables) can be displayed flexibly
* Box plots display the minimum and maximum values too
    * In CogStat, whiskers of [box plots](https://en.wikipedia.org/wiki/Box_plot) represent the minimum and maximum values. Up to v1.7, in line with some other analysis software, CogStat used the [Tukey boxplot](https://en.wikipedia.org/wiki/Box_plot#Variations) where the whiskers cannot be larger than the than 1.5 times the [interquartile range](https://en.wikipedia.org/wiki/Interquartile_range). The minimum-maximum solution is more in line with the idea that the charts should show the information the analysis relies on.

## Chart theme

The look of the charts can be changed: color themes, font sizes, etc. You can choose from preset themes.

The image format of the charts can be set in the [`CogStat > Preferences...`](CogStat-settings#chart-theme) menu.

See some examples of how those themes may look like [here](https://matplotlib.org/gallery/style_sheets/style_sheets_reference.html). Note that some features of the themes may be overwritten by CogStat to have a reasonable output. In other words, some details of the chart will not look like in the theme list above. These features include how dashed and dotted lines look like, a few colors (to make sure that [the axes look fine](Displaying-ordinal-and-nominal-data)) some of the font sizes (to make sure that some fonts are not too large).

## Image format

(New in v2.4)

The image format of the charts can be set in the [`CogStat > Preferences...`](CogStat-settings#image-format) menu.

The charts can be displayed in png and svg format. The svg format is always sharp, no matter what zooming one uses, while the png format may require less memory when there are many details in the images (mostly for large sample sizes when the individual data are displayed). The svg format later can be reformatted (e.g., changing the colors) in other image manipulation software - see below.

## Modifying the charts

In some analyses, some fundamental parts of the charts can be changes (e.g., click the `Display options...` button in several analysis dialogs).

To change the overall style of the charts, change the Chart theme in the Preferences (see above).

If you're not satisfied with the given themes, and want to modify further elements of the charts, then you may use the svg image format (see above), and then your chart can be edited in image manipulation software packages. For example, in [LibreOffice](https://www.libreoffice.org/), 
* after you copied the chart from CogStat to Writer to your report, 
* copy the chart again from Writer, open a Draw window (`File > New > Drawing`), and paste your chart, 
* right-click on the chart, choose `Break`,
* modify the required components and properties of the chart,
* and when you're satisfied with the result, select the whole chart (e.g., if you don't have anything else in the Draw document, then `Edit > Select all`), copy from Draw, and paste to Writer.