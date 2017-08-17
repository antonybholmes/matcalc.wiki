# Search Column

Search Column annotates columns matching search terms so you can quickly and easily filter the table for
matching terms. The tool does not change the dimensions of the matrix.

## Instructions

1. Load a matrix. You cannot search through annotation columns so your column of interest must be in the core matrix.
2. Select a column that you want to search in.
3. Click on the **Data** tab and choose **Search Column**.
4. In the **Search for** box, enter the terms you are interested in finding, one per line.
5. Choose the matching options you want.
6. Choose **OK**.
7. A copy of the matrix will be created with two extra columns: **Number Of Matches** to tell you how many of the search terms were found in each row of the column, and **Matches** to tell you which search terms matched  (in a semi-colon separated list.)

## Matching Options

| Matching Option            | Description |
| -------------------------- |-------------|
| Match In List              | If checked, will search for terms within the matrix (default behavior.) Unchecking this will invert the search and annotate rows not containing your search terms. |
| Match entire cell contents | If enabled, will find rows that exactly match your search terms. If unchecked, will look for partial matches of each search term.      |
| Case sensitive             | If checked, matches are case sensitive. |