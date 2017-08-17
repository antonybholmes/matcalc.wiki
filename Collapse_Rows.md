# Collapse Rows

The Collapse Rows module allows you to remove duplicate entries from a matrix using statistics to pick one representative entry per id. This module is useful for microarray and other types of data where you may have multiple entries per id (such as a gene symbol) and you wish to collapse the table so that you have a unique set of ids.

## Instructions

1. Load a numerical matrix.
2. You can only collapse a matrix with row annotations (such as gene symbol).
3. Use the column drop down to select the column you want to collapse on.
4. Choose the type of collapse you want to perform.
5. Some of the collapse methods, such as Max T-Statistic, require that you make two groups to compare. Use the group option to select the two groups of interest. For more information on creating groups, see [Creating Groups](Creating_Groups).
6. Choose **OK** to collapse the matrix. Some of the collapse methods add extra annotation to the collapsed matrix.