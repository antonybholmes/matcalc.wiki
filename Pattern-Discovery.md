# Pattern Discovery

Pattern discovery allows you to find differentially expressed genes between two phenotypes in an expression matrix. It can be used as an alternative to a T-test. Unlike the T-test, you have more control over expression behavior in individual samples and genes. The behavior of samples is controlled by a comb defining the samples that have a normalized expression within a range delta. The smaller the delta, the closer the expression of the samples. A support parameter defines how many samples must appear in the comb, thus setting the support to a number less than the number of samples means that you can allow one or samples to behave differently to the others (perhaps the experiment failed) whilst still allowing a gene to be called differentially expressed.

Each gene is considered independently of the others. All of the genes with acceptable patterns are merged and the largest cluster of genes with an intersection of combs that still meets the delta and support criteria is considered the maximal, valid pattern and is returned in a table of genes and optionally a ranked heat map.

## File Format

* Your text/xlsx file must contain a header row listing the sample names. 
* The first column must ids/gene symbols. When loading the matrix, you must have at least one annotation column. For details on how to load an expression matrix see [Loading an expression matrix](Loading).

## Instructions

1. Open an expression matrix.
2. Create or load some groups to categorize the phenotypes you want to test. For details on how to create groups see [Creating Groups](Creating_Groups).
3. Click on the **Statistics** ribbon.
4. Click on the **Pattern Discovery** button.
5. Choose the **phenotype** and **control** groups you want to compare. Results are always relative to the phenotype. The algorithm compares phenotype to control and control to phenotype and keeps only those genes which are found in both directions.
6. Choose a minimum support for the groups. The support specifies the minimum number of samples in each pattern. If you check the **Only** option, the search will look for combs with exactly the minimum number of samples present.
7. Choose whether the data is log transformed.
8. Choose whether the intersection of phenotype and control genes should be used. This option tests for differential expression in both directions between control and phenotype and then intersects the genes that are moving in either direction. This is the recommended default. If this option is not selected, the union of all genes that are differentially expressed in either direction are used.
7. Select a delta between 0 and 1. The delta specifies how tightly the phenotype samples should cluster together. The smaller this value, the more similar the phenotype samples must be to each other and the more different from the control samples they must be. A delta of 0.05 is a reasonable starting default.
8. Choose a minimum number of genes that should be in a given pattern.
9. Choose a minimum z-score for samples in the pattern.
10. Choose if the data is log2 transformed or should be log2 transformed before creating patterns.
11. If you want to see a heat map of the results, check the **Plot** option.
12. The **Patterns** panel will be loaded into the MatCalc window showing you all of the patterns found.
13. Choose the pattern options you would like. You can take the intersection or union of as many patterns as available.
14. If **Merge patterns** is selected. Genes are merged into up and down-regulated sets for the two phenotypes. If this option is switched off, the individual patterns can be displayed stacked on top of each other.
15. If **Unique samples** is selected, genes are only included once in the results table and plot, no matter how many patterns they occur in.
16. Patterns can be re-ordered by clicking and holding down the mouse on the three line (burger) icon next to a pattern and dragging to move the item up or down the list. Patterns are rendered in the order given in the panel.
17. You can use the output table from Pattern Discovery to create a classifier to assign other samples between two phenotypes. For more information on Classifiers, see [Classifiers](Classifiers).

## Working with patterns

When Pattern Discovery runs, it may generate multiple patterns based on the search criteria.

* A side panel in the main MatCalc window will be created showing you all of the patterns and allowing you to merge them to look for commonality between patterns.
* Patterns are split by phenotype and ordered by support and gene size.
* Patterns are annotated using the following nomenclature: **<3, 100> (2, 4, 6)**. This means the pattern has a support of **3**, contains **100** genes and was formed from samples **2**, **4**, and **6** from the list of input samples (samples are numbered **1** to **n** in the order they appear in the matrix.)
* To take the intersection of some patterns, check the patterns of interest, check **Intersection** button, and choose **Update...** to create the merge of the patterns.
* To take the union of some patterns, check the patterns of interest, check **Union** button, and choose **Update...**.
* Checking the **Plot** option will create