# Duplicate Rows

Duplicate Rows will take a column and scan each cell for multiple values separated by a configurable delimiter, for example **chr1;chr2** would be separated into **chr1** and **chr2** if the delimiter was **;**. If multiple values are found, the row will be duplicated to match the number of values and the cell in each of the new rows will contain one of the multiple values in the same order as they appeared in the original matrix.

## Instructions

1. Load a matrix.
2. Select a column to duplicate on.
3. Change to the **Data** tool bar and click on **Duplicate**.
4. In the **Delimiter** field, enter the character or text you want to use a delimiter. Common values include  the comma (**,**), semi-colon (**;**), and triple dash (**///**).
5. Click **OK** to create an expanded version of your matrix with duplicated rows.