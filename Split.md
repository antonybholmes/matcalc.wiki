# Split

Split takes a large matrix and splits it into smaller sub-matrices by grouping together common rows or columns. This method works best for files with repetitive ids such as chromosomes where you might find it desirable to split the file by chromosome.

## Split by column

1. Load a matrix.
2. Select a column you want to split on.
3. Click on the **Data** tab and then the **Split** button.
4. Choose **Split on column values**.
5. Select whether you want to create zip file of the sub-matrices and/or view each new sub-matrix.
6. The new matrices will be created. If you choose to create a zip file, each sub-matrix will be added as text file named by the splitting id.

## Split by group

If you load some matrix groups, you can decompose the matrix into the sub-matrices containing just the columns in each group. The number of rows will remain the same as the original matrix.

1. Load a matrix.
2. Load or create some groups. For more information on creating groups see [Groups](Groups).
3. Select a column you want to split on.
4. Click on the **Data** tab and then the **Split** button.
5. Choose **Split by group**.
6. Select whether you want to create zip file of the sub-matrices and/or view each new sub-matrix.
7. The new matrices will be created. If you choose to create a zip file, each sub-matrix will be added as text file named by the group id.