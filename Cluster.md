# Cluster

Hierarchical clustering of data.

## Instructions

1. Load a matrix.
2. Optionally, create or load some groups to describe each column. For more information on creating groups, see [Creating Groups](Creating_Groups).
3. Change to the **Plot** tool bar and click on the **Cluster** button.
4. Select your cluster options and click **OK**. Cluster options are explained below.
5. A hierarchical clustergram of your data will be displayed.

## Options

* **Distance** - the measure of how similar samples are.
* **Linkage** - Uses the distance measure to decide how close two samples are which cluster to assign them to.
* **Cluster rows** - whether to cluster the matrix's rows. By default this option is off. The problem space squares with the number of rows so if you try to cluster more than 1,000 rows, it will take a long time and a lot of computational power to create the clustergram.
* **Cluster columns** - whether to cluster the matrix's columns. By default this option is on since it assumes you have fewer than 1,000 columns to cluster.
* **Show heat map** - whether to display a heat map with the clustergrams displayed. The heat map represents your input matrix with the rows and/or columns re-ordered to match the clustergrams.






