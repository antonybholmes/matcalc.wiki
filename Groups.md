# Groups

Groups allow columns or rows of a matrix to be grouped together, for example to describe different phenotypes in an expression matrix. Many of MatCalc's tools, such as a T-test, require groups to be defined so that they know what columns to compare.

Grouping is based on row and column names.


## Instructions

### Creating a group by selecting columns

You can create a group by simply selecting columns in a matrix.

1. Load an expression matrix, making sure the matrix has a header.
2. Select the the columns in the group using <ctrl> + mouse clicks to select multiple columns.
3. Click on the **Add Group** button.
4. Enter a group name.
5. Enter search terms to match your columns of interest. See [Search terms](#markdown-header-search-terms) for more details on creating groups.
6. Select a color.
7. Choose **OK**. If successful, your group will be created and will be listed in the groups panel showing you the columns it matches.


### Creating a group from a file of search terms

You can create a group using a list of names or search terms in a file, perhaps from an already curated list.

1. Load an expression matrix, making sure the matrix has a header.
2. Click on the **Add group** button.
4. Enter a group name.
5. Click on the load button next to the search terms box. See [Search terms](#markdown-header-search-terms) for more details on creating groups.
6. You can load a series of terms from a text or Excel file where the first line is a header that is ignored and then the first column of each row will be loaded in the search terms box.
7. Select a color.
8. Choose **OK**. If successful, your group will be created and will be listed in the groups panel showing you the columns it matches.

### Deleting groups

1. Select the groups you want to delete. Use the **<ctrl>** key for multiple selections with the mouse.
2. Click on the **Remove groups** button to remove the selected groups.

### Saving groups

1. Groups can be saved for reuse. Groups are saved in an easy to parse JSON format with the extension **grpj**.
2. Select **Save groups** button.
3. Choose a location to save the groups file.


### Loading groups

1. Choose the **Load groups** button.
2. Select a groups file (**grpj**).
3. Choose **OK** to load the groups.


# Search Terms

* Groups are defined by a set of search terms to look for in the header of a matrix. Search terms can be the exact names of the columns or else partial matches and regular expressions to match multiple columns with one name. For example, if you have two columns called **Phen_1** and **Phen_2**, they can be matched with the single term **Phen**.
* Multiple search terms can be separated by commas.
* By default search terms are automatically converted to regular expressions. If you want to enter a regular expression directly, you may do so, but check the **Regular expression** option, otherwise the regular expression may be altered.

