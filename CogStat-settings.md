Find it in the `CogStat > Preferences...` menu.

After choosing the required settings, press OK. For changing the language, restart CogStat after pressing OK.

## Language

Set the language of CogStat.

In some languages, some texts may be shown in English, when the given text has not been translated yet. ([See the percentage next to the language in the to be released version of CogStat](https://poeditor.com/projects/view?id=38161).)

If you want to use a language that not available yet, or if you want to improve the current version of your chosen language, join us to [translate CogStat](https://github.com/cogstat/cogstat/wiki/Translation).

## Chart theme

(From version 2.4, CogStat doesn't have to be restarted to apply the new theme.)

Set the look of the charts. You can choose from preset themes. See some examples of how those themes may look like [here](https://matplotlib.org/gallery/style_sheets/style_sheets_reference.html).

Note that some features of the themes may be overwritten by CogStat to have a reasonable output. In other words, some details of the chart will not look like in the theme list above. These features include how dashed and dotted lines look like, a few colors (to make sure that [the axes look fine](Displaying-ordinal-and-nominal-data)) some of the font sizes (to make sure that some fonts are not too large).

If you're not satisfied with the given themes, and want to modify the charts, then you may use the svg image format (see below), and then your chart can be edited in image manipulation software packages. For example, in [LibreOffice](https://www.libreoffice.org/), 
* after you copied the chart from CogStat to Writer to your report, 
* copy the chart again from Writer, open a Draw window (`File > New > Drawing`), and paste your chart, 
* right-click on the chart, choose `Break`,
* modify the required components and properties of the chart,
* and when you're satisfied with the result, select the whole chart (e.g., if you don't have anything else in the Draw document, then `Edit > Select all`), copy from Draw, and paste to Writer.

## Image format

(New in v2.4)

Choose an image format to be used for charts.

The charts can be displayed in png and svg format. The svg format is always sharp, no matter what zooming one uses, while the png format may require less memory when there are many details in the images (mostly for large sample sizes when the individual data are displayed). The svg format later can be reformatted (e.g., changing the colors) in other image manipulation software - see above.

## Detailed error message

(New in v2.4)

A detailed error message can be turned on or off, which is displayed when CogStat cannot perform a task.

For [error reporting](Report-a-bug), with the detailed error messages you can send more detailed information to the developers when CogStat does not work the way it is supposed to be.