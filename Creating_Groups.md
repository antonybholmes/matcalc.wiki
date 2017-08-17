# Creating Groups

Groups are used to categorize samples/columns in an matrix so that MatCalc understands how to group them.

The Groups panel can be found on the upper right side of the main MatCalc window.

## Creating a group

1. Click the **Add Group** button to load the create group dialog.
2. Each group must have a name.
3. A group uses search patterns to find related samples. The system searches the header row of the matrix. Type in the search terms for your group. 
4. Multiple search terms can be separated by comma, e.g. **CB,CC**.
5. If you understand how to form regular expressions, you can use these when defining the group. Make the sure **Regular expression** option is checked.
6. Choose a color for your group so you can easily distinguish it from others. All groups are initially assigned a random color, which you are free to change.

If your samples do not have names that lend themselves to being group, i.e. they are very disparate and do not contain common words or part words, you can load a list of sample names from either a text or Excel file.

1. Click the **Load...** button.
2. Choose a text or Excel file. The first row is ignored (it is treated as a header) and there must be one sample name per row.

## Saving groups

You can save groups you have defined for reuse.

1. Click the **Save groups** button.
2. Choose a location for saving your groups file.
3. The groups file is text based and may be manually editing in any text editor.

## Loading groups

Saved groups can be loaded using the **Import** button.

## Deleting groups

Use the **Remove group** (trash can) button to delete groups. This only affects currently loaded groups in MatCalc. Saved group files are not affected.