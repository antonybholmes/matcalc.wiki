# NewDendrogram

NewDendrogram provides the same functionality as the original Windows NewDendrogram application, but is compatible with Windows. It is a variant of hierarchical clustering that log transforms and filters genes before clustering.

## Instructions

1. Load a matrix. The matrix must have a header and the first column must contain the ids (e.g. gene symbols) of interest.
2. Optionally create/load some groups if you want the samples colored on the clustergram plot. For more information on creating groups, see [Creating Groups](Creating_Groups).
3. Click on the **NewDendrogram** button.
5. Select the clustering options you want. These are explained in more detail below.
6. Choose if you want a clustergram plot to be generated and whether you want to cluster by rows, columns or both. You can cluster up to approximately 1,000 rows/columns. You may find the plotting takes a long time to render if you try to cluster a large number of samples/genes.

## Options

### Transform

* If you choose **None** the matrix data will be left untouched.
* If you choose **Log 2** the matrix will be log2 transformed before filtering and plotting.
* If you choose **Log 10** the matrix will be log10 transformed before filtering and plotting.

Note that log transforming the data will 1 to all data points to ensure the minimum log value is zero. If you prefer to log the data in an alternative manner, log the data using a separate utility and and then run NewDendrogram using the **None** option.

### Filtering

* The minimum expression option will set all values below the threshold to the threshold to ensure every data point has a minimum value
* The **minimum standard deviation** filter removes all genes who standard deviation across all samples is smaller than the supplied threshold. The smaller the standard deviation, the tighter the expression values are clustered together and the smaller the probability of them displaying phenotype signals.

### Clustering

Determines how the data should be clustered once filtered.

* Distance. Choose from Euclidian, Manhattan, Maximum, or Pearson. We recommend Pearson for gene expression data.
* Linkage determines how samples are clustered based on the distance algorithm. We recommend average linkage for most computations.
* Clustering by rows is not recommended if you have more than 1,000 genes since this step is very time consuming and processor intensive and may take several hours to generate a plot.

### Display Options

The show heat map button controls whether a heat map is created once the data is clustered.