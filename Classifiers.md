# Classifiers

Classifiers use expression differences between two phenotypes to create a model that can classify other features by which of the two phenotypes they are most similar. Both the [T-Test](T-Test) and [Pattern Discovery](Pattern_Discovery) modules generate suitable output to make a classifier.

When classifying samples, make sure the expression is on the same scale as the classifier. Do not, for example, try to classify log transformed data if you built the classifier with linear data.

## Instructions

1. To make a classifier you will need to load a matrix with each row representing a feature (e.g. gene) and having a row name (e.g. gene symbol).
2. Load/create at least two groups to describe the phenotypes of the samples in the matrix.
3. Click on the **Statistics** tab.
4. Click on the **Add Classifier** button.
5. Give your classifier a name.
6. Choose the two phenotypes/groups you want to classify samples with.
7. Choose the Annotation column you want to use classification. For example, if you are classifying rows by gene symbol, choose the gene symbol column in your matrix.
8. Click **OK** to create your classifier.
9. Load a matrix of samples you want to classify. Each row should correspond to a feature and the row names should match those in your classifier matrix.
10. Click on the **Classify** button.
11. In the Classifier dialog, select the classifiers you want to use.
12. The significance of the classifier score is determined by a bootstrapping procedure to repeatedly randomize your input data to estimate how likely it is to expect a given classifier score. Change the number of permutations you want to use. The default of 10,000 permutations is a suitable starting point.
13. Click on **OK** to classify your samples and generate a scatter plot of the scores.
14. Whilst in the Classifier dialog you can export your classifiers for re-use.
15. Use the **Export** button to export all the listed classifiers.
16. Use the **Import** button to load classifiers from a file.

