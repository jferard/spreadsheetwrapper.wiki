# Limitations
The limitations of the wrappers are :

## ODF Toolkit Odfdom API wrapper
* Add sheet to the document : only at the last position.

## ODF Toolkit Simple API wrapper
None

## Simple ODS wrapper
* A lot of limitations !

TODO : details.

## JOpenDocument 1.2 & 1.3 wrapper
None

## JExcel API wrapper
* Document creation : can't create document (empty or read) with no destination. That means no "save as"...
* Formula : can't set an incorrect formula
* Rows and columns : Excel limitations (65536 rows and 256 columns)

## POI wrapper
* Formula : can't set an incorrect formula
* Rows and columns : Excel limitations (65536 rows and 256 columns)