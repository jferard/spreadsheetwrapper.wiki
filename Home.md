## Introduction
Spreadsheetwrapper aims two goals:

1. Give a unique API to generate Calc and Excel files.
2. Give a unique API over different Calc/Excel existing APIs.

Meaning that, with the same code, you can:

1. Switch from Excel to Calc input/output files
2. Switch from jxl to poi, or odfdom to jopendocument, or...

## Use cases
* You need to create both Excel a Calc files, depending on an option. You can use one code except for a single line to switch from spreadsheetwrapper/poi to spreadsheetwrapper/simpleodf.
* You have to merge new code with legacy code based on jxl, and you have to limit the dependencies. The new code will use spreadsheetwrapper/jxl, and when you get rid of the legacy code, you simplty switch from spreadsheetwrapper/jxl to spreadsheetwrapper/poi.

## And now...
Look at the [Quick start](https://github.com/jferard/spreadsheetwrapper/wiki/Quick-start)