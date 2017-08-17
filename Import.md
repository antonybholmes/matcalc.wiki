# Importing data

* If you load a generic text or Excel table file, MatCalc needs to know about the structure of the table so that it can separate the matrix from the headers.
* Some of the MatCalc tools require that your table has either row or column headers (or both).
* **Text columns** refers to the number of columns at the beginning of the table that contain meta data describing each row, e.g. the row name or type, but do not contain numerical data that is part of the matrix.
* You need to specify how many columns (which can be zero) are at the beginning of the file.
* If **file has header** is checked, the first row of the file will be considered the column names and will be ignored in calculations etc.
* MatCalc expects tabular data and so is designed to ignore header and comment lines present in a text file. By default it will ignore lines beginning with **#**, **@**, or **%**, but you can customize the list. Comment characters should be listed in a comma separated list (therefore the comma itself cannot be used as a comment character).
* MatCalc will attempt to guess the delimiter if you load a text file. Use the drop down to select the appropriate delimiter.
* If you load a text file, MatCalc will attempt to guess how many text columns you have, but you may need to adjust this. It will not guess if you load an Excel file.