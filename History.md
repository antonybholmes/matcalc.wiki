# History

An important feature of MatCalc is the live history, which is display on the right side of the screen. Much like MATLAB, the history pane records every operation and transformation you apply to a loaded matrix. You can thus see of the transformation steps in a pipeline of operations and easily switch between each matrix to see what changed.

1. Click on a history item to load the matrix associated with that step.
2. The history item you selected last, is considered the current history item. You will notice that all history items after the current item are grayed out. 
3. If you apply a function to the current history item, any history items after this item will be deleted and replaced with a new history step for the function you just applied. The gray color indicates that a history item is volatile and can be replaced/deleted.
4. Some tools will give you the option of **resetting** the history before running the tool. This is provided as convenience if you want to run a tool multiple times from the same starting matrix to test how parameter changes affect the outcome.
5. Resetting the history will erase all your history steps except the first, which is always the file open step.