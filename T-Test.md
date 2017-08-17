# T-Test

Perform a student T-test between two groups of columns in a matrix. This tool is primarily designed for analyzing the differentially expressed genes in two phenotype in an expression matrix.

## Instructions

1. Load a matrix. The matrix must have a header and the first column must contain the ids (e.g. gene symbols) of interest.
2. Create at least two groups representing the columns you want to compare. For more information on creating groups, see [Creating Groups](Creating_Groups).
3. Columns/samples do not have to be located consecutively in the matrix.
4. Click on the **Statistics** tab and click on the "T-Test" button.
5. Specify the options you want to use for the T-test.
6. You should specify if your data is already log transformed or whether you want to log transform it.
7. Choose the columns/samples you want to compare in the **vs** section of **group options**.
8. The bottom left options let you control whether you want to generate a heat map of the differentially expressed ids ordered by Z-score and whether you want to reset the history before running the T-test. For more information on resetting the history see [History](History).