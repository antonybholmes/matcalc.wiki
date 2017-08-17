# Filter Rows

Filter Rows allows you to extract rows from a table by matching specific ids which can either be input manually or loaded from a file.

## Instructions

1. Load a matrix.
2. Click on the **Data** tab and click on **Filter Rows**
3. In the row filter dialog, first select the column you want to filter on.
4. The list in the middle of the window shows the ids that be used for filtering.
5. Use the **Clear** button to remove all items, or select some ids and click the **Remove** button to selectively remove items.
6. In the **New row id** text box, type the ids you are interest in and click the **+** button to add them to the id list. If you do not click the **+** button, the id will not be used in the filtering.
7. If you want to load a large number of ids at once, click the **Import** button. This will read items from an Excel (xlsx) or text file and load them. It will only read the first column of a file so you should put each id on its own line.
8. Choose **Match entire cell contents** if you want ids to fully match a cell's contents, otherwise partial matching is used (the default).
9. **Find in list** controls whether you want to find items in the list.
10. **Case sensitive** controls whether you want case sensitive matching or not.
