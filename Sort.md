# Sort

The Sort module allows a table to be sorted column wise. Multiple sorts can be chained together if you want to sort by one column and the sub-sort by another column.

## Instructions

1. Load a matrix.
2. Click on the **Data** tab and the **Sort** button. You do not have to specify a column of interest, although if you do, the sort dialog will automatically default to your column of interest to save you having to do this.
3. Create the sort levels you want and click **OK**.
4. A sorted version of your matrix will be created.

## Sort Levels

A sort level describes a column to be sorted and whether the values should be in ascending or descending order. Values are grouped together by a common id and then the ids sorted and the rows associated with the sorted ids are output.

Sort levels are hierarchical, therefore after a matrix has been sorted by one level, the next level will sort within each id block created by its parent level.

* Use the **Add Level** button to add a new level to your search.
* Use the **Clear** button to remove all levels.
* Use the individual **Delete** buttons next to each level to remove a specific level.

